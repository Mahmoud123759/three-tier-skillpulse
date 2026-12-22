### how to install kind tool ###
1-curl -fL --retry 2 \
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

####
argocd-gitops-readonly= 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
