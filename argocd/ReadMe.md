# Download and install argocd cli (for linux)
```bash
curl -sSL -o argocd-linux-amd64 \
https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd-linux-amd64
sudo mv argocd-linux-amd64 /usr/local/bin/argocd
```

# For Mac
```bash
brew install argocd
```


# 4. Install Argo CD Image Updater
Install into the argocd namespace:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/config/install.yaml
```
Verify pod is running:

```bash
kubectl -n argocd get pods 
```

Now create a Kubernetes Secret:

bash
kubectl create secret generic git-creds \
  -n argocd \
  --from-literal=username=YOUR_GITHUB_USERNAME \
  --from-literal=password="$GITHUB_TOKEN" \
  --from-literal=insecure=false

kubectl get secret git-creds -n argocd


kubectl create secret generic dockerhub-secret \
  -n argocd \
  --from-literal=username='YOUR_DOCKERHUB_USERNAME' \
  --from-literal=password='YOUR_DOCKERHUB_ACCESS_TOKEN'



kubectl create configmap argocd-image-updater-config \
  -n argocd \
  --from-literal=registries.conf='
registries:
  - name: Docker Hub
    prefix: docker.io
    api_url: https://registry-1.docker.io
    credentials: pullsecret:argocd/dockerhub-secret
    credsexpire: 10h
' \
  --dry-run=client -o yaml | kubectl apply -f -