## Applied PSP

ユーザがあまり権限を気にせず使えるように docker の default profile に近い状態をユーザデフォルトにする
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
  - emptyDir
  - projected
  - secret
  - downwardAPI
  - persistentVolumeClaim
```
ケーパビリティに関しては requiredDropCapabilities を設定していないので SETGID, SETUID, NET_BIND_SERVICE などの権限はある状態。
https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities

hostPath はとりあえず使用させない設定（cni や conformance テスト用に指定パスを許可するので全面禁止ではない）

cni-canal 用の psp は hostNetwork=true、NET_ADMIN および必要な hostPath を加えて以下のようになる。 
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
  allowPrivilegeEscalation: true
  hostNetwork: true
  fsGroup:
    rule: RunAsAny
  allowedCapabilities:
  - NET_ADMIN
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    rule: RunAsAny
  volumes:
  - configMap
  - projected
  - secret
  - downwardAPI
  - hostPath
  allowedHostPaths:
  # Used by canal.
  - pathPrefix: /lib/modules
  - pathPrefix: /var/run/calico
  - pathPrefix: /var/lib/calico
  - pathPrefix: /run/xtables.lock
  - pathPrefix: /sys/fs/
  # Used to install CNI.
  - pathPrefix: /opt/cni/bin
  - pathPrefix: /etc/cni/net.d
  # Used to access CNI logs.
  - pathPrefix: /var/log/calico/cni
  # Used to create per-pod Unix Domain Sockets
  - pathPrefix: /var/run/nodeagent
  # Used to install Flex Volume Driver
  - pathPrefix: /usr/libexec/kubernetes/kubelet-plugins/volume/exec/nodeagent~uds
```
ingress-nginx, coredns に関してはユーザデフォルトのポリシーでOK

【2021/02/18 追記】konnectivity-agent もユーザデフォルトのポリシーでOK

ということで、

## Summary

* kube-apiserver の起動オプションで allow-privileged=false, PodSecurityPolicy を有効化
* ユーザデフォルトのポリシー（userpods）と cni-canal 用のポリシー(cni-canal)のインストール
* Mutating Webhook で PodSecurityPolicy の作成・更新を制御　＝　userpods, cni-canal, conformance テスト用 PSP が許可され、それ以上の権限は自動的に絞られるようにする・・・動作確認中。特に問題なさそう。
    * privileged, hostIPC, hostPID, allowedUnsafeSysctls, defaultAddCapabilities -> 削除
    * allowedCapabilities, allowedHostPaths, hostPorts -> 許可アイテム以外が含まれる場合に変更・削除
    * allowPrivilegeEscalation, hostNetwork は true を許可
    * runAsUser, runAsGroup, supplementalGroups, fsGroup　は制御しない
* MutatingWebhookConfiguration 自身の削除・更新の禁止・・・実装中。基本的には client-go/informers で delete/update を監視して設定を保持。webhook バイナリと一体化する想定。

※ PodSecurityPolicy の deprecated に際しては PodSecurityPolicy が対象の Mutating Webhook ⇒ Pod.Spec.SecurityContext が対象の Validating Webhook に作り直す形に、WebhookConfiguration 自身の削除・更新の禁止については同じ仕様のままで良いと思われる。