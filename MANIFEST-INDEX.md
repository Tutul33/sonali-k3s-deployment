# Manifest index

Apply in the sequence documented in `README.md`.

## 00-namespaces
- sonali-namespace.yaml
- infrastructure-namespace.yaml

## 01-storage
- storageclass.yaml
- sqlserver-data-pvc.yaml
- redis-data-redis-0.yaml
- api-uploads-pvc.yaml
- api-reports-pvc.yaml

## 02-infrastructure
- sqlserver-secret.template.yaml
- redis-secret.template.yaml
- sqlserver-service.yaml
- redis-service.yaml
- sqlserver-statefulset.yaml
- redis-statefulset.yaml

## 03-application
- sonali-api-secret.template.yaml
- sonali-api-config.yaml
- sonali-angular-config.yaml
- sonali-api-deployment.yaml
- sonali-api-service.yaml
- sonali-angular-deployment.yaml
- sonali-angular-service.yaml
- sonali-gateway-deployment.yaml
- sonali-gateway-service.yaml

## 04-reference
- image-versions.txt

## 05-ingress
- sonali-ingress.yaml
- Ingress Deploy
- Deploy 2