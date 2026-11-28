# Cloud-Native AI Application on Amazon EKS & ECR

End-to-end containerized Python Flask application deployed on **Amazon EKS** using **Amazon ECR** and exposed externally via an **AWS LoadBalancer** Service.

## Deployment Flow
`Python (Flask) → Docker → Amazon ECR → Amazon EKS (2 Replicas) → AWS LoadBalancer → User`

## Quick Start
1. **Build & Push to Amazon ECR:**
   ```bash
   docker build -t ai-app:latest .
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
   docker tag ai-app:latest <ACCOUNT_ID>://
   docker push <ACCOUNT_ID>://
   ```
2. **Deploy to Amazon EKS:**
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name ai-cluster
   kubectl apply -f deployment.yaml
   kubectl get svc ai-app-service
   ```
