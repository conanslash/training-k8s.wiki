# Nota Penuh: Membangun Aplikasi Next.js Ringkas, Membina Docker, dan Menyebar ke Kubernetes (Dengan GitHub Container Registry)

---

## 1. Pembangunan Aplikasi Next.js Ringkas

### 1.1 Persediaan Projek
1. **Pasang Node.js dan npm**  
   ```bash
   node -v  
   npm -v
   ```
2. **Cipta Projek Next.js**  
   ```bash
   npx create-next-app@latest nama-aplikasi  
   cd nama-aplikasi
   ```
3. **Struktur Direktori**  
   ```
   nama-aplikasi/
   ├── pages/
   │   ├── index.js
   │   └── api/
   ├── public/
   ├── styles/
   ├── package.json
   └── next.config.js
   ```

### 1.2 Kod Ringkas “Hello World”
```jsx
// pages/index.js
export default function Home() {
  return (
    <div style={{ padding: '2rem', textAlign: 'center' }}>
      <h1>Assalamualaikum, Next.js!</h1>
      <p>Ini adalah aplikasi Next.js ringkas.</p>
    </div>
  );
}
```

### 1.3 Jalankan Secara Lokal
```bash
npm install  
npm run dev
```
Buka pelayar ke `http://localhost:3000` untuk melihat hasilnya.

---

## 2. Membina Imej Docker

### 2.1 Fail Dockerfile
Buat fail `Dockerfile` di akar projek:
```dockerfile
# ──────────────────────────────────────────────────
# Tahap pembinaan
# ──────────────────────────────────────────────────
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ──────────────────────────────────────────────────
# Tahap akhir: serve aplikasi
# ──────────────────────────────────────────────────
FROM node:18-alpine AS runner
WORKDIR /app
COPY --from=builder /app/.next .next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/public ./public
ENV PORT 3000
EXPOSE 3000
CMD ["npm", "start"]
```

### 2.2 `.dockerignore`
```
node_modules
npm-debug.log
.next/cache
```

### 2.3 Bina Imej
```bash
docker build -t nama-aplikasi:latest .
```

---

## 3. Menyediakan Kubernetes & Registry

### 3.1 Persediaan Kluster
- **Minikube (lokal)**  
  ```bash
  minikube start --driver=docker
  ```
- **kubectl**  
  ```bash
  kubectl version --client  
  kubectl get nodes
  ```

### 3.2 GitHub Container Registry (GHCR)
1. **Login ke GHCR**  
   ```bash
   echo $GITHUB_TOKEN | docker login ghcr.io -u GITHUB_USERNAME --password-stdin
   ```
2. **Tag Imej**  
   ```bash
   docker tag nama-aplikasi:latest ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
   ```
3. **Push Imej**  
   ```bash
   docker push ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
   ```

> **Nota:** Gantikan `GITHUB_USERNAME` dengan nama pengguna GitHub anda, dan pastikan anda telah buat repository Container Registry pada GitHub (Settings → Packages).

---

## 4. Definisi Kubernetes YAML

### 4.1 Deployment (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nextjs-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nextjs
  template:
    metadata:
      labels:
        app: nextjs
    spec:
      containers:
      - name: nextjs-container
        image: ghcr.io/GITHUB_USERNAME/nama-aplikasi:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
```

### 4.2 Service (`service.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nextjs-service
spec:
  selector:
    app: nextjs
  type: LoadBalancer    # Gunakan NodePort jika tiada LoadBalancer
  ports:
  - port: 80
    targetPort: 3000
    protocol: TCP
```

---

## 5. Menyebar Aplikasi

### 5.1 Terapkan Manifest
```bash
kubectl apply -f deployment.yaml  
kubectl apply -f service.yaml
```

### 5.2 Semak Status
```bash
kubectl get deployments  
kubectl get pods  
kubectl get svc
```
- Jika tiada **EXTERNAL-IP**, gunakan port-forward:
  ```bash
  kubectl port-forward svc/nextjs-service 8080:80
  ```
  Buka `http://localhost:8080`.

---

## 6. Pengurusan dan Pemantauan

1. **Horizontal Pod Autoscaler (`hpa.yaml`)**  
   ```yaml
   apiVersion: autoscaling/v2
   kind: HorizontalPodAutoscaler
   metadata:
     name: nextjs-hpa
   spec:
     scaleTargetRef:
       apiVersion: apps/v1
       kind: Deployment
       name: nextjs-deployment
     minReplicas: 2
     maxReplicas: 5
     metrics:
     - type: Resource
       resource:
         name: cpu
         target:
           type: Utilization
           averageUtilization: 50
   ```
   ```bash
   kubectl apply -f hpa.yaml
   ```

2. **Pemerhatian**  
   - Gunakan **Prometheus & Grafana** (Kube‑Prometheus Stack).  
   - Debug dengan `kubectl logs` dan `kubectl describe pod`.

3. **Rolling Update**  
   ```bash
   # Bina versi v2
   docker build -t nama-aplikasi:v2 .
   # Tag & push ke GHCR
   docker tag nama-aplikasi:v2 ghcr.io/GITHUB_USERNAME/nama-aplikasi:v2
   docker push ghcr.io/GITHUB_USERNAME/nama-aplikasi:v2
   # Update Deployment
   kubectl set image deployment/nextjs-deployment nextjs-container=ghcr.io/GITHUB_USERNAME/nama-aplikasi:v2
   ```

---

## Kesimpulan

Dengan panduan ini dan penggunaan **GitHub Container Registry**, anda dapat:

1. **Bina** aplikasi Next.js secara tempatan.  
2. **Dockerize**, **tag**, dan **push** imej ke GHCR.  
3. **Konfig** kluster Kubernetes.  
4. **Tulis** manifest Deployment & Service.  
5. **Terapkan**, **urus** penskalaan, dan **kemas kini** aplikasi anda dengan lancar.

Selamat mencuba!  
```