# Kubernetes Blue-Green Deployment Sample

This repository contains a simple, visual, and fully-functional example of a **Blue-Green Deployment** on Kubernetes using your custom container images.

A Blue-Green deployment is a release strategy that minimizes downtime and risk by running two identical production environments, called **Blue** and **Green**.

- **Blue** (v1) is the currently live environment.
- **Green** (v2) is the new version being deployed.
- A **Service** acts as the router/switchboard, sending user traffic to the active environment.

### What is a Blue-Green Deployment?
In a Blue-Green deployment, both environments are fully provisioned and identical, but only one serves active production traffic at any given time. The new release is deployed to the standby environment (Green) and thoroughly tested. Once verified, traffic is instantly switched (often via load balancer or DNS updates) to Green. If any issues arise, traffic can be redirected back to Blue immediately, resulting in near-zero downtime rollbacks.

### Key Use Cases
* **Zero-Downtime Upgrades**: Crucial for systems that cannot afford any maintenance windows or service interruptions.
* **Complex Data Migrations**: Ideal for releases involving database upgrades or breaking API changes where running different versions simultaneously in production is not supported.
* **Isolated Testing**: Allows developers to smoke-test new versions in a live production environment without exposing unverified code to public users.

### Real-world Adoption
Many top-tier technology platforms utilize Blue-Green deployment strategies:
* **Netflix**: Uses Blue-Green deployments for microservices via Spinnaker to switch traffic cleanly between staging and production clusters.
* **Amazon Web Services (AWS)**: Integrates native Blue-Green deployment support into services like Elastic Beanstalk, ECS, and Route 53.
* **Cloudflare**: Utilizes Blue-Green strategies at the routing layer to deploy critical updates to their global edge network.

---

## Architecture Overview

This project uses the following images:
- **Backend API**: `ghcr.io/marcuwynu23/express-typescript-sample:latest` (running on port `3000`)
- **Frontend App**: `ghcr.io/marcuwynu23/vite-app-sample:latest` (running on port `80`)

```mermaid
graph TD
    %% Styling with solid backgrounds and high-contrast text
    classDef client fill:#722ed1,color:#fff,stroke:#3f1268,stroke-width:2px;
    classDef router fill:#faad14,color:#000,stroke:#d48806,stroke-width:2px;
    classDef blueEnv fill:#1890ff,color:#fff,stroke:#096dd9,stroke-width:2px;
    classDef greenEnv fill:#52c41a,color:#fff,stroke:#389e0d,stroke-width:2px;

    %% Nodes
    Client[User / Client]:::client
    F_Service[frontend-active-service<br/>NodePort: 30080]:::router
    B_Service[backend-active-service<br/>ClusterIP: 3000]:::router
    
    subgraph Blue Environment [Blue Environment - Active v1]
        F_Blue[frontend-blue<br/>Deployment - Port 80]:::blueEnv
        B_Blue[backend-blue<br/>Deployment - Port 3000]:::blueEnv
    end

    subgraph Green Environment [Green Environment - Standby v2]
        F_Green[frontend-green<br/>Deployment - Port 80]:::greenEnv
        B_Green[backend-green<br/>Deployment - Port 3000]:::greenEnv
    end

    %% Connections
    Client -->|Access Web App| F_Service
    
    F_Service ==>|Selector: version=blue| F_Blue
    F_Service -.->|Selector: version=green| F_Green
    
    F_Blue -->|API Calls| B_Service
    F_Green -->|API Calls| B_Service

    B_Service ==>|Selector: version=blue| B_Blue
    B_Service -.->|Selector: version=green| B_Green

    %% Link styles for visual clarity
    linkStyle 1 stroke:#1890ff,stroke-width:3px;
    linkStyle 2 stroke:#bfbfbf,stroke-dasharray: 5 5;
    linkStyle 5 stroke:#1890ff,stroke-width:3px;
    linkStyle 6 stroke:#bfbfbf,stroke-dasharray: 5 5;
```

---

## Step-by-Step Guide

### 1. Deploy the Blue (v1) Environment

First, apply the Blue deployments and the active services:

```bash
# Deploy the Blue (v1) environment deployments
kubectl apply -f blue/

# Deploy the active services (initially pointing to Blue)
kubectl apply -f services/
```

Check the status of the pods:
```bash
kubectl get pods -l app=frontend
kubectl get pods -l app=backend
```

### 2. Verify and Access Blue

Access the frontend application via NodePort `30080` (e.g. `http://localhost:30080` or `http://<minikube-ip>:30080`).

### 3. Deploy the Green (v2) Environment (Pre-Release)

Now, deploy the Green version of your application. Note that since the active services are targeting `version: blue`, your users still see only the Blue environment.

```bash
# Deploy the Green (v2) environment
kubectl apply -f green/
```

Validate that the Green pods are running:
```bash
kubectl get pods -l version=green
```

### 4. Test the Green Environment (Optional)

Before releasing to the public, you can port-forward to test the Green deployment directly:

```bash
kubectl port-forward deployment/frontend-green 8081:80
```
Open `http://localhost:8081` in your browser to verify the Green deployment is running as expected.

### 5. Perform the Traffic Switch (Cutover)

To cut over all traffic from Blue to Green, patch the active service selectors to target `version: green`:

```bash
# Switch backend active service to Green
kubectl patch svc backend-active-service -p '{"spec":{"selector":{"version":"green"}}}'

# Switch frontend active service to Green
kubectl patch svc frontend-active-service -p '{"spec":{"selector":{"version":"green"}}}'
```

Refresh your browser at `http://localhost:30080`. The traffic will switch instantly from **Blue** to **Green** with zero downtime!

### 6. Rollback (If needed)

If you detect any issues with the Green release, you can rollback immediately by pointing the services back to `blue`:

```bash
kubectl patch svc backend-active-service -p '{"spec":{"selector":{"version":"blue"}}}'
kubectl patch svc frontend-active-service -p '{"spec":{"selector":{"version":"blue"}}}'
```
