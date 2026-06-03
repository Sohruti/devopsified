# DevOps Project: Go Web Application Deployment

> **Project Reference:** `iam-veeramalla/go-web-app-devops`  
> **Goal:** Learn end-to-end containerization, orchestration, and deployment  
> **Focus:** Deployment & infrastructure — application development was not the primary objective.

---

## 1. Project Overview

**Application:** A simple Go web application using `net/http` to serve static HTML pages (`/home`, `/courses`, `/about`, `/contact`).

**Why this project?**  
I cloned the `go-web-app-devops` repository from GitHub to focus on **learning deployment pipelines**, not on writing application code. The application itself was a black box — my challenge was: *"How do I take this code and make it run reliably anywhere?"*

**Technologies Used:**
- **Language:** Go (application code taken from open-source repo)
- **Containerization:** Docker, multi-stage builds, distroless images
- **Container Registry:** Docker Hub
- **Orchestration:** Kubernetes
- **Local Cluster:** kind (Kubernetes in Docker)
- **Manifests:** YAML (Deployment, Service, Ingress)

---

## 2. Containerization with Docker

### Step 1: Writing the Dockerfile

I created a **multi-stage Dockerfile** to minimize the final image size and improve security.

**Stage 1 — Build Stage:**
- Used `golang:1.22.5` as the base image (includes Go compiler and build tools).
- Copied `go.mod` and ran `go mod download` to cache dependencies.
- Copied the entire source code.
- Compiled the Go application into a single binary: `main`.

**Stage 2 — Runtime Stage:**
- Used `gcr.io/distroless/base-debian12` — a minimal image with **no shell, no package manager, no unnecessary binaries**.
- Copied only the compiled `main` binary and `static/` HTML files from Stage 1.
- Exposed port `8080`.
- Set the command to run `./main`.

**Why multi-stage?**
- The build image is ~500MB (includes Go compiler, build tools, OS packages).
- The distroless runtime image is ~20MB (only the app and its files).
- **Result:** 95% smaller image, faster pulls, smaller attack surface.

### Step 2: Building the Image

```bash
docker build -t go-web-app:latest .
```

**What happens:**
- Docker reads the Dockerfile line by line.
- Stage 1 compiles the Go binary.
- Stage 2 copies only the binary into the distroless image.
- The final image is tagged as `go-web-app:latest`.

### Step 3: Running the Container Locally

```bash
docker run -p 8080:8080 go-web-app:latest
```

**What this does:**
- Starts a container from the image.
- Maps host port `8080` to container port `8080`.
- The Go app starts listening for HTTP requests.
- Verified by visiting: `http://localhost:8080/courses`

---

## 3. Publishing to Docker Hub

### Step 1: Creating a Docker Hub Repository

- Signed into Docker Hub.
- Created a public repository: `crazyshruti/go-web-app`.

### Step 2: Tagging the Image

```bash
docker tag go-web-app:latest crazyshruti/go-web-app:v1
```

**Why tag?** Docker images need the full registry path to push. The tag tells Docker: *"This image belongs to this repository."*

### Step 3: Pushing the Image

```bash
docker login
docker push crazyshruti/go-web-app:v1
```

**Result:** The image is now publicly available at:  
`docker.io/crazyshruti/go-web-app:v1`

This is the image later referenced in the Kubernetes Deployment manifest.

---

## 4. Kubernetes Manifests

To deploy the containerized app on Kubernetes, I created three YAML manifests:

### 4.1 deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-web-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: go-web-app
  template:
    metadata:
      labels:
        app: go-web-app
    spec:
      containers:
      - name: go-web-app
        image: crazyshruti/go-web-app:v1
        ports:
        - containerPort: 8080
```

**What it does:**
- Tells Kubernetes: *"I want 1 copy of this pod running."*
- Uses the Docker Hub image.
- Exposes port `8080` inside the container.
- Kubernetes ensures this pod is always running (self-healing).

### 4.2 service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-web-app
spec:
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
  selector:
    app: go-web-app
  type: NodePort
```

**What it does:**
- Creates a stable network endpoint for the pods.
- External traffic hits port `80` → Kubernetes routes to pod's port `8080`.
- `selector: app: go-web-app` → routes only to pods with that label.
- `NodePort` exposes the service on a high port on the node (for local/testing access).

### 4.3 ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: go-web-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: go-web-app.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: go-web-app
            port:
              number: 80
```

**What it does:**
- Routes HTTP traffic based on the hostname (`go-web-app.local`) and path (`/`).
- Sends traffic to the `go-web-app` service on port `80`.
- Requires an Ingress Controller (like nginx) to be installed in the cluster.

---

## 5. Local Kubernetes Cluster with kind

### Why kind?

The reference project uses **EKS** (AWS Elastic Kubernetes Service), but my AWS lab account had restricted IAM permissions (`iam:PassRole` denied), preventing eksctl from creating a cluster.

Instead of giving up, I pivoted to **kind** (Kubernetes IN Docker):
- Runs a full Kubernetes cluster inside Docker containers on my laptop.
- **Zero cost**, **zero cloud dependency**.
- Uses the **exact same `kubectl` commands** as EKS — everything learned here transfers directly to cloud Kubernetes later.

### How kind Works

Normally Kubernetes needs multiple machines:  
- **Control Plane** (the brain: decides what runs where)  
- **Worker Nodes** (the muscle: where containers actually run)

**kind fakes this on a single laptop:**
1. Creates **one Docker container**.
2. Inside that container, installs a full Kubernetes node.
3. That single container **pretends to be both** the Control Plane and a Worker Node.
4. Result: A real Kubernetes API on your local machine.

### Creating the Cluster

```bash
kind create cluster --name go-web-app
```

**What happens:**
- Downloads the `kindest/node` image (a lightweight Kubernetes node packaged as a Docker image).
- Starts a container from that image.
- Configures `kubectl` to talk to this local cluster.
- Cluster is ready in ~30-60 seconds.

**Verification:**
```bash
kubectl get nodes
```
Output:
```
NAME                       STATUS   ROLES           VERSION
go-web-app-control-plane   Ready    control-plane   v1.32.0
```

### Deploying the Application

```bash
kubectl apply -f k8s/manifest/
```

**What this does:**
- Creates the Deployment (starts the pod).
- Creates the Service (network endpoint).
- Creates the Ingress (URL routing rules).

**Verification:**
```bash
kubectl get pods
```
Output:
```
NAME                         READY   STATUS    RESTARTS   AGE
go-web-app-xxx-yyy         1/1     Running   0          2m
```

### Accessing the Application

Since kind runs locally, LoadBalancer-type services do not receive external IPs. I used **port-forwarding** to access the app:

```bash
kubectl port-forward svc/go-web-app 8080:80
```

Then opened: **http://localhost:8080/courses**

**What port-forward does:**
- Opens a tunnel from my laptop's port `8080` to the Service's port `80` inside the cluster.
- Traffic flows: Browser → localhost:8080 → kubectl tunnel → Service:80 → Pod:8080 → Go app.

---

## 6. Architecture Summary

```
┌──────────────────────────────────────────┐
│           Local Machine (Laptop)           │
│                                          │
│  ┌────────────────────────────────────┐   │
│  │   Docker Desktop (kind cluster)   │   │
│  │                                    │   │
│  │  ┌──────────────────────────────┐   │   │
│  │  │  Kubernetes Node Container  │   │   │
│  │  │  (Control Plane + Worker)   │   │   │
│  │  │                            │   │   │
│  │  │  ┌──────────────────────┐  │   │   │
│  │  │  │    Deployment Pod    │  │   │   │
│  │  │  │  ┌────────────────┐  │  │   │   │
│  │  │  │  │  Go Web App    │  │  │   │   │
│  │  │  │  │  Container     │  │  │   │   │
│  │  │  │  │  Port: 8080    │  │  │   │   │
│  │  │  │  └────────────────┘  │  │   │   │
│  │  │  └──────────────────────┘  │   │   │
│  │  │                            │   │   │
│  │  │  ┌──────────────────────┐  │   │   │
│  │  │  │      Service         │  │   │   │
│  │  │  │   Port: 80 -> 8080   │  │   │   │
│  │  │  └──────────────────────┘  │   │   │
│  │  └──────────────────────────────┘   │   │
│  └────────────────────────────────────┘   │
│                                          │
│  Browser → http://localhost:8080         │
│           (kubectl port-forward)         │
└──────────────────────────────────────────┘
```

---

## 7. Key Learnings & Skills Demonstrated

| Area | Skills Gained |
|------|--------------|
| **Docker** | Multi-stage builds, distroless images, image optimization, tagging, pushing to registry |
| **Kubernetes** | Deployments, Services, Ingress, selectors, port mapping, port-forwarding |
| **kind** | Local cluster creation, context management, kubectl basics |
| **YAML** | Writing declarative infrastructure manifests |
| **Problem Solving** | Pivoting from blocked EKS to kind without losing learning value |
| **DevOps Mindset** | "Build once, run anywhere" — the container image is the artifact |

---

## 8. Commands Reference

```bash
# Docker
 docker build -t go-web-app:latest .
 docker run -p 8080:8080 go-web-app:latest
 docker tag go-web-app:latest crazyshruti/go-web-app:v1
 docker push crazyshruti/go-web-app:v1

# kind
 kind create cluster --name go-web-app
 kind delete cluster --name go-web-app

# Kubernetes
 kubectl apply -f k8s/manifest/
 kubectl get pods
 kubectl get svc
 kubectl port-forward svc/go-web-app 8080:80
 kubectl delete -f k8s/manifest/
```

---

*This project was completed as part of my DevOps learning journey, focusing on deployment and infrastructure skills over application development.*
