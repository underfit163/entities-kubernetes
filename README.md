# Entities kubernetes

* ConfigMap — хранение обычных настроек, конфигов.
* Secret — хранение чувствительных данных.
* PVC (PersistentVolumeClaim) — запрос на дисковое хранилище.
* PV (PersistentVolume) — физическое хранилище (в нашем случае — через StorageClass).
* Deployment с volumeMounts — связывание приложений с ConfigMap/Secret/PVC.
* Ingress — прокси-доступ к сервисам по доменному имени.

#### Домашнее задание для закрепления новых сущностей:

##### 1. ConfigMap как источник конфигурации

Создай ConfigMap app-config с ключами:
* APP_MODE=dev
* APP_COLOR=blue

Подключи ConfigMap в контейнер как переменные окружения.

Проверь внутри пода командой: env | grep APP_

##### 2. Secret для чувствительных данных

Создай Secret db-secret с ключами:
* DB_USER=demo
* DB_PASS=secret123

Примонтируй Secret в под в каталог /etc/secrets.

Проверь внутри пода: cat /etc/secrets/DB_PASS

##### 3. PVC для хранения данных

* Создай PVC logs-pvc размером 1Gi.
* Запусти под с образом busybox, который каждые 5 секунд пишет строку в файл /data/log.txt.
* Проверь: kubectl exec -it <pod-name> -- tail -f /data/log.txt

##### 4. Комплексный Deployment

Создай Deployment demo-web с двумя контейнерами:
* nginx, который раздаёт файлы из /usr/share/nginx/html.
* writer, который пишет в PVC файл index.html (дата + значение переменной $APP_COLOR).
* Настрой Service и Ingress (demo.localtest.me).
Проверка: curl -H "Host: demo.localtest.me" http://127.0.0.1:8080/

##### Чек-лист проверок

* kubectl get cm,secret,pvc,pod,svc,ing — все ресурсы в статусе Running/Bound.
* kubectl describe pvc logs-pvc — статус Bound.
* kubectl exec -it <writer-pod> -- cat /data/index.html — файл содержит данные.
* curl -H "Host: demo.localtest.me" http://127.0.0.1:8080/ — страница открывается.