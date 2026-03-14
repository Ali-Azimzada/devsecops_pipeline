## DevSecOps CI/CD Pipeline

This repository demonstrates a simple **DevSecOps pipeline** built with GitLab CI.  
The pipeline installs dependencies, performs security scanning, builds a Docker image, and deploys the application to a Kubernetes cluster.

Pipeline stages:

- **Install** – installs Node.js dependencies using `npm ci`
- **SAST & SCA** – runs security scans using **Snyk**
- **Docker** – builds and pushes the Docker image to DockerHub
- **Deploy** – deploys the application to Kubernetes using `kubectl`

The Docker image is tagged with the commit SHA and also pushed with the `latest` tag.
Deployment manifests are located in the `k8s/` directory.
