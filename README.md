# Sonali ERP — K3s Deployment Package

**Purpose:** A cleaned, portable deployment baseline reconstructed from the live K3s export supplied on 29 December 2026.

> **Safety:** This package is a deployment template. Do not apply it to the currently working cluster as a test. It was prepared to preserve the observed workload settings, not to migrate existing persistent data.

## What is included

- `00-namespaces/` — the two application namespaces.
- `01-storage/` — the `local-path-retain` StorageClass and four PVC templates.
- `02-infrastructure/` — SQL Server and Redis Services/StatefulSets plus empty Secret templates.
- `03-application/` — Angular, API and Gateway ConfigMaps, Deployments and Services, plus the API Secret template.
- `04-reference/` — image references captured from the running workloads.

## Important choices preserved from the live cluster

| Setting | Captured configuration |
|---|---|
| Gateway | NodePort `30443` → Service port `80` → container port `8080` |
| API | Service port `9090` → container port `8080` |
| Angular | ClusterIP Service port `80` → container port `80` |
| SQL Server | `20Gi` PVC, mounted at `/var/opt/mssql` |
| Redis | `5Gi` PVC, append-only persistence enabled, password from Secret |
| Uploads | `5Gi` PVC mounted at `/app/data/uploads` |
| Reports | `5Gi` PVC mounted at `/app/data/reports` |
| Storage | `local-path-retain`, provisioner `rancher.io/local-path`, reclaim policy `Retain` |
| Replicas | One replica for each application/infrastructure workload |

API and Angular image references use the immutable digests captured from the live pod image IDs. The SQL Server and Redis images retain the observed tags because no image digest was included in the supplied inventory.

## Before deployment

1. Use a **separate/new K3s cluster** or a planned maintenance window. Do not apply this package over a running environment with existing data without a migration plan.
2. Confirm the K3s `local-path` provisioner is installed. This package defines the `local-path-retain` StorageClass; it does not install or modify K3s system components.
3. Review the node's available disk space. The requested PVC capacity totals 35Gi.
4. Populate the Secret templates with the **exact key names and values** required by the existing workloads. Secret values were deliberately not exported into this package.
5. Review `sonali-api-config.yaml`, especially CORS origins and upload/report settings, for the destination environment.
6. Confirm the image registry is reachable and the captured image digests are available.

### Required Secret keys

The manifests reference these Secrets:

- `infrastructure/sqlserver-secret` — key `MSSQL_SA_PASSWORD`.
- `infrastructure/redis-secret` — key `REDIS_PASSWORD`.
- `sonali/sonali-api-secret` — the API Deployment imports all keys through `envFrom`. The supplied archive does not identify its key names or values, so they must be checked against the source cluster before deployment.

To list only the key names from the source cluster (does not print secret values):

```bash
sudo kubectl get secret sqlserver-secret -n infrastructure \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'

sudo kubectl get secret redis-secret -n infrastructure \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'

sudo kubectl get secret sonali-api-secret -n sonali \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
```

Edit the matching `*.template.yaml` files and add the required entries under `stringData`. Do not apply an empty template.

## Deployment order

Run from the extracted `sonali-k3s-deployment/` directory. These commands are for a **new/empty target cluster**, not for the source cluster that is currently working.

```bash
# 1. Namespaces
kubectl apply -f 00-namespaces/

# 2. StorageClass and PVCs
kubectl apply -f 01-storage/

# 3. Secrets (ONLY after editing templates and adding real values)
kubectl apply -f 02-infrastructure/sqlserver-secret.template.yaml
kubectl apply -f 02-infrastructure/redis-secret.template.yaml
kubectl apply -f 03-application/sonali-api-secret.template.yaml

# 4. Infrastructure Services and StatefulSets
kubectl apply -f 02-infrastructure/sqlserver-service.yaml
kubectl apply -f 02-infrastructure/redis-service.yaml
kubectl apply -f 02-infrastructure/sqlserver-statefulset.yaml
kubectl apply -f 02-infrastructure/redis-statefulset.yaml

# 5. Application ConfigMaps
kubectl apply -f 03-application/sonali-api-config.yaml
kubectl apply -f 03-application/sonali-angular-config.yaml

# 6. Application Services and Deployments
kubectl apply -f 03-application/sonali-api-service.yaml
kubectl apply -f 03-application/sonali-angular-service.yaml
kubectl apply -f 03-application/sonali-gateway-service.yaml
kubectl apply -f 03-application/sonali-api-deployment.yaml
kubectl apply -f 03-application/sonali-angular-deployment.yaml
kubectl apply -f 03-application/sonali-gateway-deployment.yaml
```

Wait for infrastructure to become Ready before starting the API:

```bash
kubectl rollout status statefulset/sqlserver -n infrastructure
kubectl rollout status statefulset/redis -n infrastructure
kubectl rollout status deployment/sonali-api -n sonali
kubectl rollout status deployment/sonali-angular -n sonali
kubectl rollout status deployment/sonali-gateway -n sonali
```

## Validation

```bash
kubectl get pods,svc,pvc -n infrastructure -o wide
kubectl get pods,svc,pvc -n sonali -o wide
kubectl get storageclass
```

Gateway URL on the target node:

```text
http://<K3S-NODE-IP>:30443/
```

## Important notes / known limitations

- **No database or uploaded-file backup is included.** PVC manifests provision empty volumes on a new cluster. They do not copy SQL Server databases, Redis state, uploads, or reports from the source machine.
- `Retain` is a PV reclaim policy, not a backup strategy. Keep separate SQL `.bak` backups and copies of uploads/reports.
- PVC templates intentionally omit the live `volumeName`, PV UID, and node binding so a new cluster can dynamically provision storage.
- The live Redis Service is a normal ClusterIP Service (not headless); this package preserves that observed setup.
- The API's live Deployment strategy (`maxSurge: 0`, `maxUnavailable: 1`) is preserved. With one replica, an update may briefly interrupt API availability.
- The API Secret's required key names were not present in the export. Verify them on the source cluster before attempting deployment.
- The Angular ConfigMap currently uses relative paths `/api/`, `/uploads/`, and `/`. Review the Gateway routing configuration in the gateway image/source code if changing the public URL layout.
- The source archive did not contain the Gateway's YARP configuration as a standalone file; it is presumed to be inside the Gateway image. This package therefore preserves the Gateway Deployment and Service but does not claim to reconstruct its internal route configuration.
- The package does not include K3s system resources, Traefik, RBAC, PV objects, Endpoints, or the `local-path` provisioner ConfigMap. Those are cluster/platform concerns and should be managed separately.

## Source and verification

Generated from the supplied `sonali-k3s-export.tar.gz`, specifically the `live-application-config/` exports. Runtime-generated metadata (`status`, UIDs, resource versions, timestamps, cluster IPs and bound PV names) was removed from the reusable manifests. Secret values were not copied.
