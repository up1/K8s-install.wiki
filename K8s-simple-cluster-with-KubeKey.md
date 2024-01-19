# K8s simple cluster with [KubeKey](https://github.com/kubesphere/kubekey/)

## 1. Install Docker
```
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common -y

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"

sudo apt-get update

sudo apt-get install docker-ce containerd.io -y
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

// List of kubernetes
kk version --show-supported-k8s
```

## 3. Create a cluster with single node (Master and Worker)
```
sudo kk create cluster
```

## Container runtime with [containerd](https://github.com/containerd/containerd)
```
// download the latest version of containerd
wget https://github.com/containerd/containerd/releases/download/v1.7.12/containerd-1.7.12-linux-amd64.tar.gz
sudo tar Czxvf /usr/local containerd-1.7.12-linux-amd64.tar.gz

// download the systemd service file and set it up so that you can manage the service via systemd.
wget https://raw.githubusercontent.com/containerd/containerd/main/containerd.service
sudo mv containerd.service /usr/lib/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now containerd
sudo systemctl status containerd

// Create cluster with containerd
sudo kk create cluster --with-kubernetes v1.25.3 --container-manager containerd

// Check node
kubectl get node -o wide
NAME   STATUS   ROLES                  AGE   VERSION   INTERNAL-IP      EXTERNAL-IP   OS-IMAGE       KERNEL-VERSION    CONTAINER-RUNTIME
demo   Ready    control-plane,worker   62s   v1.25.3   165.22.248.113   <none>        Ubuntu 23.10   6.5.0-9-generic   containerd://1.6.2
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

## 4. Create 3 nodes (HA mode)

```
ssh-copy-id <ip node 1>
ssh-copy-id <ip node 2>
ssh-copy-id <ip node 3>
```

Create cluster
```
kk create config
kk create cluster -f config-sample.yaml
```

Edit file `config-sample.yaml`
```

apiVersion: kubekey.kubesphere.io/v1alpha2
kind: Cluster
metadata:
  name: sample
spec:
  hosts:
  - {name: master1, address: 68.183.191.5, internalAddress: 10.104.0.2, user: root}
  - {name: worker1, address: 157.230.241.117, internalAddress: 10.104.0.3, user: root}
  - {name: worker2, address: 139.59.99.73, internalAddress: 10.104.0.4, user: root}
  roleGroups:
    etcd:
    - master1
    control-plane: 
    - master1
    worker:
    - worker1
    - worker2
  controlPlaneEndpoint:
    ## Internal loadbalancer for apiservers 
    # internalLoadbalancer: haproxy

    domain: lb.kubesphere.local
    address: ""
    port: 6443
  kubernetes:
    version: v1.23.10
    clusterName: cluster.local
    autoRenewCerts: true
    containerManager: docker
  etcd:
    type: kubekey
  network:
    plugin: calico
    kubePodsCIDR: 10.233.64.0/18
    kubeServiceCIDR: 10.233.0.0/18
    ## multus support. https://github.com/k8snetworkplumbingwg/multus-cni
    multusCNI:
      enabled: false
  registry:
    privateRegistry: ""
    namespaceOverride: ""
    registryMirrors: []
    insecureRegistries: []
  addons: []



```


Check nodes in cluster
```
kubectl get node
```

Delete cluster
```
kk delete cluster -f config-sample.yaml
```