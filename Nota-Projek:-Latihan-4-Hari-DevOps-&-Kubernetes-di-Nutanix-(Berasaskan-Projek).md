
# Nota Projek: Latihan 4 Hari DevOps & Kubernetes di Nutanix (Berasaskan Projek)

---

## Persediaan Sebelum Projek
- **Akaun & Akses**  
  - Akaun Nutanix Prism dengan kebenaran admin  
  - Akaun GitHub (dengan repositori & GitHub Container Registry)  
- **Perisian & CLI**  
  - `kubectl`  
  - `docker`  
  - `helm`  
  - `git`  
  - `Node.js` (v16+) & `npm`  
  - `JDK` (untuk Jenkins, jika digunakan)  
- **Infrastruktur**  
  - Kluster Nutanix Karbon aktif (atau Minikube untuk demo lokal)  
  - StorageClass Nutanix CSI tersedia  
- **Token & Credential**  
  - GitHub PAT (scope: `repo`, `write:packages`, `read:packages`)  
  - `GITHUB_TOKEN` untuk CI/CD

---

## Ringkasan Projek Akhir  
Membangunkan satu aplikasi **Next.js** yang dikontena, dibina dengan **Docker**, dikendalikan oleh **CI/CD** (Jenkins atau GitHub Actions) ke **GitHub Container Registry**, dan dideploy ke **Kubernetes di Nutanix**. Projek akan ditambah ciri setiap hari menurut modul di bawah.

---

## Struktur Branch GitHub  
- **day1-setup**  
- **day2-deploy**  
- **day3-cicd**  
- **day4-observability**

---

## Hari 1 – Setup Asas & Dockerize Next.js

1. **Clone Repo Starter**  
   ```bash
   git clone https://github.com/ORG/repo-starter.git nama-aplikasi
   cd nama-aplikasi
   git checkout -b day1-setup
   ```
2. **Jalankan Aplikasi secara Lokal**  
   ```bash
   npm install
   npm run dev
   # semak di http://localhost:3000
   ```
3. **Tulis Dockerfile & .dockerignore**  
   ```dockerfile
   # Tahap build
   FROM node:18-alpine AS builder
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build

   # Tahap runtime
   FROM node:18-alpine AS runner
   WORKDIR /app
   COPY --from=builder /app/.next .next
   COPY --from=builder /app/node_modules ./node_modules
   COPY --from=builder /app/public ./public
   ENV PORT 3000
   EXPOSE 3000
   CMD ["npm", "start"]
   ```
   ```gitignore
   node_modules
   .next/cache
   npm-debug.log
   ```
4. **Bina & Uji Imej Docker**  
   ```bash
   docker build -t nama-aplikasi:latest .
   docker run -p 3000:3000 nama-aplikasi:latest
   ```
5. **Commit & Push**  
   ```bash
   git add .
   git commit -m "Hari 1: Setup Next.js & Dockerfile"
   git push -u origin day1-setup
   ```

---

## Hari 2 – Deploy ke Kubernetes & Storage

1. **Tag & Push ke GitHub Container Registry**  
   ```bash
   echo $GITHUB_TOKEN | docker login ghcr.io -u GITHUB_USERNAME --password-stdin
   docker tag nama-aplikasi:latest ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
   docker push ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
   ```
2. **Buat Cluster di Nutanix Karbon**  
   - Login Prism → Karbon → New Cluster → ikut wizard  
   - Pasang `kubectl` dan sambung ke kubeconfig  
3. **Tulis `deployment.yaml` & `service.yaml`**  
   ```yaml
   # deployment.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata: { name: nextjs-deployment }
   spec:
     replicas: 2
     selector: { matchLabels: { app: nextjs } }
     template:
       metadata: { labels: { app: nextjs } }
       spec:
         containers:
         - name: nextjs
           image: ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
           ports: [{ containerPort: 3000 }]
   ---
   # service.yaml
   apiVersion: v1
   kind: Service
   metadata: { name: nextjs-svc }
   spec:
     type: LoadBalancer
     selector: { app: nextjs }
     ports: [{ port: 80, targetPort: 3000 }]
   ```
4. **Tambah PersistentVolumeClaim** (contoh untuk `/data/uploads`)  
   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata: { name: upload-pvc }
   spec:
     accessModes: ["ReadWriteOnce"]
     storageClassName: nutanix-volumes-csi
     resources: { requests: { storage: 10Gi } }
   ```
5. **Deploy Manifest & Semak**  
   ```bash
   kubectl apply -f deployment.yaml -f service.yaml -f pvc.yaml
   kubectl get pods,svc,pvc
   ```
6. **Commit & Push**  
   ```bash
   git checkout -b day2-deploy
   git add .
   git commit -m "Hari 2: Deploy Kubernetes & PVC"
   git push -u origin day2-deploy
   ```

---

## Hari 3 – CI/CD & Helm Chart

1. **Buat Jenkinsfile** (atau `.github/workflows/ci.yml`)  
   ```groovy
   pipeline {
     agent any
     stages {
       stage('Build Docker') {
         steps { sh 'docker build -t ghcr.io/GITHUB_USERNAME/nama-aplikasi:${GIT_COMMIT} .' }
       }
       stage('Push Image') {
         steps {
           withCredentials([string(credentialsId: 'ghcr-token', variable: 'TOKEN')]) {
             sh 'echo $TOKEN | docker login ghcr.io -u GITHUB_USERNAME --password-stdin'
             sh 'docker push ghcr.io/GITHUB_USERNAME/nama-aplikasi:${GIT_COMMIT}'
           }
         }
       }
       stage('Deploy to K8s') {
         steps { sh 'helm upgrade --install nextjs ./helm-chart --set image.tag=${GIT_COMMIT}' }
       }
     }
   }
   ```
2. **Cipta Helm Chart** (`helm-chart/`)  
   - `Chart.yaml`, `values.yaml`, `templates/deployment.yaml`, `templates/service.yaml`, `templates/pvc.yaml`
3. **Uji Pipeline**  
   - Commit ke `day3-cicd`; pantau build → deploy
4. **Commit & Push**  
   ```bash
   git checkout -b day3-cicd
   git add .
   git commit -m "Hari 3: CI/CD & Helm chart"
   git push -u origin day3-cicd
   ```

---

## Hari 4 – Observability, Autoscaling & Security

1. **Deploy Prometheus & Grafana**  
   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo add grafana https://grafana.github.io/helm-charts
   helm install prom-stack prometheus-community/kube-prometheus-stack
   ```
2. **Deploy EFK Stack**  
   ```bash
   helm repo add elastic https://helm.elastic.co
   helm install elasticsearch elastic/elasticsearch
   helm install fluentd bitnami/fluentd
   helm install kibana elastic/kibana
   ```
3. **Tambah Horizontal Pod Autoscaler**  
   ```yaml
   apiVersion: autoscaling/v2
   kind: HorizontalPodAutoscaler
   metadata: { name: nextjs-hpa }
   spec:
     scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: nextjs-deployment }
     minReplicas: 2
     maxReplicas: 5
     metrics: [{ type: Resource, resource: { name: cpu, target: { type: Utilization, averageUtilization: 50 }}}]
   ```
   ```bash
   kubectl apply -f hpa.yaml
   ```
4. **Pasang NetworkPolicy & RBAC**  
   - Cipta policy untuk hadkan trafik Namespace/Pod  
   - Cipta `Role` & `RoleBinding` untuk ServiceAccount aplikasi
5. **Commit & Push**  
   ```bash
   git checkout -b day4-observability
   git add .
   git commit -m "Hari 4: Observability, HPA & Security"
   git push -u origin day4-observability
   ```

---

## Penutup & Demo Akhir

- **Demo End‑to‑End**: Clone `day4-observability`, jalankan pipeline, dan tunjukkan aplikasi live dengan autoscaling + dashboard pemantauan.
- **Checklist Projek**:
  - [ ] Next.js + Dockerfile  
  - [ ] GHCR image registry  
  - [ ] Kubernetes Deployment, Service, PVC  
  - [ ] Jenkinsfile / GitHub Actions workflow  
  - [ ] Helm chart  
  - [ ] Prometheus/Grafana & EFK  
  - [ ] HPA & NetworkPolicy/RBAC  

---  