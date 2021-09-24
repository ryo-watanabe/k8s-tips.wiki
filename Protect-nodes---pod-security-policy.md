## PSP の有効化
kube-apiserver の Addmission Plugins で PodSecurityPolicy を有効に
```
/usr/local/bin/kube-apiserver \
:
  --enable-admission-plugins=NamespaceLifecycle,NodeRestriction,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,PodSecurityPolicy \
:
```
この状態だと誰もPod が作れない。  

とりあえず厳しいポリシー（＝ユーザ用？）を用意。  
k8s の PSP ドキュメント https://kubernetes.io/docs/concepts/policy/pod-security-policy/ の restricted-psp.yaml と同じ状態
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    apparmor.security.beta.kubernetes.io/allowedProfileNames: runtime/default
    apparmor.security.beta.kubernetes.io/defaultProfileName: runtime/default
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: docker/default,runtime/default
    seccomp.security.alpha.kubernetes.io/defaultProfileName: runtime/default
  name: userpods
spec:
  allowPrivilegeEscalation: false
  fsGroup:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  requiredDropCapabilities:
  - ALL
  runAsUser:
    rule: MustRunAsNonRoot
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  volumes:
  - configMap
  - emptyDir
  - projected
  - secret
  - downwardAPI
  - persistentVolumeClaim
```
この時点でこのポリシーを使えるのは cluster-admin が直接 Pod 作成する場合のみ（deployment や statefulset は Pod を作れない）。
上記ポリシーを任意の service account で使えるようにする
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: policy:userpods
rules:
- apiGroups: ['policy']
  resources: ['podsecuritypolicies']
  verbs:     ['use']
  resourceNames:
  - userpods
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: policy-any-service-accounts
roleRef:
  kind: ClusterRole
  name: policy:userpods
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: Group
  name: system:serviceaccounts
  apiGroup: rbac.authorization.k8s.io
```
これで deployment や statefulset からの Pod 作成がすべて上記ポリシー（userpods）に沿ってチェックされる状態。

alpine の Pod を deployment 経由で立ち上げてみる。
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: alpine
spec:
  replicas: 1
  selector:
    matchLabels:
      app: alpine
  template:
    metadata:
      labels:
        app: alpine
    spec:
      containers:
      - name: alpine
        image: alpine
        command: ["tail","-f","/dev/null"]
```
Pod は作成されるが image のユーザが root になっているので怒られる
```
kubectl get pod alpine-5b66c8c56c-m9hb6
NAME                      READY   STATUS                       RESTARTS   AGE
alpine-5b66c8c56c-m9hb6   0/1     CreateContainerConfigError   0          17s

Error: container has runAsNonRoot and image will run as root
```
root ユーザを許可して alpine コンテナが起動。
```
  runAsUser:
    rule: MustRunAsNonRoot
    ↓
  runAsUser:
    rule: RunAsAny

kubectl get pod alpine-5b66c8c56c-744n7
NAME                      READY   STATUS    RESTARTS   AGE
alpine-5b66c8c56c-744n7   1/1     Running   0          13s
```
とりあえずこの状態（root ユーザを許可はするが HostPath のマウント禁止、ケーパビリティ全部ドロップ）のポリシーをユーザ用デフォルトとしておく？

・・・もしかすると結構不便かも？　
例えば nginx のイメージをオプション無しで上げると root で上がって色々設定してから動くので、起動に必要な権限は以下のよう
```
        securityContext:
          capabilities:
            drop:
            - ALL
            add:
            - CHOWN
            - NET_BIND_SERVICE
            - SETGID
            - SETUID
          allowPrivilegeEscalation: false
```
なのでオプション無しでは nginx イメージが上がらなくなる・・・。

## PSP for canal

02 の手順で PSP を有効化した状態において 01 の手順で設定した privileged=false でも起動できる canal.yaml をデプロイすると、今のポリシー（userpods）では Pod に設定できない項目を指摘してくれる
```
kubectl apply -f canal.yaml

kubectl describe ds -n kube-system canal
:
FailedCreate  9s (x13 over 30s)  daemonset-controller  Error creating: pods "canal-" is forbidden: PodSecurityPolicy: unable to admit pod: [
spec.securityContext.hostNetwork: Invalid value: true: Host network is not allowed to be used
spec.volumes[0]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[1]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[2]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[3]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[4]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[6]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[7]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[8]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[9]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.volumes[10]: Invalid value: "hostPath": hostPath volumes are not allowed to be used 
spec.containers[0].securityContext.capabilities.add: Invalid value: "NET_ADMIN": capability may not be added spec.containers[0].securityContext.capabilities.add: Invalid value: "NET_BIND_SERVICE": capability may not be added 
spec.containers[0].securityContext.capabilities.add: Invalid value: "NET_RAW": capability may not be added spec.containers[1].securityContext.capabilities.add: Invalid value: "NET_ADMIN": capability may not be added 
spec.containers[1].securityContext.capabilities.add: Invalid value: "NET_BIND_SERVICE": capability may not be added spec.containers[1].securityContext.capabilities.add: Invalid value: "NET_RAW": capability may not be added]
```
canal の yaml で指定されている hostNetwork:true, hostPath, および該当するケーパビリティ設定を許可したポリシーを作成する。また PV, emptyDir は使わないので volumes から無くしておく
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    apparmor.security.beta.kubernetes.io/allowedProfileNames: runtime/default
    apparmor.security.beta.kubernetes.io/defaultProfileName: runtime/default
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: docker/default,runtime/default
    seccomp.security.alpha.kubernetes.io/defaultProfileName: runtime/default
  name: cni-canal
spec:
  allowPrivilegeEscalation: false
  hostNetwork: true
  fsGroup:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  requiredDropCapabilities:
  - ALL
  allowedCapabilities:
  - NET_ADMIN
  - NET_BIND_SERVICE
  - NET_RAW
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  volumes:
  - configMap
  - projected
  - secret
  - downwardAPI
  - hostPath
``` 
上記ポリシーを canal の service account で使えるようにする
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: policy:cni-canal
rules:
- apiGroups: ['policy']
  resources: ['podsecuritypolicies']
  verbs:     ['use']
  resourceNames:
  - cni-canal
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: policy-cni-canal
roleRef:
  kind: ClusterRole
  name: policy:userpods
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: ServiceAccount
  name: canal
  namespace: kube-system
```
これにより canal の DaemonsSet が起動
```
# kubectl get pod -A
NAMESPACE     NAME                                        READY   STATUS    RESTARTS   AGE
default       alpine                                      1/1     Running   0          3h25m
default       alpine-58c67bd78f-s6hc4                     1/1     Running   0          5d2h
default       ingress-nginx-controller-56c75d774d-72l26   1/1     Running   0          27h
default       nginx-6799fc88d8-hvb8q                      1/1     Running   0          24h
kube-system   canal-9svzg                                 2/2     Running   0          17s
kube-system   canal-bzp86                                 2/2     Running   0          17s
kube-system   coredns-6ccb5d565f-jxq4p                    1/1     Running   0          5d4h
kube-system   coredns-6ccb5d565f-qnlrx                    1/1     Running   0          5d4h
```

## PSP cor CoreDNS

coredns 用のポリシー設定
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    apparmor.security.beta.kubernetes.io/allowedProfileNames: runtime/default
    apparmor.security.beta.kubernetes.io/defaultProfileName: runtime/default
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: docker/default,runtime/default
    seccomp.security.alpha.kubernetes.io/defaultProfileName: runtime/default
  name: coredns
spec:
  allowPrivilegeEscalation: false
  fsGroup:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  requiredDropCapabilities:
  - ALL
  allowedCapabilities:
  - NET_BIND_SERVICE
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  volumes:
  - configMap
  - projected
  - secret
  - downwardAPI
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: policy:coredns
rules:
- apiGroups: ['policy']
  resources: ['podsecuritypolicies']
  verbs:     ['use']
  resourceNames:
  - coredns
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: policy-coredns
roleRef:
  kind: ClusterRole
  name: policy:coredns
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: ServiceAccount
  name: coredns
  namespace: kube-system
```
上記設定での coredns の正常起動、および Pod から k8s Service や forwarder dns 経由で名前解決できることを確認。
```
kubectl get pod -n kube-system
NAME                                       READY   STATUS    RESTARTS   AGE
calico-kube-controllers-744cfdf676-6ct84   1/1     Running   0          4d21h
canal-9svzg                                2/2     Running   0          5d19h
canal-bzp86                                2/2     Running   0          5d19h
coredns-6ccb5d565f-ldwbq                   1/1     Running   0          27s
coredns-6ccb5d565f-z2tw8                   1/1     Running   0          27s

kubectl exec -it alpine-5b66c8c56c-744n7 -- nslookup www.example.com
Server:         10.96.0.10
Address:        10.96.0.10:53

Name:   www.example.com
Address: 93.184.216.34

kubectl exec -it alpine-5b66c8c56c-744n7 -- nslookup kubernetes.default.svc.cluster.local
Server:         10.96.0.10
Address:        10.96.0.10:53

Name:   kubernetes.default.svc.cluster.local
Address: 10.96.0.1
```

## PSP for ingress-nginx

ingress-nginx 用のポリシー設定
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    apparmor.security.beta.kubernetes.io/allowedProfileNames: runtime/default
    apparmor.security.beta.kubernetes.io/defaultProfileName: runtime/default
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: docker/default,runtime/default
    seccomp.security.alpha.kubernetes.io/defaultProfileName: runtime/default
  name: ingress-nginx
spec:
  allowPrivilegeEscalation: true
  fsGroup:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  requiredDropCapabilities:
  - ALL
  allowedCapabilities:
  - NET_BIND_SERVICE
  runAsUser:
    ranges:
    - max: 101
      min: 101
    rule: MustRunAs
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  volumes:
  - configMap
  - projected
  - secret
  - downwardAPI
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: policy:ingress-nginx
rules:
- apiGroups: ['policy']
  resources: ['podsecuritypolicies']
  verbs:     ['use']
  resourceNames:
  - ingress-nginx
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: policy-ingress-nginx
roleRef:
  kind: ClusterRole
  name: policy:ingress-nginx
  apiGroup: rbac.authorization.k8s.io
subjects:
- kind: ServiceAccount
  name: ingress-nginx
  namespace: ingress-nginx
```
ingress-nginx Deployment の SecurityContext
```
    securityContext:
      capabilities:
        drop:
        - ALL
        add:
        - NET_BIND_SERVICE
      runAsUser: 101
      allowPrivilegeEscalation: true
```
上記設定で ingress-nginx が正常に起動
```
kubectl get pod -A
NAMESPACE       NAME                                        READY   STATUS    RESTARTS   AGE
default         alpine-5b66c8c56c-744n7                     1/1     Running   0          4h2m
default         nginx-6799fc88d8-hvb8q                      1/1     Running   0          6d21h
ingress-nginx   ingress-nginx-controller-6575c4b6db-tjhzp   1/1     Running   0          12m
kube-system     calico-kube-controllers-744cfdf676-6ct84    1/1     Running   0          5d
kube-system     canal-9svzg                                 2/2     Running   0          5d21h
kube-system     canal-bzp86                                 2/2     Running   0          5d21h
kube-system     coredns-6ccb5d565f-bcvr5                    1/1     Running   0          33m
kube-system     coredns-6ccb5d565f-jtlzk                    1/1     Running   0          33m
```
テスト用 nginx で動作確認
```
kubectl get svc -A
NAMESPACE       NAME                       TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)                      AGE
default         kubernetes                 ClusterIP   10.96.0.1     <none>        443/TCP                      12d
default         nginx                      ClusterIP   10.96.0.76    <none>        80/TCP                       7d4h
ingress-nginx   ingress-nginx-controller   NodePort    10.96.0.131   <none>        80:32318/TCP,443:30615/TCP   47m
kube-system     kube-dns                   ClusterIP   10.96.0.10    <none>        53/UDP,53/TCP,9153/TCP       3h21m

LB(111.171.200.173):443 --> NodePort:30615

kubectl get ingress
NAME    CLASS   HOSTS                          ADDRESS        PORTS     AGE
nginx   nginx   nginx.111.171.200.173.nip.io   164.70.8.161   80, 443   10m

curl -k https://nginx.111.171.200.173.nip.io
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```
