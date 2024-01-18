# K8s simple cluster with KubeKey

## 1. Install Docker
```
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common -y

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"

sudo apt-get update

sudo apt-get install docker-ce -y
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

## 2. Install KK (KubeKey) :: check [software requirements](https://github.com/kubesphere/kubekey#requirements-and-recommendations)
```
sudo apt-get install conntrack -y
apt install socat -y
apt install ipset -y
apt install ipvsadm -y

curl -sfL https://get-kk.kubesphere.io | VERSION=v3.0.13 sh -
chmod u+x kk
sudo cp kk /usr/local/bin
```

## 3. Create a cluster with single node (Master and Worker)
```
sudo kk create cluster
sudo kk create cluster --with-kubernetes v1.25.3 --container-manager containerd
```

### Check the status of the cluster
Get all nodes
```
kubectl get nodes 

NAME        STATUS   ROLES                         AGE   VERSION
master-01   Ready    control-plane,master,worker   27s   v1.23.10
```

Get all pods
```
kubectl get pod -A

NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   calico-kube-controllers-74dbdc644f-m96r6   1/1     Running   0          21s
kube-system   calico-node-cvp6x                          1/1     Running   0          22s
kube-system   coredns-b7c47bcdc-fg6b6                    1/1     Running   0          21s
kube-system   coredns-b7c47bcdc-pph28                    1/1     Running   0          21s
kube-system   kube-apiserver-master-01                   1/1     Running   0          32s
kube-system   kube-controller-manager-master-01          1/1     Running   0          36s
kube-system   kube-proxy-lfnqc                           1/1     Running   0          22s
kube-system   kube-scheduler-master-01                   1/1     Running   0          32s
```
### Install [dashboard](https://github.com/kubernetes/dashboard)
```
sudo kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml

sudo kubectl get svc -n kubernetes-dashboard
NAME                        TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
dashboard-metrics-scraper   ClusterIP   10.233.24.3    <none>        8000/TCP   11s
kubernetes-dashboard        ClusterIP   10.233.15.84   <none>        443/TCP    11s
```

[Access to dashboard](https://github.com/kubernetes/dashboard/blob/master/docs/user/accessing-dashboard/README.md#login-not-available)
* http://<ip>:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login


Get token
```
sudo kubectl -n kubernetes-dashboard describe secret $(kubectl -n kubernetes-dashboard get secret | grep admin-user | awk '{print $1}')
```

## 4. Create 3 nodes
```
kk create config
kk create cluster -f config-sample.yaml
```