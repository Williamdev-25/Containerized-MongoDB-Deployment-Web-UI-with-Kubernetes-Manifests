# Containerized MongoDB Deployment with Web UI using Kubernetes Manifests

This project deploys a MongoDB database and Mongo Express web UI on a local Kubernetes cluster using Minikube. All credentials are managed securely using Kubernetes Secrets and ConfigMaps.

---

## Architecture

```
Browser → Mongo Express Service (LoadBalancer) → Mongo Express Pod → MongoDB Service (ClusterIP) → MongoDB Pod
```

---

## Project Structure

```
├── mongo-secret.yaml       # Stores MongoDB and Mongo Express credentials
├── mongo-configmap.yaml    # Stores MongoDB service URL
├── mongo.yml               # MongoDB Deployment and ClusterIP Service
├── mongo-express.yaml      # Mongo Express Deployment and LoadBalancer Service
```

---

## Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/) installed and running
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed

---

## Deployment Steps

### 1. Start Minikube

```bash
minikube start
```

### 2. Create the Secret

Stores base64 encoded credentials for MongoDB and Mongo Express UI.

```bash
kubectl apply -f mongo-secret.yaml
```

Credentials stored:
| Key | Decoded Value |
|---|---|
| mongo-root-username | username |
| mongo-root-password | password |
| mongo-express-username | admin |
| mongo-express-password | pass |

To encode your own credentials:
```bash
echo -n 'yourcredential' | base64
```

### 3. Create the ConfigMap

Stores the MongoDB service URL used by Mongo Express to connect to MongoDB.

```bash
kubectl apply -f mongo-configmap.yaml
```

### 4. Deploy MongoDB

Creates a MongoDB Deployment and an internal ClusterIP Service on port `27017`. Credentials are injected from the secret.

```bash
kubectl apply -f mongo.yml
```

### 5. Deploy Mongo Express

Creates a Mongo Express Deployment and a LoadBalancer Service on port `8081` with nodePort `30000`. Connects to MongoDB using the configmap URL and credentials from the secret.

```bash
kubectl apply -f mongo-express.yaml
```

### 6. Verify all pods and services are running

```bash
kubectl get pods
kubectl get services
```

Wait until all pods show a `Running` status before proceeding.

### 7. Access the Mongo Express UI

```bash
minikube service mongo-express-service --url
```

Copy the URL and open it in your browser. When prompted, enter:
- Username: `admin`
- Password: `pass`

---

## Key Concepts Used

- **Secrets** — stores sensitive credentials as base64 encoded values, never hardcoded in deployment manifests
- **ConfigMap** — stores non-sensitive configuration like the database service URL
- **Deployment** — manages pod lifecycle and ensures the desired number of replicas are running
- **ClusterIP Service** — exposes MongoDB internally within the cluster only
- **LoadBalancer Service** — exposes Mongo Express externally so it can be accessed from the browser
- **secretKeyRef** — references secret values as environment variables inside pods
- **configMapKeyRef** — references configmap values as environment variables inside pods
