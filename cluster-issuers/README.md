# cluster-issuers

## Pre-requisites

- External-Secrets
  - Cloudflare API token

## Helm Install

```shell
helm upgrade --install cluster-issuers . -n cert-manager
```

```shell
helm uninstall cluster-issuers -n cert-manager
```
