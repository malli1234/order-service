# order-service

Service repository for `order-service`.

## Helm Charts

This repository contains Helm charts under the `helm/` directory, supporting the following environments:

- `dev`
- `staging`
- `prod`

Render a chart with (example for dev):

```bash
helm template order-service helm/ -f helm/values/values-dev.yaml
```

Install/upgrade:

```bash
helm upgrade --install order-service helm/ -f helm/values/values-dev.yaml -n dev --create-namespace
```
