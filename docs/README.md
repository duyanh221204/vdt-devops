# DevOps Documentation — Overview

This documentation describes how the CI/CD and Cloud Observability platform for the Student Management web system was built, step by step, on a self-managed Kubernetes cluster.

The work is split into numbered documents, in the order they were carried out:

| Step | Document | Outcome |
|------|----------|---------|
| 0 | *This page* — [Virtual machines](#virtual-machines) | Two Ubuntu VMs |
| 1 | [1-kubernetes-cluster.md](1-kubernetes-cluster.md) | kubeadm cluster: 1 master + 1 worker, Flannel CNI |
| 2 | [2-argocd-and-jenkins.md](2-argocd-and-jenkins.md) | ArgoCD installed, backend & frontend deployed for the first time, Jenkins able to build Docker images |
| 3 | [3-ci-cd-pipeline.md](3-ci-cd-pipeline.md) | Pushing a Git tag `vX.Y.Z` builds an image with the same tag and deploys it automatically |
| 4 | [4-cloud-observability-setup.md](4-cloud-observability-setup.md) | Prometheus, Grafana, Loki, Promtail and Tempo deployed through ArgoCD |
| 5 | [5-metrics-logs-traces.md](5-metrics-logs-traces.md) | Backend metrics, logs and traces collected and linked together in Grafana |
| 6 | [6-platform-upgrade.md](6-platform-upgrade.md) | MetalLB + Traefik with HTTPS on `*.vdt2026.com`, Sealed Secrets, rootless BuildKit on Jenkins agent Pods; NodePorts and Docker removed |

Steps 1–5 describe the initial setup, kept in the Git tag `initial-setup` of this repo. Step 6 changes it, and `main` holds the result.

## Virtual machines

The cluster runs on two VMs (VMware Workstation on a Windows host), both **Ubuntu Server** with **2 vCPU**, on the same network:

| Role | Hostname | IP address | RAM | Disk |
|------|----------|------------|-----|------|
| Master node (control plane) | `k8s-master-node` | `192.168.192.136` | 3 GB | 20 GB |
| Worker node | `k8s-worker-node-1` | `192.168.192.138` | 5 GB | 50 GB |

- Both VMs use a **static IP**: the API server address and node registration depend on it.
- The master keeps its default `NoSchedule` taint and only runs the control plane. Every workload (applications, ArgoCD, Jenkins, observability stack) runs on the worker, which is why the worker has most of the RAM and disk.
- All operations are done over SSH from the host. The Windows host is also used to run **ngrok** (step 3) and to build the very first Docker images (step 2).

## Exposed services

Since [step 6](6-platform-upgrade.md), every service is reached over HTTPS through Traefik on `192.168.192.100` (MetalLB). The Windows host resolves the names with its hosts file:

| URL | Service | Ingress defined in |
|-----|---------|--------------------|
| `https://vdt2026.com` | Frontend; `/api` goes to the backend | [frontend-ingress.yaml](https://github.com/duyanh221204/vdt-frontend-config/blob/main/templates/frontend-ingress.yaml), [backend-ingress.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/backend-ingress.yaml) |
| `https://api.vdt2026.com` | Backend (FastAPI — `/docs`, `/metrics`) | [backend-ingress.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/backend-ingress.yaml) |
| `https://jenkins.vdt2026.com` | Jenkins | [ci-cd/jenkins/jenkins-ingress.yaml](../ci-cd/jenkins/jenkins-ingress.yaml) |
| `https://argocd.vdt2026.com` | ArgoCD | [ci-cd/argocd/argocd-ingress.yaml](../ci-cd/argocd/argocd-ingress.yaml) |
| `https://grafana.vdt2026.com` | Grafana | [prometheus-stack-values.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/main/values/prometheus-stack-values.yaml) |
| `https://prometheus.vdt2026.com` | Prometheus | [prometheus-stack-values.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/main/values/prometheus-stack-values.yaml) |

In steps 1–5, every service was a `NodePort`, reachable on either node IP (`192.168.192.136` or `192.168.192.138`):

| Port | Service | Defined in |
|------|---------|------------|
| 30000 | Backend | [app/helm/backend/values.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/9041ade/values.yaml) |
| 30001 | Frontend | [app/helm/frontend/values.yaml](https://github.com/duyanh221204/vdt-frontend-config/blob/68dc55e/values.yaml) |
| 32000 | Jenkins | [ci-cd/jenkins/jenkins.yaml](https://github.com/duyanh221204/vdt-devops/blob/initial-setup/ci-cd/jenkins/jenkins.yaml) |
| 32001 / 32002 | ArgoCD (HTTP / HTTPS) | [ci-cd/argocd/argocd.yaml](https://github.com/duyanh221204/vdt-devops/blob/initial-setup/ci-cd/argocd/argoCD.yaml) |
| 32100 | Grafana | [prometheus-stack-values.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/1241964/values/prometheus-stack-values.yaml) |
| 32200 | Prometheus | [prometheus-stack-values.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/1241964/values/prometheus-stack-values.yaml) |

## Scripts

Long sequences of consecutive commands are also kept as scripts in [scripts/](../scripts). Each document shows the commands and links to the matching script. The repository is cloned on both nodes, and the scripts and `kubectl apply -f` commands are run from its root.

| Script | Run on | Step |
|--------|--------|------|
| [1-node-prepare.sh](../scripts/1-node-prepare.sh) | both nodes (`sudo`) | 1 |
| [1-master-init.sh](../scripts/1-master-init.sh) | master (normal user) | 1 |
| [2-worker-prepare.sh](../scripts/2-worker-prepare.sh) | worker (`sudo`) | 2 |
| [2-jenkins-docker-cli.sh](../scripts/2-jenkins-docker-cli.sh) | master | 2 |

## Repository map

```text
vdt-devops/
├── app/
│   ├── src/                          # source code (submodules)
│   │   ├── backend/                  # FastAPI, Dockerfile, Jenkinsfile
│   │   └── frontend/                 # Vue, nginx.conf, Dockerfile, Jenkinsfile
│   └── helm/                         # Helm charts watched by ArgoCD (submodules)
│       ├── backend/                  # backend + PostgreSQL + ServiceMonitor + Ingress + SealedSecret
│       └── frontend/                 # frontend + Ingress
├── ci-cd/
│   ├── argocd/
│   │   ├── argocd.yaml               # argocd-server Service
│   │   ├── argocd-ingress.yaml       # server.insecure ConfigMap + Ingress
│   │   └── apps/
│   │       ├── vdt-backend-app.yaml
│   │       └── vdt-frontend-app.yaml
│   └── jenkins/
│       ├── jenkins-pvc.yaml          # PV + PVC (hostPath /data/jenkins_home)
│       ├── jenkins-rbac.yaml         # ServiceAccount + Role for agent Pods
│       ├── jenkins.yaml              # Deployment + Service
│       └── jenkins-ingress.yaml
├── cloud-observability/              # submodule
│   ├── root-app.yaml                 # parent Application (app-of-apps)
│   ├── applications/                 # loki, prometheus-stack, promtail, tempo
│   ├── secrets/                      # SealedSecret for the Grafana admin
│   └── values/                       # Helm values for each chart
├── platform/                         # ArgoCD Applications added in step 6
│   ├── metallb/
│   │   ├── metallb-app.yaml
│   │   └── metallb-config.yaml       # IPAddressPool + L2Advertisement
│   ├── traefik/
│   │   ├── traefik-app.yaml
│   │   └── vdt2026-tls-sealedsecret.yaml
│   └── sealed-secrets/
│       └── sealed-secrets-app.yaml
├── docs/                             # this documentation
├── images/                           # screenshots used by the documentation
└── scripts/
    ├── 1-node-prepare.sh
    ├── 1-master-init.sh
    ├── 2-worker-prepare.sh
    └── 2-jenkins-docker-cli.sh
```

## Reproducing this setup

The pipelines push images to the Docker Hub account `nguyenduyanh221204` and commit to the GitHub repos of `duyanh221204`, so another account needs its own copies:

- Fork the six repositories (`vdt-devops` and the five submodules), point the submodule URLs in `.gitmodules` to the forks, and clone the `vdt-devops` fork on both nodes.
- In the forks, replace `nguyenduyanh221204` with the Docker Hub account and `duyanh221204` with the GitHub account. `grep -rn duyanh221204 .` finds every place, since the string is part of both names.
- Set `image.tag` to `v1.0.0` in both config repos. The current tags only exist on the original Docker Hub account, and the pipeline only accepts a Git tag greater than `image.tag`.
- Use the IPs of your own VMs wherever `192.168.192.136` / `192.168.192.138` appear in the commands and URLs, and a free range of your own network for the MetalLB pool.
- For steps 1–5, check out the tag `initial-setup` (`git checkout initial-setup`). Step 6 uses `main`.
- SealedSecrets can only be decrypted by the cluster that sealed them. Seal your own values with your cluster's `kubeseal` before applying step 6.
- Add the `*.vdt2026.com` names to the hosts file of the machine that opens the web UIs.
