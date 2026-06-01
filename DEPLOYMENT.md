```markdown
# Kubernetes Infrastructure Automation on Azure
## Full Observability Stack with ELK and Prometheus/Grafana

This project demonstrates end-to-end infrastructure automation on Azure using Ansible and Kubespray to deploy a multi-node Kubernetes cluster with a full observability stack including ELK (Elasticsearch, Logstash, Kibana) for log aggregation and Prometheus/Grafana for metrics monitoring.
```
---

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
                │   ├── Elasticsearch
                │   ├── Logstash
                │   └── Kibana
                └── Monitoring Namespace
                    ├── Prometheus
                    └── Grafana
```

---

## Prerequisites

- Ubuntu machine with Ansible installed
- Azure CLI installed and authenticated
- SSH key pair at `~/.ssh/id_rsa`
- Azure subscription

---

## Step 1: Install Ansible and Azure CLI

Ansible is the automation engine used to provision Azure infrastructure and configure the Kubernetes cluster. Azure CLI is needed to authenticate to Azure.

```bash
# Install Ansible
sudo apt update
sudo apt install ansible -y

# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Install Azure Ansible collection
ansible-galaxy collection install azure.azcollection

# Install Azure Python dependencies
pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt

# Login to Azure
az login --use-device-code
```

---

## Step 2: Provision Azure Infrastructure with Ansible

Instead of manually creating resources through the Azure portal, we use Ansible to provision everything as code. This ensures reproducibility and follows IaC best practices.

The playbook creates:
- Resource group
- Virtual network and subnet
- Network Security Group (NSG) with SSH rule
- NICs for both VMs
- Two Ubuntu 22.04 VMs

```yaml
# create_vms.yml
- name: Create Azure VMs
  hosts: localhost
  connection: local
  tasks:
    - name: Create resource group
      azure_rm_resourcegroup:
        name: k8s-rg
        location: westus2

    - name: Create virtual network
      azure_rm_virtualnetwork:
        resource_group: k8s-rg
        name: k8s-vnet
        address_prefixes: "10.0.0.0/16"
        location: westus2

    - name: Add subnet
      azure_rm_subnet:
        resource_group: k8s-rg
        name: k8s-subnet
        address_prefix: "10.0.1.0/24"
        virtual_network: k8s-vnet

    - name: Create NSG
      azure_rm_securitygroup:
        resource_group: k8s-rg
        name: k8s-nsg
        location: westus2
        rules:
          - name: SSH
            protocol: Tcp
            destination_port_range: 22
            access: Allow
            priority: 1001
            direction: Inbound

    - name: Create NIC for control plane
      azure_rm_networkinterface:
        resource_group: k8s-rg
        name: controlplane-nic
        location: westus2
        virtual_network: k8s-vnet
        subnet_name: k8s-subnet
        security_group: k8s-nsg

    - name: Create control plane VM
      azure_rm_virtualmachine:
        resource_group: k8s-rg
        name: control-plane
        location: westus2
        vm_size: Standard_D4as_v4
        admin_username: azureuser
        ssh_password_enabled: false
        ssh_public_keys:
          - path: /home/azureuser/.ssh/authorized_keys
            key_data: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
        network_interfaces: controlplane-nic
        images/image:
          offer: 0001-com-ubuntu-server-jammy
          publisher: Canonical
          sku: 22_04-lts
          version: latest

    - name: Create NIC for worker
      azure_rm_networkinterface:
        resource_group: k8s-rg
        name: worker-nic
        location: westus2
        virtual_network: k8s-vnet
        subnet_name: k8s-subnet
        security_group: k8s-nsg

    - name: Create worker VM
      azure_rm_virtualmachine:
        resource_group: k8s-rg
        name: worker-node
        location: westus2
        vm_size: Standard_D2ds_v4
        admin_username: azureuser
        ssh_password_enabled: false
        ssh_public_keys:
          - path: /home/azureuser/.ssh/authorized_keys
            key_data: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
        network_interfaces: worker-nic
        images/image:
          offer: 0001-com-ubuntu-server-jammy
          publisher: Canonical
          sku: 22_04-lts
          version: latest
```

Run it:
```bash
ansible-playbook create_vms.yml
```

---

## Step 3: Add Public IPs to VMs

By default the VMs only have private IPs inside the VNet. We add public IPs so we can SSH in from our local machine and access services via browser.

```bash
# Create and attach public IP to control plane
az network public-ip create --resource-group k8s-rg --name k8s-pip --sku Standard --allocation-method Static
az network nic ip-config update --resource-group k8s-rg --nic-name controlplane-nic --name default --public-ip-address k8s-pip

# Create and attach public IP to worker
az network public-ip create --resource-group k8s-rg --name worker-pip --sku Standard --allocation-method Static
az network nic ip-config update --resource-group k8s-rg --nic-name worker-nic --name default --public-ip-address worker-pip

# Get IPs
az vm list-ip-addresses --resource-group k8s-rg --output table
```

---

## Step 4: Configure Auto Shutdown

To avoid unnecessary Azure credit consumption, we configure an automatic shutdown cron job on both VMs. Ansible deploys the cron job remotely via SSH.

```yaml
# shutdown.yml
- name: Configure auto shutdown on VMs
  hosts: all
  become: yes
  tasks:
    - name: Schedule auto shutdown after 1 hour
      cron:
        name: "auto shutdown after 1 hour"
        special_time: reboot
        job: "sleep 3600 && shutdown -h now"
```

```ini
# inventory.ini
[all]
control ansible_host=<CONTROL_PLANE_IP> ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_rsa
worker1 ansible_host=<WORKER_IP> ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_rsa
```

```bash
ansible-playbook -i inventory.ini shutdown.yml
```

---

## Step 5: Deploy Kubernetes with Kubespray

Kubespray is an Ansible-based tool for deploying production-ready Kubernetes clusters. It automates the entire cluster setup including networking, DNS, and container runtime.

```bash
# Clone Kubespray
git clone --branch release-2.26 https://github.com/kubernetes-sigs/kubespray.git
cd kubespray
pip install -r requirements.txt

# Create inventory
mkdir -p kubespray/inventory/mycluster
```

Edit `inventory/mycluster/inventory.ini`:
```ini
[all]
control ansible_host=<CONTROL_PLANE_IP> ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_rsa
worker1 ansible_host=<WORKER_IP> ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_rsa

[kube_control_plane]
control

[etcd]
control

[kube_node]
worker1

[k8s_cluster:children]
kube_control_plane
kube_node
```

Test connectivity:
```bash
root@ubuntu:/home/niraz/Desktop/azure/kubespray# ansible all -i inventory/mycluster/inventory.ini -m ping
```

Deploy Kubernetes:
```bash
root@ubuntu:/home/niraz/Desktop/azure/kubespray# ansible-playbook -i inventory/mycluster/inventory.ini cluster.yml -b
```

Configure kubectl on control plane:

First, ssh into the control plan and run the below commands.
```bash
root@ubuntu# ssh -i ~/.ssh/id_rsa azureuser@<CONTROL-PLANE-PUBLIC-IP>
```

```bash
azureuser@control:~$ mkdir -p $HOME/.kube
azureuser@control:~$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
azureuser@control:~$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
azureuser@control:~$ kubectl get nodes
```

---

## Step 6: Install Local Path Provisioner

Kubernetes pods that need persistent storage require a StorageClass. The local-path provisioner enables dynamic provisioning of persistent volumes on the nodes.

```bash
azureuser@control:~$ kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
azureuser@control:~$ kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
azureuser@control:~$ kubectl get storageclass
```

---

## Step 7: Install Helm

Helm is the package manager for Kubernetes. It simplifies deploying complex applications like ELK and Prometheus/Grafana using pre-built charts.

```bash
azureuser@control:~$ curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
azureuser@control:~$ helm version
```

---

## Step 8: Deploy ELK Stack

The ELK stack provides centralized log aggregation. Elasticsearch stores logs, Logstash ingests and parses them, and Kibana provides a visualization interface.

```bash
# Add Elastic helm repo
azureuser@control:~$ helm repo add elastic https://helm.elastic.co
azureuser@control:~$ helm repo update

# Install Elasticsearch
azureuser@control:~$ helm install elasticsearch elastic/elasticsearch \
  --namespace logging \
  --create-namespace \
  --set replicas=1 \
  --set minimumMasterNodes=1 \
  --set resources.requests.cpu=500m \
  --set resources.limits.cpu=1000m \
  --set resources.requests.memory=1Gi \
  --set resources.limits.memory=2Gi \
  --set esJavaOpts="-Xmx1g -Xms1g"

# Install Kibana
azureuser@control:~$ helm install kibana elastic/kibana \
  --namespace logging \
  --set resources.requests.cpu=200m \
  --set resources.limits.cpu=500m \
  --set resources.requests.memory=512Mi \
  --set resources.limits.memory=1Gi

# Install Logstash
azureuser@control:~$ helm install logstash elastic/logstash \
  --namespace logging \
  --set resources.requests.cpu=200m \
  --set resources.limits.cpu=500m \
  --set resources.requests.memory=512Mi \
  --set resources.limits.memory=1Gi \
  --set logstashJavaOpts="-Xmx512m -Xms512m"
```

Verify:
```bash
azureuser@control:~$ kubectl get pods -n logging
```
![alt text](images/image-5.png)

---

## Step 9: Expose Kibana via NodePort

By default Kubernetes services are only accessible inside the cluster. We expose Kibana on a fixed NodePort so it's accessible via the VM's public IP from a browser.

```bash
# Expose Kibana on port 30001
azureuser@control:~$ kubectl patch svc kibana-kibana -n logging -p '{"spec": {"type": "NodePort", "ports": [{"port": 5601, "targetPort": 5601, "nodePort": 30001}]}}'

# Open port in Azure NSG
azureuser@control:~$ az network nsg rule create \
  --resource-group k8s-rg \
  --nsg-name k8s-nsg \
  --name Kibana \
  --protocol Tcp \
  --destination-port-range 30001 \
  --access Allow \
  --priority 1002

# Get Kibana password
azureuser@control:~$ kubectl get secrets --namespace=logging elasticsearch-master-credentials -ojsonpath='{.data.password}' | base64 -d
```

Access Kibana at: `http://<CONTROL_PLANE_IP>:30001`
- Username: `elastic`
- Password: output from above command

![alt text](images/Kibana.png)

## Step 10: Install Filebeat

Filebeat is a lightweight log shipper that runs on each Kubernetes node, collecting logs from all pods and shipping them to Elasticsearch. Without Filebeat, Kibana has no log data to display.

```bash
azureuser@control:~$ helm install filebeat elastic/filebeat \
  --namespace logging \
  --set resources.requests.cpu=100m \
  --set resources.limits.cpu=200m \
  --set resources.requests.memory=128Mi \
  --set resources.limits.memory=256Mi
```

Verify:
```bash
azureuser@control:~$ kubectl get pods -n logging -w
```

All Filebeat pods should show `Running`, one per node.

---

## Step 11: Configure Kibana Data View

Filebeat uses data streams instead of traditional indices in newer versions. We create a data view in Kibana to query and visualize the logs.

1. Open `http://<CONTROL_PLANE_IP>:30001`
2. Click hamburger menu → **Stack Management** → **Data Views**
3. Click **Create data view**
4. Name: `filebeat`
5. Index pattern: `filebeat-*`
6. Timestamp field: `@timestamp`
7. Click **Save data view to Kibana**

Then go to **Discover** and select the `filebeat` data view, We should see real pod logs flowing in from across the cluster.

![alt text](images/image-4.png)



## Step 12: Install Metricbeat

Metricbeat collects system-level metrics from all Kubernetes nodes including CPU, memory, disk, and network usage. It runs as a DaemonSet one pod per node, automatically collecting metrics from both the control plane and worker node.

```bash
azureuser@control:~$ helm install metricbeat elastic/metricbeat \
  --namespace logging \
  --set resources.requests.cpu=100m \
  --set resources.limits.cpu=200m \
  --set resources.requests.memory=128Mi \
  --set resources.limits.memory=256Mi
```

Verify, we should see one Metricbeat pod per node:
```bash
azureuser@control:~$ kubectl get pods -n logging -w
```

---

## Step 13: Configure Metricbeat Data View in Kibana

Create a data view so Kibana can query Metricbeat metrics.

1. Open `http://<CONTROL_PLANE_IP>:30001`
2. Click hamburger menu → **Stack Management** → **Data Views**
3. Click **Create data view**
4. Name: `metricbeat`
5. Index pattern: `metricbeat-*`
6. Timestamp field: `@timestamp`
7. Click **Save data view to Kibana**

Then go to **Discover** → select `metricbeat` data view to see raw system metrics from both nodes.

---

## Step 14: Load Metricbeat Dashboards

Import the pre-built Metricbeat dashboards into Kibana for visualizing system metrics.

```bash
kubectl exec -it $(kubectl get pods -n logging -l app=metricbeat -o jsonpath='{.items[0].metadata.name}') -n logging -- metricbeat setup --dashboards
```

Then in Kibana:
1. Go to hamburger menu → **Dashboards**
2. Search for `metricbeat`
3. Open **[Metricbeat System] Overview ECS** to see:
   - CPU usage per node
   - Memory usage per node
   - Disk I/O
   - Network traffic
   - System load

Both control plane and worker node metrics are visible since Metricbeat runs on each node as a DaemonSet.

---

## Step 15: Deploy Prometheus and Grafana

Prometheus scrapes cluster metrics from Kubernetes nodes and pods. Grafana visualizes those metrics with pre-built dashboards for real-time infrastructure monitoring.

```bash
azureuser@control:~$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
azureuser@control:~$ helm repo update

azureuser@control:~$ helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.resources.requests.cpu=200m \
  --set prometheus.prometheusSpec.resources.limits.cpu=500m \
  --set grafana.resources.requests.cpu=100m \
  --set grafana.resources.limits.cpu=300m \
  --set alertmanager.alertmanagerSpec.resources.requests.cpu=50m \
  --set alertmanager.alertmanagerSpec.resources.limits.cpu=100m

# Verify
azureuser@control:~$ kubectl get pods -n monitoring
```

---

## Step 16: Expose Grafana via NodePort

Same as Kibana — expose Grafana on a fixed NodePort for browser access.

```bash
# Expose Grafana on port 30002
kubectl patch svc monitoring-grafana -n monitoring -p '{"spec": {"type": "NodePort", "ports": [{"port": 80, "targetPort": 3000, "nodePort": 30002}]}}'

# Open port in Azure NSG
az network nsg rule create \
  --resource-group k8s-rg \
  --nsg-name k8s-nsg \
  --name Grafana \
  --protocol Tcp \
  --destination-port-range 30002 \
  --access Allow \
  --priority 1003

# Get Grafana password
kubectl get secret monitoring-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode
```

Access Grafana at: `http://<CONTROL_PLANE_IP>:30002`
- Username: `admin`
- Password: output from above command

---

## Step 17: Verify Grafana Kubernetes Dashboards

Prometheus automatically scrapes metrics from all Kubernetes nodes and pods. Grafana comes pre-loaded with Kubernetes dashboards that visualize this data in real time.

1. Open `http://<CONTROL_PLANE_IP>:30002`
2. Click hamburger menu → **Dashboards**
3. Open the following dashboards and select values from the dropdowns:
   - **Kubernetes / Compute Resources / Cluster** - overall cluster CPU and memory
   - **Kubernetes / Compute Resources / Node** - per node metrics
   - **Kubernetes / Compute Resources / Pod** - per pod metrics
   - **Kubernetes / Compute Resources / Namespace** - per namespace breakdown

All dashboards show real-time metrics collected by Prometheus from the cluster.

Kubernetes / Compute Resources / Cluster
![alt text](images/Grafana-1.png)

Kubernetes / Compute Resources / Node (Pods)
![alt text](images/image.png)

Kubernetes / Compute Resources / Pod
![alt text](images/image-1.png)

Kubernetes / Compute Resources / Namespace
![alt text](images/image-2.png)

![alt text](image-6.png)


## Final Verification

```bash
# Check all pods are running
kubectl get pods -n logging
kubectl get pods -n monitoring

```

![alt text](images/image-3.png)

---

## Project Summary

This project demonstrates end-to-end infrastructure automation on Azure, provisioning cloud infrastructure with Ansible, deploying a multi-node Kubernetes cluster with Kubespray, and running a full observability stack for both log aggregation and metrics monitoring.

| What | How |
|------|-----|
| Infrastructure provisioning | Ansible + Azure collection |
| VM configuration | Ansible playbooks |
| Kubernetes cluster | Kubespray (v1.30.6) |
| Log aggregation | ELK Stack (Elasticsearch, Logstash, Kibana) |
| Log collection | Filebeat (DaemonSet — one pod per node) |
| System metrics | Metricbeat (DaemonSet — one pod per node) |
| Cluster metrics | Prometheus + Grafana |
| Access | NodePort services exposed via Azure NSG rules |

---

