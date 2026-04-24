# 🚀 DevOps Project – Docker, Kubernetes & Ansible

## 📌 Overview

This project demonstrates a complete DevOps workflow: containerizing a web application using Docker, deploying it on Kubernetes, scaling it, performing rolling updates with zero downtime, rolling back when needed, and automating tasks using Ansible.

---

## 🧰 Tech Stack

* Docker
* Kubernetes
* Ansible
* Nginx

---

## ⚙️ Features

* Containerized web application using Docker
* Kubernetes Deployment with multiple replicas
* Service exposure using NodePort
* Self-healing (automatic pod recreation)
* Rolling updates (zero downtime deployment)
* Rollback to previous versions
* Automation using Ansible playbooks

---

## 📁 Project Structure

* `Dockerfile` – Builds the container image
* `index.html` – Sample web application
* `deployment.yaml` – Kubernetes deployment configuration
* `service.yaml` – Kubernetes service configuration
* `playbook.yml` – Docker automation
* `k8s-playbook.yml` – Kubernetes automation

---

## 🚀 How to Run

### 1. Build Docker Image

```
docker build -t myapp .
```

### 2. Deploy to Kubernetes

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### 3. Access Application

```
kubectl port-forward service/myapp-service 8081:80
```

Open in browser:

```
http://localhost:8081
```

---

## 🔍 Detailed Implementation

### 🔹 Containerization

* Created a Dockerfile using Nginx as the base image
* Copied static HTML content into the container

### 🔹 Kubernetes Deployment

* Created a Deployment with multiple replicas
* Exposed the application using a Service

### 🔹 Scaling & Self-Healing

* Scaled the application to multiple pods
* Verified automatic pod recreation after deletion

### 🔹 Rolling Updates

* Updated application version without downtime
* Observed new pods replacing old ones

### 🔹 Rollback

* Used rollout undo to revert to a previous stable version

### 🔹 Automation (Ansible)

* Automated Docker container execution
* Automated Kubernetes deployment

---

## 🧠 Key Learnings

* Containerization using Docker
* Kubernetes orchestration and scaling
* Self-healing systems
* Rolling updates and rollback strategies
* Infrastructure automation with Ansible

---

## 👨‍💻 Author

Clifton Vaz
