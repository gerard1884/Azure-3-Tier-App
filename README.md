# azure-3tier-k8s-terraform

A fully IaC-managed deployment of a 3-tier React application on Azure, using:

- **AKS** — 3-node Kubernetes cluster (Standard_D2s_v3)
- **Nginx Ingress Controller** — via Helm
- **Azure SQL Managed Instance** — persistent, HA-enabled database tier
- **Azure Container Registry** — private image registry
- **Azure Key Vault** — secrets management
- **Azure Monitor + Log Analytics** — observability

---

## Architecture

```
Internet
   │  HTTPS
   ▼
Azure Load Balancer (Public IP)
   │
   ▼
Nginx Ingress Controller (ingress-nginx namespace)
   ├──► / → React Frontend (3 replicas)
   └──► /api → API Service (3 replicas)
            │
            ▼
     SQL Managed Instance
     (snet-sqlmi, delegated subnet)
```

All resources live inside a single **Resource Group** and a **VNet** with two subnets:

| Subnet      | CIDR          | Purpose                        |
|-------------|---------------|--------------------------------|
| `snet-aks`  | 10.0.1.0/24   | AKS node pool                  |
| `snet-sqlmi`| 10.0.2.0/24   | SQL MI (delegated + NSG + RT)  |

---

## Prerequisites

| Tool        | Min Version | Install                          |
|-------------|-------------|----------------------------------|
| Terraform   | 1.7+        | `brew install terraform`         |
| Azure CLI   | latest      | `brew install azure-cli`         |
| kubectl     | latest      | `brew install kubectl`           |
| Helm        | 3.x         | `brew install helm`              |
| Docker      | latest      | [docker.com](https://docker.com) |

---

## Quick Start

### 1. Clone and configure

```bash
git clone https://github.com/<your-org>/azure-3tier-k8s-terraform.git
cd azure-3tier-k8s-terraform

cp terraform/terraform.tfvars.example terraform/terraform.tfvars
# Edit terraform/terraform.tfvars with your values
```

### 2. Log in to Azure

```bash
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

### 3. Deploy infrastructure

```bash
cd terraform
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

> ⚠️ **SQL Managed Instance takes 4–6 hours to provision.** AKS and networking complete in ~10 minutes. Terraform will wait on SQL MI before printing outputs.

### 4. Configure kubectl

```bash
az aks get-credentials \
  --resource-group $(terraform output -raw resource_group_name) \
  --name $(terraform output -raw aks_cluster_name) \
  --overwrite-existing

kubectl get nodes   # expect 3 nodes in Ready state
```

### 5. Install Nginx Ingress

```bash
cd ..
chmod +x scripts/install-nginx-ingress.sh
./scripts/install-nginx-ingress.sh
```

### 6. Build and push your images

```bash
ACR=$(cd terraform && terraform output -raw acr_login_server)

az acr login --name $(echo $ACR | cut -d'.' -f1)

docker build -t $ACR/react-frontend:latest ./app/frontend
docker push $ACR/react-frontend:latest

docker build -t $ACR/api-service:latest ./app/backend
docker push $ACR/api-service:latest
```

### 7. Deploy to Kubernetes

```bash
chmod +x scripts/deploy-k8s.sh
./scripts/deploy-k8s.sh
```

---

## Repository Structure

```
.
├── README.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── terraform.tfvars.example   ← copy to terraform.tfvars, never commit tfvars
│   └── modules/
│       ├── network/
│       │   ├── main.tf
│       │   ├── variables.tf
│       │   └── outputs.tf
│       ├── aks/
│       │   ├── main.tf
│       │   ├── variables.tf
│       │   └── outputs.tf
│       └── sqlmi/
│           ├── main.tf
│           ├── variables.tf
│           └── outputs.tf
├── k8s/
│   ├── namespace.yaml
│   ├── react-frontend.yaml
│   └── api-service.yaml
├── scripts/
│   ├── install-nginx-ingress.sh
│   └── deploy-k8s.sh
├── app/
│   ├── frontend/
│   │   └── Dockerfile
│   └── backend/
│       └── Dockerfile
└── .gitignore
```

---

## Variables Reference

| Variable               | Default            | Description                        |
|------------------------|--------------------|------------------------------------|
| `location`             | `eastus`           | Azure region                       |
| `resource_group_name`  | `rg-3tier-test`    | Resource group name                |
| `environment`          | `test`             | Environment tag                    |
| `aks_node_count`       | `3`                | Number of AKS nodes                |
| `aks_node_size`        | `Standard_D2s_v3`  | AKS node VM SKU                    |
| `sqlmi_admin_login`    | —                  | SQL MI admin username (sensitive)  |
| `sqlmi_admin_password` | —                  | SQL MI admin password (sensitive)  |

---

## Cost Estimate (East US, test environment)

| Resource              | ~Monthly Cost |
|-----------------------|--------------|
| AKS (3x D2s_v3)       | ~$210        |
| SQL MI (GP 4 vCores)  | ~$900        |
| ACR (Standard)        | ~$10         |
| Load Balancer + VNet  | ~$20         |
| Key Vault + Monitor   | ~$10         |
| **Total**             | **~$1,150**  |

> **Tip:** Run `terraform destroy` when done testing. SQL MI is the dominant cost driver.

---

## Teardown

```bash
cd terraform
terraform destroy -auto-approve
```

> SQL MI may take 30–60 minutes to fully deprovision.

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m 'feat: describe your change'`
4. Push and open a Pull Request

---

## License

MIT
