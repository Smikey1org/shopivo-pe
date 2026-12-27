# Install Envoy Crd

kubectl apply --server-side --force-conflicts \
  -f https://github.com/envoyproxy/gateway/releases/download/v1.10.1/install.yaml