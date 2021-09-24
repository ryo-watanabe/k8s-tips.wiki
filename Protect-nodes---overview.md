## Overviews - 現行 k8s（v1.20）で出来る処置

### 可能な権限制限：

- privileged Pod を禁止（現行 privileged で動いているシステム Pod に対しては必要な権限を整理して最小限の権限しか与えないようにする）
- apparmor/seccomp のプロファイルがカスタマイズできない、および unconfined プロファイルは使えない

上記2つの両方が施行できれば cluster-admin が Pod に与えられる権限はこちらで指定した Policy ＋システム Pod に与える権限の和に制限が可能

### 施行のための処置：

- privileged Pod を禁止
  - kube-apiserver の起動オプション --allow-privileged=false
- システム Pod の詳細権限設定
  - kube-proxy  
  CAP_NET_ADMIN のみでOK？
  - coredns  
  add : NET_BIND_SERVICE  
  ※　この場合は現行 privileged でなく下記 Policy で起動されているので分かりやすい。
  ```
  "securityContext": {
    "allowPrivilegeEscalation": false,
    "capabilities": {
      "add": [
        "NET_BIND_SERVICE"
      ],
      "drop": [
        "all"
      ]
    },
    "readOnlyRootFilesystem": true
  }
  ```
  - calico-node  
  https://github.com/projectcalico/calico/issues/2000
  CAP_NET_ADMIN のみでOK？
  - csi-node  
  TODO:
- PodSecurityPolicy 設定
  - デフォルト用 apparmor/seccomp プロファイルを node にインストール（docker-default より厳しくする場合）  
  docker-default: https://github.com/moby/moby/blob/master/profiles/apparmor/template.go
  - ユーザ用およびシステム Pod 用の PodSecurityPolicy を作成の際 unconfined は使用できないようにする  
  https://kubernetes.io/docs/concepts/policy/pod-security-policy/  
  allowedProfileNames にアスタリスク（'*'）を設定するとインストール済みプロファイル以外に unconfined も設定できてしまう ⇒ ちゃんと列挙、もしくは記述なしでデフォルトプロファイルから変更不可に設定する必要あり。
- PodSecurityPolicy の更新・追加・削除の禁止
  - kube-apiserver の WebHook（subjectAccessReview）
 https://kubernetes.io/docs/reference/access-authn-authz/webhook/
 により禁止  
 ＝ マスターに入らないと設定／解除できない
  - マスター localhost 上に WebHook サーバ（python 等で軽量 json API）稼働の必要

### 評価：

- 上記処置についていろいろ未確認のため実施が難しいもの、正常動作の確認が難しいものがあるかも・・・
- システム Pod のバージョンアップのフォローの必要あり。k8s も場合によっては
- ユーザが PodSecurityPolicy を使えない・・・やりたいことの性格上それで良い
- cni、csi など k8s プラグインの権限設定はこれから細かくなっていきそうなので方向性自体はそんなに間違ってない。
- CAP_NET_ADMIN などシステム Pod 関連で渡す権限をどう評価する？

# OpenShift のコンテナセキュリティ

### ～ v3.x
- k8s の PodSecurityPolicy と rbac により制御
- system-user が PodSecurityPolicy を管理

### v3.x ～　v4 ～
- oc コマンドで管理する Security Context Constraints から PodSecurityPolicy が生成される
- SCC はコンテキストの重ね合わせや優先度処理が可能
- 使用権限やデフォルト以外の SCC 設定は system-user が行う

※　いずれの場合も system-user（cluster-admin）に対しては権限の制限はかけられない。生成される PodSecurityPolicy の内容自体は参考になりそう

# Rootless kubernetes

### k8s へのマージ状況
- cgroup v2 対応（Giuseppe Scrivano さん作）⇒ 初期版が v1.19 にマージ済
https://github.com/kubernetes/enhancements/pull/1370
- rootless mode（usernates のスダさん作）のマージリクエスト ⇒ 約1年前にオープン、現在 v1.21 のマイルストーンに居る  
https://github.com/kubernetes/enhancements/pull/1371

※ v1.21 で初期版（α？）として、GA および e2e テスト対応は v1.23 以降くらい？

### 影響箇所
- cgroup v2 によるリソース制御（request/limit）  
v1.19 の kubelet は対応している。Ubuntu で cgroup v2 を有効にすればよい
- fuse-overlayfs（overlayfs の User namespace 版）  
Ubuntu 20.04LTS で使用可能
- Network IF、port 等が namespaced になる  
構築時に外部からの接続設定必要・・・、VMWare の neutron (OpenStackでいう) みたいなやつで出来るのかな？
- apparmor 使用不可  
まあ、そりゃそうか・・

※ k8s にマージされたら、すぐに Ubuntu 上では動きそう。
外部接続 ～ netns 関連で色々ありそう・・・CSI の Pod から PV の NFS をノードにマウントさせたりできるのかな？等。