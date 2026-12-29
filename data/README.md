# data: RustFS object storage + Spark Operator

One Helm chart, release `data`, namespace `data`, with two subcharts:

| Subchart | Version | App | Repository | URL |
|---|---|---|---|---|
| `rustfs` | 1.1.0 | 1.1.0 | [charts.rustfs.com](https://charts.rustfs.com) | S3 API `http://192.168.1.13:9000`, console `http://192.168.1.13:9001` |
| `spark-operator` | 2.6.1 | 2.6.1 | [kubeflow/spark-operator](https://kubeflow.github.io/spark-operator) | none (per-app UI Services) |

Disable either one with `rustfs.enabled: false` or `spark-operator.enabled: false`.

## RustFS

RustFS runs in **standalone** mode: a single-pod Deployment with one data drive, no erasure coding.
Its data (100Gi) and logs (1Gi) PVCs use the `nfs-csi` StorageClass, so they live on the SSD's
`cold-storage` NFS share. The Service is a MetalLB `LoadBalancer` on a pinned IP; the cluster has no
ingress controller, so the chart's Ingress is off.

## Prerequisites

- The `base` chart (NFS server and the `nfs-csi` StorageClass), the
  [NFS CSI driver](../README.md#nfs-csi-driver-dynamic-nfs-volumes) and
  [MetalLB](../README.md#metallb-load-balancer) are installed.
- `192.168.1.13` is free. Services without a pinned IP (`postgresql`, `frigate`) take a random one
  from the MetalLB pool, so check first:

  ```bash
  kubectl get svc -A | grep LoadBalancer
  ```

## Before installing: credentials

The chart refuses to render with RustFS's well-known default login, and `values.yaml` points it at
a Secret that is kept out of git. Create it with the S3 access key and secret key you want:

```bash
kubectl create namespace data
kubectl -n data create secret generic rustfs-credentials \
  --from-literal=RUSTFS_ACCESS_KEY=<access-key> \
  --from-literal=RUSTFS_SECRET_KEY="$(openssl rand -hex 32)"
```

The same pair logs in to the web console and signs S3 requests.

## Install / upgrade

```bash
helm repo add rustfs https://charts.rustfs.com
helm repo add spark-operator https://kubeflow.github.io/spark-operator
helm dependency build ./data
helm upgrade --install data ./data -n data --create-namespace
```

Check that it came up:

```bash
kubectl -n data get pods,pvc,svc
kubectl -n data rollout status deployment/data-rustfs
kubectl -n data rollout status deployment/data-spark-operator-controller
kubectl -n data rollout status deployment/data-spark-operator-webhook
```

Both PVCs should be `Bound` and `data-rustfs-svc` should show `EXTERNAL-IP 192.168.1.13`. Then open
the console at `http://192.168.1.13:9001`, or point any S3 client at the API:

```bash
aws --endpoint-url http://192.168.1.13:9000 s3 mb s3://test
aws --endpoint-url http://192.168.1.13:9000 s3 ls
```

(with `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` set to the keys from the Secret). Inside the
cluster, use `http://data-rustfs-svc.data.svc.cluster.local:9000`.

Optionally run the chart's connection test:

```bash
helm test data -n data
```

## Spark Operator

The operator runs `SparkApplication` and `ScheduledSparkApplication` resources. Its CRDs come from
the subchart's `crds/` folder, so Helm installs them on the first install but never upgrades or
deletes them.

It only watches the namespaces in `spark-operator.spark.jobNamespaces` (`data` for now). In each
one it creates the `spark` service account and its RBAC, which drivers need to create executor
pods. To run jobs in another namespace, create the namespace, add it to the list and upgrade.

### Run a test job

The SparkPi example from the operator's v2.6.1 release, set up for the `data` namespace:

```bash
kubectl apply -f - <<'YAML'
apiVersion: sparkoperator.k8s.io/v1beta2
kind: SparkApplication
metadata:
  name: spark-pi
  namespace: data
spec:
  type: Scala
  mode: cluster
  image: docker.io/apache/spark:4.2.1
  mainClass: org.apache.spark.examples.SparkPi
  mainApplicationFile: local:///opt/spark/examples/jars/spark-examples.jar
  arguments: ["1000"]
  sparkVersion: 4.2.1
  driver:
    cores: 1
    memory: 512m
    serviceAccount: spark
  executor:
    instances: 1
    cores: 1
    memory: 512m
YAML

kubectl -n data get sparkapplication spark-pi -w      # wait for COMPLETED
kubectl -n data logs spark-pi-driver | grep "Pi is roughly"
kubectl -n data delete sparkapplication spark-pi
```

While a job runs, its Spark UI is on the `<app>-ui-svc` Service:
`kubectl -n data port-forward svc/spark-pi-ui-svc 4040`.

### Reading and writing RustFS from Spark

Use the S3A connector with path-style access. The stock `apache/spark` image does not ship
`hadoop-aws`, so add it to the image or with `spec.deps.packages` (match your image's Hadoop
version), and pass the keys from the `rustfs-credentials` Secret:

```yaml
spec:
  sparkConf:
    spark.hadoop.fs.s3a.endpoint: http://data-rustfs-svc.data.svc.cluster.local:9000
    spark.hadoop.fs.s3a.path.style.access: "true"
    spark.hadoop.fs.s3a.connection.ssl.enabled: "false"
  driver:
    envFrom:
      - secretRef:
          name: rustfs-credentials   # exposes RUSTFS_ACCESS_KEY / RUSTFS_SECRET_KEY
```

Map them to `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (or `spark.hadoop.fs.s3a.access.key` /
`secret.key`) on the driver and the executors, then read paths like `s3a://<bucket>/<key>`.

## Configuration

Everything lives in `values.yaml`, under `rustfs:` and `spark-operator:`. All options:

```bash
helm show values rustfs --repo https://charts.rustfs.com --version 1.1.0
helm show values spark-operator --repo https://kubeflow.github.io/spark-operator --version 2.6.1
```

- **Size:** `rustfs.storageclass.dataStorageSize`. The NFS share is 480Gi in total and shared with
  other workloads.
- **IP:** `rustfs.service.annotations."metallb.io/loadBalancerIPs"`.
- **Spark job namespaces:** `spark-operator.spark.jobNamespaces`.

To upgrade, bump the subchart version in `Chart.yaml`, then run `helm dependency update ./data` and
the upgrade command above.

## Troubleshooting

- **Pod stuck in `Pending`:** the PVCs are not bound. Check `kubectl -n data describe pvc` and that
  the NFS CSI driver and NFS server are running.
- **Service `EXTERNAL-IP` stays `<pending>`:** `192.168.1.13` is already taken by another Service.
- **SparkApplication never starts:** its namespace is not in `spark.jobNamespaces`, or the driver
  does not use the `spark` service account. `kubectl -n data describe sparkapplication <name>`
  shows the reason.
- **`permission denied` writing `/data`:** RustFS runs as UID/GID 10001 and relies on `fsGroup` to
  own the volume. If the NFS server does not apply it, the subdirectory stays owned by root.

## Uninstall

```bash
helm uninstall data -n data
```

The PVCs `data-rustfs-data` and `data-rustfs-logs` are kept (`helm.sh/resource-policy: keep`), so
the objects survive. To delete the data as well:

```bash
kubectl -n data delete pvc data-rustfs-data data-rustfs-logs
```

The Spark Operator CRDs are kept too. Deleting them also deletes every SparkApplication:

```bash
kubectl delete crd sparkapplications.sparkoperator.k8s.io \
  scheduledsparkapplications.sparkoperator.k8s.io sparkconnects.sparkoperator.k8s.io
```
