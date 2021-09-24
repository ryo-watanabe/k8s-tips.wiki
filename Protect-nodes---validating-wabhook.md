## Using validating(mutating) webhook

### Sample webhook app
https://github.com/ryo-watanabe/k8s-admission-webhook/blob/main/main.go

### Certs
admission-webhook-csr.json
```
{ "CN": "admission-webhook", ..."names": [{..."O": "Kubernetes",...}]}
```
Create admission-webhook.pem and admission-webhook-key.pem
```
cfssl gencert \
  -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes \
  -hostname=164.70.14.118,192.168.10.196,127.0.0.1,localhost \
  admission-webhook-csr.json | cfssljson -bare admission-webhook
```
### Config
kube-apiserver option
```
ExecStart=/usr/local/bin/kube-apiserver \
:
  --enable-admission-plugins=NamespaceLifecycle,NodeRestriction,LimitRanger,ServiceAccount,DefaultStorageClass,ResourceQuota,ValidatingAdmissionWebhook,PodSecurityPolicy \
:
```
unit file /etc/systemd/system/admission-webhook.service
```
[Unit]
Description=Admission Webhook server for kube-apiserver authentication
Documentation=https://github.com/ryo-watanabe/k8s-admission-webhook

[Service]
ExecStart=/usr/local/bin/k8s-admission-webhook \
  --tls-cert-file=/var/lib/kubernetes/admission-webhook.pem \
  --tls-key-file=/var/lib/kubernetes/admission-webhook-key.pem \
  --debug
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
MutatingWebhookConfiguration
```
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: pod-security-policies
webhooks:
- name: psp-policy.example.com
  clientConfig:
    url: https://localhost:9443/mutate-psp
    caBundle: LS0tLS1CRUd.....VRFLS0tLS0K  ### <== $(cat ca.pem | base64) 
  rules:
  - operations: ["CREATE","UPDATE"]
    apiGroups: ["policy"]
    apiVersions: ["*"]
    resources: ["podsecuritypolicies"]
  sideEffects: None
  admissionReviewVersions: ["v1beta1"]
  timeoutSeconds: 5
```
### Verify
Apply a test PSP.

test-psp.yaml (privileged) 
```
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: '*'
  name: test-psp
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
and see how it has been mutated.
```
# kubectl apply -f test-psp.yaml
podsecuritypolicy.policy/test-psp created

# kubectl get psp test-psp -o yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"policy/v1beta1","kind":"PodSecurityPolicy","metadata":{"annotations":{"seccomp.security.alpha.kubernetes.io/allowedProfileNames":"*"},"name":"test-psp"},"spec":{"allowPrivilegeEscalation":true,"allowedCapabilities":["*"],"allowedUnsafeSysctls":["*"],"fsGroup":{"rule":"RunAsAny"},"hostIPC":true,"hostNetwork":true,"hostPID":true,"hostPorts":[{"max":65535,"min":0}],"privileged":true,"runAsUser":{"rule":"RunAsAny"},"seLinux":{"rule":"RunAsAny"},"supplementalGroups":{"rule":"RunAsAny"},"volumes":["*"]}}
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: '*'
  name: test-psp
:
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

## TODO: Forbid delete/edit the webhook config

- Validating webhook cannot have the rule for webhook configs, so the webhook app must watch and keep its config by itself.