# ToDo App Helm Charts

## Prerequisites
- Kind installed
- Helm 3 installed
- `kubectl` configured

## Deploy

```bash
chmod +x bootstrap.sh
./bootstrap.sh
```

## Validate Helm Release

```bash
helm list -n mateapp
helm status todoapp -n mateapp
```

Expected: release `todoapp` is `deployed`.

## Validate Resources

```bash
kubectl get all,cm,secret,ing -A
```

Expected: ToDo Deployment, Service, HPA, PV, PVC, Secret, ConfigMap, Ingress, and MySQL StatefulSet, Service, Secret are present.

## Validate Application Access

```bash
curl -i http://localhost
```

Expected: HTTP `200 OK` with the ToDo app HTML.

## Validate output.log

The `output.log` file in the repository root contains the output of:

```bash
kubectl get all,cm,secret,ing -A
```

## Troubleshooting

If Helm install fails:

```bash
helm lint helm-chart/todoapp
helm template todoapp helm-chart/todoapp
```

Check pod events:

```bash
kubectl describe pod -n mateapp <pod-name>
```
