# K8s Local

This repo holds several projects to be deployed in my local cluster using Turing Pi board

### Bill Of Materials

1. Turing PI v2.5
2. 4x Turing RK1 16GB with heatsink
3. 144w power supply and 24 pin PSU
4. 4x NVME PCIe Gen 3 256GB
5. SSD SATA III 512GB

### Projects

1. [Base](./base/) for the cluster foundations: storage (Longhorn, NFS) and metrics-server.
2. [Argos](./argos/) for Argo CD (GitOps continuous delivery) and Argo Workflows, with GitHub SSO.
3. [csi-driver-nfs](./csi-driver-nfs/) for installing the NFS CSI driver in the cluster.
4. [Data](./data/) for RustFS, an S3-compatible object store on the SSD, and the Spark Operator.
5. [ELK](./elk/) for Elasticsearch, Logstash and Kibana, managed by the ECK operator, with Filebeat collecting the logs of the `data` and `argos` namespaces.
6. [Frigate](./frigate/) for accessing security cameras.
7. [Hermes](./hermes/) for Hermes Agent, an AI agent with a Webapp, an OpenAI-compatible API and chat-platform gateways.
8. [MetalLB](./metallb/) for the load balancer IP address pool configuration.
9. [PI-Hole](./pi-hole/) for filtering ads.
10. [PostgreSQL](./postgresql/) for provisioning postgresql databases, with pgAdmin 4 to manage them.
11. [Talos](./talos/) for creating a talos k8s cluster, only the patches are stored.

#### Talos (cluster)

The cluster runs [Talos Linux](https://www.talos.dev/): one control plane
(`192.168.1.3`) and three workers (`192.168.1.4`, `.5`, `.6`). Only the patches in
[talos/patches](./talos/patches/) are committed; the generated `controlplane.yaml`,
`worker.yaml`, `talosconfig` and `kubeconfig.yaml` hold secrets and are gitignored.

| Patch | Applies to | Purpose |
| --- | --- | --- |
| `controlplane.yaml`, `worker1-3.yaml` | one node each | Static IP on `ens18` and default gateway |
| `api-server-certs.yaml` | all nodes (gitignored) | Tailscale IPs/hostnames as extra cert SANs |
| `tailscale.yaml` | all nodes | Tailscale extension settings (set a real `TS_AUTHKEY`) |
| `nvme-storage.yaml` | nodes with `/dev/nvme0n1` | `fast-storage` user volume |
| `ssd-storage.yaml` | nodes with `/dev/sda` | `cold-storage` user volume (NFS share) |

**Installation:**

Boot every node from a Talos image built on the
[Image Factory](https://factory.talos.dev/) with the `siderolabs/tailscale`
extension. Each node starts in maintenance mode on a DHCP address; use that
address (`<maintenance-ip>`) for the first `apply-config`.

```bash
cd talos

# Generate the base machine configs and talosconfig
talosctl gen config talos-k8s https://192.168.1.3:6443 \
  --config-patch @patches/api-server-certs.yaml \
  --config-patch @patches/tailscale.yaml

# Control plane
talosctl apply-config --insecure --nodes <maintenance-ip> \
  --file controlplane.yaml \
  --config-patch @patches/controlplane.yaml

# Workers (add the storage patches on the nodes that have those disks)
talosctl apply-config --insecure --nodes <maintenance-ip> \
  --file worker.yaml \
  --config-patch @patches/worker1.yaml \
  --config-patch @patches/nvme-storage.yaml \
  --config-patch @patches/ssd-storage.yaml
# ...repeat with worker2.yaml and worker3.yaml

# Point talosctl at the control plane and bootstrap etcd (run once)
export TALOSCONFIG=$(pwd)/talosconfig
talosctl config endpoint 192.168.1.3
talosctl config node 192.168.1.3
talosctl bootstrap

# Fetch the kubeconfig and check the cluster
talosctl kubeconfig ./kubeconfig.yaml
talosctl health
kubectl --kubeconfig ./kubeconfig.yaml get nodes
```

#### MetalLB (Load Balancer)

MetalLB is **not** included in the base Helm chart because it requires `hostNetwork=true`, elevated capabilities (`NET_ADMIN`, `NET_RAW`, `SYS_ADMIN`), and root privileges for BGP/L2 routing. Instead, it is deployed to the standard `metallb-system` namespace with relaxed pod security policies.

**Installation:**

```bash
# Add and install metallb to the default system namespace
helm repo add metallb https://metallb.github.io/metallb
helm repo update
helm install metallb metallb/metallb \
  --namespace metallb-system \
  --create-namespace \
  --set crds.enabled=true

# Label the metallb-system namespace to allow privileged pod security
kubectl label namespace metallb-system \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/audit=privileged \
  pod-security.kubernetes.io/warn=privileged \
  pod-security.kubernetes.io/enforce-version=latest

# Configure IP address pool
kubectl apply -f ./metallb/config.yaml
```

#### NFS CSI driver (dynamic NFS volumes)

The `nfs-csi` StorageClass in the base chart needs the
[csi-driver-nfs](https://github.com/kubernetes-csi/csi-driver-nfs) driver. It is
**not** a dependency of the base chart because its node DaemonSet needs
`hostNetwork`, `privileged` and hostPath mounts, and Talos enforces the
PodSecurity `baseline` profile on every namespace except `kube-system`. A Helm
subchart can only deploy into the release namespace, so the driver is installed
as its own release in `kube-system` instead.

**Installation:**

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --namespace nfs-server \
  --version 4.13.4 \
  -f ./csi-driver-nfs/values.yaml
```

Claims on the `nfs-csi` class get their own subdirectory on the NFS server's
cold-storage share.

#### Argos (Argo CD + Argo Workflows)

One Helm chart installs Argo CD (`https://192.168.1.11`) and Argo Workflows
(`http://192.168.1.12:2746`) in the `argos` namespace. Both log users in with GitHub
through Argo CD's Dex. Create the SSO secrets first (see [argos/README.md](./argos/README.md)), then:

```bash
helm dependency build ./argos
helm upgrade --install argos ./argos -n argos --create-namespace

# Argo CD admin password (user `admin`)
kubectl -n argos get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

#### Data (RustFS object storage + Spark Operator)

One Helm chart installs two apps in the `data` namespace:

- [RustFS](https://rustfs.com), an S3-compatible object store: standalone mode, data on the SSD
  through the `nfs-csi` StorageClass, exposed through MetalLB at `http://192.168.1.13:9000` (S3 API)
  and `http://192.168.1.13:9001` (console).
- The [Kubeflow Spark Operator](https://github.com/kubeflow/spark-operator), which runs
  `SparkApplication` resources in the `data` namespace with the `spark` service account.

Create the RustFS credentials Secret first (see [data/README.md](./data/README.md)), then:

```bash
kubectl create namespace data
kubectl -n data create secret generic rustfs-credentials \
  --from-literal=RUSTFS_ACCESS_KEY=<access-key> \
  --from-literal=RUSTFS_SECRET_KEY="$(openssl rand -hex 32)"

helm repo add rustfs https://charts.rustfs.com
helm repo add spark-operator https://kubeflow.github.io/spark-operator
helm dependency build ./data
helm upgrade --install data ./data -n data --create-namespace
```

#### PostgreSQL (+ pgAdmin 4)

PostgreSQL 19 with the [pgvector](https://github.com/pgvector/pgvector) 1.0.0 extension (image
`pgvector/pgvector:1.0.0-pg19`) runs as a single-replica StatefulSet in the `data` namespace. Its data is on a
30Gi Longhorn volume, and it is exposed on port 5432 at an IP that MetalLB assigns from its pool.
[pgAdmin 4](https://www.pgadmin.org/) 9.20 (the `runix/pgadmin4` subchart) is installed alongside,
with the server already registered; it is also on a MetalLB IP, on port 80. Look both up with
`kubectl -n data get svc postgresql postgresql-pgadmin4`.

Create the credentials Secrets first; they are kept out of git. pgAdmin's login email is
`pgadmin4.env.email` in [postgresql/values.yaml](./postgresql/values.yaml).

```bash
kubectl -n data create secret generic postgresql-credentials \
  --from-literal=POSTGRES_USER=postgres \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 24)"
kubectl -n data create secret generic pgadmin-credentials \
  --from-literal=password="$(openssl rand -hex 16)"

helm repo add runix https://helm.runix.net
helm dependency build ./postgresql
helm upgrade --install postgresql ./postgresql -n data
```

#### Hermes (Hermes Agent)

One Helm chart runs [Hermes Agent](https://github.com/nousresearch/hermes-agent) v1.1.2 in the
`hermes` namespace: the gateway serves the Webapp (port 9120, behind a username/password sign-in)
and the OpenAI-compatible API (port 8642, behind `API_SERVER_KEY`) on an IP that MetalLB assigns
from its pool (`kubectl -n hermes get svc hermes`). The model and Webapp settings in
[hermes/values.yaml](./hermes/values.yaml) `config` are applied with `hermes config set` on every
start; the models run on [Ollama Cloud](https://ollama.com/cloud).

Storage is split in two:

- **Long-term memory in PostgreSQL.** The [Mem0](https://github.com/mem0ai/mem0) plugin (OSS mode)
  stores extracted facts as pgvector embeddings in the `hermes` database of the PostgreSQL chart.
  Facts are extracted by `gpt-oss:20b` on Ollama Cloud; embeddings (`nomic-embed-text`) come from a
  small CPU Ollama in the `hermes` namespace, because Ollama Cloud serves no embedding models.
- **Hermes's own state on Longhorn.** Sessions, messages and gateway routing are SQLite-only in
  Hermes (no PostgreSQL backend), so they stay in `/opt/data` on a 10Gi Longhorn volume, with the
  config, skills, plugins and their Python dependencies.

Create the `hermes` database and role (with pgvector) and the Secret; both are kept out of git and
share one password:

```bash
PG_PASSWORD="$(openssl rand -hex 24)"

kubectl -n data exec -i postgresql-0 -- sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d postgres' <<SQL
CREATE ROLE hermes LOGIN PASSWORD '${PG_PASSWORD}';
CREATE DATABASE hermes OWNER hermes;
\c hermes
CREATE EXTENSION IF NOT EXISTS vector;
SQL

kubectl create namespace hermes
kubectl -n hermes create secret generic hermes-secrets \
  --from-literal=OLLAMA_API_KEY=<key> \
  --from-literal=API_SERVER_KEY="$(openssl rand -hex 32)" \
  --from-literal=HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin \
  --from-literal=HERMES_DASHBOARD_BASIC_AUTH_PASSWORD="$(openssl rand -hex 16)" \
  --from-literal=HERMES_PG_PASSWORD="$PG_PASSWORD"

helm upgrade --install hermes ./hermes -n hermes
```

Then, once the pods are ready, run the Mem0 setup script once (`helm get notes hermes -n hermes`
shows the command again):

```bash
kubectl -n hermes exec deploy/hermes -c hermes -- /command/s6-setuidgid hermes sh /opt/hermes-setup/setup-mem0.sh
```

`hermes memory setup` in v1.1.2 takes no flags, and no Hermes extra installs the PostgreSQL driver
Mem0 needs, so the script ([hermes/templates/mem0-setup.yaml](./hermes/templates/mem0-setup.yaml))
installs the `mem0` plugin, adds a dependency-only `mem0-pgvector` plugin that makes Hermes install
`psycopg2-binary` on the volume, writes `/opt/data/mem0.json` and selects `mem0`. It ends with
`hermes memory status`, which should show `Status: available`.

Run other `hermes` commands (`hermes model`, `hermes memory status`, `hermes doctor`) with
`kubectl -n hermes exec -it deploy/hermes -- hermes <command>`: the image drops them to the
`hermes` user, so the files they write stay readable by the gateway.

#### ELK (Elasticsearch, Logstash, Kibana, Filebeat)

One Helm chart installs the Elastic Stack 9.6.0 in the `elk` namespace through the
[ECK operator](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s), which is its own
release in `elastic-system`. Elasticsearch (`https://192.168.1.14:9200`) and the Logstash queue keep
their data on Longhorn; Kibana is at `https://192.168.1.15:5601` and Logstash takes Beats input on
`192.168.1.16:5044`. A Filebeat DaemonSet ships the logs of the `data` and `argos` namespaces through
Logstash into Elasticsearch; it reads host paths, so the namespace is labelled `privileged`. See
[elk/README.md](./elk/README.md) for logging in and searching logs.

```bash
helm repo add elastic https://helm.elastic.co
helm upgrade --install elastic-operator elastic/eck-operator \
  -n elastic-system --create-namespace --version 3.6.0

kubectl create namespace elk
kubectl label namespace elk pod-security.kubernetes.io/enforce=privileged

helm dependency build ./elk
helm upgrade --install elk ./elk -n elk
```
