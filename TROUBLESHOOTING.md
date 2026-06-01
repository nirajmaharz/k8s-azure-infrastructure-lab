## Troubleshooting

### Check pod status
```bash
kubectl get pods -n logging
kubectl get pods -n monitoring
```

### Describe a failing pod
```bash
kubectl describe pod <pod-name> -n logging
kubectl describe pod <pod-name> -n monitoring
```

### View pod logs
```bash
kubectl logs <pod-name> -n logging
kubectl logs <pod-name> -n monitoring
```

### Check node resource usage
```bash
kubectl describe nodes | grep -A 5 "Allocated resources"
```

### Check persistent volumes
```bash
kubectl get pvc -n logging
kubectl get pv
```

### Pod stuck in Pending
```bash
# Check events for scheduling errors
kubectl describe pod <pod-name> -n logging | grep -A 10 Events

# Common fixes
# 1. Insufficient CPU/memory — resize VM or reduce resource requests
# 2. No StorageClass — install local-path provisioner
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml

# 3. Control plane taint blocking scheduling
kubectl taint nodes control node-role.kubernetes.io/control-plane:NoSchedule-
```

### Pod OOMKilled
```bash
# Increase memory limits during helm install
--set resources.limits.memory=1Gi
--set resources.requests.memory=512Mi
```

### Cannot access Kibana or Grafana
```bash
# Verify NodePort services
kubectl get svc -n logging
kubectl get svc -n monitoring

# Verify NSG rules are open
az network nsg rule list --resource-group k8s-rg --nsg-name k8s-nsg --output table
```

### Kibana no data
```bash
# Check Filebeat pods are running
kubectl get pods -n logging -l app=filebeat

# Check Filebeat logs
kubectl logs <filebeat-pod-name> -n logging
```

### Grafana dashboards empty
```bash
# Check Prometheus is scraping targets
# Open Grafana -> Explore -> Select Prometheus datasource
# Run query: up
# All targets should return 1
```

### Reset everything
```bash
helm uninstall elasticsearch kibana logstash filebeat metricbeat -n logging
helm uninstall monitoring -n monitoring
kubectl delete pvc --all -n logging
kubectl delete namespace logging
kubectl create namespace logging
```