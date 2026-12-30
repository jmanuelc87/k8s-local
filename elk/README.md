# elk: Elasticsearch, Logstash, Kibana, Filebeat

One Helm chart, release `elk`, namespace `elk`, wrapping Elastic's
[`eck-stack`](https://github.com/elastic/cloud-on-k8s/tree/main/deploy/eck-stack) chart (0.21.0).
It creates `Elasticsearch`, `Kibana`, `Logstash` and `Beat` (Filebeat) resources; the
[ECK operator](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s) (3.6.0) runs them.

| App | Version | Pods | Storage | URL |
|---|---|---|---|---|
| Elasticsearch | 9.6.0 | 1 (all roles), 4Gi | 50Gi on `longhorn` | `https://192.168.1.14:9200` |
| Kibana | 9.6.0 | 1, 1Gi | none | `https://192.168.1.15:5601` |
| Logstash | 9.6.0 | 1, 2Gi (1g heap) | 5Gi queue on `longhorn` | Beats input `192.168.1.16:5044` |
| Filebeat | 9.6.0 | 1 per node (DaemonSet), 400Mi | registry in a hostPath | none |

Disable a component with `eck-stack.eck-kibana.enabled: false` (or `eck-logstash`, `eck-beats`,
`eck-elasticsearch`).

## Application logs

Filebeat runs on every node, the control plane included, and collects the stdout/stderr of the
containers in the **`data` and `argos` namespaces** only; pods in other namespaces are ignored:

```
pod logs (/var/log/containers) -> Filebeat -> Logstash (logstash-ls-beats:5044) -> Elasticsearch
```

Each event carries Kubernetes metadata (`kubernetes.namespace`, `kubernetes.pod.name`,
`kubernetes.container.name`, labels, node) and lands in the `logs-generic-default` data stream.
To collect another namespace, add an `equals: { kubernetes.namespace: <name> }` entry to the
condition under `eck-stack.eck-beats.config.filebeat.autodiscover` in `values.yaml`.

Notes:

- **Storage:** Elasticsearch and the Logstash queue use Longhorn (NVMe). Elasticsearch on NFS is not
  supported by Elastic, so the SSD's `nfs-csi` class is not used here.
- **Elasticsearch mmap:** the chart sets `node.store.allow_mmap: false`, so Elasticsearch needs
  no privileged init container to raise `vm.max_map_count` (Talos namespaces default to
  PodSecurity `baseline`).
  To turn mmap back on, add a Talos machine patch with `sysctls: { vm.max_map_count: "262144" }`
  and remove that setting.
- **Filebeat and PodSecurity:** Filebeat reads the node's log files through `hostPath` volumes as
  root, which PodSecurity `baseline` forbids, so the `elk` namespace must be labelled
  `privileged` (step 2). Without the label the Filebeat DaemonSet creates no pods.
- **TLS:** ECK serves Elasticsearch and Kibana over HTTPS with a self-signed CA, so browsers warn
  on first visit.

## Prerequisites

- [MetalLB](../README.md#metallb-load-balancer) and Longhorn (the `base` chart) are installed.
- `192.168.1.14`, `.15` and `.16` are free:

  ```bash
  kubectl get svc -A | grep LoadBalancer
  ```

## 1. Install the ECK operator (once)

The operator is a separate release because its CRDs are chart templates, not `crds/` files: in the
same release Helm would try to create the `Elasticsearch` resources before their CRDs exist. It also
watches every namespace and owns cluster-scoped objects.

```bash
helm repo add elastic https://helm.elastic.co
helm repo update
helm upgrade --install elastic-operator elastic/eck-operator \
  --namespace elastic-system --create-namespace \
  --version 3.6.0

kubectl -n elastic-system rollout status statefulset/elastic-operator
```

## 2. Install / upgrade the stack

Create the namespace and allow privileged pods in it (for Filebeat), then install:

```bash
kubectl create namespace elk
kubectl label namespace elk \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/audit=privileged \
  pod-security.kubernetes.io/warn=privileged

helm dependency build ./elk
helm upgrade --install elk ./elk -n elk
```

Check that it came up (health turns `green` once Elasticsearch is ready):

```bash
kubectl -n elk get elasticsearch,kibana,logstash,beat
kubectl -n elk get pods,pvc,svc
```

## Logging in

ECK creates the `elastic` superuser and stores its password in a Secret:

```bash
kubectl -n elk get secret elasticsearch-es-elastic-user -o jsonpath='{.data.elastic}' | base64 -d
```

Use it at `https://192.168.1.15:5601` (Kibana), or against the API:

```bash
PASSWORD=$(kubectl -n elk get secret elasticsearch-es-elastic-user -o jsonpath='{.data.elastic}' | base64 -d)
curl -k -u "elastic:$PASSWORD" https://192.168.1.14:9200/_cluster/health?pretty
```

To verify the certificate instead of `-k`, take the CA from
`elasticsearch-es-http-certs-public` (key `ca.crt`).

## Viewing logs

In Kibana, open **Discover** and create a data view for `logs-*`. Filter with, for example,
`kubernetes.namespace : "data"` or `kubernetes.pod.name : postgresql*`. From the API:

```bash
curl -k -u "elastic:$PASSWORD" "https://192.168.1.14:9200/logs-generic-default/_search?q=kubernetes.namespace:argos&size=5&pretty"
```

## Sending logs from outside the cluster

Point Filebeat, Metricbeat or Elastic Agent's Logstash output at `192.168.1.16:5044`. The pipeline
(`eck-stack.eck-logstash.pipelines` in `values.yaml`) writes every event to Elasticsearch with
Logstash's default index naming. Edit it there to add filters or other inputs; each new input port
also needs a port on the `beats` Service.

## Uninstall

```bash
helm uninstall elk -n elk
# PVCs are kept by default (volumeClaimDeletePolicy: DeleteOnScaledownOnly); delete them to drop the data
kubectl -n elk delete pvc --all
```

Uninstall the operator last, and only once no Elastic resources remain in any namespace.
