# VMs
|Hostname|Type|OS|Public IP|Private IP|
|---|---|---|---|---|
|rootless01m1|1 vcpu 4GB ram|Ubuntu 20.04LTS|111.11.1.10|192.168.10.196|
|rootless01w1|2 vcpu 8GB ram|Ubuntu 20.04LTS|111.11.1.11|192.168.10.197|
|rootless01w2|2 vcpu 8GB ram|Ubuntu 20.04LTS|111.11.1.12|192.168.10.198|

# Tools
```
wget -q --show-progress --https-only --timestamping \
  https://storage.googleapis.com/kubernetes-the-hard-way/cfssl/1.4.1/linux/cfssl \
  https://storage.googleapis.com/kubernetes-the-hard-way/cfssl/1.4.1/linux/cfssljson
chmod +x cfssl cfssljson
mv cfssl cfssljson /usr/local/bin/

snap install kubectl
```
# Certs
## CA certs
ca-config.json
```
{
  "signing": {
    "default": {
      "expiry": "87600h"
    },
    "profiles": {
      "kubernetes": {
        "usages": ["signing", "key encipherment", "server auth", "client auth"],
        "expiry": "87600h"
      }
    }
  }
}
```
ca-csr.json
```
{
  "CN": "Kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "JP",
      "L": "Kawasaki",
      "O": "Kubernetes",
      "OU": "CA",
      "ST": "Tokyo"
    }
  ]
}
```
Create ca-key.pem  ca.pem
```
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```
## Admin certs
admin-csr.json
```
{"CN": "admin", ... "names": [{ ..., "O": "system:masters", ...}]}
```
Create admin-key.pem  admin.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  admin-csr.json | cfssljson -bare admin
```
## Kubelet certs
rootless01w1-csr.json
```
{"CN": "system:node:rootless01w1", ... "names": [{ ..., "O": "system:nodes", ...}]}
```
Create rootless01w1-key.pem rootless01w1.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  -hostname=rootless01w1,111.11.1.11,192.168.10.197 \
  rootless01w1-csr.json | cfssljson -bare rootless01w1
```
rootless01w2-csr.json
```
{"CN": "system:node:rootless01w2", ... "names": [{ ..., "O": "system:nodes", ...}]}
```
Create rootless01w2-key.pem rootless01w2.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  -hostname=rootless01w2,111.11.1.12,192.168.10.198 \
  rootless01w2-csr.json | cfssljson -bare rootless01w2
```
## Controller Manager certs
kube-controller-manager-csr.json
```
{"CN": "system:kube-controller-manager", ... "names": [{ ..., "O": "system:kube-controller-manager", ...}]}
```
Create kube-controller-manager.csr  kube-controller-manager-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  kube-controller-manager-csr.json | cfssljson -bare kube-controller-manager
```
## Kube Proxy certs
kube-proxy-csr.json
```
{"CN": "system:kube-proxy", ... "names": [{ ..., "O": "system:node-proxier", ...}]}
```
Create kube-proxy.csr  kube-proxy-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  kube-proxy-csr.json | cfssljson -bare kube-proxy
```
## Kube Scheduler certs
kube-scheduler-csr.json
```
{"CN": "system:kube-scheduler", ... "names": [{ ..., "O": "system:kube-scheduler", ...}]}
```
Create kube-scheduler.csr  kube-scheduler-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  kube-scheduler-csr.json | cfssljson -bare kube-scheduler
```
## Kube Apiserver certs
kubernetes-csr.json
```
{"CN": "kubernetes", ... "names": [{ ..., "O": "Kubernetes", ...}]}
```
Create kubernetes.csr  kubernetes-key.pem
```
KUBERNETES_HOSTNAMES=kubernetes,kubernetes.default,kubernetes.default.svc,kubernetes.default.svc.cluster,kubernetes.svc.cluster.local

cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  -hostname=111.11.11.10,192.168.10.196,10.96.0.1,127.0.0.1,${KUBERNETES_HOSTNAMES} \
  kubernetes-csr.json | cfssljson -bare kubernetes
```
## Service Account certs
service-account-csr.json
```
{"CN": "service-accounts", ... "names": [{ ..., "O": "Kubernetes", ...}]}
```
Create service-account.pem  service-account-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  service-account-csr.json | cfssljson -bare service-account
```
Create pulic key service-account-key.pub
```
openssl rsa -in service-account-key.pem -pubout -out service-account-key.pub
```
## Front Proxy (Aggregation) certs
front-proxy-csr.json
```
{"CN": "front-proxy-client", ... "names": [{ ..., "O": "Kubernetes", ...}]}
```
Create front-proxy.pem  front-proxy-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  front-proxy-csr.json | cfssljson -bare front-proxy
```
## Konnectivity server certs
konnectivity-server-csr.json
```
{"CN": "system:konnectivity-server", ... "names": [{ ..., "O": "Kubernetes", ...}]}
```
Create konnectivity-server.pem  konnectivity-server-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  konnectivity-server-csr.json | cfssljson -bare konnectivity-server
```
## Copy certs to worker node
```
scp ca.pem rootless01w1.pem rootless01w1-key.pem 111.11.1.11:~/
scp ca.pem rootless01w2.pem rootless01w2-key.pem 111.11.1.12:~/
```

# Configs
## Kubelet configs
```
KUBERNETES_PUBLIC_ADDRESS=111.11.1.10
```
create rootless01w1.kubeconfig
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://${KUBERNETES_PUBLIC_ADDRESS}:6443 \
  --kubeconfig=rootless01w1.kubeconfig

kubectl config set-credentials system:node:rootless01w1 \
  --client-certificate=rootless01w1.pem \
  --client-key=rootless01w1-key.pem \
  --embed-certs=true \
  --kubeconfig=rootless01w1.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:node:rootless01w1 \
  --kubeconfig=rootless01w1.kubeconfig

kubectl config use-context default --kubeconfig=rootless01w1.kubeconfig
```
create rootless01w2.kubeconfig
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://${KUBERNETES_PUBLIC_ADDRESS}:6443 \
  --kubeconfig=rootless01w2.kubeconfig

kubectl config set-credentials system:node:rootless01w2 \
  --client-certificate=rootless01w2.pem \
  --client-key=rootless01w2-key.pem \
  --embed-certs=true \
  --kubeconfig=rootless01w2.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:node:rootless01w2 \
  --kubeconfig=rootless01w2.kubeconfig

kubectl config use-context default --kubeconfig=rootless01w2.kubeconfig
```
## Kube Proxy config
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://${KUBERNETES_PUBLIC_ADDRESS}:6443 \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-credentials system:kube-proxy \
  --client-certificate=kube-proxy.pem \
  --client-key=kube-proxy-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:kube-proxy \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config use-context default --kubeconfig=kube-proxy.kubeconfig
```
## Controller Manager config
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config set-credentials system:kube-controller-manager \
  --client-certificate=kube-controller-manager.pem \
  --client-key=kube-controller-manager-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:kube-controller-manager \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config use-context default --kubeconfig=kube-controller-manager.kubeconfig
```
## Kube Scheduler config
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-credentials system:kube-scheduler \
  --client-certificate=kube-scheduler.pem \
  --client-key=kube-scheduler-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:kube-scheduler \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config use-context default --kubeconfig=kube-scheduler.kubeconfig
```
## Admin config
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=admin.kubeconfig

kubectl config set-credentials admin \
  --client-certificate=admin.pem \
  --client-key=admin-key.pem \
  --embed-certs=true \
  --kubeconfig=admin.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=admin \
  --kubeconfig=admin.kubeconfig

kubectl config use-context default --kubeconfig=admin.kubeconfig
```
## Konnectivity server config
```
kubectl config set-cluster kubernetes-rootless-test \
  --certificate-authority=ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=konnectivity-server.kubeconfig

kubectl config set-credentials system:konnectivity-server \
  --client-certificate=konnectivity-server.pem \
  --client-key=konnectivity-server-key.pem \
  --embed-certs=true \
  --kubeconfig=konnectivity-server.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-rootless-test \
  --user=system:konnectivity-server \
  --kubeconfig=konnectivity-server.kubeconfig

kubectl config use-context default --kubeconfig=konnectivity-server.kubeconfig
```
## Encryption config
```
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)

cat > encryption-config.yaml <<EOF
kind: EncryptionConfig
apiVersion: v1
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: ${ENCRYPTION_KEY}
      - identity: {}
EOF
```
## Copy configs to worker nodes
```
scp rootless01w1.kubeconfig kube-proxy.kubeconfig 111.11.1.11:~/
scp rootless01w2.kubeconfig kube-proxy.kubeconfig 111.11.1.12:~/
```