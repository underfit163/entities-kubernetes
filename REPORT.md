# Отчет: ConfigMap, Secret, PVC, Ingress

```
PS D:\projects\controllers-kubernetes> k3d cluster create lab --agents 2 `
>>   --port "80:80@loadbalancer" `
>>   --port "443:443@loadbalancer"
INFO[0000] portmapping '80:80' targets the loadbalancer: defaulting to [servers:*:proxy agents:*:proxy]
INFO[0000] portmapping '443:443' targets the loadbalancer: defaulting to [servers:*:proxy agents:*:proxy]
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-lab'
INFO[0000] Created image volume k3d-lab-images
INFO[0000] Starting new tools node...
INFO[0000] Starting node 'k3d-lab-tools'
INFO[0001] Creating node 'k3d-lab-server-0'
INFO[0001] Creating node 'k3d-lab-agent-0'
INFO[0001] Creating node 'k3d-lab-agent-1'
INFO[0001] Creating LoadBalancer 'k3d-lab-serverlb'
INFO[0002] Using the k3d-tools node to gather environment information
INFO[0002] Starting new tools node...
INFO[0003] Starting node 'k3d-lab-tools'
INFO[0004] Starting cluster 'lab'
INFO[0004] Starting servers...
INFO[0004] Starting node 'k3d-lab-server-0'
INFO[0009] Starting agents...
INFO[0011] Starting node 'k3d-lab-agent-0'
INFO[0011] Starting node 'k3d-lab-agent-1'
INFO[0014] Starting helpers...
INFO[0014] Starting node 'k3d-lab-serverlb'
INFO[0022] Injecting records for hostAliases (incl. host.k3d.internal) and for 5 network members into CoreDNS configmap...
INFO[0024] Cluster 'lab' created successfully!
INFO[0024] You can now use it like this:
kubectl cluster-info

PS D:\projects\controllers-kubernetes> kubectl get nodes
NAME               STATUS   ROLES                  AGE   VERSION
k3d-lab-agent-0    Ready    <none>                 14s   v1.31.5+k3s1
k3d-lab-agent-1    Ready    <none>                 14s   v1.31.5+k3s1
k3d-lab-server-0   Ready    control-plane,master   19s   v1.31.5+k3s1
PS D:\projects\controllers-kubernetes> kubectl get svc -n kube-system
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
kube-dns         ClusterIP      10.43.0.10      <none>        53/UDP,53/TCP,9153/TCP       26s
metrics-server   ClusterIP      10.43.49.111    <none>        443/TCP                      26s
traefik          LoadBalancer   10.43.204.173   <pending>     80:32495/TCP,443:31747/TCP   5s
PS D:\projects\controllers-kubernetes> kubectl get svc -n kube-system
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP                        PORT(S)                      AGE
kube-dns         ClusterIP      10.43.0.10      <none>                             53/UDP,53/TCP,9153/TCP       44s
metrics-server   ClusterIP      10.43.49.111    <none>                             443/TCP                      44s
traefik          LoadBalancer   10.43.204.173   172.24.0.3,172.24.0.4,172.24.0.5   80:32495/TCP,443:31747/TCP   23s
PS D:\projects\controllers-kubernetes> cd D:\projects\entities-kubernetes
PS D:\projects\entities-kubernetes> kubectl apply -f configmap.yaml
configmap/app-config created
PS D:\projects\entities-kubernetes> kubectl apply -f configmap-pod.yaml
pod/config-test created
PS D:\projects\entities-kubernetes> kubectl exec config-test -- env | findstr APP_
APP_COLOR=blue
APP_MODE=dev
PS D:\projects\entities-kubernetes> kubectl apply -f secret.yaml
secret/db-secret created
PS D:\projects\entities-kubernetes> kubectl apply -f secret-pod.yaml
pod/secret-test created
PS D:\projects\entities-kubernetes> kubectl get pods
NAME          READY   STATUS    RESTARTS   AGE
config-test   1/1     Running   0          6m41s
secret-test   1/1     Running   0          21s
PS D:\projects\entities-kubernetes> kubectl exec secret-test -- cat /etc/secrets/DB_PASS
secret123
PS D:\projects\entities-kubernetes> kubectl exec secret-test -- cat /etc/secrets/DB_USER
demo
PS D:\projects\entities-kubernetes> kubectl exec secret-test -- cat /etc/secrets
cat: read error: Is a directory
command terminated with exit code 1
PS D:\projects\entities-kubernetes> kubectl apply -f pvc.yaml
persistentvolumeclaim/logs-pvc created
PS D:\projects\entities-kubernetes> kubectl apply -f logger-pod.yaml
pod/logger created
PS D:\projects\entities-kubernetes> kubectl get pvc
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
logs-pvc   Bound    pvc-eeca9ac4-2767-4d1f-8755-f45585d7c731   1Gi        RWO            local-path     <unset>                 17s
PS D:\projects\entities-kubernetes> kubectl exec -it logger -- tail -f /data/log.txt
Sat Nov  8 13:49:45 UTC 2025
Sat Nov  8 13:49:50 UTC 2025
Sat Nov  8 13:49:55 UTC 2025
Sat Nov  8 13:50:00 UTC 2025
Sat Nov  8 13:50:05 UTC 2025
Sat Nov  8 13:50:10 UTC 2025
Sat Nov  8 13:50:15 UTC 2025
Sat Nov  8 13:50:20 UTC 2025
Sat Nov  8 13:50:26 UTC 2025
Sat Nov  8 13:50:30 UTC 2025
Sat Nov  8 13:50:35 UTC 2025
Sat Nov  8 13:50:41 UTC 2025
Sat Nov  8 13:50:46 UTC 2025
Sat Nov  8 13:50:51 UTC 2025
Sat Nov  8 13:50:56 UTC 2025
Sat Nov  8 13:51:01 UTC 2025
^Ccommand terminated with exit code 130
PS D:\projects\entities-kubernetes> kubectl apply -f complex-deployment.yaml
configmap/web-config created
persistentvolumeclaim/web-pvc created
error: error parsing complex-deployment.yaml: error converting YAML to JSON: yaml: line 30: mapping values are not allowed in this context
PS D:\projects\entities-kubernetes> kubectl apply -f complex-deployment.yaml
configmap/web-config unchanged
persistentvolumeclaim/web-pvc unchanged
deployment.apps/demo-web created
service/demo-web-svc created
ingress.networking.k8s.io/demo-ingress created
PS D:\projects\entities-kubernetes> kubectl get pods,svc,ing,pvc
NAME                            READY   STATUS              RESTARTS   AGE
pod/config-test                 1/1     Running             0          31m
pod/demo-web-5fcb4cf77f-926gt   0/2     ContainerCreating   0          15s
pod/logger                      1/1     Running             0          18m
pod/secret-test                 1/1     Running             0          25m

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/demo-web-svc   ClusterIP   10.43.78.206   <none>        80/TCP    15s
service/kubernetes     ClusterIP   10.43.0.1      <none>        443/TCP   35m

NAME                                     CLASS     HOSTS               ADDRESS                            PORTS   AGE
ingress.networking.k8s.io/demo-ingress   traefik   demo.localtest.me   172.24.0.3,172.24.0.4,172.24.0.5   80      15s

NAME                             STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/logs-pvc   Bound    pvc-eeca9ac4-2767-4d1f-8755-f45585d7c731   1Gi        RWO            local-path     <unset>                 18m
persistentvolumeclaim/web-pvc    Bound    pvc-a0d9b960-4915-499d-a2e5-2f956ae3eda4   100Mi      RWO            local-path     <unset>                 5m20s
PS D:\projects\entities-kubernetes> kubectl get pods,svc,ing,pvc
NAME                            READY   STATUS    RESTARTS   AGE
pod/config-test                 1/1     Running   0          32m
pod/demo-web-5fcb4cf77f-926gt   2/2     Running   0          62s
pod/logger                      1/1     Running   0          19m
pod/secret-test                 1/1     Running   0          25m

NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/demo-web-svc   ClusterIP   10.43.78.206   <none>        80/TCP    62s
service/kubernetes     ClusterIP   10.43.0.1      <none>        443/TCP   36m

NAME                                     CLASS     HOSTS               ADDRESS                            PORTS   AGE
ingress.networking.k8s.io/demo-ingress   traefik   demo.localtest.me   172.24.0.3,172.24.0.4,172.24.0.5   80      62s

NAME                             STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/logs-pvc   Bound    pvc-eeca9ac4-2767-4d1f-8755-f45585d7c731   1Gi        RWO            local-path     <unset>                 19m
persistentvolumeclaim/web-pvc    Bound    pvc-a0d9b960-4915-499d-a2e5-2f956ae3eda4   100Mi      RWO            local-path     <unset>                 6m7s
PS D:\projects\entities-kubernetes> kubectl exec -it pod/demo-web-5fcb4cf77f-926gt -c writer -- cat /usr/share/nginx/html/index.html
<h1>Sat Nov  8 14:09:46 UTC 2025 - Color: blue</h1>
PS D:\projects\entities-kubernetes> curl.exe -H "Host: demo.localtest.me" http://localhost
<h1>Sat Nov  8 14:11:46 UTC 2025 - Color: blue</h1>
```
![img.png](img.png)