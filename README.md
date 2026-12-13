<p align="center">
    <img width="500" src="https://mikhail.io/lab/arm/logo.png">
</p>
<p align="center">
    <h1 align="center">Azure All-In-One Solution</h1>
</p>
<h3 align="center">
    <img src="https://img.shields.io/github/license/Hassan-Eid-Hassan/azure-all-in-one?logoColor=white&label=License&color=F44336" alt="License Badge">
    <img src="https://img.shields.io/github/last-commit/Hassan-Eid-Hassan/azure-all-in-one?style=flat&logo=git&logoColor=white&color=FFFFFF" alt="Last Commit Badge">
    <img src="https://img.shields.io/github/languages/top/Hassan-Eid-Hassan/azure-all-in-one?style=flat&color=000000" alt="Top Language Badge">
    <img src="https://img.shields.io/github/languages/count/Hassan-Eid-Hassan/azure-all-in-one?style=flat&color=000000" alt="Language Count Badge">
</h3>

<p align="left">
   Welcome to the <strong>Azure All-In-One</strong> repository — a comprehensive, multi-region, high-availability cloud architecture built on Microsoft Azure using Infrastructure-as-Code (IaC) via ARM templates. This project was developed as part of the <strong>DEPI (Developing the Skills of the Productive Class) Scholarship Program</strong> final project, Azure track.
</p>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Key Components](#key-components)
- [Deployment Order](#deployment-order)
- [Parameters Reference](#parameters-reference)
- [How to Deploy](#how-to-deploy)
- [Technologies Used](#technologies-used)
- [Repository Structure](#repository-structure)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Project Overview

This project implements a production-grade infrastructure designed for **scalability**, **availability**, and **security** across two Azure regions:

| Region | Purpose |
|---|---|
| **Germany West Central** | Application tier — VMs, Load Balancer, Bastion, Monitoring |
| **North Europe** | Database tier — Azure MySQL Flexible Server, DB VNet |

All resources are provisioned using **ARM templates** (generated from Bicep v0.26.54), split into modular, independently deployable templates covering networking, security, compute, monitoring, and database layers.

---

## Architecture

![Azure All-In-One Architecture](AZ_Architecture.png)

### Cross-Region Connectivity

- **VNet-to-VNet VPN Gateway** connects the web-tier VNet (Germany West Central) with the database-tier VNet (North Europe).
- Two route-based VPN gateways (`DepiWebVnetGateway` and `DepiDbVnetGateway`) establish a bidirectional site-to-site connection using a shared key.
- Dedicated `GatewaySubnet` (/27) in each VNet hosts the VPN gateway.

### Network Addressing

| VNet | Address Space | Subnets |
|---|---|---|
| `DFP-web-vnet` (Germany West Central) | `10.20.0.0/16` | `BackendSubnet` (10.20.10.0/24), `AzureBastionSubnet` (10.20.20.0/24), `GatewaySubnet` (10.20.30.0/27) |
| `DFP-db-vnet` (North Europe) | `10.30.0.0/16` | `DataBaseSubnet` (10.30.10.0/24), `GatewaySubnet` (10.30.20.0/27) |

---

## Key Components

### 1. Security (`templates/security.json`)

| Feature | Description |
|---|---|
| **DDoS Protection Plan** | `depiDdosProtectionPlan` — protects all public-facing IPs |
| **Network Security Groups** | `DFP-nsg` — allows inbound HTTP (port 80) from the Internet |
| **Azure Bastion** | `DFP-bastion` — secure RDP/SSH access to VMs without exposing public IPs |
| **VPN Gateways** | Route-based VNet-to-VNet gateways in both regions |
| **Public IP Addresses** | Static Standard-tier PIPs for Load Balancer, Bastion, and both VPN gateways (all with DDoS protection enabled) |

### 2. Network (`templates/network.json`)

| Feature | Description |
|---|---|
| **Virtual Networks** | Two VNets — one for web tier, one for database tier |
| **Subnets** | Backend subnet for VMs, Bastion subnet, Gateway subnets, and Database subnet |
| **Database Subnet Delegation** | Delegated to `Microsoft.DBforMySQL/flexibleServers` for private endpoint support |
| **Private DNS** | Private DNS zone linked to the DB VNet for resolving the MySQL server |
| **VNet Peering / VPN** | Cross-region connectivity via VNet-to-VNet VPN gateway connections |

### 3. Compute (`templates/compute.json`)

| Feature | Description |
|---|---|
| **Virtual Machines** | 2x Windows Server 2019 Datacenter VMs deployed across availability zones |
| **VM Size** | `Standard_D2s_v3` (2 vCPUs, 8 GB RAM) — configurable |
| **Azure Load Balancer** | `DFP-lb` (Standard SKU) with HTTP health probe on port 80 |
| **Custom Script Extension** | Automatically installs IIS and deploys a custom welcome page |
| **Security Profile** | Supports both `Standard` and `TrustedLaunch` (UEFI Secure Boot + vTPM) |
| **Scaling** | `vmNumbers` parameter controls how many VMs are provisioned (default: 2) |

### 4. Monitoring (`templates/monitoring.json`)

| Feature | Description |
|---|---|
| **Log Analytics Workspace** | `DFP-monitoring` (PerGB2018 pricing tier, 30-day retention) |
| **Azure Monitor Agent** | `AzureMonitorWindowsAgent` deployed on each VM |
| **Data Collection Rules** | VM Insights performance counters collected every 60 seconds |
| **Data Collection Rule Associations** | Each VM linked to the DCR |
| **Action Groups** | `vmNotifyActionGroup` — sends email alerts to the configured admin |
| **CPU Alerts** | Triggers when average CPU > 80% over 5 minutes |
| **Memory Alerts** | Triggers when available memory < 500 bytes over 5 minutes |

### 5. Database (`templates/database.json`)

| Feature | Description |
|---|---|
| **Azure MySQL Flexible Server** | MySQL 8.0.21, `Standard_B2s` (Burstable tier) |
| **Storage** | 20 GB with auto-grow enabled, 1280 IOPS |
| **Availability Zone** | Zone 1 |
| **High Availability** | Configurable — Disabled, SameZone, or ZoneRedundant |
| **Backup** | 7-day retention, geo-redundant backup configurable |
| **Private Networking** | Deployed in a delegated subnet with private DNS zone |
| **Admin Credentials** | Configurable login name and password (min 8 characters) |

---

## Deployment Order

The templates are designed to be deployed in the following order to resolve dependencies:

| Step | Template | What It Deploys |
|---|---|---|
| 1 | `network.json` | VNets, subnets, private DNS zone |
| 2 | `security.json` | DDoS protection, NSG, Bastion, VPN gateways, connections |
| 3 | `compute.json` | VMs, load balancer, NICs, Custom Script Extension, Monitoring Agent |
| 4 | `monitoring.json` | Log Analytics workspace, DCR, alerts, action groups |
| 5 | `database.json` | MySQL Flexible Server, private DNS link |

> **Note:** The `azure-all-in-one.json` file is a **unified monolithic template** that deploys all resources in a single operation. Use it if you prefer one-command deployment.

---

## Parameters Reference

### Global Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `projectName` | string | `DFP` | Prefix for all resource names |
| `sharedKey` | securestring | *(required)* | VPN gateway shared key for VNet-to-VNet connection |
| `adminUsername` | string | `depi01` | VM administrator username |
| `adminPassword` | securestring | *(required)* | VM administrator password |
| `vmSize` | string | `Standard_D2s_v3` | VM size |
| `securityType` | string | `Standard` | VM security type (`Standard` or `TrustedLaunch`) |
| `vmlocation` | string | `germanywestcentral` | Azure region for VMs and web-tier resources |
| `dblocation` | string | `northeurope` | Azure region for database resources |

### Monitoring Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `monitoringWorkspaceName` | string | `DFP-monitoring` | Log Analytics workspace name |
| `monitoringRetentionInDays` | int | `30` | Data retention (7–730 days) |
| `monitoringSku` | string | `PerGB2018` | Pricing tier (`PerGB2018`, `Free`, `Standalone`) |
| `actionGroupName` | string | `vmNotifyActionGroup` | Action group name |
| `emailAddress` | string | `hassaneid339@gmail.com` | Alert recipient email |
| `vmNumbers` | int | `2` | Number of VMs to provision |

### Database Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `dbServerName` | string | `mysql-depi-01` | MySQL server name |
| `dbAdministratorLogin` | string | `depi01` | Database admin username |
| `dbAdministratorLoginPassword` | securestring | *(required)* | Database admin password (min 8 chars) |
| `dbSkuName` | string | `Standard_B2s` | MySQL SKU |
| `dbSkuTier` | string | `Burstable` | Pricing tier (`GeneralPurpose`, `MemoryOptimized`, `Burstable`) |
| `mysqlVersion` | string | `8.0.21` | MySQL version (`5.7` or `8.0.21`) |
| `dbStorageSizeGB` | int | `20` | Storage size in GB |
| `dbStorageIops` | int | `1280` | Provisioned IOPS |
| `dbAvailabilityZone` | string | `1` | Availability zone |
| `dbHAEnabled` | string | `Disabled` | High availability mode |
| `dbBackupRetentionDays` | int | `7` | Backup retention days |
| `dbGeoRedundantBackup` | string | `Disabled` | Geo-redundant backup |

---

## How to Deploy

### Prerequisites

- [Azure CLI](https://docs.microsoft.com/cli/azure/) installed and authenticated (`az login`)
- An Azure subscription with appropriate permissions
- A resource group created (or use the `--name` flag to create one)

### Option 1: Deploy Individual Templates (Recommended)

```bash
# Set variables
RESOURCE_GROUP="azure-all-in-one-rg"
LOCATION="germanywestcentral"
PROJECT_NAME="DFP"
SHARED_KEY="MyStr0ngVPNSecret!"
ADMIN_PASSWORD="YourStr0ngP@ssw0rd!"
DB_ADMIN_PASSWORD="YourDBP@ssw0rd!"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Step 1: Deploy Network
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file templates/network.json \
  --parameters projectName=$PROJECT_NAME vmlocation=$LOCATION dblocation="northeurope"

# Step 2: Deploy Security
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file templates/security.json \
  --parameters projectName=$PROJECT_NAME sharedKey=$SHARED_KEY vmlocation=$LOCATION dblocation="northeurope"

# Step 3: Deploy Compute
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file templates/compute.json \
  --parameters projectName=$PROJECT_NAME adminPassword=$ADMIN_PASSWORD vmlocation=$LOCATION monitoringWorkspaceName="DFP-monitoring"

# Step 4: Deploy Monitoring
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file templates/monitoring.json \
  --parameters projectName=$PROJECT_NAME vmlocation=$LOCATION

# Step 5: Deploy Database
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file templates/database.json \
  --parameters projectName=$PROJECT_NAME dbAdministratorLoginPassword=$DB_ADMIN_PASSWORD dblocation="northeurope"
```

### Option 2: Deploy Everything at Once

```bash
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file azure-all-in-one.json \
  --parameters \
    sharedKey=$SHARED_KEY \
    adminPassword=$ADMIN_PASSWORD \
    dbAdministratorLoginPassword=$DB_ADMIN_PASSWORD
```

---

## Technologies Used

| Category | Technology |
|---|---|
| **Compute** | Azure Virtual Machines (Windows Server 2019 Datacenter), Azure Load Balancer (Standard) |
| **Database** | Azure Database for MySQL Flexible Server (v8.0.21) |
| **Networking** | Azure Virtual Networks, VNet-to-VNet VPN Gateway, Private DNS Zones |
| **Security** | DDoS Protection Plan, Network Security Groups, Azure Bastion, Trusted Launch VMs |
| **Monitoring** | Azure Monitor, Log Analytics Workspace, Azure Monitor Agent, Data Collection Rules, Metric Alerts, Action Groups |
| **Automation** | ARM Templates (Bicep v0.26.54), PowerShell Custom Script Extension |
| **CI/CD** | *(Not yet implemented — see Future Improvements)* |

---

## Repository Structure

```
azure-all-in-one/
├── azure-all-in-one.json          # Unified monolithic ARM template (all resources)
├── AZ_Architecture.png            # Architecture diagram
├── LICENSE                        # MIT License
├── README.md                      # This file
├── scripts/
│   └── iisinstaller.ps1           # PowerShell script: installs IIS & custom welcome page
└── templates/
    ├── security.json              # DDoS, NSG, Bastion, VPN Gateways
    ├── network.json               # VNets, subnets, private DNS
    ├── compute.json               # VMs, Load Balancer, NICs, extensions
    ├── monitoring.json            # Log Analytics, DCR, alerts, action groups
    └── database.json              # MySQL Flexible Server, private DNS
```

---

## Future Improvements

| Priority | Feature | Description |
|---|---|---|
| 🔹 | **Autoscaling** | Implement VM scale sets with autoscaling rules based on CPU/memory metrics |
| 🔹 | **CI/CD Pipeline** | Add GitHub Actions or Azure DevOps pipelines for automated ARM template deployment |
| 🔹 | **Cost Optimization** | Implement Azure Cost Management tags, reserved instances, and right-sizing recommendations |
| 🔹 | **Application Deployment** | Integrate Azure App Service or Container Instances for the web tier |
| 🔹 | **SSL/TLS** | Add Application Gateway with WAF and SSL certificate management |
| 🔹 | **Backup & DR** | Implement Azure Backup for VMs and enable geo-redundant MySQL backups |
| 🔹 | **Bicep Migration** | Convert ARM templates to native Bicep files for improved readability and maintainability |
| 🔹 | **Testing** | Add ARM template linting (PSRule for Azure) and deployment validation in CI |

---

## License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2024 Hassan-Eid-Hassan.

Feel free to explore, fork, and use the templates as a foundation for your own Azure projects. Contributions and suggestions are welcome!
