# 2. ArgoCD, First Deployment and Jenkins

This step installs the two tools of the delivery chain and deploys the application for the first time:

- **ArgoCD**, the GitOps CD tool. It keeps the cluster in sync with the Helm config repos.
- The **backend and frontend**, deployed through ArgoCD from their Helm config repos.
- **Jenkins**, the CI tool. It can build Docker images by using the worker's Docker Engine.

All `kubectl` commands run on the **master** unless stated otherwise.

## 2.1 Prepare the worker node

> Run on the **worker**.
> Script: [scripts/2-worker-prepare.sh](../scripts/2-worker-prepare.sh) (`sudo ./scripts/2-worker-prepare.sh`)

Jenkins and PostgreSQL store their data in **hostPath** volumes, which are directories on the worker's disk. A hostPath is enough here because there is only one worker. Each directory must belong to the UID the container runs as:

```bash
sudo mkdir -p /data/jenkins_home
sudo chown -R 1000:1000 /data/jenkins_home    # user "jenkins" in jenkins/jenkins:lts

sudo mkdir -p /data/postgres_home
sudo chown -R 999:999 /data/postgres_home     # user "postgres" in postgres:15-alpine
```

**Docker Engine** is also installed on the worker. The Jenkins image has no Docker, so Jenkins builds images with this engine through `/var/run/docker.sock` (see [2.5](#25-let-jenkins-build-docker-images)).

Install Docker **before** deploying Jenkins. Otherwise the socket does not exist yet, and the kubelet creates an empty directory in its place when it mounts the hostPath.

```bash
sudo apt-get update
sudo apt-get install -y docker.io
```

By default, only `root` and the `docker` group can use `docker.sock`, and its permissions are reset on every reboot. A systemd override makes the socket permanently readable and writable for everyone (`0666`), so the `jenkins` user (UID 1000) inside the pod can use it:

```bash
sudo mkdir -p /etc/systemd/system/docker.socket.d
sudo systemctl start docker.socket
echo -e "[Socket]\nSocketMode=0666" | sudo tee /etc/systemd/system/docker.socket.d/override.conf

sudo systemctl daemon-reload
sudo systemctl enable --now docker.socket
sudo systemctl enable --now docker
sudo systemctl restart docker.socket
sudo systemctl restart docker
```

> **Changed in step 6:** Docker was removed from the worker, and images are built by rootless BuildKit ([6.6](6-platform-upgrade.md#66-buildkit-on-jenkins-kubernetes-agents), [6.8](6-platform-upgrade.md#68-cleanup)).

## 2.2 ArgoCD

**GitOps** treats Git as the single source of truth: the desired state of the cluster is declared in Git. An agent *inside* the cluster pulls that state and keeps reconciling the cluster against it. **ArgoCD** is that agent.

Install it into its own namespace from the official manifest. `--server-side` is required because some ArgoCD CRDs are too large for a client-side apply.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --server-side
```

### Expose the UI with a NodePort

[ci-cd/argocd/argocd.yaml](https://github.com/duyanh221204/vdt-devops/blob/initial-setup/ci-cd/argocd/argoCD.yaml) redefines the `argocd-server` Service as `NodePort`, with fixed ports **32001** (HTTP) and **32002** (HTTPS):

```yaml
spec:
  type: NodePort
  ports:
    - name: http
      port: 80
      targetPort: 8080
      nodePort: 32001
    - name: https
      port: 443
      targetPort: 8080
      nodePort: 32002
```

Apply it:

```bash
kubectl apply -f ci-cd/argocd/argocd.yaml
kubectl get services -n argocd
```

![argocd-server as NodePort](../images/2-argocd-service-nodeport.png)

> **Changed in step 6:** the Service is `ClusterIP`, and ArgoCD is reached at `https://argocd.vdt2026.com` through Traefik ([6.4](6-platform-upgrade.md#64-ingress-for-every-service)).

### Log in

The user is `admin`. The initial password is stored in a Secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Open https://192.168.192.136:32002 and accept the self-signed certificate:

![ArgoCD login](../images/2-argocd-login.png)

The ArgoCD dashboard after the first login, with no Application yet:

![ArgoCD without applications](../images/2-argocd-empty.png)

## 2.3 First deployment of the backend and frontend

### Initial images

The very first images are built and pushed by hand from the Windows host (Docker Desktop). After that, Jenkins does it (see [step 3](3-ci-cd-pipeline.md)). Run each command from the matching source folder:

```powershell
docker login
# app/src/backend
docker build -t nguyenduyanh221204/vdt-backend:v1.0.0 .
docker push nguyenduyanh221204/vdt-backend:v1.0.0
# app/src/frontend
docker build -t nguyenduyanh221204/vdt-frontend:v1.0.0 .
docker push nguyenduyanh221204/vdt-frontend:v1.0.0
```

Dockerfiles: [backend](https://github.com/duyanh221204/vdt-backend/blob/main/Dockerfile) (multi-stage, `uvicorn` on port 8000) and [frontend](https://github.com/duyanh221204/vdt-frontend/blob/main/Dockerfile) (Vite build, served by nginx with [nginx.conf](https://github.com/duyanh221204/vdt-frontend/blob/v1.2.0/nginx.conf)).

### Helm config repos

Each app has a separate **config repo** that holds its Helm chart. ArgoCD watches these repos, not the source repos.

| Chart | Resources | Main settings |
|-------|-----------|---------------|
| [vdt-backend-config](https://github.com/duyanh221204/vdt-backend-config) | backend (NodePort); PostgreSQL with hostPath `/data/postgres_home` and the [db.sql](https://github.com/duyanh221204/vdt-backend-config/blob/main/db.sql) seed; ServiceMonitor (added in [step 4](4-cloud-observability-setup.md)) | [values.yaml](https://github.com/duyanh221204/vdt-backend-config/blob/9041ade/values.yaml) |
| [vdt-frontend-config](https://github.com/duyanh221204/vdt-frontend-config) | frontend (NodePort) | [values.yaml](https://github.com/duyanh221204/vdt-frontend-config/blob/68dc55e/values.yaml) |

The backend reaches the database through the `vdt-database-svc` Service. The DB credentials, JWT settings and OTLP endpoint are passed as environment variables from `values.yaml`. Excerpt of the backend `values.yaml`:

```yaml
database:
  password: duyanh221204
backend:
  auth:
    secretKey: fd6bf8bfbc5b1f608d1dc7c25e1f6b92ca2490844bd3da5622177024d5f2728e
  service:
    type: NodePort
    nodePort: 30000
```

> **Changed in step 6:** both values moved into a SealedSecret, and both Services became `ClusterIP` ([6.5](6-platform-upgrade.md#65-sealed-secrets), [6.8](6-platform-upgrade.md#68-cleanup)).

`image.tag` holds the image version `vX.Y.Z`. From step 3 on, Jenkins sets it to the release's **Git tag**.

### ArgoCD Applications

An ArgoCD **Application** connects a Git source (repo, revision, path) to a destination (cluster and namespace). With `syncPolicy.automated`:

- **`prune: true`** deletes resources that were removed from Git.
- **`selfHeal: true`** reverts manual changes made in the cluster.

The two Applications are [ci-cd/argocd/apps/vdt-backend-app.yaml](../ci-cd/argocd/apps/vdt-backend-app.yaml) and [ci-cd/argocd/apps/vdt-frontend-app.yaml](../ci-cd/argocd/apps/vdt-frontend-app.yaml). Both apps track `HEAD` of their config repo, path `.`, and deploy into the `default` namespace.

```bash
kubectl apply -f ci-cd/argocd/apps/vdt-backend-app.yaml
kubectl apply -f ci-cd/argocd/apps/vdt-frontend-app.yaml
```

Both applications become **Synced** and **Healthy**:

![ArgoCD applications](../images/2-argocd-apps.png)

![vdt-backend-app resource tree](../images/2-argocd-backend-tree.png)

![vdt-frontend-app resource tree](../images/2-argocd-frontend-tree.png)

### Verify

Frontend at http://192.168.192.136:30001. The admin account is created by the backend at startup (`admin` / `admin`), and the student list comes from the database seed:

![Frontend](../images/2-frontend-ui.png)

The Vue app calls the API at the relative path `/api`, so the browser sends `/api/...` to the frontend (`:30001`), and nginx forwards it to `http://vdt-backend-svc:8000/api/`. The backend URL is not hard-coded in the bundle, and no CORS is needed.

![API requests go through nginx](../images/2-frontend-api-proxy.png)

> **Changed in step 6:** the frontend and backend are reached at `https://vdt2026.com` and `https://api.vdt2026.com`. Traefik routes `/api` straight to the backend, and the `location /api/` block was removed from `nginx.conf` ([6.4](6-platform-upgrade.md#64-ingress-for-every-service)).

Backend Swagger UI at http://192.168.192.136:30000/docs:

![Swagger UI](../images/2-backend-swagger.png)

## 2.4 Jenkins

Jenkins runs as a Deployment in its own namespace. Its home directory (`/var/jenkins_home`) is on a PersistentVolume, so jobs, plugins and credentials survive Pod restarts.

```bash
kubectl create namespace jenkins
```

[ci-cd/jenkins/jenkins-pvc.yaml](../ci-cd/jenkins/jenkins-pvc.yaml) defines:

- a 10 Gi **PersistentVolume** backed by hostPath `/data/jenkins_home` (`storageClassName: manual`)
- a **PersistentVolumeClaim** `jenkins-pvc` in the `jenkins` namespace that binds to it

```bash
kubectl apply -f ci-cd/jenkins/jenkins-pvc.yaml
```

[ci-cd/jenkins/jenkins.yaml](https://github.com/duyanh221204/vdt-devops/blob/initial-setup/ci-cd/jenkins/jenkins.yaml) defines:

- **Deployment** `jenkins/jenkins:lts`, with the JVM heap capped at 512 MB (`JAVA_OPTS="-Xms256m -Xmx512m"`) so Jenkins cannot use up the worker's RAM.
- Mounts `jenkins-pvc` on `/var/jenkins_home`, and the worker's `/var/run/docker.sock` on the same path (used in [2.5](#25-let-jenkins-build-docker-images)).
- **Service** `NodePort` **32000**.

```yaml
          volumeMounts:
            - name: jenkins-data
              mountPath: /var/jenkins_home
            - name: docker-sock
              mountPath: /var/run/docker.sock
      volumes:
        - name: jenkins-data
          persistentVolumeClaim:
            claimName: jenkins-pvc
        - name: docker-sock
          hostPath:
            path: /var/run/docker.sock
---
spec:
  type: NodePort
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 32000
```

```bash
kubectl apply -f ci-cd/jenkins/jenkins.yaml
kubectl get services -n jenkins
```

![Jenkins service](../images/2-jenkins-service-nodeport.png)

> **Changed in step 6:** no `docker.sock` mount, a `ClusterIP` Service, the ServiceAccount `jenkins` and `strategy: Recreate`. Jenkins is reached at `https://jenkins.vdt2026.com` ([6.4](6-platform-upgrade.md#64-ingress-for-every-service), [6.6](6-platform-upgrade.md#66-buildkit-on-jenkins-kubernetes-agents), [6.8](6-platform-upgrade.md#68-cleanup)).

### Initial setup

Get the initial admin password from the logs. It is also stored in `/var/jenkins_home/secrets/initialAdminPassword`:

```bash
kubectl logs -n jenkins deployment/jenkins
```

Open http://192.168.192.136:32000 and paste the password:

![Unlock Jenkins](../images/2-jenkins-unlock.png)

Then:

1. Choose **Install suggested plugins**. They include the Git, GitHub and Pipeline plugins the jobs need.
2. Create the admin user.
3. Keep the Jenkins URL.

![Install suggested plugins](../images/2-jenkins-plugins.png)

![Instance configuration](../images/2-jenkins-instance-url.png)

Then log in with the admin account:

![Jenkins login](../images/2-jenkins-login.png)

The dashboard is empty until the pipeline jobs are created in [step 3](3-ci-cd-pipeline.md#34-pipeline-jobs):

![Jenkins dashboard](../images/2-jenkins-dashboard.png)

## 2.5 Let Jenkins build Docker images

> **Replaced in step 6:** builds run in an agent Pod with rootless BuildKit, and this CLI was deleted ([6.6](6-platform-upgrade.md#66-buildkit-on-jenkins-kubernetes-agents), [6.8](6-platform-upgrade.md#68-cleanup)).

The Jenkins image has no `docker` **CLI**. The static binary is downloaded into `/var/jenkins_home`, which is on the PVC, and the pipelines call it through `DOCKER_PATH = '/var/jenkins_home/docker'`.

> Run on the **master**.
> Script: [scripts/2-jenkins-docker-cli.sh](../scripts/2-jenkins-docker-cli.sh) (`./scripts/2-jenkins-docker-cli.sh`)

```bash
kubectl exec -it deployment/jenkins -n jenkins -- /bin/bash

# inside the Jenkins container
cd /var/jenkins_home
curl -fsSL https://download.docker.com/linux/static/stable/x86_64/docker-27.0.3.tgz -o docker.tgz
tar xzvf docker.tgz                       # creates ./docker/ (docker, containerd, runc, ...)
mv docker docker-folder                   # free the name "docker" for the binary
mv docker-folder/docker /var/jenkins_home/
chmod +x /var/jenkins_home/docker
rm -rf docker-folder docker.tgz
/var/jenkins_home/docker version          # Client + Server (the worker's engine) = OK
exit
```

Jenkins can now run `docker build` and `docker push`.

Next: [3. CI/CD pipeline](3-ci-cd-pipeline.md)
