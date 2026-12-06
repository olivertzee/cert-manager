# cert-manager

## Helm install

```shell
helm upgrade --install cert-manager . -f values.yaml -n cert-manager --create-namespace
```

## Helm uninstall

```shell
helm uninstall cert-manager -n cert-manager
```
