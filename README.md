# Go Web Application – DevOps CI/CD & GitOps Project

## Go Web Application

This is a simple website written in Golang. It uses the `net/http` package to serve HTTP requests.

## Looks like this

![Website](static/images/golang-website.png)

## Project Overview

This project demonstrates an end-to-end DevOps workflow for a simple Go-based web application. The application is containerized using Docker, deployed on Amazon EKS using Kubernetes and Helm, and automated using GitHub Actions and Argo CD.

The main objective of this project is to implement containerization, CI/CD automation, Kubernetes deployment, and GitOps-based continuous delivery.

## Technology Stack

- **Cloud:** AWS (Amazon EKS)
- **Application:** Go (Golang)
- **Containerization:** Docker, Docker Hub
- **Orchestration:** Kubernetes
- **Package Management:** Helm
- **CI/CD:** GitHub Actions
- **GitOps / Continuous Delivery:** Argo CD
- **Ingress:** NGINX Ingress Controller
- **Cluster Management:** eksctl

## Project Workflow

```text
GitHub Repository
        |
        v
  GitHub Actions
        |
        +----------------------------+
        |                            |
        v                            v
  Build & Test              Code Quality Analysis
        |
        v
  Build Docker Image
        |
        v
  Push Image to Docker Hub
        |
        v
  Update Helm Chart Image Tag
        |
        v
  Commit Changes to GitHub
        |
        v
      Argo CD
        |
        v
    Amazon EKS
        |
        v
 Kubernetes Deployment
        |
        v
  Go Web Application
```

## Key Implementations

### 1. Containerization with Docker

- Created a multi-stage Dockerfile to build and package the Go application.
- Used a lightweight Distroless base image for the runtime stage.
- Built and pushed the application image to Docker Hub.

### 2. Kubernetes Deployment on Amazon EKS

- Created an Amazon EKS cluster using eksctl.
- Deployed the application using Kubernetes Deployment and Service manifests.
- Configured NGINX Ingress to route external traffic to the application.
- Exposed the NGINX Ingress Controller through an AWS-provisioned LoadBalancer service for external access.

### 3. Helm

- Created a Helm chart to manage Kubernetes application resources.
- Used `values.yaml` to configure the Docker image repository and tag.
- Used Helm templates for Deployment, Service, and Ingress resources.

### 4. CI/CD with GitHub Actions

- Configured GitHub Actions to automate the application build and test process.
- Added a code quality analysis job using golangci-lint.
- Automated Docker image building and pushing to Docker Hub.
- Updated the image tag in the Helm chart using the GitHub Actions run ID.
- Automated committing and pushing the updated Helm chart to GitHub.

### 5. GitOps with Argo CD

- Installed and configured Argo CD on the EKS cluster.
- Connected Argo CD to the GitHub repository and Helm chart.
- Configured automatic synchronization to apply Git changes to the Kubernetes cluster.
- Enabled continuous delivery of updated application versions.

## Repository Structure

```text
go-web-app-devops/
│
├── .github/
│   └── workflows/
│       └── ci.yaml
│
├── K8s/
│   └── manifests/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
│
├── helm/
│   └── go-web-app-chart/
│       ├── templates/
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── ingress.yaml
│       ├── Chart.yaml
│       └── values.yaml
│
├── static/
├── Dockerfile
├── main.go
├── main_test.go
├── go.mod
└── README.md
```

## Run the Application Locally

Clone the repository:

```bash
git clone https://github.com/kalim-patel/go-web-app-devops.git
cd go-web-app-devops
```

Run the Go application:

```bash
go run main.go
```

Open the application in your browser:

```text
http://localhost:8080/courses
```

## Build and Run Using Docker

Build the Docker image:

```bash
docker build -t kalimpatel/go-web-app:v1 .
```

Run the container:

```bash
docker run -d -p 8080:8080 kalimpatel/go-web-app:v1
```

Open the application at `http://localhost:8080/courses`.

## GitHub Actions Configuration

The GitHub Actions workflow uses repository secrets for Docker Hub authentication and GitHub access:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `TOKEN`

These credentials are stored securely in GitHub repository settings and are not included in the source code.