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
```

## 🎯 Key Components

1. **Cluster Creation**: Supports vcluster with custom CNI(cilium)
2. **Helm Values**: Store Helm values for deploy application like Prometheus, Grafana, AlertManager, Argo CD, Argo Rollouts
3. **Grafana Dashboard**: Store JSON for deploy dashboard to Grafana
4. **Elastic Operator**: Store YAML file for deploy ES, Kibana, Curator

### Create Kubernetes cluster via vCluster
```bash
vcluster create cluster-1 -f vcluster.yaml
```
