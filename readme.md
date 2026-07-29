# Kubernetes Observability Platform

> A production-grade Site Reliability Engineering monitoring stack provisioned entirely with Terraform and deployed on Kubernetes. Combines infrastructure automation, container orchestration, metrics collection, and real-time visualization into a single deployable system.

---

![Grafana Dashboard](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image51.png)

---

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Infrastructure as Code | Terraform | Provision AWS VPC, subnets, EC2 nodes |
| Cloud Provider | AWS (EC2, VPC, IAM) | Compute and networking |
| Container Runtime | containerd | Low-level container execution |
| Orchestration | Kubernetes 1.32 | Workload scheduling and management |
| Networking (CNI) | Calico | Pod-to-pod and cross-node networking |
| Package Management | Helm 3 | Kubernetes application lifecycle |
| Metrics Collection | Prometheus | Time-series metrics scraping |
| Alerting | Prometheus Alerting Rules | Production-grade SRE alert definitions |
| Visualization | Grafana | Real-time dashboards and data exploration |
| Demo Application | React (containerized) | End-to-end workload validation |

---

## Architecture Overview

```
AWS Region: us-east-1
└── VPC (10.0.0.0/16)
    ├── Public Subnet 1 (10.0.1.0/24) — AZ-a
    │   └── EC2: Kubernetes Master (Control Plane)
    │       ├── kube-apiserver
    │       ├── kube-scheduler
    │       ├── kube-controller-manager
    │       ├── etcd
    │       ├── Prometheus (via Helm)  :9090
    │       └── Grafana    (via Helm)  :3000
    │
    └── Public Subnet 2 (10.0.2.0/24) — AZ-b
        ├── EC2: Kubernetes Worker Node 0
        └── EC2: Kubernetes Worker Node 1
            └── React Application Pod  :1233

All nodes: t2.medium | Amazon Linux 2 AMI | Calico CNI
Internet Gateway → Route Table → Public Subnets
Security Group: open ingress/egress (lab configuration)
```

---

## Infrastructure Components

Terraform provisions the following AWS resources across two modules:

**VPC Module**

- Custom VPC with DNS resolution and hostname support enabled
- Internet Gateway for public internet access
- Two public subnets across separate availability zones
- Public route table with a default `0.0.0.0/0` route
- Security group permitting all inbound and outbound traffic (scoped for lab use)

**Compute Module**

- 1 Kubernetes Master node — `t2.medium`, Amazon Linux 2 (via SSM parameter)
- 2 Kubernetes Worker nodes — `t2.medium`, Amazon Linux 2
- EC2 Key Pair provisioned from a local SSH public key
- All instances assigned public IP addresses for direct access

**Outputs**

```hcl
k8s-master-Public-IP  # Control plane public IP
k8s-node-Public-IP    # List of worker node public IPs
```

---

## Project Structure

```
kubernetes-observability-platform/
├── main.tf                    # Root Terraform configuration
├── variables.tf               # Root variables (region)
├── outputs.tf                 # Terraform output definitions
├── modules/
│   ├── vpc/
│   │   ├── main.tf            # VPC, subnets, IGW, route tables, SG
│   │   ├── variables.tf       # VPC module input variables
│   │   └── outputs.tf         # Subnet IDs, security group ID exports
│   └── compute/
│       ├── main.tf            # EC2 master and worker node resources
│       ├── variables.tf       # Instance type, SSH keys, subnet references
│       └── outputs.tf         # Node public IP outputs
├── kube-config.yml            # kubeadm cluster initialization config
├── react-app-pod.yml          # React app Kubernetes Deployment + Service
├── prometheus.yml             # Prometheus Helm values (persistence disabled)
├── alerting-rules.yml         # Production Prometheus alerting rules (ConfigMap)
├── grafana.yml                # Grafana Helm values (NodePort + credentials)
├── Implementation_steps.md    # Condensed command reference
└── Images/                    # 52 step-by-step screenshots
```

---

## Deployment Guide

### Prerequisites

- AWS account with programmatic access (Access Key + Secret Key)
- Terraform >= 0.15.5 installed on your local Linux/macOS machine
- An SSH key pair generated at `~/.ssh/docker` and `~/.ssh/docker.pub`

---

### Step 1 — Transfer Project Files to Linux Machine

Transfer the project files from your local Windows machine to your Ubuntu/Linux host using `scp`:

```shell
scp -r -v "C:\Users\<YourUser>\kubernetes-observability-platform" administrator@<linux-ip>:/home/administrator/
```

Set correct ownership and permissions after transfer:

```shell
sudo chown -R administrator:administrator /home/administrator/kubernetes-observability-platform
sudo chmod -R u+rwx /home/administrator/kubernetes-observability-platform
```

![File transfer to Linux](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/aa52954a0f3867382ba343528973d727b9a48d82/Images/Image1.png)

---

### Step 2 — Install Terraform

```shell
# Install dependencies
sudo apt update && sudo apt install -y gnupg software-properties-common curl

# Add HashiCorp GPG key
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add HashiCorp repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Terraform
sudo apt update && sudo apt install terraform -y

# Verify
terraform -v
```

![Terraform version verified](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/aa52954a0f3867382ba343528973d727b9a48d82/Images/Image3.png)

---

### Step 3 — Install and Configure AWS CLI

```shell
# Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify installation
aws --version
```

![AWS CLI installed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/aa52954a0f3867382ba343528973d727b9a48d82/Images/Image4.png)

**Create AWS Access Keys**

In the AWS Console, navigate to your account name → Security Credentials → Create Access Key.

![Security credentials](https://github.com/gurpreet2828/jenkins-cicd-terraform-aws/blob/51d4f14a4001b6679c4c4977191cf7a04ea76768/Images/Image50.png)

![Create access key](https://github.com/gurpreet2828/Jenkins-CICD/blob/47b28cca86aff817a0d18ae3a7d99cb69b7591f3/Images/Image51.png)

**Configure CLI with your credentials:**

```shell
aws configure
```

Provide: Access Key ID, Secret Access Key, default region (e.g., `us-east-1`), output format (`json`).

**Validate configuration:**

```shell
aws sts get-caller-identity
```

![AWS identity verified](https://github.com/gurpreet2828/Terraform-Kubernetes/blob/9bc9affe2c6baf0846cd729b516f49e255c59c1e/Images/Image9.png)

---

### Step 4 — Assign Elastic IP to Your Bastion EC2

Allocate an Elastic IP from the EC2 dashboard and associate it with your management EC2 instance to maintain a stable public IP across restarts.

Steps: EC2 Dashboard → Elastic IPs → Allocate → Associate with instance.

![Elastic IP associated](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image20.png)

---

### Step 5 — Provision AWS Infrastructure with Terraform

**Update SSH key paths** before running plan. Edit `modules/compute/variables.tf`:

```hcl
variable "ssh_key_public" {
  default = "~/.ssh/docker.pub"   # Update to your actual path
}
variable "ssh_key_private" {
  default = "~/.ssh/docker"       # Update to your actual path
}
```

![SSH key variable location](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image7.png)

```shell
terraform init      # Download providers and modules
terraform fmt       # Format configuration files
terraform validate  # Validate syntax and configuration
```

![Terraform init completed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image5.png)

![Terraform validate passed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image6.png)

```shell
terraform plan      # Preview infrastructure changes
terraform apply     # Provision infrastructure (confirm with: yes)
```

![Terraform apply output — node IPs](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image9.png)

After apply completes, the master and worker node public IPs are printed as outputs. Verify the provisioned instances in your AWS console:

![EC2 instances in AWS Console](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image10.png)

---

### Step 6 — Connect to the Kubernetes Master Node

```shell
ssh -i ~/.ssh/docker ec2-user@<k8s-master-Public-IP>
```

![Connected to master node](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image11.png)

---

### Step 7 — Configure the Master Node

Run the following on the **master node**:

**System preparation:**

```shell
# Update system packages
sudo yum update -y && sudo yum install -y curl wget git

# Disable swap (required by Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Verify swap is off
free -h
```

![Swap disabled](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image12.png)

**Load kernel modules for containerd:**

```shell
sudo modprobe overlay
sudo modprobe br_netfilter
```

**Configure sysctl for Kubernetes networking:**

```shell
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sudo sysctl --system
```

![sysctl applied](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image13.png)

**Verify kernel modules are loaded:**

```shell
lsmod | grep overlay
lsmod | grep br_netfilter
```

![Modules loaded](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image14.png)

**Install cri-tools:**

```shell
cd ~
curl -LO https://download.opensuse.org/repositories/isv:/kubernetes:/core:/stable:/v1.30/rpm/x86_64/cri-tools-1.30.0-150500.1.1.x86_64.rpm
sudo yum localinstall -y cri-tools-1.30.0-150500.1.1.x86_64.rpm
crictl --version
```

![cri-tools installed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image15.png)

**Install containerd:**

```shell
sudo yum update -y
sudo yum install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl enable containerd --now
sudo systemctl restart containerd
```

![containerd running](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image16.png)

![containerd configuration generated](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image17.png)

![containerd version confirmed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image18.png)

**Add Kubernetes repository and install components:**

```shell
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF
```

![Kubernetes repo configured](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image19.png)

```shell
# Set SELinux to permissive mode
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# Install Kubernetes components
sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

# Enable kubelet
sudo systemctl enable --now kubelet
```

![Kubernetes components installed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image21.png)

---

### Step 8 — Initialize the Kubernetes Cluster

Create the kubeadm configuration file:

```shell
vi kube-config.yml
```

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kubernetesVersion: 1.32.0
kind: ClusterConfiguration
networking:
  podSubnet: 192.168.0.0/16
apiServer:
  extraArgs:
    service-node-port-range: 1024-1233
```

Initialize the cluster:

```shell
sudo kubeadm init --config kube-config.yml --ignore-preflight-errors=all
```

![Cluster initialized](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image22.png)

Configure `kubectl` access:

```shell
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**Check initial node status:**

```shell
kubectl get nodes
```

![Node NotReady before CNI](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image23.png)

**Install Calico CNI:**

```shell
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

![Calico CNI applied](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image24.png)

Wait approximately 2 minutes, then verify the node is Ready:

```shell
kubectl get nodes
```

![Node Ready after Calico](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image25.png)

---

### Step 9 — Join Worker Nodes to the Cluster

On each **worker node**, complete steps 7 through the kubelet installation section.

On the **master node**, generate the join command:

```shell
kubeadm token create --print-join-command
```

Run the output command on each worker node:

```shell
sudo kubeadm join <master-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --ignore-preflight-errors=all
```

![Worker node joined](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image26.png)

Verify all nodes are Ready on the master:

```shell
kubectl get nodes
```

![All nodes Ready](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image28.png)

---

### Step 10 — Deploy the React Application

Apply the React application manifest:

```shell
kubectl create -f react-app-pod.yml
```

![React app created](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image27.png)

Verify the deployment:

```shell
kubectl get pods
kubectl get services
kubectl get pods -o wide
kubectl get deployment
```

![Pods running](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image29.png)

![Services exposed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image30.png)

![Pod placement across nodes](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image31.png)

Test pod connectivity:

```shell
curl <react-app-pod-IP>
```

![Pod responds to curl](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image32.png)

![Deployment confirmed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image33.png)

Access the React app from a browser at port 1233 on any node:

```
http://<master-public-ip>:1233/
http://<worker-node-0-ip>:1233/
http://<worker-node-1-ip>:1233/
```

![React application running in browser](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/19f1cb1fabf04847c82fa00d32ad17c4ccbabc10/Images/Image34.png)

---

### Step 11 — Install Helm

```shell
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

![Helm installed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image35.png)

Grant cluster-admin to the default service account in kube-system:

```shell
kubectl --namespace=kube-system create clusterrolebinding add-on-cluster-admin \
  --clusterrole=cluster-admin \
  --serviceaccount=kube-system:default
```

![ClusterRoleBinding created](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image36.png)

---

### Step 12 — Deploy Alerting Rules (New SRE Feature)

Before installing Prometheus, apply the production alerting rules ConfigMap:

```shell
kubectl apply -f alerting-rules.yml
```

This deploys a `ConfigMap` named `prometheus-alerting-rules` in the `default` namespace. The rules cover four alert groups:

| Group | Alerts |
|---|---|
| `node.alerts` | NodeDown, NodeHighCPUUsage, NodeHighMemoryUsage, NodeDiskPressure, NodeNotReady |
| `pod.alerts` | PodCrashLooping, PodNotReady, PodOOMKilled, PodPendingTooLong, ContainerHighCPUThrottling |
| `cluster.alerts` | KubeAPIServerDown, PVCPending, KubeSchedulerDown, KubeControllerManagerDown, DeploymentReplicasMismatch |
| `prometheus.alerts` | PrometheusTargetMissing, PrometheusConfigReloadFailed |

Verify the ConfigMap is created:

```shell
kubectl get configmap prometheus-alerting-rules -o yaml
```

---

### Step 13 — Install and Configure Prometheus

Add the Prometheus Helm repository:

```shell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

![Helm repo added](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image37.png)

Install Prometheus with the custom values file (which mounts the alerting rules):

```shell
helm install -f prometheus.yml prometheus prometheus-community/prometheus
```

![Prometheus installed](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image38.png)

Verify all Prometheus pods are running:

```shell
kubectl get pods
```

![Prometheus pods running](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image39.png)

Expose Prometheus via NodePort:

```shell
kubectl expose service prometheus-server \
  --type=NodePort \
  --target-port=9090 \
  --name=prometheus-server-np

kubectl get svc
```

![Prometheus NodePort service](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image40.png)

Access the Prometheus UI:

```
http://<node-public-ip>:<nodeport>/query
```

![Prometheus Expression Browser](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image41.png)

**Verify alerting rules are loaded** in the Prometheus UI under Status → Rules.

---

### Step 14 — Install and Configure Grafana

Add the Grafana Helm repository:

```shell
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

![Grafana repo added](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image42.png)

Install Grafana with the custom values file:

```shell
helm install -f grafana.yml grafana grafana/grafana
```

![Grafana Helm install output](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image43.png)

Verify the Grafana pod is running:

```shell
kubectl get pods
```

![Grafana pod running](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image44.png)

Expose Grafana via NodePort:

```shell
kubectl expose service grafana \
  --type=NodePort \
  --target-port=3000 \
  --name=grafana-np

kubectl get svc
```

![Grafana NodePort service](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image45.png)

Access the Grafana login at:

```
http://<node-public-ip>:<nodeport>/login
```

| Credential | Value |
|---|---|
| Username | admin |
| Password | YUDevOps |

![Grafana login page](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image46.png)

Grafana is accessible from all nodes:

![Grafana on worker node](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image47.png)

![Grafana home dashboard](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image48.png)

---

### Step 15 — Configure Prometheus as Grafana Data Source

1. In Grafana, navigate to Connections → Data Sources → Add data source
2. Select **Prometheus**
3. Enter the internal cluster URL:

```
http://prometheus-server.default.svc.cluster.local
```

4. Click **Save & Test**

![Data source configured](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image49.png)

The DNS format `<service-name>.<namespace>.svc.cluster.local` resolves internally within the Kubernetes cluster without exposing Prometheus externally.

---

### Step 16 — Import Grafana Dashboards

Grafana's dashboard marketplace provides pre-built, production-quality dashboards importable by ID.

**Import Dashboard ID 10000** (Kubernetes cluster overview):

1. Create → Import → enter `10000` → Load
2. Select **Prometheus** as data source → Import

**Import Dashboard ID 13770** (Node exporter metrics):

Repeat the above with ID `13770`.

![Dashboard import](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image50.png)

![Populated Grafana dashboards](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image51.png)

**Verify all cluster resources:**

```shell
kubectl get all
```

![All cluster resources](https://github.com/gurpreet2828/Terraform-Kubernetes-Monitoring/blob/17a95c04959781136e71332bdc96f9c1a2659c0e/Images/Image52.png)

---

## Grafana Dashboard Reference

| Dashboard ID | Name | Covers |
|---|---|---|
| 10000 | Kubernetes Cluster Monitoring | Namespace, pod, and node-level metrics |
| 13770 | Node Exporter Full | CPU, memory, disk I/O, network per node |

To locate additional dashboards: [grafana.com/grafana/dashboards](https://grafana.com/grafana/dashboards)

---

## Alerting Rules Reference

The `alerting-rules.yml` file defines 17 production-grade alert rules organized across four groups. All alerts include `severity` and `team` labels for routing, and `runbook` annotations for operational response.

### Alert Severity Matrix

| Alert | Severity | Trigger Condition | Hold Duration |
|---|---|---|---|
| NodeDown | critical | Node unreachable | 2 minutes |
| NodeHighCPUUsage | warning | CPU > 85% | 5 minutes |
| NodeHighMemoryUsage | warning | Memory > 90% | 5 minutes |
| NodeDiskPressure | warning | Disk > 85% | 5 minutes |
| NodeNotReady | critical | Node not in Ready state | 3 minutes |
| PodCrashLooping | critical | >3 restarts in 15 minutes | 5 minutes |
| PodNotReady | warning | Pod not in Ready condition | 5 minutes |
| PodOOMKilled | critical | OOM termination detected | Immediate |
| PodPendingTooLong | warning | Pod stuck in Pending | 10 minutes |
| ContainerHighCPUThrottling | warning | Throttled >80% of cycles | 5 minutes |
| KubeAPIServerDown | critical | API server unreachable | 2 minutes |
| PersistentVolumeClaimPending | warning | PVC stuck in Pending | 10 minutes |
| KubeSchedulerDown | critical | Scheduler unreachable | 5 minutes |
| KubeControllerManagerDown | critical | Controller manager down | 5 minutes |
| DeploymentReplicasMismatch | warning | Desired vs available mismatch | 10 minutes |
| PrometheusTargetMissing | warning | Scrape target down | 5 minutes |
| PrometheusConfigReloadFailed | critical | Config reload failed | 5 minutes |

Apply the alerting rules to your cluster:

```shell
kubectl apply -f alerting-rules.yml
```

Verify rules are loaded in Prometheus:

```
http://<node-ip>:<prometheus-port>/rules
```

---

## Teardown

When finished, destroy all provisioned AWS infrastructure to avoid ongoing costs:

```shell
terraform destroy
```

Terraform will display the destruction plan and prompt for confirmation. Enter `yes` to proceed.

All EC2 instances, subnets, route tables, the internet gateway, security group, and VPC will be removed.

---

## Notes on Production Readiness

This project is structured as a production-adjacent SRE reference. The following configurations are intentionally simplified for the lab environment and should be hardened before production use:

| Configuration | Lab Setting | Production Recommendation |
|---|---|---|
| Security Group | All ports open (0.0.0.0/0) | Restrict to required ports and CIDR ranges |
| Prometheus persistence | Disabled | Enable with a persistent volume |
| Grafana credentials | Default password in plain YAML | Use Kubernetes secrets or a secrets manager |
| Helm service account | cluster-admin on default SA | Create a scoped service account |
| Node count | 2 worker nodes (t2.medium) | Auto-scaling node groups |
| Alertmanager | Not configured | Configure with PagerDuty, Slack, or email routing |

---

## Copyright

Copyright (c) 2025 Kubernetes Observability Platform. All rights reserved.
