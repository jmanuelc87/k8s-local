# Argo CD Installation

This folder contains the Kustomize configuration for installing Argo CD with MetalLB LoadBalancer exposure.

## Installation

Apply the Kustomize configuration:

```bash
kubectl apply -k argocd/ --server-side --force-conflicts
```

This will:
- Create the `argocd` namespace
- Install Argo CD from the official stable manifest
- Patch the `argocd-server` service to use `LoadBalancer` type
- Associate it with the MetalLB `default` address pool (192.168.1.10-192.168.1.253)

## Accessing Argo CD

After installation, wait for MetalLB to assign an external IP:

```bash
kubectl get svc argocd-server -n argocd -w
```

You should see an `EXTERNAL-IP` from your MetalLB pool, e.g., `192.168.1.10`.

Once assigned, access Argo CD at `https://<EXTERNAL-IP>`

## Getting Admin Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

The default username is `admin`.

## Configuration Options

### Running in Insecure Mode (HTTP)

If you plan to use TLS termination at an ingress or load balancer, enable insecure mode by uncommenting the ConfigMap in `config.yaml` and applying it:

```bash
kubectl apply -f argocd/config.yaml
kubectl rollout restart deployment argocd-server -n argocd
```

### Adding Git Repositories

Configure repository credentials in `config.yaml` under the Secret template. Update with your Git repository details and GitHub/GitLab token.

### RBAC Configuration

Customize role-based access control by uncommenting the RBAC ConfigMap in `config.yaml`.

## Upgrade

To upgrade Argo CD to a newer version, update the reference in `kustomization.yaml`:

```yaml
resources:
  - https://raw.githubusercontent.com/argoproj/argo-cd/v2.10.0/manifests/install.yaml
```

Then re-apply:

```bash
kubectl apply -k argocd/ --server-side --force-conflicts
```

## Uninstall

```bash
kubectl delete -k argocd/
```

## Pin a Specific IP (Optional)

If you want a fixed IP from your pool (e.g., `192.168.1.200`), modify the patch in `kustomization.yaml` to add the MetalLB annotation:

```yaml
patches:
  - target:
      kind: Service
      name: argocd-server
    patch: |-
      - op: replace
        path: /spec/type
        value: LoadBalancer
      - op: add
        path: /spec/loadBalancerIP
        value: 192.168.1.200
      - op: add
        path: /metadata/annotations/metallb.io~1loadBalancerIPs
        value: 192.168.1.200
      - op: add
        path: /metadata/annotations/metallb.io~1address-pool
        value: default
```

See `patches-advanced.yaml` for additional examples (HA replicas, resource limits, etc.).

## MetalLB Annotations

This configuration uses the current MetalLB annotations:
- `metallb.io/address-pool` - Request assignment from a specific address pool
- `metallb.io/loadBalancerIPs` - Request specific IPs from the pool

See [MetalLB usage documentation](https://metallb.io/usage) for more details.

## Notes

- MetalLB must be installed and configured with a pool (already done in your cluster)
- The service uses the MetalLB `default` address pool (192.168.1.10-192.168.1.253)
- HTTPS with self-signed certificates by default; browser will show a warning
- For production use, consider setting up proper TLS certificates and ingress configuration
