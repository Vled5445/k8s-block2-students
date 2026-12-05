# Блок 2. Конфигурация и доступ в Kubernetes

Выполнил: Подсадный Владислав. Среда: minikube, Docker, Kubernetes; для опытов использованы отдельные namespaces `lab-vlad-2`, `lab-vlad-final`, `lab-vlad-2-incident`, чтобы не изменять объекты первой лабораторной. Использован учебный образ `calc-app:v2`.

## 0–4. Конфигурация через переменные окружения

Образ v2 собран и загружен в minikube, контроллер ingress включён. В исходном запуске `/config` показал имя `calc-app` и точность 2 ([вывод](#file-0)). Это значения по умолчанию в `app/app.py`: они задаются через `os.getenv`, а не в манифесте. Вшитые настройки затрудняют перенос между окружениями: изменение требует изменения приложения или конфигурации запуска.

ConfigMap `calc-config` хранит `APP_NAME=calc-prod`, `CALC_PRECISION="4"`. Значения в `data` — строки: API ConfigMap определяет их как строковые пары ключ–значение. В кавычках `4` остаётся строкой YAML; без них это число и API не примет его как строку. Серверный dry-run вернул ошибку типа ([вывод](#file-3)); клиентский dry-run в этой версии kubectl ошибку не обнаружил ([вывод](#file-2)). Объекты хранятся в etcd кластера. После подключения `envFrom` приложение показало точность 4 ([вывод](#file-4)). После изменения ConfigMap на 1 старый процесс продолжал видеть 4, а после rolling restart — 1 ([до](#file-6), [после](#file-5)). Переменные окружения задаются контейнеру при старте и не обновляются в работающем процессе. Для доступности нужны несколько готовых реплик, readiness probe и rolling update без недоступных реплик.

## 5–8. Файлы конфигурации и Secret

| Способ | Обновление без перезапуска | Что нужно приложению | Целый файл |
|---|---|---|---|
| Переменные окружения | Нет | Перезапустить контейнер | Неудобно |
| Файл из ConfigMap | Да, с задержкой | Перечитать файл | Удобно |



ConfigMap смонтирован в `/etc/calc/app.conf`. Без пересоздания Pod содержимое сменилось с `mode = production` на `mode = debug`: [до](#file-8), [после](#file-7). Kubernetes обновляет проекцию тома с задержкой; приложение должно перечитать файл. Монтирование через `subPath` автоматически не обновляется. В отличие от env, файл подходит для целых конфигураций и может обновиться без restart.

Secret `db-credentials` создан с учебными значениями из задания. `/config` показал `calc_user` и `s3cret-pass` ([вывод](#file-9)). Base64 — кодирование, а не шифрование; доступ ограничивают RBAC и другие меры, включая шифрование Secret в etcd при соответствующей настройке. Secret не следует выводить в логи, коммитить или отдавать через HTTP в настоящем сервисе. В манифесте с Secret отдельно заданы `env` и `envFrom`, поэтому обе группы настроек доступны одновременно. Для задачи 8 создан отдельный учебный Secret с примером `newpassword`, успешно декодированный ([вывод](#file-10)); это демонстрационный пароль, не настоящий доступ.

## 9–15. Service и Ingress

ClusterIP предназначен для доступа внутри кластера. Из Pod запрос на `calc-service` вернул 42 ([вывод](#file-11)); наличие локальной службы на компьютере само по себе не доказывает доступность ClusterIP снаружи. При неправильном selector endpoints стали `<none>` ([вывод](#file-13)); Service выбирает Pod по совпадающим labels. После исправления проверен NodePort, доступ с Mac выполнен через туннель minikube ([Service](#file-15), [ответ](#file-14)).

| Тип | Доступ | Применение |
|---|---|---|
| ClusterIP | внутри кластера | внутренняя БД или API |
| NodePort | порт каждого узла, при наличии маршрута | временная демонстрация |
| LoadBalancer | внешний адрес балансировщика при поддержке провайдера | публичный сервис в облаке |

PostgreSQL для внутреннего приложения — ClusterIP; публичный сайт — Ingress за балансировщиком либо LoadBalancer; демонстрация — NodePort при доступности узла. Service ingress-контроллера имеет тип NodePort: контроллер принимает внешний трафик и направляет его по правилам к внутренним сервисам. Одного Ingress хватает для нескольких правил по host. В нашем случае `calc.local` направляет в калькулятор, `web.local` — в nginx; оба ответа получены через port-forward ingress-controller и HTTP Host ([калькулятор](#file-18), [nginx](#file-19)). На macOS это не требует изменения `/etc/hosts`, но такой способ отличается от проверки локальной DNS-записи.

## 16. Диагностика инцидента

В изолированном пространстве применён учебный неисправный набор. Так как образ v3 в кластере уже существует, вместо него для имитации отсутствующего образа использован `calc-app:v-missing`.

| Поломка | Как обнаружить | Исправление |
|---|---|---|
| Ingress ссылается на `calc-svc` | `kubectl describe ingress` и сравнение с именем Service | backend `calc-service` |
| Service выбирает `app=calc-ap` | selector и endpoints | `app=calc-app` |
| отсутствующий образ | состояние Pod и events | `calc-app:v2` |

[До](#file-21), [после](#file-20), [проверка health](#file-22). Сразу после применения Ingress сначала вернул 503, затем после распространения конфигурации — `{"status":"ok"}`.

## 17. Итог

Путь запроса: клиент → ingress-controller → правило host/path → Service → выбранный готовый Pod → контейнер. Финальная сборка в отдельном namespace использует ConfigMap, Deployment, Service и Ingress; запрос с заголовком `Host: final.local` вернул `calc-final` ([результат](#file-23)). При повторной проверке в отдельном namespace с готовым манифестом Deployment стал готов за 4,22 секунды; время подготовки манифеста в замер не входило ([журнал](#file-25), [ответ](#file-24)). При повторе использовалось имя repeat-final.local. Исходное время выполнения не измерялось.


---

## Приложение: манифесты и выводы команд

<a id="file-0"></a>

### evidence/01-default.txt

```
{"app_name":"calc-app","calc_precision":2,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}


```

<a id="file-1"></a>

### evidence/02-invalid-configmap.txt

```
apiVersion: v1
data:
  APP_NAME: calc-prod
  CALC_PRECISION: "1"
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"APP_NAME":"calc-prod","CALC_PRECISION":"4"},"kind":"ConfigMap","metadata":{"annotations":{},"name":"calc-config","namespace":"lab-vlad-2"}}
  creationTimestamp: "2026-12-02T19:17:24Z"
  name: calc-config
  namespace: lab-vlad-2
  resourceVersion: "26883"
  uid: 5a0bfaef-ce59-4f5c-9597-8069cb2bb84a

```

<a id="file-2"></a>

### evidence/02-invalid-create.txt

```
apiVersion: v1
data:
  APP_NAME: calc-prod
  CALC_PRECISION: 4
kind: ConfigMap
metadata:
  name: calc-config
  namespace: lab-vlad-2

```

<a id="file-3"></a>

### evidence/02-invalid-server.txt

```
Error from server (BadRequest): error when creating "STDIN": ConfigMap in version "v1" cannot be handled as a ConfigMap: json: cannot unmarshal number into Go struct field ConfigMap.data of type string

```

<a id="file-4"></a>

### evidence/03-config.txt

```
{"app_name":"calc-prod","calc_precision":4,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}


```

<a id="file-5"></a>

### evidence/04-after-restart.txt

```
{"app_name":"calc-prod","calc_precision":1,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}


```

<a id="file-6"></a>

### evidence/04-before-restart.txt

```
{"app_name":"calc-prod","calc_precision":4,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}


```

<a id="file-7"></a>

### evidence/05-after.txt

```
mode = debug
log_level = info

```

<a id="file-8"></a>

### evidence/05-before.txt

```
mode = production
log_level = info

```

<a id="file-9"></a>

### evidence/07-secret.txt

```
{"app_name":"calc-prod","calc_precision":1,"db_password":"s3cret-pass","db_user":"calc_user"}


```

<a id="file-10"></a>

### evidence/08-example.txt

```
newpassword
```

<a id="file-11"></a>

### evidence/09-service.txt

```
{"app":"calc-prod","result":42.0}


```

<a id="file-12"></a>

### evidence/10-before.txt

```
NAME                 ADDRESSTYPE   PORTS   ENDPOINTS                                         AGE
calc-service-rprbr   IPv4          5000    10.244.0.16,10.244.0.17,10.244.0.18 + 1 more...   115s

```

<a id="file-13"></a>

### evidence/10-broken.txt

```
NAME           ENDPOINTS   AGE
calc-service   <none>      2m8s

```

<a id="file-14"></a>

### evidence/11-nodeport-response.txt

```
{"app":"calc-prod","result":42.0}

```

<a id="file-15"></a>

### evidence/11-nodeport.txt

```
NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE    SELECTOR
calc-service   NodePort   10.107.212.62   <none>        80:31462/TCP   2m8s   app=calc-app

```

<a id="file-16"></a>

### evidence/14-ingress-response.txt

```
{"app":"calc-prod","result":42.0}

```

<a id="file-17"></a>

### evidence/14-ingress.txt

```
NAME           CLASS   HOSTS        ADDRESS   PORTS   AGE
calc-ingress   nginx   calc.local             80      0s

```

<a id="file-18"></a>

### evidence/15-calc.txt

```
{"app":"calc-prod","result":42.0}

```

<a id="file-19"></a>

### evidence/15-web.txt

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>

```

<a id="file-20"></a>

### evidence/16-incident-after.txt

```
NAME                                     CLASS   HOSTS            ADDRESS   PORTS   AGE
ingress.networking.k8s.io/calc-ingress   nginx   incident.local             80      18s

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/calc-service   ClusterIP   10.106.83.54   <none>        80/TCP    18s   app=calc-app

NAME                            READY   STATUS        RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/calc-app-58b78d4568-vgb29   1/1     Running       0          1s    10.244.0.50   minikube   <none>           <none>
pod/calc-app-7f987db5f5-n7w75   0/1     Terminating   0          18s   10.244.0.49   minikube   <none>           <none>

NAME                     ENDPOINTS          AGE
endpoints/calc-service   10.244.0.50:5000   18s

```

<a id="file-21"></a>

### evidence/16-incident-before.txt

```
NAME                            READY   STATUS    RESTARTS   AGE   IP       NODE       NOMINATED NODE   READINESS GATES
pod/calc-app-7f987db5f5-n7w75   0/1     Pending   0          0s    <none>   minikube   <none>           <none>

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/calc-service   ClusterIP   10.106.83.54   <none>        80/TCP    0s    app=calc-ap

NAME                                     CLASS   HOSTS            ADDRESS   PORTS   AGE
ingress.networking.k8s.io/calc-ingress   nginx   incident.local             80      0s

```

<a id="file-22"></a>

### evidence/16-incident-response.txt

```
{"status":"ok"}

```

<a id="file-23"></a>

### evidence/17-final.txt

```
{"app_name":"calc-final","calc_precision":4,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}

```

<a id="file-24"></a>

### evidence/17-repeat-response.txt

```
{"app_name":"calc-final","calc_precision":4,"db_password":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>","db_user":"<\u043d\u0435 \u0437\u0430\u0434\u0430\u043d>"}

```

<a id="file-25"></a>

### evidence/17-repeat-timed.txt

```
Повторный запуск с подготовленным манифестом, отдельное пространство lab-vlad-final-repeat.
$ kubectl apply -f solution/final-repeat.yaml
namespace/lab-vlad-final-repeat created
configmap/calc-config created
deployment.apps/calc-app created
service/calc-service created
ingress.networking.k8s.io/calc-ingress created

$ kubectl rollout status deployment/calc-app -n lab-vlad-final-repeat --timeout=120s
Waiting for deployment "calc-app" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 2 updated replicas are available...
deployment "calc-app" successfully rolled out

Время от запуска apply до готовности Deployment: 4.22 с
$ kubectl get pods,svc,ingress -n lab-vlad-final-repeat
NAME                           READY   STATUS    RESTARTS   AGE
pod/calc-app-5f78c7765-6q75v   1/1     Running   0          3s
pod/calc-app-5f78c7765-ndlbw   1/1     Running   0          3s

NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/calc-service   ClusterIP   10.110.23.117   <none>        80/TCP    3s

NAME                                     CLASS   HOSTS                ADDRESS   PORTS   AGE
ingress.networking.k8s.io/calc-ingress   nginx   repeat-final.local             80      3s

```

<a id="file-26"></a>

### solution/configmap-file.yaml

```
apiVersion: v1
kind: ConfigMap
metadata: {name: calc-file-config, namespace: lab-vlad-2}
data:
  app.conf: |
    mode = production
    log_level = info

```

<a id="file-27"></a>

### solution/configmap.yaml

```
apiVersion: v1
kind: ConfigMap
metadata: {name: calc-config, namespace: lab-vlad-2}
data:
  APP_NAME: calc-prod
  CALC_PRECISION: "4"

```

<a id="file-28"></a>

### solution/deployment-config.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc-app
  namespace: lab-vlad-2
spec:
  replicas: 2
  selector:
    matchLabels: {app: calc-app}
  template:
    metadata:
      labels: {app: calc-app}
    spec:
      containers:
        - name: calc-app
          image: calc-app:v2
          imagePullPolicy: Never
          envFrom:
            - configMapRef:
                name: calc-config
          ports:
            - containerPort: 5000

```

<a id="file-29"></a>

### solution/deployment-secret.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc-app
  namespace: lab-vlad-2
spec:
  replicas: 2
  selector:
    matchLabels: {app: calc-app}
  template:
    metadata:
      labels: {app: calc-app}
    spec:
      containers:
        - name: calc-app
          image: calc-app:v2
          imagePullPolicy: Never
          env:
            - name: DB_USER
              valueFrom:
                secretKeyRef: {name: db-credentials, key: username}
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef: {name: db-credentials, key: password}
          envFrom:
            - configMapRef:
                name: calc-config
          volumeMounts:
            - name: config-volume
              mountPath: /etc/calc
          ports:
            - containerPort: 5000
      volumes:
        - name: config-volume
          configMap:
            name: calc-file-config

```

<a id="file-30"></a>

### solution/deployment-volume.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc-app
  namespace: lab-vlad-2
spec:
  replicas: 2
  selector:
    matchLabels: {app: calc-app}
  template:
    metadata:
      labels: {app: calc-app}
    spec:
      containers:
        - name: calc-app
          image: calc-app:v2
          imagePullPolicy: Never
          envFrom:
            - configMapRef:
                name: calc-config
          volumeMounts:
            - name: config-volume
              mountPath: /etc/calc
          ports:
            - containerPort: 5000
      volumes:
        - name: config-volume
          configMap:
            name: calc-file-config

```

<a id="file-31"></a>

### solution/deployment.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc-app
  namespace: lab-vlad-2
spec:
  replicas: 2
  selector:
    matchLabels: {app: calc-app}
  template:
    metadata:
      labels: {app: calc-app}
    spec:
      containers:
        - name: calc-app
          image: calc-app:v2
          imagePullPolicy: Never
          ports:
            - containerPort: 5000

```

<a id="file-32"></a>

### solution/final-repeat.yaml

```
apiVersion: v1
kind: Namespace
metadata: {name: lab-vlad-final-repeat}
---
apiVersion: v1
kind: ConfigMap
metadata: {name: calc-config, namespace: lab-vlad-final-repeat}
data: {APP_NAME: calc-final, CALC_PRECISION: "4"}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: calc-app, namespace: lab-vlad-final-repeat}
spec:
  replicas: 2
  selector: {matchLabels: {app: calc-app}}
  template:
    metadata: {labels: {app: calc-app}}
    spec:
      containers:
      - name: calc
        image: calc-app:v2
        imagePullPolicy: Never
        envFrom: [{configMapRef: {name: calc-config}}]
        ports: [{containerPort: 5000}]
---
apiVersion: v1
kind: Service
metadata: {name: calc-service, namespace: lab-vlad-final-repeat}
spec:
  selector: {app: calc-app}
  ports: [{port: 80, targetPort: 5000}]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: calc-ingress, namespace: lab-vlad-final-repeat}
spec:
  ingressClassName: nginx
  rules:
  - host: repeat-final.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: calc-service, port: {number: 80}}}

```

<a id="file-33"></a>

### solution/final.yaml

```
apiVersion: v1
kind: Namespace
metadata: {name: lab-vlad-final}
---
apiVersion: v1
kind: ConfigMap
metadata: {name: calc-config, namespace: lab-vlad-final}
data: {APP_NAME: calc-final, CALC_PRECISION: "4"}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: calc-app, namespace: lab-vlad-final}
spec:
  replicas: 2
  selector: {matchLabels: {app: calc-app}}
  template:
    metadata: {labels: {app: calc-app}}
    spec:
      containers:
      - name: calc
        image: calc-app:v2
        imagePullPolicy: Never
        envFrom: [{configMapRef: {name: calc-config}}]
        ports: [{containerPort: 5000}]
---
apiVersion: v1
kind: Service
metadata: {name: calc-service, namespace: lab-vlad-final}
spec:
  selector: {app: calc-app}
  ports: [{port: 80, targetPort: 5000}]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: calc-ingress, namespace: lab-vlad-final}
spec:
  ingressClassName: nginx
  rules:
  - host: final.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: calc-service, port: {number: 80}}}

```

<a id="file-34"></a>

### solution/incident/01-ingress.yaml

```
# Поломка 1 из 3. Ingress указывает... куда?
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: calc-ingress
  namespace: lab-vlad-2-incident
spec:
  ingressClassName: nginx
  rules:
    - host: incident.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: calc-svc          # <-- ?
                port:
                  number: 80

```

<a id="file-35"></a>

### solution/incident/02-service.yaml

```
# Поломка 2 из 3. Service с опечаткой в selector
apiVersion: v1
kind: Service
metadata:
  name: calc-service
  namespace: lab-vlad-2-incident
spec:
  type: ClusterIP
  selector:
    app: calc-ap                        # <-- ?
  ports:
    - port: 80
      targetPort: 5000

```

<a id="file-36"></a>

### solution/incident/03-deployment.yaml

```
# Поломка 3 из 3. Deployment с несуществующим образом
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc-app
  namespace: lab-vlad-2-incident
spec:
  replicas: 1
  selector:
    matchLabels:
      app: calc-app
  template:
    metadata:
      labels:
        app: calc-app
    spec:
      containers:
        - name: calc-app
          image: calc-app:v-missing            # <-- ?
          imagePullPolicy: Never
          ports:
            - containerPort: 5000

```

<a id="file-37"></a>

### solution/ingress.yaml

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: calc-ingress, namespace: lab-vlad-2}
spec:
  ingressClassName: nginx
  rules:
  - host: calc.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: calc-service
            port: {number: 80}

```

<a id="file-38"></a>

### solution/secret-example.yaml

```
# Только учебное значение. Настоящие секреты в Git не хранятся.
apiVersion: v1
kind: Secret
metadata: {name: api-token, namespace: lab-vlad-2}
type: Opaque
data:
  password: bmV3cGFzc3dvcmQ=

```

<a id="file-39"></a>

### solution/service.yaml

```
apiVersion: v1
kind: Service
metadata: {name: calc-service, namespace: lab-vlad-2}
spec:
  type: ClusterIP
  selector: {app: calc-app}
  ports:
    - port: 80
      targetPort: 5000

```

<a id="file-40"></a>

### solution/web-ingress.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, namespace: lab-vlad-2}
spec:
  replicas: 1
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers: [{name: web, image: 'nginx:alpine', ports: [{containerPort: 80}]}]
---
apiVersion: v1
kind: Service
metadata: {name: web, namespace: lab-vlad-2}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 80}]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: calc-ingress, namespace: lab-vlad-2}
spec:
  ingressClassName: nginx
  rules:
  - host: calc.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: calc-service, port: {number: 80}}}
  - host: web.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: {service: {name: web, port: {number: 80}}}

```

