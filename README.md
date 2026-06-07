# Project Name:
## kubernetes-kubespray-nexus-lab

README Structure
1. Environment Overview
2. Infrastructure Design
3. Nexus Repository Setup
4. VM Provisioning
5. Hostname Configuration
6. SSH Configuration
7. Ansible User Setup
8. Kubespray Deployer Node
9. Nexus Registry Integration
10. Kubernetes Installation
11. Validation

---
# Step 1 — Environment Overview

## Kubernetes Cluster Deployment with Kubespray and Nexus

This guide describes how to deploy a Kubernetes cluster using Kubespray in a VirtualBox environment while using a local Nexus Repository as the container registry.

### Infrastructure

| Node | Role | IP Address |
|--------|--------|--------|
| Host Machine | Nexus Repository | 192.168.56.1 |
| deployer | Ansible / Kubespray | 192.168.56.10 |
| master1 | Kubernetes Control Plane | 192.168.56.11 |
| worker1 | Kubernetes Worker | 192.168.56.12 |
| worker2 | Kubernetes Worker | 192.168.56.13 |

### Network

Host-Only Network:

```text
192.168.56.0/24
```

Gateway:

```text
None
```

DHCP:

```text
Disabled
```

### Registry

Nexus Repository:

```text
192.168.56.1:5000
```

---

# Step 2 — Hostname Configuration

## Configure Hostnames

Configure the hostname on each VM.

### deployer

```bash
hostnamectl set-hostname deployer
```

### master1

```bash
hostnamectl set-hostname master1
```

### worker1

```bash
hostnamectl set-hostname worker1
```

### worker2

```bash
hostnamectl set-hostname worker2
```

Verify:

```bash
hostname
```
---

# Step 3 — Configure Hosts File

## Configure Name Resolution

Update `/etc/hosts` on all nodes.

```text
192.168.56.1    nexus
192.168.56.10   deployer
192.168.56.11   master1
192.168.56.12   worker1
192.168.56.13   worker2
```

Test:

```bash
ping master1
ping worker1
ping worker2
ping nexus
```

---

# Step 4 - Configure Passwordless SSH Access

## Configure Passwordless SSH Access

All nodes use the same administrative user:

```text
sahand
```

### Generate SSH Key

Run on the deployer node:

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
```

Verify:

```bash
ls -la ~/.ssh
```

Expected files:

```text
id_ed25519
id_ed25519.pub
```

### Copy Public Key to Cluster Nodes

```bash
ssh-copy-id sahand@master1
ssh-copy-id sahand@worker1
ssh-copy-id sahand@worker2
```

### Verify Access

```bash
ssh sahand@master1 hostname
ssh sahand@worker1 hostname
ssh sahand@worker2 hostname
```

Expected output:

```text
master1
worker1
worker2
```

# Step 5 - Configure Sudo Access

## Configure Passwordless Sudo

Kubespray requires sudo privileges.

Run on every Kubernetes node:

```bash
sudo usermod -aG sudo sahand
```

Create sudoers entry:

```bash
echo 'sahand ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/sahand
```

Set permissions:

```bash
sudo chmod 440 /etc/sudoers.d/sahand
```

Verify:

```bash
sudo whoami
```

Expected output:

```text
root
```
---

# Step 6 - Install Kubespray on Deployer

## Install Kubespray

### Update System

```bash
sudo apt update
sudo apt upgrade -y
```

### Install Dependencies

```bash
sudo apt install -y \
git \
python3 \
python3-pip \
python3-venv \
curl
```

### Clone Kubespray

```bash
git clone https://github.com/kubernetes-sigs/kubespray.git
```

### Checkout Supported Version

```bash
cd kubespray
git checkout release-2.27
```

### Create Python Virtual Environment

```bash
python3 -m venv venv
```

Activate:

```bash
source venv/bin/activate
```

Install Requirements:

```bash
pip install -U pip
pip install -r requirements.txt
```
---

# Step 7 - Create Kubespray Inventory

## Create Inventory Directory

Create a dedicated inventory for the Kubernetes cluster.

```bash
cd ~/kubespray

cp -rfp inventory/sample inventory/lab
```

Verify:

```bash
ls inventory/lab
```

Expected output:

```text
group_vars
inventory.ini
```

## Configure Cluster Nodes

Edit the inventory file:

```bash
nano inventory/lab/inventory.ini
```

Example:

```ini
[all]
master1 ansible_host=192.168.56.11 ip=192.168.56.11
worker1 ansible_host=192.168.56.12 ip=192.168.56.12
worker2 ansible_host=192.168.56.13 ip=192.168.56.13

[kube_control_plane]
master1

[etcd]
master1

[kube_node]
worker1
worker2

[k8s_cluster:children]
kube_control_plane
kube_node

[calico_rr]
```

## Verify Ansible Connectivity

Run:

```bash
ansible all -i inventory/lab/inventory.ini -m ping -u sahand --become
```

Expected result:

```text
master1 | SUCCESS
worker1 | SUCCESS
worker2 | SUCCESS
```

## Verify Inventory

Check inventory parsing:

```bash
ansible-inventory -i inventory/lab/inventory.ini --list
```

The output should display all nodes and groups correctly.

---
## Note - Verify Kubespray Deployment Environment

Before running the cluster deployment, verify that the deployment host meets all Kubespray requirements.

### Check Ansible Version

```bash
ansible --version
```

### Check Python Version

```bash
python3 --version
```

### Check Required Python Packages

```bash
pip list | grep -E "ansible|netaddr|jmespath|ruamel"
```

Expected packages:

```text
ansible
ansible-core
netaddr
jmespath
ruamel.yaml
```

### Why This Validation Matters

Kubespray relies on these dependencies for:

- Inventory parsing
- Network calculations
- YAML processing
- Ansible task execution

Missing dependencies may cause unexpected failures during cluster deployment.

---

# Step 8 - Configure Nexus Container Registry

## Objective

Configure Nexus Repository Manager as a local container image registry for Kubernetes and Kubespray.

This approach reduces dependency on external registries and improves installation reliability in restricted network environments.

## Nexus Repositories

The following repositories should already exist in Nexus:

| Repository    | Type   | Port |
| ------------- | ------ | ---- |
| docker-hosted | Hosted | 8085 |
| k8s-proxy     | Proxy  | 8082 |
| docker-proxy  | Proxy  | 8083 |
| quay-proxy    | Proxy  | 8084 |
| docker-group  | Group  | 5000 |

Repository group members:

```text
docker-hosted
k8s-proxy
docker-proxy
quay-proxy
```

## Verify Nexus Access

From every node verify connectivity to Nexus:

```bash
curl http://192.168.56.1:5000/v2/
```

Expected response:

```json
{
  "errors": [
    {
      "code": "UNAUTHORIZED"
    }
  ]
}
```

This confirms that the Docker Registry API is reachable.

## Configure Docker Client on Host

Edit:

```bash
sudo nano /etc/docker/daemon.json
```

Example:

```json
{
  "insecure-registries": [
    "192.168.56.1:5000"
  ]
}
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Verify:

```bash
docker info | grep -A5 Insecure
```

## Test Image Push

Pull a test image:

```bash
docker pull busybox:latest
```

Tag image:

```bash
docker tag busybox:latest 192.168.56.1:8085/busybox:latest
```

Push image:

```bash
docker push 192.168.56.1:8085/busybox:latest
```

Verify image exists in Nexus.

## Notes

* Port 8085 is used for pushing images to the hosted repository.
* Port 5000 is used by Kubernetes nodes as the unified registry endpoint through the Docker Group repository.
* All Kubernetes nodes must be able to reach `192.168.56.1`.

---

# Step 9 - Verify Node Connectivity

Before deploying Kubernetes, verify that Ansible can reach all nodes.

Run:

```bash
ansible all -i inventory/lab/inventory.ini -m ping -u sahand --become
```

Expected result:

```text
master1 | SUCCESS => pong
worker1 | SUCCESS => pong
worker2 | SUCCESS => pong
```

This confirms:

* SSH connectivity is working.
* Sudo privileges are configured correctly.
* Python 3 is installed on all nodes.
* Inventory configuration is valid.

The environment is now ready for Kubespray deployment.

---

# Step 10 - Verify Kubespray Inventory Structure

Verify the generated inventory structure:

```bash
find inventory/lab -type f
```

Expected important files:

```text
inventory/lab/inventory.ini

inventory/lab/group_vars/all/
├── all.yml
├── containerd.yml
├── docker.yml
├── etcd.yml
└── offline.yml

inventory/lab/group_vars/k8s_cluster/
├── k8s-cluster.yml
├── kube_control_plane.yml
├── addons.yml
└── k8s-net-calico.yml
```

These files contain the cluster-wide configuration used by Kubespray.

The most commonly customized files are:

* group_vars/all/all.yml
* group_vars/all/containerd.yml
* group_vars/all/offline.yml
* group_vars/k8s_cluster/k8s-cluster.yml
* group_vars/k8s_cluster/addons.yml

---

# Step 11 - Configure Nexus Registry Mirrors

Configure Kubespray to use local Nexus proxy repositories instead of pulling images directly from public registries.

Edit:

```bash
nano inventory/lab/group_vars/all/containerd.yml
```

Append:

```yaml
containerd_registries_mirrors:

  - prefix: registry.k8s.io
    mirrors:
      - host: "http://192.168.56.1:8082"
        capabilities: ["pull", "resolve"]
        skip_verify: true

  - prefix: docker.io
    mirrors:
      - host: "http://192.168.56.1:8083"
        capabilities: ["pull", "resolve"]
        skip_verify: true

  - prefix: quay.io
    mirrors:
      - host: "http://192.168.56.1:8084"
        capabilities: ["pull", "resolve"]
        skip_verify: true
```

This configuration instructs containerd to pull Kubernetes, Docker Hub and Quay images through Nexus proxy repositories.

---

# Step 12 - Deploy Kubernetes Cluster

Run the Kubespray deployment:

```bash
ansible-playbook \
-i inventory/lab/inventory.ini \
-u sahand \
--become \
cluster.yml
```

Expected result:

```text
PLAY RECAP

master1 : failed=0
worker1 : failed=0
worker2 : failed=0
```

This indicates that the Kubernetes cluster was deployed successfully.

# Step 13 - Configure kubectl Access

By default, the Kubernetes admin configuration is stored in:

```bash
/etc/kubernetes/admin.conf
```

Copy the configuration file to the current user's home directory:

```bash
mkdir -p ~/.kube

sudo cp /etc/kubernetes/admin.conf ~/.kube/config

sudo chown sahand:sahand ~/.kube/config
```

Verify kubectl connectivity:

```bash
kubectl get nodes
```

Expected output:

```text
NAME      STATUS   ROLES           AGE   VERSION
master1   Ready    control-plane   ...
worker1   Ready    <none>          ...
worker2   Ready    <none>          ...
```

This step allows the non-root user to manage the Kubernetes cluster using kubectl without requiring sudo privileges.


# Step 14 - Verify Cluster Health

Verify all nodes are in Ready state:

```bash
kubectl get nodes -o wide
```

Expected result:

```text
master1   Ready
worker1   Ready
worker2   Ready
```

---

Verify all system pods:

```bash
kubectl get pods -A
```

Expected components:

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- coredns
- calico-node
- calico-kube-controllers
- kube-proxy

All pods should be in `Running` state.
```
