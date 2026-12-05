# cert-manager

## Helm install

```
helm upgrade --install cert-manager . -f values.yaml -n cert-manager --create-namespace
```

## TODO: Move templates out to a different chart to load after cert-manager chart.
