# Go Web App — Complete Project Explained from First Principles

> **Repository:** `github.com/Sohruti/devopsified` (forked from `iam-veeramalla/go-web-app-devops`)
>
> **Goal:** Learn end-to-end DevOps — containerization, orchestration, CI/CD, and Kubernetes deployment — using a minimal Go web application as the vehicle.

---

## Table of Contents

1. [What Is This Project?](#1-what-is-this-project)
2. [First Principles Breakdown](#2-first-principles-breakdown)
3. [Application Layer: The Go Web Server](#3-application-layer-the-go-web-server)
4. [Containerization Layer: Docker](#4-containerization-layer-docker)
5. [Orchestration Layer: Kubernetes](#5-orchestration-layer-kubernetes)
6. [Helm: Kubernetes Package Manager](#6-helm-kubernetes-package-manager)
7. [Local Cluster: kind](#7-local-cluster-kind)
8. [CI/CD Pipeline: GitHub Actions](#8-cicd-pipeline-github-actions)
9. [End-to-End Architecture](#9-end-to-end-architecture)
10. [Data Flow: Request to Response](#10-data-flow-request-to-response)
11. [File-by-File Inventory](#11-file-by-file-inventory)
12. [How Everything Connects](#12-how-everything-connects)

---

## 1. What Is This Project?

This is a **DevOps learning project** that takes a trivial Go web application and runs it through a complete production-grade deployment pipeline:

```
Source Code → Docker Image → Docker Hub → Kubernetes → kind Cluster → Browser
                         ↘                          ↙
                      GitHub Actions (CI/CD)   Helm Chart
```

The application code itself is deliberately simple — a static website with 4 pages. **The real complexity is in the infrastructure around it.**

---

## 2. First Principles Breakdown

Let's break down every technology choice from first principles.

### The Problem We're Solving

You have Go source code. You want people on the internet to see your website.

### The Naive Approach

```bash
go run main.go
# Now listening on :8080
```

Problems:
- Dies when you close the terminal
- Only works on your machine
- No load balancing, no scaling, no self-healing
- No automated way to update the code

### The Layered Solution

Each layer solves a specific problem:

| Layer | Problem Solved | Technology |
|-------|---------------|------------|
| **Application** | Serve web pages | Go + `net/http` |
| **Containerization** | Package app + dependencies so it runs anywhere | Docker |
| **Container Registry** | Store & distribute the package | Docker Hub |
| **Orchestration** | Run, scale, heal containers | Kubernetes |
| **Package Manager** | Template Kubernetes resources | Helm |
| **Local Cluster** | Run Kubernetes on your laptop | kind |
| **CI/CD** | Automatically build, test, deploy | GitHub Actions |

---

## 3. Application Layer: The Go Web Server

### What Go Does

Go is a compiled language. `main.go` compiles to a **single static binary** (~8.5 MB). This binary embeds everything needed to run — no runtime, no VM, no interpreter.

### How the Server Works

```
┌─────────────────────────────────────────────────────────────┐
│                        main.go                              │
│                                                             │
│  main()                                                     │
│    ├── /       → HTTP 301 Redirect → /home                  │
│    ├── /home   → http.ServeFile("static/home.html")         │
│    ├── /courses→ http.ServeFile("static/courses.html")      │
│    ├── /about  → http.ServeFile("static/about.html")        │
│    └── /contact→ http.ServeFile("static/contact.html")      │
│                                                             │
│  http.ListenAndServe("0.0.0.0:8080", nil)                   │
│    ├── Binds to ALL network interfaces (0.0.0.0)            │
│    ├── Listens on TCP port 8080                             │
│    └── Uses Go's default http.ServeMux                      │
└─────────────────────────────────────────────────────────────┘
```

**Key insight:** Go's `net/http` has a built-in HTTP server. No external frameworks needed.

### The Test File

`main_test.go` uses Go's `httptest` package to:
1. Create a fake HTTP request to `/home`
2. Pass it through the `homePage` handler
3. Assert the response status is `200 OK`
4. Assert the content type is `text/html; charset=utf-8`

This is a **unit test** — it tests the handler function without starting a real server.

### Routes Table

| Path | Handler | Serves | Status Code |
|------|---------|--------|-------------|
| `/` | Redirect | — | 301 |
| `/home` | `homePage` | `static/home.html` | 200 |
| `/courses` | `coursePage` | `static/courses.html` | 200 |
| `/about` | `aboutPage` | `static/about.html` | 200 |
| `/contact` | `contactPage` | `static/contact.html` | 200 |

### Static Files

Four HTML files under `static/`, all sharing a similar inline CSS style (plus a `style.css` file for reference). Each page has:
- A dark header with navigation
- A content section
- A fixed footer with copyright

---

## 4. Containerization Layer: Docker

### Why Containerize?

Without Docker: "Works on my machine" problems. You need Go 1.22.5 installed, the right OS, the right directory structure.

With Docker: Everything the app needs is bundled into a single immutable image.

### Multi-Stage Dockerfile

```
Dockerfile
│
├── STAGE 1: base (golang:1.22.5)
│   ├── WORKDIR /app
│   ├── COPY go.mod ./
│   ├── RUN go mod download    # Cache dependencies
│   ├── COPY . .               # Copy source
│   └── RUN go build -o main . # Compile → binary
│
│   Image size: ~500 MB (includes Go compiler, OS packages)
│
└── STAGE 2: runtime (gcr.io/distroless/base-debian12)
    ├── COPY --from=base /app/main .       # Only the binary
    ├── COPY --from=base /app/static ./static  # Only static files
    ├── EXPOSE 8080
    └── CMD ["./main"]
    
    Image size: ~20 MB (binary + static files ONLY)
```

### Why Distroless?

Distroless images contain:
- Your application
- Its runtime dependencies (libc, etc.)
- **NO** shell, package manager, or utilities

Benefits:
- **Smaller** — ~20 MB vs ~500 MB
- **More secure** — no shell to exploit, no `apt install`, no `curl`
- **Faster** — pulls in seconds

### The Build Process Visualized

```
┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│  go.mod     │────→│  go mod      │     │               │
│  main.go    │     │  download    │     │               │
│  static/    │     │              │     │               │
│             │     │  go build    │────→│   ./main      │
│             │     │  -o main .   │     │   binary      │
└─────────────┘     └──────────────┘     │   static/     │
                                         │               │
                                    ┌────┴───────────┐   │
                                    │  distroless    │──→│
                                    │  image         │   │
                                    └────────────────┘   │
                                         ~20 MB          │
                                         (final image)   │
                                         ┌───────────────┘
                                         │
                                    ┌────▼─────┐
                                    │ Docker   │
                                    │ Hub      │
                                    └──────────┘
```

---

## 5. Orchestration Layer: Kubernetes

### Why Kubernetes?

Docker runs one container on one machine. Kubernetes runs many containers across many machines, and handles:
- **Scheduling** — which machine runs which container
- **Health** — restart if the app crashes
- **Scaling** — run more copies when traffic is high
- **Networking** — route traffic to the right container
- **Updates** — roll out new versions without downtime

### The Three Kubernetes Resources

```
┌────────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster                          │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Ingress (go-web-app)                                        │  │
│  │  ┌─────────────────────────────────────────────────────────┐ │  │
│  │  │  Rules: go-web-app.local → / → Service:80               │ │  │
│  │  └─────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                          │                                         │
│                          ▼                                         │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Service (go-web-app)                                        │  │
│  │  Type: NodePort                                              │  │
│  │  Port: 80 → TargetPort: 8080                                 │  │
│  │  Selector: app=go-web-app                                    │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                          │                                         │
│                          ▼                                         │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Deployment (go-web-app)                                     │  │
│  │  Replicas: 1                                                 │  │
│  │  Selector: app=go-web-app                                    │  │
│  │  ┌─────────────────────────────────────────────────────────┐ │  │
│  │  │  Pod (go-web-app-xxx-yyy)                               │ │  │
│  │  │  ┌────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  Container: crazyshruti/go-web-app:latest          │ │ │  │
│  │  │  │  Port: 8080                                        │ │ │  │
│  │  │  └────────────────────────────────────────────────────┘ │ │  │
│  │  └─────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

### How They Work Together

| Resource | Kind | Purpose |
|----------|------|---------|
| **Deployment** | `apps/v1` | Declares desired state: "1 replica running `crazyshruti/go-web-app:latest` on port 8080" |
| **Service** | `v1` | Stable network endpoint: "port 80 forwards to pod port 8080, any pod with `app=go-web-app`" |
| **Ingress** | `networking.k8s.io/v1` | External routing: "`go-web-app.local` → Service:80" |

### The Key Concept: Labels & Selectors

Everything in Kubernetes connects via **labels** (key-value pairs on resources) and **selectors** (queries that match labels).

```yaml
# Pod gets this label:
labels:
  app: go-web-app

# Service selects pods with:
selector:
  app: go-web-app

# Deployment manages pods with:
selector:
  matchLabels:
    app: go-web-app
```

This is a **loose coupling** pattern — the Service doesn't know Pod IPs. It just says "find pods matching `app=go-web-app`."

---

## 6. Helm: Kubernetes Package Manager

### Why Helm?

Raw YAML files are static. If you want to deploy to staging vs production (different replica counts, different image tags), you'd need to duplicate files. Helm **templates** the YAML with variables.

### Helm Chart Structure

```
helm/go-web-app-chart/
├── .helmignore          # Files to exclude when packaging
├── Chart.yaml           # Metadata (name, version, type)
├── values.yaml          # Default configuration values
└── templates/
    ├── deployment.yaml  # Parameterized Deployment
    ├── service.yaml     # Parameterized Service
    └── ingress.yaml     # Parameterized Ingress
```

### How Templating Works

The static `k8s/manifest/deployment.yaml` has:

```yaml
image: crazyshruti/go-web-app:latest
```

The Helm version has:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

And `values.yaml` provides:

```yaml
image:
  repository: crazyshruti/go-web-app
  tag: "10016307834"
```

To deploy with a different tag:

```bash
helm install my-release ./helm/go-web-app-chart --set image.tag=v2
```

### Why This Matters in CI/CD

The CI/CD pipeline:
1. Builds image with tag = `github.run_id` (e.g., `10016307834`)
2. Pushes to Docker Hub
3. Updates `helm/go-web-app-chart/values.yaml` with the new tag
4. Commits and pushes

Now the Helm chart always points to the latest built image.

---

## 7. Local Cluster: kind

### Why kind?

To use Kubernetes, you need a cluster. Cloud clusters (EKS, AKS, GKE) cost money and require cloud accounts. **kind** (Kubernetes IN Docker) runs a full Kubernetes cluster inside Docker containers on your laptop.

### How kind Works

```
┌──────────────────────────────────────────────────────────┐
│                  Your Laptop                             │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Docker Desktop                                   │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │  kind Container (go-web-app-control-plane)   │  │  │
│  │  │                                              │  │  │
│  │  │  ┌────────────────────────────────────────┐  │  │  │
│  │  │  │  Kubernetes Control Plane Components  │  │  │  │
│  │  │  │  ┌─────────┐ ┌──────────┐ ┌────────┐ │  │  │  │
│  │  │  │  │API Server│ │  Scheduler│ │Controller│ │  │  │  │
│  │  │  │  │ :6443   │ │          │ │  Manager │ │  │  │  │
│  │  │  │  └─────────┘ └──────────┘ └────────┘ │  │  │  │
│  │  │  └────────────────────────────────────────┘  │  │  │
│  │  │                                               │  │  │
│  │  │  ┌────────────────────────────────────────┐  │  │  │
│  │  │  │  Worker Node (same container!)         │  │  │  │
│  │  │  │  ┌──────────────────────────────────┐  │  │  │  │
│  │  │  │  │  Your Pod                        │  │  │  │  │
│  │  │  │  │  ┌────────────────────────────┐  │  │  │  │  │
│  │  │  │  │  │  go-web-app container      │  │  │  │  │  │
│  │  │  │  │  │  Port: 8080               │  │  │  │  │  │
│  │  │  │  │  └────────────────────────────┘  │  │  │  │  │
│  │  │  │  └──────────────────────────────────┘  │  │  │  │
│  │  │  └────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  Browser → localhost:8080                                │
│         → kubectl port-forward svc/go-web-app 8080:80   │
│         → Service:80 → Pod:8080                          │
└──────────────────────────────────────────────────────────┘
```

### kind Config Explained

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "127.0.0.1"  # Only accessible locally
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80    # Forward host:80 → container:80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
```

The `extraPortMappings` allow Ingress to work by mapping host ports directly to the kind node.

### Port-Forwarding

Since kind doesn't support LoadBalancer Services, you use:

```bash
kubectl port-forward svc/go-web-app 8080:80
```

This creates a tunnel:
```
localhost:8080 → [kubectl tunnel] → Service:80 → Pod:8080
```

---

## 8. CI/CD Pipeline: GitHub Actions

### Pipeline Overview

```
                    ┌──────────────────────┐
                    │  Push to main        │
                    │  (excluding helm/*,  │
                    │   k8s/*, README.md)  │
                    └──────────┬───────────┘
                               │
                   ┌───────────┴───────────┐
                   │                       │
                   ▼                       ▼
          ┌────────────────┐     ┌──────────────────┐
          │  build         │     │  code-quality    │
          │  - setup go    │     │  - golangci-lint │
          │  - go build    │     └──────────────────┘
          │  - go test     │
          │  - go vet      │
          └───────┬────────┘
                  │ (needs: build)
                  ▼
          ┌────────────────┐
          │  push           │
          │  - docker login │
          │  - build & push │
          │    image        │
          │  - tags:        │
          │    • :latest    │
          │    • :$run_id   │
          └───────┬────────┘
                  │ (needs: push)
                  ▼
          ┌──────────────────────────────────┐
          │  update-newtag-in-helm-chart     │
          │  - sed update values.yaml        │
          │  - git commit & push             │
          └──────────────────────────────────┘
```

### Job Dependencies

```
build ──→ push ──→ update-newtag-in-helm-chart
  │
  └──→ code-quality (parallel, independent)
```

### Step-by-Step Flow

**1. Trigger:** Push to `main` branch, ignoring changes to `helm/`, `k8s/`, and `README.md`.

**2. build job:**
- Checkout the code
- Install Go 1.22 (with caching)
- `go build -o go-web-app` — compile the binary
- `go test ./...` — run all tests
- `go vet ./...` — static analysis for suspicious constructs

**3. code-quality job:**
- Runs `golangci-lint` v1.56.2 — a comprehensive linter that checks style, bugs, performance, etc.
- Runs in parallel with `build` (doesn't wait for it)

**4. push job (waits for build):**
- Logs into Docker Hub using GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`)
- Builds the Docker image using `Dockerfile`
- Pushes two tags:
  - `crazyshruti/go-web-app:latest`
  - `crazyshruti/go-web-app:${{github.run_id}}` (unique run ID as version)
- Uses GitHub Actions cache (`type=gha`) for faster rebuilds

**5. update-newtag-in-helm-chart job (waits for push):**
- Checks out the repo again (with a dedicated PAT token for write access)
- Runs `sed` to replace the `tag:` line in `helm/go-web-app-chart/values.yaml`
- Commits and pushes the change

**Result:** After every successful build, the Helm chart automatically points to the newest image.

---

## 9. End-to-End Architecture

### Full System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DEVELOPMENT LOOP                            │
│                                                                     │
│  Developer writes code → git push origin/main                      │
│                                                                     │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     GITHUB ACTIONS (CI/CD)                          │
│                                                                      │
│  ┌─────────┐   ┌──────────┐   ┌──────────┐   ┌───────────────────┐ │
│  │  Build  │──→│   Push   │──→│  Update  │   │  Code Quality     │ │
│  │  Test   │   │  Docker  │   │  Helm    │   │  (parallel)       │ │
│  │  Vet    │   │  Hub     │   │  Values  │   │                   │ │
│  └─────────┘   └────┬─────┘   └──────────┘   └───────────────────┘ │
│                      │                                               │
└──────────────────────┼───────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     DOCKER HUB                                       │
│                                                                      │
│  ┌─────────────────────────────────────────────┐                    │
│  │  Repository: crazyshruti/go-web-app         │                    │
│  │                                             │                    │
│  │  Tags:                                      │                    │
│  │    • latest                                 │                    │
│  │    • 10016307834 (run_id)                   │                    │
│  │    • v1                                     │                    │
│  └─────────────────────────────────────────────┘                    │
└──────────────────────┬───────────────────────────────────────────────┘
                       │
                       ▼ (kubectl apply -f k8s/manifest/ or helm install)
┌──────────────────────────────────────────────────────────────────────┐
│                     KIND CLUSTER (Local Kubernetes)                  │
│                                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐   │
│  │  Ingress     │───→│  Service     │───→│  Deployment          │   │
│  │  (nginx)     │    │  NodePort    │    │  ┌────────────────┐  │   │
│  │  go-web-app  │    │  port 80     │    │  │  Pod           │  │   │
│  │  .local      │    │  → 8080      │    │  │  ┌──────────┐ │  │   │
│  └──────────────┘    └──────────────┘    │  │  │ Go App  │ │  │   │
│                                           │  │  │ :8080   │ │  │   │
│                                           │  │  └──────────┘ │  │   │
│                                           │  └────────────────┘  │   │
│                                           └──────────────────────┘   │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  kind Configuration                                           │  │
│  │  portMapping: host:80 → container:80                          │  │
│  │  portMapping: host:443 → container:443                        │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────┬───────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        END USER                                      │
│                                                                      │
│  Browser → http://localhost/courses                                  │
│                                                                      │
│  Path:                                                              │
│    localhost:80 → Ingress → Service:80 → Pod:8080 → Go App         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### Technology Stack Diagram

```
┌────────────────────────────────────────────┐
│               PRESENTATION                 │
│     HTML · CSS · Static Website            │
├────────────────────────────────────────────┤
│               APPLICATION                  │
│     Go 1.22.5 · net/http · ServeFile       │
├────────────────────────────────────────────┤
│             CONTAINERIZATION               │
│     Docker · Multi-stage · Distroless      │
├────────────────────────────────────────────┤
│            IMAGE REGISTRY                  │
│     Docker Hub · crazyshruti/go-web-app    │
├────────────────────────────────────────────┤
│              ORCHESTRATION                 │
│     Kubernetes · Deployment · Service      │
│     · Ingress                              │
├────────────────────────────────────────────┤
│            PACKAGE MANAGER                 │
│     Helm · Chart · values.yaml             │
├────────────────────────────────────────────┤
│             LOCAL CLUSTER                  │
│     kind (Kubernetes IN Docker)            │
├────────────────────────────────────────────┤
│              CI/CD                         │
│     GitHub Actions · Docker Buildx         │
│     · golangci-lint · Automated Deploy     │
└────────────────────────────────────────────┘
```

---

## 10. Data Flow: Request to Response

### When a User Visits http://localhost/courses

```
STEP 1: Browser
───────────────
User types http://localhost/courses
DNS resolves localhost → 127.0.0.1
Browser sends HTTP GET /courses to 127.0.0.1:80

       │
       ▼

STEP 2: Ingress (if configured)
────────────────────────────────
Ingress controller (nginx) receives the request.
Matches rule: host "go-web-app.local" → path "/" → Service "go-web-app" on port 80.
Forwards request to Service IP.

       │
       ▼

STEP 3: Service
───────────────
Service receives on port 80.
Uses iptables (or ipvs) to forward to a Pod matching selector "app=go-web-app".
Destination: Pod IP (e.g., 10.244.0.5) on port 8080.

       │
       ▼

STEP 4: Pod / Container
───────────────────────
The Go binary (compiled from main.go) is listening on 0.0.0.0:8080.

http.HandleFunc("/courses", coursePage) matches the request.
coursePage() is called with (ResponseWriter, Request).

       │
       ▼

STEP 5: Application Logic
─────────────────────────
http.ServeFile(w, r, "static/courses.html")
  - Opens static/courses.html from the container filesystem
  - Reads the file
  - Writes it to the ResponseWriter with:
    - Status: 200 OK
    - Content-Type: text/html; charset=utf-8 (auto-detected)
    - Body: the HTML content

       │
       ▼

STEP 6: Response Journey Back
─────────────────────────────
HTTP Response ← Pod ← Service ← Ingress ← Browser

       │
       ▼

STEP 7: Browser
───────────────
Receives HTML.
Parses and renders the page.
User sees "Learn DevOps from Basics" with navigation links.
```

### Port Mapping Summary

| Component | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| Go App | 8080 | TCP | HTTP server |
| Container | 8080 | TCP | EXPOSE in Dockerfile |
| Service | 80 | TCP | Cluster-internal abstraction |
| Ingress | 80/443 | TCP | External HTTP/HTTPS |
| kind (host) | 80 | TCP | Maps to container 80 |
| kind (host) | 443 | TCP | Maps to container 443 |
| port-forward | 8080 | TCP | Developer tunnel |

---

## 11. File-by-File Inventory

### Root Directory

| File | Purpose | First Principles Reason |
|------|---------|------------------------|
| `main.go` | HTTP server with 5 route handlers | The core application — maps URLs to files |
| `main_test.go` | Unit test for `/home` handler | Verify app works without starting the server |
| `go.mod` | Go module definition | Declares module path and Go version |
| `Dockerfile` | Multi-stage container build | Packages app into portable, secure image |
| `.gitignore` | Lists files Git should ignore | Prevents binaries and OS files from being committed |
| `README.md` | Basic usage instructions | Tells developers how to run the app |
| `LICENSE` | Apache License 2.0 | Legal permission for others to use the code |

### Static Files

| File | Purpose |
|------|---------|
| `static/home.html` | Homepage with course overview |
| `static/about.html` | Author bio and credentials |
| `static/contact.html` | Slack channel invitation |
| `static/courses.html` | Course catalog with YouTube links |
| `static/style.css` | Global stylesheet |
| `static/images/golang-website.png` | Screenshot of the running site |

### Kubernetes Manifests

| File | Kind | Key Details |
|------|------|-------------|
| `k8s/manifest/deployment.yaml` | Deployment | 1 replica, `crazyshruti/go-web-app:latest`, port 8080 |
| `k8s/manifest/service.yaml` | Service | NodePort, port 80 → targetPort 8080 |
| `k8s/manifest/ingress.yaml` | Ingress | Host: `go-web-app.local`, nginx class |

### Helm Chart

| File | Purpose |
|------|---------|
| `helm/go-web-app-chart/Chart.yaml` | Chart metadata (name, version, type) |
| `helm/go-web-app-chart/values.yaml` | Default config (image repo/tag, replicas, ingress) |
| `helm/go-web-app-chart/.helmignore` | Patterns to exclude from chart packaging |
| `helm/go-web-app-chart/templates/deployment.yaml` | Parameterized Deployment |
| `helm/go-web-app-chart/templates/service.yaml` | Parameterized Service |
| `helm/go-web-app-chart/templates/ingress.yaml` | Parameterized Ingress |

### kind Configuration

| File | Purpose |
|------|---------|
| `kind/kind-config.yaml` | Cluster definition with port mappings |
| `kind/README.md` | Instructions for setting up kind |

### CI/CD

| File | Purpose |
|------|---------|
| `.github/workflows/ci.yaml` | 4-job GitHub Actions pipeline |

### Documentation

| File | Purpose |
|------|---------|
| `docs/PROJECT-JOURNEY.md` | Author's learning journey and reflections |
| `PROJECT-EXPLAINED.md` | This file — complete first-principles explanation |

---

## 12. How Everything Connects

### The Complete Deployment Pipeline

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Everything Connected                                 │
│                                                                             │
│  main.go ────┐                                                            │
│  main_test.go │                                                            │
│  go.mod       │                                                            │
│  static/      │                                                            │
│       │       │                                                            │
│       ▼       │                                                            │
│  Dockerfile ──┤                                                            │
│       │       │                                                            │
│       ▼       ▼                                                            │
│  ┌─────────────────────┐   GitHub Actions reads Dockerfile, builds image   │
│  │  GitHub Actions     │   ─────────────────────────────────────────────   │
│  │  (ci.yaml)          │                                                   │
│  │                     │                                                   │
│  │  1. go build        │   Output: go-web-app binary                       │
│  │  2. go test         │   Verifies: handlers return correct status codes  │
│  │  3. go vet          │   Verifies: no suspicious code patterns           │
│  │  4. docker buildx   │   Output: Docker image with binary + static files │
│  │  5. docker push     │   Uploads to: docker.io/crazyshruti/go-web-app    │
│  │  6. sed + git push  │   Updates: helm/go-web-app-chart/values.yaml     │
│  └─────────────────────┘                                                   │
│       │                                                                    │
│       ▼                                                                    │
│  ┌─────────────────────┐                                                   │
│  │  Docker Hub          │                                                   │
│  │  crazyshruti/        │   Stores: go-web-app images, versioned by run_id │
│  │  go-web-app          │                                                   │
│  └─────────────────────┘                                                   │
│       │                                                                    │
│       ▼                                                                    │
│  ┌─────────────────────┐  kind README.md shows how to:                     │
│  │  kind cluster        │  1. kind create cluster --name go-web-app       │
│  │  (Local K8s)         │  2. kubectl apply -f k8s/manifest/              │
│  │                      │      OR                                         │
│  │  Deployment ────────│─── helm install go-web-app ./helm/go-web-app-    │
│  │  Service             │    chart/                                       │
│  │  Ingress             │  3. kubectl port-forward svc/go-web-app 8080:80 │
│  └─────────────────────┘                                                   │
│       │                                                                    │
│       ▼                                                                    │
│  ┌─────────────────────┐                                                   │
│  │  Browser             │                                                   │
│  │  localhost/courses   │   Renders: static/courses.html from Go server    │
│  └─────────────────────┘                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Principles Demonstrated

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    FIRST PRINCIPLES OF DEVOPS                          │
│                                                                         │
│  1. REPRODUCIBILITY                                                     │
│     └── Docker image guarantees same app everywhere                    │
│                                                                         │
│  2. IMMUTABLE INFRASTRUCTURE                                            │
│     └── Never modify a running server → always deploy a new image      │
│                                                                         │
│  3. DECLARATIVE CONFIGURATION                                           │
│     └── Kubernetes YAML says WHAT, not HOW (desired state)             │
│                                                                         │
│  4. AUTOMATION                                                          │
│     └── GitHub Actions runs build → test → push → update automatically │
│                                                                         │
│  5. SEPARATION OF CONCERNS                                              │
│     └── App code (main.go) ≠ Infra code (k8s/*) ≠ CI code (.github/)  │
│                                                                         │
│  6. SHIFT LEFT                                                          │
│     └── Test + vet run early in pipeline, catch issues before deploy   │
│                                                                         │
│  7. SECURITY BY DESIGN                                                  │
│     └── Distroless images (no shell), minimal attack surface           │
│                                                                         │
│  8. VERSION EVERYTHING                                                  │
│     └── Git for code, Docker tags for images, Helm chart for infra     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Git History Summary

```
Initial commit (Jul 2024) ──→ Go web app ──→ Tests ──→ HTTP fix
                                  │
                            (original author: Abhishek Veeramalla)
                                  │
                                  ▼
                         Forked by Shruti Ingole
                                  │
                                  ▼
                    Dockerfile + k8s manifests (May 2026)
                                  │
                                  ▼
                    CSS refactor + CI/CD pipeline (Jun 2026)
                                  │
                                  ▼
                    Stage1 commit (Jun 2026) ← current HEAD
```

---

## Quick Reference

### Essential Commands

```bash
# Run locally (no Docker)
go run main.go                                # → http://localhost:8080/courses

# Test
go test ./...                                 # Run all tests

# Docker
docker build -t go-web-app:latest .           # Multi-stage build → ~20 MB image
docker run -p 8080:8080 go-web-app:latest     # Run container

# kind
kind create cluster --name go-web-app         # Create local K8s cluster
kubectl apply -f k8s/manifest/                # Deploy app
kubectl port-forward svc/go-web-app 8080:80   # Access app

# Helm
helm install go-web-app ./helm/go-web-app-chart/  # Deploy via Helm
```

### Architecture in One Sentence

> A Go web server is compiled into a binary, packaged into a distroless Docker image, stored on Docker Hub, deployed to a local kind Kubernetes cluster via static manifests or a Helm chart, with the entire build-test-push cycle automated by a GitHub Actions CI/CD pipeline that also auto-updates the Helm chart values.
