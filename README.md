````markdown
# Kubernetes Infrastructure Automation on Azure

End-to-end infrastructure automation project deploying a multi-node Kubernetes cluster on Azure using Ansible and Kubespray, with a full observability stack including ELK and Prometheus/Grafana.

## Architecture

```
Local Machine (Ubuntu)
│
└── Ansible
    ├── create_vms.yml        # Provisions Azure infrastructure
    ├── shutdown.yml          # Auto shutdown cron job
    └── kubespray/            # Kubernetes cluster deployment
        │
        └── Kubernetes Cluster
            ├── control-plane (Standard_D4as_v4 - 4 vCPU, 16GB)
            └── worker-node   (Standard_D2ds_v4 - 2 vCPU, 8GB)
                │
                ├── Logging Namespace
                │   ├── Elasticsearch      # Log storage
                │   ├── Logstash           # Log ingestion
                │   ├── Kibana             # Log visualization
                │   ├── Filebeat           # Pod log collection (DaemonSet)
                │   └── Metricbeat         # System metrics collection (DaemonSet)
                │
                └── Monitoring Namespace
                    ├── Prometheus         # Kubernetes metrics scraping
                    └── Grafana            # Metrics dashboards and alerting
```

## Stack

- **Cloud:** Microsoft Azure (westus2)
- **IaC:** Ansible, Azure Collection
- **Cluster:** Kubernetes v1.30.6 (Kubespray)
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **Log Collection:** Filebeat, Metricbeat (DaemonSet)
- **Monitoring:** Prometheus, Grafana

## Prerequisites

- Ansible installed
- Azure CLI installed and authenticated (`az login`)
- SSH key pair at `~/.ssh/id_rsa`

---

## Documentation

- 📖 [Deployment Guide](DEPLOYMENT.md) — Step-by-step installation and configuration
- 🔧 [Troubleshooting](TROUBLESHOOTING.md) — Common issues and fixes

---

## Infrastructure Summary

| Resource | Details |
|----------|---------|
| Location | West US 2 |
| Resource Group | k8s-rg |
| VNet | k8s-vnet (10.0.0.0/16) |
| Subnet | k8s-subnet (10.0.1.0/24) |
| Control Plane | Standard_D4as_v4 (4 vCPU, 16GB) |
| Worker Node | Standard_D2ds_v4 (2 vCPU, 8GB) |
| OS | Ubuntu 22.04 LTS |
| Kubernetes | v1.30.6 |

## Stack Summary

| Component | Namespace | Purpose |
|-----------|-----------|---------|
| Elasticsearch | logging | Log storage and search |
| Logstash | logging | Log ingestion and parsing |
| Kibana | logging | Log visualization and exploration |
| Filebeat | logging | Pod log collection (DaemonSet) |
| Metricbeat | logging | System metrics collection (DaemonSet) |
| Prometheus | monitoring | Kubernetes metrics scraping |
| Grafana | monitoring | Metrics dashboards and alerting |
````

Make sure your files are named exactly `DEPLOYMENT.md` and `TROUBLESHOOTING.md` in the same repo for the links to work.