# argos: Argo CD + Argo Workflows

One Helm chart, release `argos`, namespace `argos`, with two subcharts from
[argo-helm](https://argoproj.github.io/argo-helm):

| Subchart | Version | App | URL |
|---|---|---|---|
| `argo-cd` | 10.20.14 | v3.6.7 | `https://192.168.1.11` (Dex: `/api/dex`) |
| `argo-workflows` | 2.0.23 | v4.1.8 | `http://192.168.1.12:2746` |

Both are exposed through MetalLB (`default` pool) on pinned IPs, because the SSO URLs depend on them.
Users log in to both with GitHub, through the Dex that ships with Argo CD; Argo Workflows is an
OIDC client of that Dex.

## Before installing: secrets

1. Create a GitHub OAuth app (GitHub → Settings → Developer settings → OAuth Apps) with the
   callback URL `https://192.168.1.11/api/dex/callback`, and store its credentials. Dex reads them
   as `$argocd-github-oauth:<key>`, which needs the `part-of=argocd` label:

   ```bash
   kubectl create namespace argos
   kubectl -n argos create secret generic argocd-github-oauth \
     --from-literal=clientID=<client-id> \
     --from-literal=clientSecret=<client-secret>
   kubectl -n argos label secret argocd-github-oauth app.kubernetes.io/part-of=argocd
   ```

2. Create the client secret shared by Dex and Argo Workflows:

   ```bash
   kubectl -n argos create secret generic argo-workflows-sso \
     --from-literal=client-id=argo-workflows-sso \
     --from-literal=client-secret="$(openssl rand -hex 32)"
   ```

3. Set who gets admin in Argo Workflows: `ssoRbac.admin.rule` in `values.yaml`.

## Install / upgrade

```bash
helm dependency build ./argos
helm upgrade --install argos ./argos -n argos --create-namespace
```

Admin password for Argo CD (user `admin`):

```bash
kubectl -n argos get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## Access control

- **Argo Workflows**: an SSO user gets the service account whose `ssoRbac` rule matches their
  OIDC claims (`templates/sso-rbac.yaml`); nobody matches → no access.
- **Argo CD**: GitHub login only authenticates; grant permissions in `argo-cd.configs.rbac`
  (commented example in `values.yaml`).

## Configuration

Everything lives in `values.yaml`, under `argo-cd:` and `argo-workflows:`. Commented examples there
cover insecure (HTTP) mode, Git repositories, RBAC, HA replicas and resource limits. All options:

```bash
helm show values argo-cd --repo https://argoproj.github.io/argo-helm --version 10.20.14
helm show values argo-workflows --repo https://argoproj.github.io/argo-helm --version 2.0.23
```

Disable either app with `argo-cd.enabled: false` or `argo-workflows.enabled: false`.

To upgrade, bump the subchart version in `Chart.yaml`, then run `helm dependency update ./argos`
and the upgrade command above.

## Uninstall

```bash
helm uninstall argos -n argos
```

The CRDs are kept (`crds.keep: true`); delete them by hand if you want them gone.
