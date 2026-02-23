# microservices-demo

### Create linode kubernetes cluster
Config:
3 CPU Cores
6 GB RAM
150 GB Storage

After the cluster is created, download the kubeconfig and update for more secure permission
```bash
chmod 600 kubeconfig.yaml
export KUBECONFIG=./kubeconfig.yaml
```

### Deploy
```bash
kubectl create namespace microservices
kubectl apply -f config.yaml -n microservices
```

### Verify
```bash
kubectl get pods -n microservices
NAME                                                READY   STATUS    RESTARTS   AGE
adservice-deployment-85d9897c66-78htd               1/1     Running   0          116s
adservice-deployment-85d9897c66-w8vjk               1/1     Running   0          116s
cartservice-deployment-5986cd794d-cdx88             1/1     Running   0          116s
cartservice-deployment-5986cd794d-mpgzz             1/1     Running   0          116s
checkoutservice-deployment-68676c64b8-kvzgg         1/1     Running   0          116s
checkoutservice-deployment-68676c64b8-t99h6         1/1     Running   0          116s
currencyservice-deployment-6d7d7db45d-fjrtm         1/1     Running   0          115s
currencyservice-deployment-6d7d7db45d-k6mdv         1/1     Running   0          116s
emailservice-deployment-7d7ddcdb79-8v4dq            1/1     Running   0          115s
emailservice-deployment-7d7ddcdb79-lncfx            1/1     Running   0          116s
frontend-deployment-5d84b7f548-m6dt7                1/1     Running   0          115s
frontend-deployment-5d84b7f548-tklvv                1/1     Running   0          115s
paymentservice-deployment-7596f79c97-69v48          1/1     Running   0          115s
paymentservice-deployment-7596f79c97-x84wm          1/1     Running   0          115s
productcatalogservice-deployment-5876ff5d65-w9szr   1/1     Running   0          115s
productcatalogservice-deployment-5876ff5d65-wz6z7   1/1     Running   0          115s
recommendationservice-deployment-9768bbbb5-4xjl7    1/1     Running   0          115s
recommendationservice-deployment-9768bbbb5-fpb6f    1/1     Running   0          115s
rediscache-deployment-66dc975f5-cptpq               1/1     Running   0          115s
rediscache-deployment-66dc975f5-q7zqm               1/1     Running   0          115s
shippingservice-deployment-6fdd8d9d67-rntkc         1/1     Running   0          115s
shippingservice-deployment-6fdd8d9d67-tk57q         1/1     Running   0          115s

kubectl get services -n microservices
NAME                    TYPE           CLUSTER-IP       EXTERNAL-IP     PORT(S)        AGE
adservice               ClusterIP      10.128.212.167   <none>          5000/TCP       35m
cartservice             ClusterIP      10.128.138.102   <none>          5001/TCP       35m
checkoutservice         ClusterIP      10.128.21.88     <none>          5002/TCP       35m
currencyservice         ClusterIP      10.128.162.122   <none>          5003/TCP       35m
emailservice            ClusterIP      10.128.57.5      <none>          5004/TCP       35m
frontendservice         LoadBalancer   10.128.54.45     172.238.59.68   80:30007/TCP   35m
paymentservice          ClusterIP      10.128.206.182   <none>          5006/TCP       35m
productcatalogservice   ClusterIP      10.128.93.223    <none>          5007/TCP       35m
recommendationservice   ClusterIP      10.128.250.197   <none>          5008/TCP       35m
rediscacheservice       ClusterIP      10.128.139.3     <none>          6379/TCP       35m
shippingservice         ClusterIP      10.128.58.190    <none>          5009/TCP       35m
```

### Verify in browser
```
http://172.238.59.68
```
