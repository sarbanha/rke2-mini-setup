# RKE2 + Istio High-Availability Cluster Deployment

This Ansible project automates the deployment of a multi-master, multi-worker **Rancher RKE2** Kubernetes cluster on **Debian 12 (Bookworm)**, pre-configured with **custom cluster CAs/TLS**, **certificate-based break-glass RBAC**, **ArgoCD**, and **Istio Service Mesh** synced from Git.

---

## Architecture & Playbooks

This repository provides two main playbooks:

### 1. Cluster Provisioning (`rke2-site-setup.yml`)
Executes six sequential roles across your cluster:
1. **`rke2_prerequisites`:** Installs required packages (including `python3-kubernetes`), disables swap, loads kernel modules (including Istio netfilter modules), tunes `sysctl`, prepares RKE2 CNI directories, and configures UFW firewall rules.
2. **`rke2_tls`:** Generates a custom Root CA, separate Server CA and Client CA intermediates locally on the Ansible controller, and signs the API server serving certificates (`serving-kube-apiserver.crt`) before RKE2 initializes.
3. **`rke2_setup`:** Installs pinned RKE2 binaries, disables the built-in NGINX ingress controller (leaving ports `80`/`443` free for Istio), bootstraps the primary control-plane node, and sequentially joins secondary servers and worker agents.
4. **`rke2_rbac_admins`:** Deploys the baseline break-glass admins RBAC configuration onto the cluster during bootstrap.
5. **`argocd_setup`:** Deploys ArgoCD via RKE2's built-in Helm Controller, optionally registers credentials for a private Git repository, and waits until the `applications.argoproj.io` CRD is active.
6. **`istio_setup`:** Deploys `istio-base`, `istio-cni` (configured for RKE2's CNI paths), `istiod`, and continuously syncs your custom Istio manifests (`Gateway`, `VirtualService`, `PeerAuthentication`) from Git.

### 2. Break-Glass Admin Certificate & RBAC Management (`rke2-update-admins.yml`)
Runs **`rke2_admins`** locally on your Ansible controller to:
* Generate or rotate individual X.509 client certificates (`CN=<user>`, `O=rke2-cluster-admins`) signed by your cluster's `client-ca.key`.
* Output a ready-to-use `.kubeconfig`, `.crt`, `.key`, and personalized `README.md` guide per admin in `generated-kubeconfigs/<username>/`.
* Reconcile live cluster RBAC (`ClusterRoleBinding` per active user) so removed admins have their cluster access revoked immediately.

---

## Prerequisites

### Control Machine (Where you run Ansible)
* **Ansible Core:** `>= 2.15`
* **Python:** `>= 3.10` (with `cryptography` library for `community.crypto`)
* **Galaxy Collections:** `ansible.posix`, `community.general`, `community.crypto`, and `kubernetes.core`

### Target Cluster Nodes
* **OS:** Debian 12 (Bookworm)
* **Control Plane (`rke2_servers`):** Must contain an **odd number** of hosts (`1`, `3`, or `5`) for `etcd` quorum.
* **Workers (`rke2_agents`):** Any number of worker nodes.
* **Access:** Passwordless SSH with `sudo` (`become: true`) privileges on all nodes, with host keys trusted by the Ansible controller.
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
Set your target RKE2 release, HA API endpoint, network CIDRs, GitOps repositories, and break-glass admin usernames in `group_vars/all.yml`. Replace the `OWNER/REPOSITORY` placeholders with the actual Git repository before provisioning:
```yaml
---
# RKE2 Cluster Version & HA API Endpoint
rke2_setup_version: "v1.31.4+rke2r1"
rke2_setup_api_endpoint: "10.0.1.10"

# Cluster Networking CIDRs (shared with rke2_prerequisites so firewall rules stay aligned)
rke2_setup_pod_cidr: "10.42.0.0/16"
rke2_setup_service_cidr: "10.43.0.0/16"
rke2_prerequisites_pod_cidr: "{{ rke2_setup_pod_cidr }}"
rke2_prerequisites_service_cidr: "{{ rke2_setup_service_cidr }}"

# ArgoCD & Istio GitOps Settings
argocd_setup_repo_url: "https://github.com/OWNER/REPOSITORY.git"
istio_setup_repo_url: "https://github.com/OWNER/REPOSITORY.git"
istio_setup_manifests_path: "clusters/prod/istio-config"

# Active Break-Glass Admin Usernames
rke2_admins_users:
  - alice
  - bob
```

### 5. Provision the Cluster
Run `rke2-site-setup.yml` to prepare the hosts, generate CAs/TLS certificates, bootstrap RKE2, and deploy ArgoCD and Istio:
```bash
ansible-playbook rke2-site-setup.yml
```

### 6. Generate Break-Glass Admin Certificates
Run `rke2-update-admins.yml` to issue client certificates, `kubeconfig` files, and per-admin `README.md` guides in `generated-kubeconfigs/`, and sync their RBAC bindings on the cluster:
```bash
ansible-playbook rke2-update-admins.yml
```

---

## Key Configuration Variables

Override any of these defaults in `group_vars/all.yml` or `host_vars/`:

| Role | Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `rke2_prerequisites` | `rke2_prerequisites_manage_firewall` | `true` | Configures UFW rules for RKE2, `etcd`, and Istio ports. |
| `rke2_prerequisites` | `rke2_prerequisites_enable_istio` | `true` | Opens Istio ports (`15008`, `15012`, `15017`, `15021`) and prepares RKE2 CNI paths. |
| `rke2_tls` | `rke2_tls_local_ca_dir` | `./generated-ca` | Local controller directory storing generated Root, Server, and Client CAs (gitignored). |
| `rke2_tls` | `rke2_tls_server_cert_days` | `365` | Validity period (in days) for API server serving TLS certificates. |
| `rke2_setup` | `rke2_setup_version` | `"v1.31.4+rke2r1"` | Pinned RKE2 version installed across all nodes. |
| `rke2_setup` | `rke2_setup_api_endpoint` | First server IP | Load balancer DNS or floating VIP used by joining nodes and TLS SANs. |
| `rke2_setup` | `rke2_setup_pod_cidr` | `"10.42.0.0/16"` | Cluster Pod network CIDR (must not overlap with host or Service CIDRs). |
| `rke2_setup` | `rke2_setup_service_cidr` | `"10.43.0.0/16"` | Cluster Service network CIDR (must not overlap with host or Pod CIDRs). |
| `rke2_setup` | `rke2_setup_cni` | `"canal"` | Primary CNI plugin (`canal`, `cilium`, `calico`). |
| `rke2_setup` | `rke2_setup_disable_components` | `["rke2-ingress-nginx"]` | Disables built-in NGINX ingress so Istio IngressGateway can bind ports `80`/`443`. |
| `rke2_rbac_admins` | `rke2_rbac_admins_group_name` | `"rke2-cluster-admins"` | RBAC group name mapped to the `O=` field in admin client certificates. |
| `rke2_admins` | `rke2_admins_users` | `[]` | List of active break-glass admin usernames. |
| `rke2_admins` | `rke2_admins_cert_days` | `90` | Validity period (in days) for issued admin client certificates. |
| `rke2_admins` | `rke2_admins_force_renew` | `false` | Set to `true` when rotating existing unexpired admin certificates. |
| `argocd_setup` | `argocd_setup_chart_version` | `"7.7.10"` | Pinned ArgoCD Helm chart version deployed via RKE2 Helm Controller. |
| `argocd_setup` | `argocd_setup_repo_url` | Git repo URL | Git repository registered with ArgoCD. |
| `istio_setup` | `istio_setup_version` | `"1.24.2"` | Pinned Istio version (`base`, `cni`, `istiod`) synced via GitOps. |
| `istio_setup` | `istio_setup_repo_url` | Git repo URL | Git repository containing custom Istio manifests. |
| `istio_setup` | `istio_setup_manifests_path` | `"clusters/prod/istio-config"` | Directory path inside the Git repo holding your Istio YAML manifests. |

---

## Verifying & Accessing the Cluster

### Using a Generated Break-Glass Admin Kubeconfig (Recommended)
Distribute `generated-kubeconfigs/<username>/` securely to each admin. They can immediately authenticate over mTLS—even if OIDC/Keycloak is offline:
```bash
kubectl --kubeconfig ./generated-kubeconfigs/alice/alice-breakglass.kubeconfig get nodes -o wide
kubectl --kubeconfig ./generated-kubeconfigs/alice/alice-breakglass.kubeconfig get pods -n argocd
kubectl --kubeconfig ./generated-kubeconfigs/alice/alice-breakglass.kubeconfig get pods -n istio-system
```

### Direct Control-Plane Access (Emergency Fallback)
SSH into `k8s-cp-01` and use RKE2's local superuser `kubeconfig`:
```bash
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
export PATH=$PATH:/var/lib/rancher/rke2/bin
kubectl get nodes -o wide
```

---

## Day-2 Operations

* **Onboarding or Revoking Break-Glass Admins:** Update `rke2_admins_users` in `group_vars/all.yml` and run `ansible-playbook rke2-update-admins.yml`. Removed users immediately lose their `ClusterRoleBinding` on the cluster and have their local folder deleted.
* **Rotating Expiring Admin Certificates:** Re-run with `rke2_admins_force_renew=true` before the 90-day window expires:
  ```bash
  ansible-playbook rke2-update-admins.yml -e "rke2_admins_force_renew=true"
  ```
