### Certs
```
openssl genrsa -out server.key 1024
openssl req -new -key server.key -out server.csr
    :
    Common Name (e.g. server FQDN or YOUR name) []:*.111.11.1.11.nip.io
    :
openssl x509 -req -days 3650 -in server.csr -signkey server.key -out server.crt
kubectl create secret tls tls-111.11.1.11.nip.io --key server.key --cert server.crt
```
### Ingress
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: yourapp
spec:
  ingressClassName: nginx
  rules:
  - host: yourapp.111.11.1.11.nip.io
    http:
      paths:
      - backend:
          service:
            name: yourapp
            port:
              number: 80
        pathType: ImplementationSpecific
  tls:
  - hosts:
    - yourapp.111.11.1.11.nip.io
    secretName: tls-111.11.1.11.nip.io
```