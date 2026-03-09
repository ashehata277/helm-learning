# Install with Helm

## 1) Prerequisites

- `kubectl` connected to your target cluster
- `helm` installed
- An ingress controller installed (for example NGINX Ingress Controller)

Check tools:

```bash
kubectl version --client
helm version
kubectl get nodes
```

## 2) Go to the chart directory

```bash
cd /Users/ahmedmohamedshehata/KKesh/Fellowship/aspnet-core/etc/k8s/helm-chart/Fellowship
```

## 3) Adjust values

Edit `values.yaml` for your real images, replicas, SQL password, and hostnames:

```bash
vim values.yaml
```

Important values:

- `externalPortal.image.*`
- `angular.image.*`
- `aspnet.image.*`
- `sqlserver.saPassword`
- `externalPortal.appConfig.remoteServiceBaseUrl`
- `angular.appConfig.remoteServiceBaseUrl`

Note: frontend `assets/appconfig.json` is injected by Kubernetes ConfigMaps and mounted into each frontend container.

## 4) Create namespace

```bash
kubectl create namespace learning-platform
```

If it already exists, continue.

## 5) Install the chart

```bash
helm upgrade --install fellowship . \
  --namespace learning-platform
```

## 6) Verify resources

```bash
kubectl get all -n learning-platform
kubectl get pvc -n learning-platform
kubectl get ingress -n learning-platform
kubectl get secret -n learning-platform
kubectl get configmap -n learning-platform
```

## 7) Wait for workloads to be ready

```bash
kubectl rollout status deploy/fellowship-external-portal -n learning-platform
kubectl rollout status deploy/fellowship-angular -n learning-platform
kubectl rollout status deploy/fellowship-aspnet -n learning-platform
kubectl rollout status statefulset/fellowship-sqlserver -n learning-platform
```

## 8) Configure local hostnames for ingress

Get ingress controller external IP/hostname:

```bash
kubectl get svc -A | grep -i ingress
```

Add host entries on your machine (`/etc/hosts`) pointing to the ingress IP:

```text
<INGRESS_IP> external-portal.local
<INGRESS_IP> angular.local
<INGRESS_IP> api.local
```

Then test:

```bash
curl -I http://external-portal.local
curl -I http://angular.local
curl -I http://api.local
```

## 9) Upgrade after changes

```bash
helm upgrade fellowship . \
  --namespace learning-platform
```

## 10) Uninstall

```bash
helm uninstall fellowship -n learning-platform
```

Optional cleanup (deletes namespace and all remaining resources inside it):

```bash
kubectl delete namespace learning-platform
```
