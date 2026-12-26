# Wisecow Application — DevOps CI/CD Deployment

## Project Overview

This project demonstrates the containerization and deployment of the Wisecow application using Docker and Kubernetes, with an automated CI/CD pipeline built using GitHub Actions.

The application is deployed with multiple replicas, exposed through a Kubernetes Service and Ingress, and secured using TLS. GitHub Actions automates Docker image building, publishing, and Kubernetes deployment.

## Architecture

```text
Developer
   |
   | Git Push (main)
   v
GitHub Repository
   |
   v
GitHub Actions CI/CD
   |
   | Build Multi-Architecture Image
   | (AMD64 + ARM64)
   v
Docker Hub
   |
   | Image Pull
   v
Kubernetes Cluster
   |
   |-- Wisecow Deployment (2 Replicas)
   |
   |-- Kubernetes Service (Port 4499)
   |
   |-- NGINX Ingress Controller
   |
   |-- TLS / HTTPS
   v
Wisecow Application
```

## Technologies Used

- Docker
- Docker Buildx
- Kubernetes
- GitHub Actions
- Docker Hub
- NGINX Ingress Controller
- TLS / HTTPS
- Bash Shell Scripting
- YAML

## Project Requirements

- Containerize the Wisecow application using Docker.
- Deploy the application in Kubernetes.
- Expose the application using a Kubernetes Service.
- Configure GitHub Actions for automated Docker image builds.
- Push Docker images to Docker Hub.
- Automate Kubernetes deployment through a self-hosted GitHub Actions runner.
- Enable secure TLS communication through Kubernetes Ingress.

## Docker Image

Docker Hub Repository:

https://hub.docker.com/r/vairavank87/wisecow

Multi-architecture support:

- linux/amd64
- linux/arm64

## CI/CD Pipeline

The GitHub Actions workflow automates the following steps:

1. Trigger the workflow when code is pushed to the `main` branch.
2. Checkout the source code.
3. Configure QEMU and Docker Buildx.
4. Authenticate with Docker Hub using GitHub Secrets.
5. Build multi-architecture Docker images.
6. Push `latest` and commit-specific image tags to Docker Hub.
7. Execute the deployment job using a self-hosted runner.
8. Update the Kubernetes Deployment image.
9. Verify the Kubernetes rollout status.

## Kubernetes Deployment

The application is deployed with two replicas to provide availability.

| Component | Configuration |
|---|---|
| Deployment | `wisecow` |
| Replicas | 2 |
| Container Port | 4499 |
| Service | NodePort |
| Service Port | 4499 |
| NodePort | 30153 |
| Ingress | `wisecow-ingress` |
| Ingress Host | `wisecow.local` |
| TLS | Enabled |

## TLS Configuration

The application is exposed securely through an NGINX Ingress Controller using HTTPS.

TLS certificates are configured through a Kubernetes TLS Secret.

## Verification

The deployment was verified using the following Kubernetes commands:

```bash
kubectl get deployment wisecow
kubectl get pods
kubectl get svc wisecow
kubectl get ingress
kubectl rollout status deployment/wisecow
```

### Verified Results

- GitHub Actions multi-architecture build completed successfully.
- Docker image publishing completed successfully.
- Self-hosted runner successfully executed the deployment job.
- Kubernetes deployment reached `2/2` available replicas.
- Both Wisecow pods reached `Running` status.
- Application Service and Ingress were configured.
- TLS-enabled HTTPS access was tested locally.

## Repository Structure

```text
wisecow/
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Dockerfile
├── wisecow.sh
├── README.md
└── LICENSE
```

## GitHub Repository

https://github.com/vairavankolanchinathanvairavan-ux/wisecow

## Docker Hub

https://hub.docker.com/r/vairavank87/wisecow

## Conclusion

This project demonstrates an end-to-end DevOps workflow using Docker, Kubernetes, and GitHub Actions. It automates multi-architecture image builds, image publishing, and Kubernetes deployment while providing application availability through replicas and secure communication through TLS-enabled Ingress.


