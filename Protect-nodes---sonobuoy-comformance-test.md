## Sonobuoy conformance test

kube-apiserver で allow-privileged=false および PodSecurityPolicy が有効
```
ExecStart=/usr/local/bin/kube-apiserver \
:
  --allow-privileged=false \
:
  --enable-admission-plugins=NamespaceLifecycle,NodeRestriction,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,PodSecurityPolicy \
:
```
の状態で conformance テストは pasesed
```
# sonobuoy run --mode=certified-conformance --plugin=e2e
:
# sonobuoy results $(sonobuoy retrieve)
Plugin: e2e
Status: passed
Total: 5238
Passed: 305
Failed: 0
Skipped: 4933
```
※　--plugin=e2e を指定しないと systemd-logs プラグインも同時に実行されるが、そちらは DaemonSet が privileged のためエラーとなる。 certified の提出物としてはオプションの tar.gz の中にのみ含まれるものなので --plugin=e2e を指定して e2e のみの実行でよいと思われる。

このとき conformance テスト内では以下の e2e-test-privileged-psp という PodSecurityPolicy が作成され使用されれている。内容的には root 全権という感じ。
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: '*'
  name: e2e-test-privileged-psp
spec:
  allowPrivilegeEscalation: true
  allowedCapabilities:
  - '*'
  allowedUnsafeSysctls:
  - '*'
  fsGroup:
    rule: RunAsAny
  hostIPC: true
  hostNetwork: true
  hostPID: true
  hostPorts:
  - max: 65535
    min: 0
  privileged: true
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    rule: RunAsAny
  volumes:
  - '*'
```
conformance テストに上記 root 全権は必要なさそう。
Mutating Webhook を使ってe2e-test-privileged-psp 作成時に自動で権限を絞るようにしてみる。
まずは以下のように絞りたい権限（privileged, allowedCapabilities, allowedUnsafeSysctls,  hostIPC, hostNetwork, hostPID, hostPorts, volume:hostPath）を無くす
```
spec:
  allowPrivilegeEscalation: true
  fsGroup:
    rule: RunAsAny
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    rule: RunAsAny
  volumes:
  - configMap
  - downwardAPI
  - emptyDir
  - persistentVolumeClaim
  - secret
  - projected
```
この状態でテストを実行すると4つのテストが failed
```
# sonobuoy run --mode=certified-conformance --plugin=e2e
:
# sonobuoy results $(sonobuoy retrieve)
Plugin: e2e
Status: failed
Total: 5238
Passed: 301
Failed: 4
Skipped: 4933

Failed tests:
[k8s.io] KubeletManagedEtcHosts should test kubelet managed /etc/hosts file [LinuxOnly] [NodeConformance] [Conformance]
[sig-scheduling] SchedulerPredicates [Serial] validates that there exists conflict between pods with same hostPort and protocol but one using 0.0.0.0 hostIP [Conformance]
[sig-scheduling] SchedulerPredicates [Serial] validates that there is no conflict between pods with same hostPort but different hostIP and protocol [Conformance]
[sig-apps] StatefulSet [k8s.io] Basic StatefulSet functionality [StatefulSetBasic] Should recreate evicted statefulset [Conformance]
```
それぞれ必要な権限を見てみると

|実行失敗したテスト|必要な権限|
|---|---|
|KubeletManagedEtcHosts ～|ノードの /etc/hosts のマウント、hostNetwork=true|
|conflict between pods with ～|host port 54321 の使用|
|no conflict between pods with ～|host port 54322 の使用|
|Should recreate evicted statefulset|host port 21017 の使用|

これらを考慮してMutate 後に以下のようになるように設定
```
spec:
  allowPrivilegeEscalation: true
  allowedHostPaths:
  - pathPrefix: /etc/hosts
  fsGroup:
    rule: RunAsAny
  hostNetwork: true
  hostPorts:
  - max: 65535
    min: 20000
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    rule: RunAsAny
  volumes:
  - '*'
```
この状態で conformance テストが passed になることを確認
```
# sonobuoy run --mode=certified-conformance --plugin=e2e
:
# sonobuoy results $(sonobuoy retrieve)
Plugin: e2e
Status: passed
Total: 5238
Passed: 305
Failed: 0
Skipped: 4933
```
v1.20.1 でも同設定で passed となることを確認
```
# kubectl version
Client Version: version.Info{Major:"1", Minor:"20", GitVersion:"v1.20.1", GitCommit:"c4d752765b3bbac2237bf87cf0b1c2e307844666", GitTreeState:"clean", BuildDate:"2020-12-18T12:09:25Z", GoVersion:"go1.15.5", Compiler:"gc", Platform:"linux/amd64"}
Server Version: version.Info{Major:"1", Minor:"20", GitVersion:"v1.20.1", GitCommit:"c4d752765b3bbac2237bf87cf0b1c2e307844666", GitTreeState:"clean", BuildDate:"2020-12-18T12:00:47Z", GoVersion:"go1.15.5", Compiler:"gc", Platform:"linux/amd64"}

# sonobuoy run --mode=certified-conformance --plugin=e2e
:
# sonobuoy results $(sonobuoy retrieve)
Plugin: e2e
Status: passed
Total: 5667
Passed: 311
Failed: 0
Skipped: 5356
```
【2021/02/18 追記】konnectitivy-server/agent 構成でも passed となることを確認

https://kubernetes.io/docs/tasks/extend-kubernetes/setup-konnectivity/
 ⇒ konnectivity-server は master に systemd で起動
```
# kubectl get pod -A -o wide
NAMESPACE       NAME                                        READY   STATUS    RESTARTS   AGE     IP             NODE           NOMINATED NODE   READINESS GATES
default         alpine-5b66c8c56c-xrs55                     1/1     Running   0          8d      10.244.1.144   rootless01w2   <none>           <none>
default         nginx-6799fc88d8-qq9r6                      1/1     Running   0          9d      10.244.1.161   rootless01w2   <none>           <none>
ingress-nginx   ingress-nginx-controller-587d8967f9-nqspv   1/1     Running   0          10d     10.244.1.81    rootless01w2   <none>           <none>
kube-system     calico-kube-controllers-744cfdf676-kvfjc    1/1     Running   0          9d      10.244.1.163   rootless01w2   <none>           <none>
kube-system     canal-lxtdn                                 2/2     Running   0          10d     164.70.0.195   rootless01w1   <none>           <none>
kube-system     canal-rwqxr                                 2/2     Running   0          10d     164.70.8.161   rootless01w2   <none>           <none>
kube-system     coredns-6ccb5d565f-m8ff2                    1/1     Running   0          3h55m   10.244.1.206   rootless01w2   <none>           <none>
kube-system     coredns-6ccb5d565f-s7km2                    1/1     Running   0          103m    10.244.1.219   rootless01w2   <none>           <none>
kube-system     konnectivity-agent-6458b9f444-bhk8n         1/1     Running   0          103m    10.244.1.218   rootless01w2   <none>           <none>

# sonobuoy run --mode=certified-conformance --plugin=e2e
:
# sonobuoy results $(sonobuoy retrieve)
Plugin: e2e
Status: passed
Total: 5667
Passed: 311
Failed: 0
Skipped: 5356
```