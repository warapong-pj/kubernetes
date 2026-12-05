# Kubernetes Workspace

## Workspace Structure

```
kubernetes/
├── .claude/                      # Claude Code settings & memory
├── .git/                         # Git repository
├── .gitignore                    # Git ignore rules
├── README.md                     # Workspace documentation
├── Makefile                      # Common operations
├── .pre-commit-config.yaml       # Pre-commit hooks
├── kind.yaml                     # Kind cluster config (deleted)
├── vcluster.yaml                 # Vcluster configuration
├── vcluster/                     # Vcluster deployment
│   ├── README.md                 # Syncer config
│   ├── application.yaml          # App deployment
│   ├── clusterpolicy.yaml        # Cluster policies
│   └── values.yaml               # Vcluster values
├── elastic-operator/             # Elasticsearch stack
│   ├── curator.yaml              # Curator config
│   ├── elasticsearch.yaml        # ES deployment
│   └── kibana.yaml               # Kibana deployment
├── grafana-dashboard/            # Grafana dashboards
│   ├── pod.json
│   └── node.json
├── actions-runner/               # GitHub Actions Runner
│   └── runnerdeployment.yaml
└── helm-values/                  # Helm chart values (24 files)
    ├── README.md                 # Installation instructions
    ├── values-argo-cd.yaml       # Argo CD
    ├── values-argo-rollouts.yaml # Argo Rollouts
    ├── values-alertmanager.yaml  # AlertManager
    ├── values-actions-runner-controller.yaml # Actions Runner Controller
    ├── values-cert-manager.yaml  # Cert Manager
    ├── values-cilium.yaml        # Cilium CNI
    ├── values-filebeat.yaml      # Filebeat
    ├── values-fluent-bit.yaml    # Fluent Bit
    ├── values-gatekeeper.yaml    # Gatekeeper
    ├── values-ingress-nginx.yaml # Ingress Nginx
    ├── values-loki.yaml          # Loki
    ├── values-logstash.yaml      # Logstash
    ├── values-metrics-server.yaml # Metrics Server
    ├── values-opensearch.yaml    # OpenSearch
    ├── values-prometheus.yaml    # Prometheus
    ├── values-promtail.yaml      # Promtail
    ├── secrets-store-csi-driver.yaml # Secrets Store CSI
    ├── values-chaos-mesh.yaml    # Chaos Mesh
    └── values-vault.yaml         # Vault

## 🎯 Key Components

1. **Cluster Creation**: Supports vcluster and kind clusters with custom CNI (cilium/calico)
2. **Monitoring Stack**: Prometheus, Grafana, AlertManager, Loki, Fluent-bit, Filebeat
3. **GitOps**: Argo CD, Argo Rollouts
4. **Security**: Cert-Manager, Vault, Gatekeeper, Secrets Store CSI
5. **Network**: Cilium CNI, Ingress Nginx
6. **Testing**: Chaos Mesh
7. **CI/CD**: GitHub Actions Runner Controller
8. **Logging**: OpenSearch, Logstash, Promtail
9. **Elasticsearch Stack**: ES, Kibana, Curator

## 📝 Installation

### VCluster Setup
```bash
# Provision vcluster
1. vcluster create vc1 --connect=false --distro k8s --values vcluster/values.yaml
2. helm install argo-cd argo/argo-cd --values ./helm-values/values-argo-cd.yaml --create-namespace --namespace mgmt --version 7.4.7
3. kubectl -n mgmt get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
4. helm install kyverno kyverno/kyverno --namespace mgmt --version 3.2.6
5. kubectl apply -f vcluster/clusterpolicy.yaml
```

### Kind Setup
```bash
# See kind.yaml for vcluster with custom CNI configuration
```

### Helm Charts Installation
```bash
# install cilium
1. helm repo add cilium https://helm.cilium.io/
2. helm install cilium cilium/cilium --values values-cilium.yaml --namespace kube-system --version 1.20.1

# install argo cd and argo rollouts
1. helm repo add argo https://argoproj.github.io/argo-helm
2. helm install argo-cd argo/argo-cd --values values-argo-cd.yaml --namespace mgmt --version 9.1.0
3. helm install argo-rollouts argo/argo-rollouts --values values-argo-rollouts.yaml --namespace mgmt --version 2.40.5
4. kubectl rollout restart deployment argo-cd-argocd-server -n mgmt

# install metrics-server
1. helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
2. helm install metrics-server metrics-server/metrics-server --values values-metrics-server.yaml --namespace kube-system --version 3.12.2

# install node-exporter, kube-state-metrics and prometheus
1. helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
2. helm install node-exporter prometheus-community/prometheus-node-exporter --namespace mgmt --version 4.49.1
3. helm install kube-state-metrics prometheus-community/kube-state-metrics --namespace mgmt --version 6.4.1
4. helm install prometheus prometheus-community/prometheus --values values-prometheus.yaml --namespace mgmt --version 27.44.1
5. helm repo add grafana https://grafana.github.io/helm-charts
6. helm install grafana grafana/grafana --values values-grafana.yaml --namespace mgmt --version 10.1.4

# install alertmanager
1. helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
2. helm install alertmanager prometheus-community/alertmanager --values values-alertmanager.yaml --namespace mgmt --version 1.5.0

# install fluent-bit and opensearch
1. helm repo add opensearch-project-helm-charts https://opensearch-project.github.io/helm-charts
2. helm install opensearch opensearch-project-helm-charts/opensearch --values values-opensearch.yaml --namespace mgmt --version 2.16.1
3. helm install opensearch-dashboards opensearch-project-helm-charts/opensearch-dashboards --namespace mgmt --version 2.14.0
4. helm repo add fluent https://fluent.github.io/helm-charts
5. helm install fluent-bit fluent/fluent-bit --values values-fluent-bit.yaml --namespace mgmt --version 0.39.1

# install filebeat and logstash
1. helm install filebeat elastic/filebeat --values ./values-filebeat.yaml --namespace mgmt --version 8.5.1
2. helm install logstash elastic/logstash --values ./values-logstash.yaml --namespace mgmt --version 8.5.1

# install promtail and loki
1. helm repo add grafana https://grafana.github.io/helm-charts
2. helm install loki grafana/loki --values values-loki.yaml --namespace mgmt --version 6.44.0
3. helm install promtail grafana/promtail --values values-promtail.yaml --namespace mgmt --version 6.17.0
4. helm install grafana grafana/grafana --values values-grafana.yaml --namespace mgmt --version 9.2.10

# install vault and secret store csi driver
1. helm repo add hashicorp https://helm.releases.hashicorp.com
2. helm install vault hashicorp/vault --values values-vault.yaml --namespace mgmt --version 0.28.1
3. helm repo add secret-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
4. helm install secrets-store-csi-driver secret-store-csi-driver/secrets-store-csi-driver --values values-secrets-store-csi-driver.yaml --namespace mgmt --version 1.4.6

# install gatekeeper
1. helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
2. helm install gatekeeper gatekeeper/gatekeeper --values values-gatekeeper.yaml --namespace gatekeeper-system --version 3.13.0
### policy library
- https://open-policy-agent.github.io/gatekeeper-library/website/

# install kyverno
1. helm repo add kyverno https://kyverno.github.io/kyverno/
2. helm install kyverno kyverno/kyverno --namespace mgmt --version 3.2.6
### policy library
- https://main.kyverno.io/policies/

# install actions-runner-controller
1. helm repo add cert-manager https://charts.jetstack.io
2. helm install cert-manager cert-manager/cert-manager --values values-cert-manager.yaml --namespace arc-systems --version v1.20.3
3. generate personal access token by grant permission `repo`
4. helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller
5. kubectl create secret generic controller-manager -n mgmt --from-literal=github_token=<GITHUB_PERSONAL_TOKEN>
6. helm install actions-runner-controller actions-runner-controller/actions-runner-controller --values values-actions-runner-controller.yaml --namespace mgmt --version 0.23.4

# install chaos mesh
1. helm repo add chaos-mesh https://charts.chaos-mesh.org
2. helm install chaos-mesh chaos-mesh/chaos-mesh --values values-chaos-mesh.yaml --namespace mgmt --version 2.5.2

# install ingress nginx
1. helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
2. helm install ingress-nginx ingress-nginx/ingress-nginx --values values-ingress-nginx.yaml --version 4.8.2
```

## 🔧 Makefile

Common operations for Kubernetes workspace deployment and management.

## ⚠️ Notes

- When using Docker driver with vCluster, private nodes mode is automatically enabled
- MUST define worker nodes in experimental.docker.nodes (without nodes, kubectl get nodes returns empty)
- Without CNI plugin, pods will be stuck in Pending state
- IMPORTANT: Install CNI plugin (Cilium/Calico) IMMEDIATELY after cluster creation
- Check pod CIDR: `kubectl cluster-info dump | grep -m 1 cluster-cidr`

## 📚 Resources

- [vcluster documentation](https://www.vcluster.com/)
- [Helm Charts Repository](https://helm.sh/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)