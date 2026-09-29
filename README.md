# 🛒 E-Commerce DevOps Project

A full-stack **E-Commerce web application** built using **React.js, Node.js, and Express.js**, containerized with **Docker**, automated using **Jenkins CI/CD**, and deployed on **Kubernetes**.

This project demonstrates a complete DevOps workflow from application development to containerization, continuous integration, continuous deployment, and Kubernetes deployment.

---

## 📌 Project Overview

The application consists of a frontend built with React.js and a backend API developed using Node.js and Express.js.

The application is:

* 🖥️ Developed using React.js, Node.js, and Express.js
* 🐳 Containerized using Docker
* 🔄 Automated using Jenkins CI/CD
* ☸️ Deployed on Kubernetes
* 🩺 Tested using basic application health checks
* 🔧 Troubleshooted using Docker and Kubernetes commands

---

## 🏗️ Project Architecture

```text
                    ┌─────────────────┐
                    │      GitHub     │
                    │   Source Code   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │     Jenkins     │
                    │    CI / CD      │
                    └────────┬────────┘
                             │
                       Build & Test
                             │
                             ▼
                    ┌─────────────────┐
                    │      Docker     │
                    │  Build Images   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Docker Registry │
                    │  Image Storage  │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    Kubernetes   │
                    │   Deployment    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    Kubernetes   │
                    │     Service     │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ E-Commerce App  │
                    │ React + Node.js │
                    └─────────────────┘
```

---

## 🛠️ Technologies Used

| Technology   | Purpose                            |
| ------------ | ---------------------------------- |
| React.js     | Frontend                           |
| Node.js      | Backend Runtime                    |
| Express.js   | Backend API                        |
| Docker       | Containerization                   |
| Jenkins      | CI/CD Automation                   |
| Kubernetes   | Container Orchestration            |
| Git & GitHub | Version Control                    |
| Linux        | Development/Deployment Environment |

---

## 📂 Project Structure

```text
ecommerce-devops/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
│
├── k8s/
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── backend-deployment.yaml
│   └── backend-service.yaml
│
├── Jenkinsfile
├── docker-compose.yml
└── README.md
```

---

# 🐳 Docker Setup

## 1. Build the Backend Docker Image

```bash
cd backend

docker build -t ecommerce-backend:latest .
```

## 2. Build the Frontend Docker Image

```bash
cd frontend

docker build -t ecommerce-frontend:latest .
```

## 3. View Docker Images

```bash
docker images
```

---

# 🚀 Run Containers

## Backend

```bash
docker run -d \
  --name ecommerce-backend \
  -p 5000:5000 \
  ecommerce-backend:latest
```

## Frontend

```bash
docker run -d \
  --name ecommerce-frontend \
  -p 3000:3000 \
  ecommerce-frontend:latest
```

Check running containers:

```bash
docker ps
```

---

# 🐳 Docker Compose

If Docker Compose is configured:

```bash
docker-compose up -d --build
```

Check running services:

```bash
docker-compose ps
```

Stop the application:

```bash
docker-compose down
```

---

# 🔄 Jenkins CI/CD Pipeline

Jenkins is used to automate the application's build and deployment process.

### Pipeline Workflow

```text
GitHub
   │
   ▼
Jenkins
   │
   ├── Checkout Source Code
   │
   ├── Install Dependencies
   │
   ├── Run Tests
   │
   ├── Build Docker Images
   │
   ├── Push Images to Docker Registry
   │
   └── Deploy to Kubernetes
```

### Example Jenkins Stages

```text
1. Checkout
2. Install Dependencies
3. Test
4. Docker Build
5. Docker Push
6. Kubernetes Deployment
```

---

# ☸️ Kubernetes Deployment

Kubernetes is used to deploy and manage the containerized application.

## Apply Kubernetes Configurations

```bash
kubectl apply -f k8s/
```

Check deployments:

```bash
kubectl get deployments
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get services
```

---

## 🔍 Kubernetes Health Checks

Check the status of pods:

```bash
kubectl get pods
```

View detailed pod information:

```bash
kubectl describe pod <pod-name>
```

View application logs:

```bash
kubectl logs <pod-name>
```

Check deployment status:

```bash
kubectl rollout status deployment/<deployment-name>
```

---

# 🔧 Troubleshooting

### View Docker Container Logs

```bash
docker logs <container-name>
```

### Enter a Running Container

```bash
docker exec -it <container-name> /bin/bash
```

### Check Kubernetes Pod Logs

```bash
kubectl logs <pod-name>
```

### Describe Kubernetes Resources

```bash
kubectl describe pod <pod-name>
```

### Check Kubernetes Events

```bash
kubectl get events
```

---

# 🩺 Application Health Checks

Basic health checks were performed to verify that the application and containers were running correctly.

Example backend health endpoint:

```text
GET /health
```

Expected response:

```json
{
  "status": "OK"
}
```

Health checks can also be performed using:

```bash
curl http://localhost:5000/health
```

---

# 📋 Prerequisites

Before running the project, install:

* Node.js
* npm
* Docker
* Jenkins
* Kubernetes
* kubectl
* Git

---

# ⚙️ Local Development

## Clone the Repository

```bash
git clone <your-github-repository-url>
```

Navigate into the project:

```bash
cd ecommerce-devops
```

### Start Backend

```bash
cd backend
npm install
npm start
```

### Start Frontend

Open another terminal:

```bash
cd frontend
npm install
npm start
```

---

# 🔐 Environment Variables

Create a `.env` file for environment-specific configuration.

Example:

```env
PORT=5000
NODE_ENV=production
```

> Do not commit sensitive credentials, API keys, passwords, or secrets to GitHub.

---

# 📊 DevOps Workflow

The complete workflow followed in this project is:

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins CI/CD
    │
    ├── Build
    ├── Test
    └── Docker Image
             │
             ▼
       Docker Registry
             │
             ▼
        Kubernetes
             │
       ┌─────┴─────┐
       ▼           ▼
   Frontend      Backend
   Deployment   Deployment
       │           │
       ▼           ▼
   Frontend      Backend
    Service       Service
```

---

# 🎯 Key Features

* Full-stack e-commerce application
* React.js frontend
* Node.js and Express.js backend
* Docker containerization
* Jenkins CI/CD pipeline
* Kubernetes Deployments
* Kubernetes Services
* Application health checks
* Container and pod troubleshooting
* Git-based version control

---

# 📜 License

This project is created for educational and portfolio purposes.
