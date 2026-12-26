### how to install kind tool ###
1- curl -fL --retry 2 \
  --connect-timeout 15 \
  --max-time 180 \
  -o kind \
  https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-amd64

2-  chmod +x kind & sudo install -m 0755 kind /usr/local/bin/kind
3-  kind --version

##### curl test ####
kubectl run curl-test \
  -n monitoring \
  --rm -it \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -sS http://backend.three-tier-dev.svc.cluster.local:8080/metrics

#### install otel collector ####
helm upgrade --install otel-collector \
  open-telemetry/opentelemetry-collector \
  -n monitoring \
  -f values/otel-collector-config.yaml

##### install prometheus helm #####
helm upgrade --install prometheus \
  prometheus-community/prometheus \
  -n monitoring \
  -f values/prometheus.yaml


###### argocd #####
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

helm install argocd argo/argo-cd \\n  --namespace argocd \\n  --create-namespace
