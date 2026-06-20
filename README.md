# ArgoCD nginx deploy demo

This is a demo project to deploy an nginx app using ArgoCD. The app is deployed in a local k8s cluster (Minikube) using ArgoCD.

## Prerequisites

- Local k8s (Minikube, or similar) installed

## Setup

```bash
# create a namespace for your ArgoCD in your K8s cluster
kubectl create namespace argocd

# install ArgoCD from the preconfigured manifest on ArgoCD official repo
# wait for the ArgoCD pods to be up and running
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml

# install ArgoCD CLI on your local linux machine (version 3.4.4)
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/download/v3.4.4/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/

# confirm ArgoCD CLI is installed correctly and can connect to the ArgoCD server
argocd version

# check the status of the ArgoCD pods
kubectl get pods -n argocd

# get the initial Admin password to login to ArgoCD
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# open up ArgoCD UI to see... take note of the port
# go to User Info | Update Password to change your password
kubectl port-forward -n argocd service/argocd-server <your-argocd-port>:80

# login to the ArgoCD server via CLI
argocd login 127.0.0.1:<your-argocd-port>

# deploy your app using ArgoCD CLI
argocd app create <app-name> \
  --repo <app-repo-url> \
  --path <deploy-path> \
  --dest-server <k8s-server> \
  --dest-namespace <k8s-app-namespace>

# check the status of your deployed app
# you can also check on the ArgoCD UI
argocd app get <app-name>
```

