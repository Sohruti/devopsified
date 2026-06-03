# kind Setup

Run Kubernetes locally using Docker.

## Prerequisites

- Docker Desktop installed and running
- kubectl installed

## Install kind

Download: https://kind.sigs.k8s.io/dl/v0.26.0/kind-windows-amd64

Or use Chocolatey:
```powershell
choco install kind
```

## Create Cluster

```bash
kind create cluster --name go-web-app
```

## Deploy App

```bash
kubectl apply -f k8s/manifest/
```

## Access App

```bash
kubectl port-forward svc/go-web-app 8080:80
```

Open: http://localhost:8080/courses

## Delete Cluster

```bash
kind delete cluster --name go-web-app
```
