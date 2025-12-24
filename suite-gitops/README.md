# suite-gitops (K3s Home Lab)

This repo is a starter GitOps skeleton for your **suite** cluster.

What it provides:
- **Argo CD** bootstrap (minimal) + **App-of-Apps**
- **ExternalDNS -> Cloudflare** for `allenwmoorejr.org`
- An **apps** folder with `suite-command-center` (API + UI) manifests
- A **platform** folder for cluster-wide components

## 1) Replace placeholders
Search/replace `REPO_URL` in:
- `bootstrap/01-root-app.yaml`
- `clusters/home/argocd/root-app-of-apps.yaml`

Example:
```
REPO_URL = https://github.com/allenwmoorejr/suite-gitops.git
```

## 2) Bootstrap Argo CD
> One-time install. Apply from your admin machine that can `kubectl` your cluster.

```
kubectl apply -f bootstrap/00-argocd-install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd rollout status deploy/argocd-repo-server
kubectl -n argocd rollout status deploy/argocd-application-controller
```

Then:
```
kubectl apply -f bootstrap/01-root-app.yaml
```

Argo should begin syncing `platform/` and `apps/` automatically.

## 3) ExternalDNS (Cloudflare token)
This repo includes an example secret file:
- `platform/external-dns/secret-cloudflare-token.yaml.example`

Create the real secret directly (recommended for “simple mode”):
```
cat <<'YAML' | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: cloudflare-api-token
  namespace: external-dns
type: Opaque
stringData:
  api-token: "PASTE_YOUR_CLOUDFLARE_TOKEN_HERE"
YAML
```

Verify:
```
kubectl -n external-dns logs deploy/external-dns --tail=200
```

## 4) Command Center API/UI images
Update image names/tags if needed:
- `apps/suite-command-center/api.yaml`
- `apps/suite-command-center/ui.yaml`

The UI is configured to call the API via stable cluster DNS:
- `http://suite-command-center-api.suite.svc.cluster.local`

## Notes
- The Argo CD install manifest here is intentionally **minimal** to keep bootstrap lightweight.
  You can swap it later with the upstream Argo CD install.yaml + proper ingress/TLS.
