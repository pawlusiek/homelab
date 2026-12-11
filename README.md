# homelab

Platform for my home Kubernetes cluster (k3s on one machine), managed **as code with GitOps**.
Nothing here is installed by hand except Argo CD itself (once). Everything else is a commit:
Argo CD watches this repository and makes the cluster look exactly like it.

Applications live in their own repositories (e.g. [jobhunt](https://github.com/pawlusiek/jobhunt));
this repo is the platform they run on. How the server itself was prepared:
[jobhunt/docs/infra/home-server-setup.md](https://github.com/pawlusiek/jobhunt/blob/main/docs/infra/home-server-setup.md).

## Layout
```
bootstrap/                 used once, by hand
  argocd-values.yaml       Argo CD settings (also used by apps/argocd.yaml afterwards)
  root-app.yaml            "app of apps" - points Argo CD at apps/
apps/                      one Argo CD Application per platform component
  argocd.yaml              Argo CD manages its own installation
  monitoring.yaml          Prometheus + Grafana (kube-prometheus-stack)
  cloudnative-pg.yaml      PostgreSQL operator - apps declare their databases as `Cluster` resources
```

## Addresses (home network)
Traefik (built into k3s) listens on ports 80/443 of the server and routes by host name.
The laptop resolves the names through its `hosts` file (see below).

| URL | What |
|---|---|
| http://argocd.jobhunt.home | Argo CD UI |
| http://grafana.jobhunt.home | Grafana (user `admin`, password from the hand-made Secret `grafana-admin` - see `apps/monitoring.yaml`) |
| http://prometheus.jobhunt.home | Prometheus UI |
| http://jobhunt.home | JobHunt application |

`C:\Windows\System32\drivers\etc\hosts` (edit as Administrator):
```
192.168.1.40  jobhunt.home argocd.jobhunt.home grafana.jobhunt.home prometheus.jobhunt.home
```

## Rules
- No `helm install` / `kubectl apply` on the cluster after the bootstrap - change Git instead.
- Versions are pinned (charts and images). No `latest`.
- Every workload has resource requests/limits.
- No plain-text secrets in Git - Sealed Secrets (planned).

## Bootstrap (once)
Requires `kubectl` with the cluster as the current context, and `helm`.
```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm install argocd argo/argo-cd --version 10.20.9 \
  --namespace argocd --create-namespace -f bootstrap/argocd-values.yaml
kubectl apply -f bootstrap/root-app.yaml
```
From then on Argo CD syncs `apps/`, including itself.

## Roadmap
- [x] Argo CD 3.6.6 (self-managed, app of apps) - bootstrapped 11.12.2026
- [ ] cert-manager - TLS certificates
- [ ] Sealed Secrets - encrypted secrets in Git
- [x] Ingress + `*.jobhunt.home` names (hosts file) for the UIs
- [x] Monitoring: kube-prometheus-stack (Prometheus, Grafana)
- [x] CloudNativePG operator
- [ ] Loki (logs)
