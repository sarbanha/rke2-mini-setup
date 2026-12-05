# RKE2 + Istio High-Availability Cluster Deployment

This Ansible project automates the deployment of a multi-master, multi-worker **Rancher RKE2** Kubernetes cluster on **Debian 12 (Bookworm)**, pre-configured with **ArgoCD** and **Istio Service Mesh** synced from Git.

It executes four sequential stages across your cluster:
1. **Host Preparation (`rke2_prerequisites`):** Installs required packages, disables swap, loads kernel modules (including Istio netfilter modules for Envoy traffic interception), tunes `sysctl`, prepares RKE2 CNI directories, and configures UFW firewall rules for RKE2 and Istio.
2. **Cluster Bootstrapping (`rke2_setup`):** Installs pinned RKE2 binaries, disables the built-in NGINX ingress controller (leaving ports `80`/`443` free for Istio), bootstraps the primary control-plane node, extracts the cluster join token, and sequentially joins secondary servers and worker agents.
3. **GitOps Controller (`argocd_setup`):** Deploys ArgoCD via RKE2's built-in Helm Controller, registers your Git repository credentials, and waits until the `applications.argoproj.io` CRD is active.
4. **Service Mesh (`istio_setup`):** Deploys `istio-base`, `istio-cni` (configured for RKE2's CNI paths), `istiod`, and continuously syncs your custom Istio manifests (`Gateway`, `VirtualService`, `PeerAuthentication`) from Git.

---

## Prerequisites

### Control Machine (Where you run Ansible)
* **Ansible Core:** `>= 2.15`
* **Python:** `>= 3.10`
* **Galaxy Collections:** `ansible.posix` and `community.general`

### Target Cluster Nodes
* **OS:** Debian 12 (Bookworm)
* **Control Plane (`rke2_servers`):** Must contain an **odd number** of hosts (`1`, `3`, or `5`) for `etcd` quorum.
* **Workers (`rke2_agents`):** Any number of worker nodes.
* **Access:** Passwordless SSH with `sudo` (`become: true`) privileges on all nodes.
* **Load Balancer / VIP:** A TCP load balancer or floating VIP fronting ports `6443` (Kubernetes API) and `9345` (RKE2 supervisor API) across all `rke2_servers`.

---

## Usage Guide

### 1. Install Required Collections
Install the Ansible Galaxy dependencies listed in `requirements.yml`:
```bash
ansible-galaxy collection install -r requirements.yml
```

### 2. Activate Ansible Configuration
Copy the sample configuration file to `ansible.cfg`:
```bash
cp ansible-sample.cfg ansible.cfg
```

### 3. Define Your Cluster Inventory
Edit `inventory.yml` and list your control-plane nodes under `rke2_servers` and worker nodes under `rke2_agents`:
```yaml
---
all:
  children:
    rke2_cluster:
      children:
        rke2_servers:
          hosts:
            k8s-cp-01:
              ansible_host: 10.0.1.11
            k8s-cp-02:
              ansible_host: 10.0.1.12
            k8s-cp-03:
              ansible_host: 10.0.1.13
        rke2_agents:
          hosts:
            k8s-wk-01:
              ansible_host: 10.0.2.21
            k8s-wk-02:
              ansible_host: 10.0.2.22
```

### 4. Configure Global Variables
Set your target RKE2 release, HA API endpoint, network CIDRs, and GitOps repository settings in `group_vars/all.yml`:
```yaml
---
rke2_setup_version: "v1.31.4+rke2r1"
rke2_setup_api_endpoint: "10.0.1.10"

rke2_setup_pod_cidr: "10.42.0.0/16"
rke2_setup_service_cidr: "10.43.0.0/16"
rke2_prerequisites_pod_cidr: "{{ rke2_setup_pod_cidr }}"
rke2_prerequisites_service_cidr: "{{ rke2_setup_service_cidr }}"

argocd_setup_repo_url: "https://github.com"
istio_setup_repo_url: "https://github.com"
istio_setup_manifests_path: "clusters/prod/istio-config"
```

### 5. Run the Provisioning Playbook
Execute `rke2-site-setup.yml` to provision the entire cluster and deploy ArgoCD and Istio:
```bash
ansible-playbook rke2-site-setup.yml
```

---

## Key Configuration Variables

Override any of these defaults in `group_vars/all.yml` or `host_vars/`:

| Role | Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `rke2_prerequisites` | `rke2_prerequisites_manage_firewall` | `true` | Configures UFW rules for RKE2, `etcd`, and Istio ports. |
| `rke2_prerequisites` | `rke2_prerequisites_enable_istio` | `true` | Opens Istio ports (`15008`, `15012`, `15017`, `15021`) and prepares RKE2 CNI paths. |
| `rke2_setup` | `rke2_setup_version` | `"v1.31.4+rke2r1"` | Pinned RKE2 version installed across all nodes. |
| `rke2_setup` | `rke2_setup_api_endpoint` | First server IP | Load balancer DNS or floating VIP used by joining nodes and TLS SANs. |
| `rke2_setup` | `rke2_setup_pod_cidr` | `"10.42.0.0/16"` | Cluster Pod network CIDR (must not overlap with host or Service CIDRs). |
| `rke2_setup` | `rke2_setup_service_cidr` | `"10.43.0.0/16"` | Cluster Service network CIDR (must not overlap with host or Pod CIDRs). |
| `rke2_setup` | `rke2_setup_cni` | `"canal"` | Primary CNI plugin (`canal`, `cilium`, `calico`). |
| `rke2_setup` | `rke2_setup_disable_components` | `["rke2-ingress-nginx"]` | Disables built-in NGINX ingress so Istio IngressGateway can bind ports `80`/`443`. |
| `argocd_setup` | `argocd_setup_chart_version` | `"7.7.10"` | Pinned ArgoCD Helm chart version deployed via RKE2 Helm Controller. |
| `argocd_setup` | `argocd_setup_repo_url` | Git repo URL | Git repository registered with ArgoCD. |
| `argocd_setup` | `argocd_setup_repo_private` | `false` | Set to `true` and provide username/token if the Git repo is private. |
| `istio_setup` | `istio_setup_version` | `"1.24.2"` | Pinned Istio version (`base`, `cni`, `istiod`) synced via GitOps. |
| `istio_setup` | `istio_setup_repo_url` | Git repo URL | Git repository containing custom Istio manifests. |
| `istio_setup` | `istio_setup_repo_branch` | `"main"` | Target Git branch or tag to track. |
| `istio_setup` | `istio_setup_manifests_path` | `"clusters/prod/istio-config"` | Directory path inside the Git repo holding your Istio YAML manifests. |

---

## Verifying & Accessing the Cluster

1. SSH into the first control-plane node (`k8s-cp-01`) and configure `kubectl`:
   ```bash
   export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
   export PATH=\$PATH:/var/lib/rancher/rke2/bin
   kubectl get nodes -o wide
   ```
2. Verify that ArgoCD and Istio pods are running:
   ```bash
   kubectl get pods -n argocd
   kubectl get pods -n istio-system
   ```
3. To manage the cluster remotely, copy `/etc/rancher/rke2/rke2.yaml` to your local `~/.kube/config` and replace `127.0.0.1` with your `rke2_setup_api_endpoint`.

---

## Day-2 Operations

* **Updating Istio Configuration:** Push changes (`Gateway`, `VirtualService`, `PeerAuthentication`, etc.) to `istio_setup_manifests_path` in your Git repository. ArgoCD automatically syncs and self-heals the cluster state.
* **Enforcing Host & RKE2 Drift:** Re-running `ansible-playbook rke2-site-setup.yml` with the same pinned versions safely reapplies OS settings, firewall rules, and `/etc/rancher/rke2/config.yaml` without restarting healthy nodes.
* **Upgrading RKE2 or OS Kernels:** Never upgrade RKE2 versions or reboot all nodes simultaneously. Cordon, drain, upgrade/reboot, and uncordon nodes **one at a time (`serial: 1`)**, completing all `rke2_servers` before `rke2_agents`.
