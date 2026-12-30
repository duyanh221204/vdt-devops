# 6. Platform Upgrade

Steps 1–5 built a working system, but with weaknesses in how images are built, how services are exposed and how credentials are stored. This step fixes them without changing what the application does.

Steps 1–5 describe the **initial setup**, kept in this repo's Git tag `initial-setup`. This step describes the changes, and the `main` branch holds the result.

## Why

| Problem in steps 1–5 | Risk | Fix |
|----------------------|------|-----|
| Jenkins builds images through the worker's `docker.sock`, with mode `0666` | Anything that can reach the socket is root on the worker | Rootless BuildKit in a Kubernetes agent Pod ([6.6](#66-buildkit-on-jenkins-kubernetes-agents)) |
| The DB password, JWT key and Grafana admin password are plain text in public Git repos | Anyone who reads the repo has the credentials | Sealed Secrets ([6.5](#65-sealed-secrets)) |
| Six NodePorts over plain HTTP, reached as `IP:port` | Logins travel unencrypted; every Service is open on every node | MetalLB + Traefik Ingress with HTTPS and host names ([6.1](#61-metallb)–[6.4](#64-ingress-for-every-service), [6.8](#68-cleanup)) |
| The backend sees the proxy's IP as the client | The 5/min rate limit is shared by all users | Trusted proxy headers ([6.7](#67-application-changes-and-release)) |
| PostgreSQL and Jenkins use `RollingUpdate` on a hostPath volume | During an update, two instances can write to the same data directory | `strategy: Recreate` ([6.5](#65-sealed-secrets), [6.6](#66-buildkit-on-jenkins-kubernetes-agents)) |

After the upgrade, every request enters the cluster through **one IP** and **one component**:

```text
browser ──> hosts file: *.vdt2026.com = 192.168.192.100 (MetalLB)
        ──> Traefik (TLS, routing by host and path)
        ──> ClusterIP Service ──> Pod
```

| Component | Version |
|-----------|---------|
| MetalLB (chart / app) | 0.16.2 |
| Traefik (chart / app) | 41.7.1 / v3.7.14 |
| Sealed Secrets (chart / controller, `kubeseal`) | 2.22.0 / 0.41.2 |
| BuildKit | `moby/buildkit:v0.35.2-rootless` |
| Jenkins Kubernetes plugin | 4568.v451eb_61b_83ea_ |

The new platform components are installed **the GitOps way**, like the observability stack: each one is an ArgoCD Application that points to an upstream Helm chart and sets its values inline. The Applications are in [platform/](../platform), one folder per component.

## 6.1 MetalLB

A Service of type **LoadBalancer** needs an external IP. On a cloud provider, the cloud's load balancer provides it. On self-managed VMs like these, nothing provides it, and the Service's `EXTERNAL-IP` stays `<pending>`.

**MetalLB** provides these IPs. In **L2 mode** it gives the Service an IP from a pool, and one node replies to ARP requests for that IP, so the rest of the network sees it as an extra address of that node. No router configuration is needed.

The pool is `192.168.192.100–110`. It must stay outside the DHCP range of the VMware NAT network (`192.168.192.128–254`).

- [platform/metallb/metallb-app.yaml](../platform/metallb/metallb-app.yaml) is the ArgoCD Application for chart `metallb` 0.16.2. `frrk8s.enabled: false` turns off the FRR backend, which only BGP mode needs.
- [platform/metallb/metallb-config.yaml](../platform/metallb/metallb-config.yaml) defines the `IPAddressPool` and the `L2Advertisement`.

The config uses MetalLB's CRDs, so it is applied after the app is Synced:

```bash
kubectl apply -f platform/metallb/metallb-app.yaml
kubectl -n argocd get app metallb        # wait for Synced / Healthy
kubectl apply -f platform/metallb/metallb-config.yaml
kubectl -n metallb-system get pods,ipaddresspool,l2advertisement
```

![MetalLB](../images/6-metallb.png)

## 6.2 Traefik and the vdt2026.com domain

An **Ingress** routes HTTP requests to Services by **host name and path** (layer 7). The Ingress resource only holds the rules; an **Ingress controller** enforces them. Here the controller is **Traefik**, which reads standard `Ingress` resources. Its Service is the only `LoadBalancer` Service in the cluster.

[platform/traefik/traefik-app.yaml](../platform/traefik/traefik-app.yaml) is the ArgoCD Application for chart `traefik` 41.7.1. Chart 42.0.0 and later need Kubernetes 1.30 or newer, and this cluster runs v1.29. The main values are:

- `service.annotations: metallb.io/loadBalancerIPs: 192.168.192.100` asks MetalLB for a fixed IP.
- `externalTrafficPolicy: Local` keeps the client's real IP, which the backend needs ([6.7](#67-application-changes-and-release)).
- The `traefik` IngressClass is the default class.
- Port 80 redirects to 443, and a `TLSStore` serves the certificate from [6.3](#63-https-with-mkcert) for every host.
- A ServiceMonitor lets Prometheus scrape Traefik's metrics.

```bash
kubectl apply -f platform/traefik/traefik-app.yaml
kubectl -n traefik get pods,svc
```

![Traefik Service with the MetalLB IP](../images/6-traefik-svc.png)

**Domain.** `vdt2026.com` is not a registered domain, so no real website uses it. The Windows host resolves the names through its hosts file (`C:\Windows\System32\drivers\etc\hosts`):

```text
192.168.192.100  vdt2026.com api.vdt2026.com jenkins.vdt2026.com argocd.vdt2026.com grafana.vdt2026.com prometheus.vdt2026.com
```

| Host | Service |
|------|---------|
| `vdt2026.com` | frontend; `/api` goes to the backend |
| `api.vdt2026.com` | backend (`/docs`, `/metrics`) |
| `jenkins.vdt2026.com` | Jenkins |
| `argocd.vdt2026.com` | ArgoCD |
| `grafana.vdt2026.com` | Grafana |
| `prometheus.vdt2026.com` | Prometheus |

## 6.3 HTTPS with mkcert

A browser trusts a TLS certificate only if it is signed by a CA it trusts. Let's Encrypt only issues certificates for domains you own, so a **local CA** is used instead. **mkcert** creates the CA on the Windows host and signs one wildcard certificate that covers every host:

```powershell
winget install FiloSottile.mkcert
mkcert -cert-file vdt2026.com.pem -key-file vdt2026.com-key.pem vdt2026.com "*.vdt2026.com"
```

```text
subject=O=mkcert development certificate, OU=DESKTOP-3BD48GJ\OS@DESKTOP-3BD48GJ (Duy Anh Nguyen)
issuer=O=mkcert development CA, OU=DESKTOP-3BD48GJ\OS@DESKTOP-3BD48GJ (Duy Anh Nguyen), CN=mkcert DESKTOP-3BD48GJ\OS@DESKTOP-3BD48GJ (Duy Anh Nguyen)
X509v3 Subject Alternative Name:
    DNS:vdt2026.com, DNS:*.vdt2026.com
notAfter=Mar 28 08:04:21 2029 GMT
```

In the cluster, the certificate is the Secret `vdt2026-tls` in the `traefik` namespace, the one the `TLSStore` points to. It is committed as a SealedSecret ([6.5](#65-sealed-secrets)).

TLS is terminated at Traefik; inside the cluster, Traefik talks to the Services over plain HTTP. ArgoCD normally redirects HTTP to HTTPS itself, which causes a redirect loop behind Traefik. `server.insecure: "true"` in `argocd-cmd-params-cm` ([ci-cd/argocd/argocd-ingress.yaml](../ci-cd/argocd/argocd-ingress.yaml)) turns that off.

## 6.4 Ingress for every service

Each Ingress is defined together with the service it exposes:

| Host | Defined in |
|------|------------|
| `vdt2026.com` | frontend chart: [templates/frontend-ingress.yaml](https://github.com/duyanh221204/vdt-frontend-config/blob/main/templates/frontend-ingress.yaml), `frontend.ingress` in [values.yaml](https://github.com/duyanh221204/vdt-frontend-config/blob/main/values.yaml) |
| `api.vdt2026.com`, `vdt2026.com/api` | backend chart: [templates/backend-ingress.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/backend-ingress.yaml), `backend.ingress` in [values.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/values.yaml) |
| `jenkins.vdt2026.com` | [ci-cd/jenkins/jenkins-ingress.yaml](../ci-cd/jenkins/jenkins-ingress.yaml) |
| `argocd.vdt2026.com` | [ci-cd/argocd/argocd-ingress.yaml](../ci-cd/argocd/argocd-ingress.yaml), together with the `server.insecure` ConfigMap |
| `grafana.vdt2026.com`, `prometheus.vdt2026.com` | `grafana.ingress` and `prometheus.ingress` in [prometheus-stack-values.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/main/values/prometheus-stack-values.yaml); Grafana also gets `root_url: https://grafana.vdt2026.com` |

The charts are deployed by ArgoCD after a push. The Jenkins and ArgoCD manifests are applied directly:

```bash
kubectl apply -f ci-cd/jenkins/jenkins-ingress.yaml
kubectl apply -f ci-cd/argocd/argocd-ingress.yaml
kubectl -n argocd rollout restart deployment argocd-server
kubectl get ingress -A
```

![Ingresses](../images/6-ingress-list.png)

**`/api` is now routed by Traefik.** In step 2, nginx in the frontend Pod reverse-proxied `/api/` to the backend. The backend chart now adds a second rule, `vdt2026.com` + path `/api` → `vdt-backend-svc:8000`. Traefik picks the longest matching path, so `/api/...` goes straight to the backend and everything else goes to nginx. The `location /api/` block was removed from [nginx.conf](https://github.com/duyanh221204/vdt-frontend/blob/main/nginx.conf). The browser still calls its own origin, so CORS is still not needed.

![Frontend at https://vdt2026.com](../images/6-frontend-domain.png)

![Swagger UI at https://api.vdt2026.com/docs](../images/6-backend-docs-domain.png)

![Grafana at https://grafana.vdt2026.com](../images/6-grafana-domain.png)

![Prometheus targets at https://prometheus.vdt2026.com](../images/6-prometheus-domain.png)

**Jenkins and the GitHub webhook.** *Manage Jenkins → System → Jenkins URL* is now `https://jenkins.vdt2026.com/`. ngrok now forwards to Traefik instead of the old NodePort, and it must use `https://` directly: Traefik redirects HTTP to HTTPS, and GitHub does not follow redirects when it delivers a webhook. `--host-header=rewrite` replaces the ngrok host name with `jenkins.vdt2026.com`, so Traefik can route the request:

```powershell
ngrok http https://jenkins.vdt2026.com --host-header=rewrite
```

![ngrok forwarding to Traefik](../images/6-ngrok-https.png)

## 6.5 Sealed Secrets

A Kubernetes Secret is only **base64-encoded**, not encrypted, so it must not be committed to Git. **Sealed Secrets** solves this with a key pair:

- A **controller** in the cluster holds a private key.
- **`kubeseal`** encrypts a Secret with the matching public key into a **SealedSecret**, which is safe to commit.
- The controller decrypts each SealedSecret into a normal Secret. A SealedSecret can only be decrypted into the name and namespace it was sealed for.

[platform/sealed-secrets/sealed-secrets-app.yaml](../platform/sealed-secrets/sealed-secrets-app.yaml) is the ArgoCD Application for chart `sealed-secrets` 2.22.0. Apply it, then install `kubeseal` on the master:

```bash
kubectl apply -f platform/sealed-secrets/sealed-secrets-app.yaml

V=0.41.2
curl -fsSLO https://github.com/bitnami/sealed-secrets/releases/download/v$V/kubeseal-$V-linux-amd64.tar.gz
tar xzf kubeseal-$V-linux-amd64.tar.gz kubeseal
install -m 755 kubeseal ~/.local/bin/kubeseal
```

Three Secrets are sealed:

| SealedSecret | Namespace | Keys | File |
|--------------|-----------|------|------|
| `vdt-backend-secret` | `default` | `db-password`, `jwt-secret-key`, `admin-password`, `user-password` | [templates/backend-sealedsecret.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/backend-sealedsecret.yaml) |
| `grafana-admin` | `observability` | `admin-user`, `admin-password` | [secrets/grafana-admin-sealedsecret.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/main/secrets/grafana-admin-sealedsecret.yaml), added as a third source of [prometheus-stack-app.yaml](https://github.com/duyanh221204/vdt-cloud-observability/blob/main/applications/prometheus-stack-app.yaml) |
| `vdt2026-tls` | `traefik` | `tls.crt`, `tls.key` | [platform/traefik/vdt2026-tls-sealedsecret.yaml](../platform/traefik/vdt2026-tls-sealedsecret.yaml) |

Each one is produced the same way: build the Secret locally with `--dry-run`, then pipe it to `kubeseal`. For the backend:

```bash
kubectl create secret generic vdt-backend-secret -n default \
  --from-literal=db-password=duyanh221204 \
  --from-literal=jwt-secret-key=fd6bf8bfbc5b1f608d1dc7c25e1f6b92ca2490844bd3da5622177024d5f2728e \
  --from-literal=admin-password=admin --from-literal=user-password=user \
  --dry-run=client -o yaml | kubeseal --format yaml > templates/backend-sealedsecret.yaml
```

The plain-text fields were removed from `values.yaml`. The Deployments now read the Secret, for example in [backend-deployment.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/backend-deployment.yaml):

```yaml
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: {{ .Values.secret.name }}   # vdt-backend-secret
      key: db-password
```

Other details:

- Each SealedSecret has `argocd.argoproj.io/sync-wave: "-1"`, so ArgoCD creates it before the Deployments that use it.
- [db-deployment.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/main/templates/db-deployment.yaml) now uses `strategy: Recreate`. Moving `POSTGRES_PASSWORD` to `secretKeyRef` changes the Pod spec, so the Pod is replaced. With `RollingUpdate`, the new PostgreSQL Pod would start on the same hostPath data directory before the old one stops.
- The controller's private key is backed up outside Git. Without it, a rebuilt cluster cannot decrypt the SealedSecrets in the repos:

```bash
kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key-backup.yaml
```

![SealedSecrets](../images/6-sealedsecrets.png)

ArgoCD now manages ten Applications, including `metallb`, `traefik` and `sealed-secrets`:

![ArgoCD applications](../images/6-argocd-apps.png)

## 6.6 BuildKit on Jenkins Kubernetes agents

The **Kubernetes plugin** runs every build in its own **agent Pod**, which is deleted when the build ends. The Pod has two containers:

- `jnlp`, added by the plugin, connects back to Jenkins and runs the checkout and the `git` steps.
- `buildkit` builds and pushes the image.

**Rootless BuildKit** builds images as UID 1000 inside a user namespace. It needs no Docker daemon and no root access on the node.

**1. Allow user namespaces on the worker.** Ubuntu 26.04 blocks unprivileged user namespaces by default, and rootless BuildKit needs them:

```bash
echo 'kernel.apparmor_restrict_unprivileged_userns=0' | sudo tee /etc/sysctl.d/99-userns.conf
sudo sysctl --system
```

**2. Give Jenkins a ServiceAccount.** [ci-cd/jenkins/jenkins-rbac.yaml](../ci-cd/jenkins/jenkins-rbac.yaml) defines a ServiceAccount `jenkins` that can create, watch and delete Pods, only in the `jenkins` namespace. [ci-cd/jenkins/jenkins.yaml](../ci-cd/jenkins/jenkins.yaml) now sets `serviceAccountName: jenkins` and `strategy: Recreate`, for the same hostPath reason as PostgreSQL.

```bash
kubectl apply -f ci-cd/jenkins/jenkins-rbac.yaml
kubectl apply -f ci-cd/jenkins/jenkins.yaml
```

**3. Install the plugin and add the cloud.** Install **Kubernetes** from *Manage Jenkins → Plugins*:

![Kubernetes plugin](../images/6-jenkins-k8s-plugin.png)

Then add a cloud in *Manage Jenkins → Clouds → New cloud*:

| Field | Value |
|-------|-------|
| Name | `kubernetes` |
| Kubernetes URL | empty: Jenkins runs in the cluster and uses its ServiceAccount |
| Kubernetes Namespace | `jenkins` |
| WebSocket | checked: agents connect over port 8080, so no port 50000 is needed |
| Jenkins URL | `http://jenkins-service.jenkins.svc.cluster.local:8080` |

![Cloud settings and Test Connection](../images/6-jenkins-cloud-1.png)

![WebSocket and Jenkins URL](../images/6-jenkins-cloud-2.png)

**4. Change the Jenkinsfiles.** In [vdt-backend/Jenkinsfile](https://github.com/duyanh221204/vdt-backend/blob/main/Jenkinsfile) and [vdt-frontend/Jenkinsfile](https://github.com/duyanh221204/vdt-frontend/blob/main/Jenkinsfile), `agent any` becomes a Pod definition. The `Check Git Tag` and `Update Config Repo` stages are unchanged.

```groovy
agent {
    kubernetes {
        yaml '''
apiVersion: v1
kind: Pod
metadata:
  annotations:
    container.apparmor.security.beta.kubernetes.io/buildkit: unconfined
spec:
  containers:
    - name: buildkit
      image: moby/buildkit:v0.35.2-rootless
      command: ["cat"]
      tty: true
      env:
        - name: BUILDKITD_FLAGS
          value: --oci-worker-no-process-sandbox
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        seccompProfile:
          type: Unconfined
'''
    }
}
```

The AppArmor and seccomp profiles are set to unconfined because the default container profiles block the mounts that rootless BuildKit performs inside its user namespace. `--oci-worker-no-process-sandbox` skips a separate PID namespace for build steps, which rootless mode cannot create in a Pod.

The Docker Hub credential stays in Jenkins. The build stage writes it into `config.json` at run time and calls `buildctl` instead of `docker`:

```groovy
container('buildkit') {
    withCredentials([usernamePassword(credentialsId: "${DOCKER_HUB_CREDENTIALS_ID}", passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
        sh '''
        mkdir -p "$HOME/.docker"
        AUTH=$(printf '%s:%s' "$DOCKER_USERNAME" "$DOCKER_PASSWORD" | base64 | tr -d '\\n')
        printf '{"auths":{"https://index.docker.io/v1/":{"auth":"%s"}}}' "$AUTH" > "$HOME/.docker/config.json"
        buildctl-daemonless.sh build \\
            --frontend dockerfile.v0 \\
            --local context=. \\
            --local dockerfile=. \\
            --output type=image,name=docker.io/$DOCKER_IMAGE:$IMAGE_TAG,push=true
        '''
    }
}
```

Each build creates an agent Pod, which is deleted when the build ends:

![Agent Pod lifecycle](../images/6-jenkins-agent-pod.png)

## 6.7 Application changes and release

Two changes in the application repos were released as backend **`v1.5.1`** and frontend **`v1.2.1`**.

**Real client IP.** A request to `/api` passes through Traefik, so the backend saw Traefik's Pod IP as the client, and the rate limit counted every user as one. The backend now trusts the `X-Forwarded-For` header, but only from proxies inside the Pod network ([Dockerfile](https://github.com/duyanh221204/vdt-backend/blob/main/Dockerfile)):

```dockerfile
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--no-access-log", "--forwarded-allow-ips", "10.244.0.0/16"]
```

uvicorn reads the header from right to left and skips trusted addresses, so it takes the first address outside `10.244.0.0/16`, which is the client. Traefik also drops any `X-Forwarded-For` sent by the client, so the header cannot be forged from outside.

**Seed passwords from the Secret.** [configuration/app_init.py](https://github.com/duyanh221204/vdt-backend/blob/main/configuration/app_init.py) used to create `admin` and `user` with hard-coded passwords. It now reads `ADMIN_PASSWORD` and `USER_PASSWORD`, which come from `vdt-backend-secret`. If a stored hash no longer matches, it is updated at startup, so changing a password only means changing the Secret.

Pushing the tags `v1.5.1` and `v1.2.1` ran both pipelines on agent Pods, pushed the images with BuildKit and updated the config repos, as in step 3:

![Jenkins jobs](../images/6-jenkins-domain.png)

![BuildKit in the console output of build #29](../images/6-backend-console-buildkit.png)

## 6.8 Cleanup

Once every host worked through Traefik, the old access paths were removed:

- **Services:** every NodePort Service is now `ClusterIP`:
  - `service.type` was changed in both app charts, [ci-cd/jenkins/jenkins.yaml](../ci-cd/jenkins/jenkins.yaml) and [ci-cd/argocd/argocd.yaml](../ci-cd/argocd/argocd.yaml) (applied with `kubectl apply -f ci-cd/argocd/argocd.yaml`).
  - The `service` blocks of Grafana and Prometheus were removed, so the chart default (`ClusterIP`) applies.
- **Jenkins:** the `docker.sock` mount was removed from [jenkins.yaml](../ci-cd/jenkins/jenkins.yaml), and the Docker CLI from [step 2.5](2-argocd-and-jenkins.md#25-let-jenkins-build-docker-images) was deleted from `/var/jenkins_home`.
- **Worker:** Docker was removed. `containerd`, the Kubernetes runtime, was installed separately in step 1 and must stay, so do **not** run `apt autoremove` afterwards:

```bash
sudo systemctl disable --now docker.service docker.socket
sudo apt-get purge -y docker.io
sudo rm -rf /etc/systemd/system/docker.socket.d /var/lib/docker
sudo systemctl daemon-reload
systemctl is-active containerd
```

Only Traefik is left as a `LoadBalancer`; everything else is `ClusterIP`:

![Services](../images/6-services-clusterip.png)

## 6.9 Results

| | Steps 1–5 | After step 6 |
|-|-----------|--------------|
| Access | `http://192.168.192.136:<NodePort>` | `https://<name>.vdt2026.com` |
| Entry points | 6 NodePorts on every node | 1 IP (MetalLB), 1 controller (Traefik) |
| Image build | `docker` CLI on the worker's `docker.sock` (`0666`) | Rootless BuildKit in a per-build Pod |
| Credentials | Plain text in `values.yaml` | SealedSecrets |
| Client IP in the backend | Proxy's Pod IP | Real client IP |
| Docker on the worker | Installed | Removed |
