# Kubernetes + GitHub Lab

**Name:** Atif Shehzad
**Roll Number:** 042

## Project Description
This project demonstrates Docker image creation,
Kubernetes deployment and GitHub Actions automation.

## How to Run

docker build -t myweb:1.0 .
kind create cluster --name lab042
kind load docker-image myweb:1.0 --name lab042
kubectl apply -f k8s/
kubectl get nodes
kubectl get pods
kubectl port-forward service/web042 8083:80

## Scaling and Self-Healing

kubectl scale deployment web042 --replicas=4
kubectl get pods
kubectl delete pod POD_NAME
kubectl get pods

## How this would run in the cloud

1. Developer pushes code to GitHub.
2. GitHub stores the project.
3. GitHub Actions builds the Docker image.
4. A container registry stores the image.
5. Cloud Kubernetes (EKS, AKS or GKE) pulls the image.
6. Kubernetes runs three application copies.
7. Users access the website.

## Lab Completion

I created a Docker image, deployed the website
on local Kubernetes, tested scaling and self-healing,
and configured GitHub Actions.

The registry and cloud Kubernetes cluster require
a cloud account.