# SecureShop 🛡️ | DevSecOps Microservices Project

A cost-optimized **DevSecOps reference project** built with:
- **GitLab CI/CD** for pipelines
- **Docker** for microservices
- **Terraform** for infra-as-code
- **AWS ECS + ECR** for container hosting
- **Kubernetes (dev mode)** for local testing
- **DevSecOps tools (LGTM, Trivy, Bandit)** for security scanning

## Architecture
Users Service → Gateway → Orders Service  
Deployed on **AWS ECS Fargate**, registered in **Cloud Map** for service discovery.  
Cost-optimized with **scale-to-zero** ECS tasks and no ALB.

## How to Run Locally
```bash
docker build -t users ./microservices/users
docker run -p 5000:5000 users
