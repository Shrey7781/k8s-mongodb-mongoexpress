MongoDB & Mongo Express on Kubernetes (Minikube)
📌 Project Overview

This project demonstrates how to deploy a secure MongoDB database along with Mongo Express (web-based UI) on Kubernetes using Minikube.

The goal of this project is not just deployment, but to showcase:

Kubernetes fundamentals

Secure configuration using Secrets

Configuration management using ConfigMaps

Service-based communication between Pods

Debugging real-world Kubernetes and container issues

This setup is designed for local development and learning, closely mirroring how such systems are built in real DevOps environments.

🏗 Architecture Overview
Browser
   |
   |  NodePort (30081)
   v
Mongo Express Service
   |
   |  ClusterIP (8081)
   v
Mongo Express Pod
   |
   |  Service DNS (mongodb-service:27017)
   v
MongoDB Service
   |
   v
MongoDB Pod

🧩 Components Used
Component	Purpose
MongoDB Deployment	Runs MongoDB with authentication enabled
MongoDB Service (ClusterIP)	Internal access for Mongo Express
Mongo Express Deployment	Web UI to manage MongoDB
Mongo Express Service (NodePort)	External access from browser
ConfigMap	Non-sensitive configuration
Secret	MongoDB credentials
Minikube	Local Kubernetes cluster
📁 Repository Structure
.
├── mongo.yaml
├── mongo-express.yaml
├── mongo-configmap.yaml
├── mongo-secret.example.yaml
└── README.md


⚠️ mongo-secret.example.yaml is a template.
Do NOT commit real passwords to GitHub.

🔐 Security Considerations

MongoDB authentication is enabled

Credentials are stored in Kubernetes Secrets

No credentials are hard-coded in ConfigMaps or YAML files

Mongo Express authentication is disabled only for local development

🛠 Prerequisites

Make sure you have the following installed:

Docker

Minikube

kubectl

Verify:

docker --version
minikube version
kubectl version --client

🚀 Setup Instructions (Step-by-Step)
1️⃣ Start Minikube
minikube start

2️⃣ Load Docker Images into Minikube

(This is required if Minikube cannot access Docker Hub)

docker pull mongo:6.0
docker pull mongo-express:1.0.2

minikube image load mongo:6.0
minikube image load mongo-express:1.0.2

3️⃣ Create MongoDB Secret

Copy the example file and edit credentials:

cp mongo-secret.example.yaml mongo-secret.yaml


Apply the secret:

kubectl apply -f mongo-secret.yaml

4️⃣ Apply ConfigMap
kubectl apply -f mongo-configmap.yaml

5️⃣ Deploy MongoDB
kubectl apply -f mongo.yaml


Verify:

kubectl get pods


MongoDB should be:

mongodb-deployment-xxxxx   1/1   Running

6️⃣ Deploy Mongo Express
kubectl apply -f mongo-express.yaml


Restart to ensure env vars are picked up:

kubectl rollout restart deployment mongo-express


Verify:

kubectl get pods


Expected:

mongo-express-xxxxx   1/1   Running

🌐 Access Mongo Express UI
Option 1: Using Minikube helper (recommended)
minikube service mongo-express-service

Option 2: Using NodePort manually
minikube ip


Open in browser:

http://<MINIKUBE_IP>:30081

🧪 Verification Commands

Check logs:

kubectl logs <mongo-express-pod-name>


Expected output:

Mongo Express server listening at http://0.0.0.0:8081
