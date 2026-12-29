

# Cert-Manager CRD for github runners

kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.22.0/cert-manager.yaml

helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller


# Install Helm chart
```bash
helm upgrade --install actions-runner-controller \
  actions-runner-controller/actions-runner-controller \
  --namespace actions-runner-system \
  --create-namespace \
  --set authSecret.create=true \
  --set authSecret.github_token='YOUR_GITHUB_TOKEN' \
  --wait
```

# Check the pod is running or not 
```bash
kubectl get pod -n actions-runner-system
```

# Create deployment
```yaml
# Create the GitHub self hosted runners and configure to run against your repository. 
# Create a runnerdeployment.yaml file and copy the following YAML contents into it:

apiVersion: actions.summerwind.dev/v1alpha1
kind: RunnerDeployment
metadata:
  name: self-hosted-runners
  namespace: actions-runner-system
spec:
  replicas: 1
  template:
    spec:
      repository: smikey1org/shopivo-pe

```

Then apply it 
```bash
kubectl apply -f runnerdeployment.yaml
```