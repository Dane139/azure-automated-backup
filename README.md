# Project 2 — Automated Backup System on Azure

> **Difficulty:** Beginner &nbsp;|&nbsp; **Estimated Time:** 3–4 hours &nbsp;|&nbsp; **IaC:** Terraform &nbsp;|&nbsp; **Cloud:** Microsoft Azure


**[▶ Watch me build this on Loom](https://www.loom.com/share/84af602f9fdb4ea68cc3e0453615d011)**

---

**Author:** Dane Willms [LinkedIn](https://www.linkedin.com/in/dane-willms-3612a9281/) · [GitHub](https://github.com/Dane139)

---

## Overview

This project provisions a fully automated, enterprise-grade backup system on Azure using Infrastructure as Code (Terraform). It replaces unreliable manual backup processes with a system that replicates data across geographically separate Azure data centers the moment it is uploaded, retains every version of every file, automatically moves data to cheaper storage tiers as it ages, and sends a daily confirmation email so the backup system's health is always visible without manual checks.

**The business problem it solves:** Most small businesses rely on someone manually copying files to an external drive. When that person is unavailable or forgets, nothing gets backed up. When data loss occurs — and it will — the data is simply gone. This system makes the entire backup process automatic and self-confirming.

---

## Architecture

```
rg-backup-[yourname]
├── Storage Account (stbackup[yourname])
│   ├── Replication       GRS — East US primary → West US secondary
│   ├── Container         documents              (private)
│   ├── Container         database-exports       (private)
│   ├── Container         application-files      (private)
│   ├── Blob Versioning   enabled · 30-day soft delete
│   └── Lifecycle Policy  30d Hot→Cool · 90d Cool→Archive · 365d delete
├── Log Analytics Workspace (law-backup-[yourname])
├── Diagnostic Settings   StorageRead/Write/Delete + Transactions → Log Analytics
├── Logic App Workflow    (la-backup-confirm-[yourname])
│   └── Trigger           Daily recurrence at 08:00
│       └── Action        List blobs → Send confirmation email via Outlook
├── Monitor Action Group  (ag-backup-[yourname]) → email receiver
└── Monitor Alert Rule    (alert-no-backup-writes)
    └── Fires if          PutBlob + PutBlock transactions < 1 over 24h
```

### Data Tier Lifecycle

```
Upload → [ Hot  0–30d ] → [ Cool  30–90d ] → [ Archive  90–365d ] → [ Deleted  365d+ ]
```

Cost decreases at each tier. Reads become progressively more expensive. Archive is for compliance and disaster recovery only — not day-to-day retrieval.

---

## What Gets Deployed

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-backup-[yourname]` | Logical container for all resources |
| Storage Account | `stbackup[yourname]` | Primary backup store with GRS replication |
| Storage Container | `documents` | General document backups |
| Storage Container | `database-exports` | Database dump files |
| Storage Container | `application-files` | Application config and asset backups |
| Lifecycle Policy | `backup-lifecycle` | Automated tier transitions to control cost |
| Log Analytics Workspace | `law-backup-[yourname]` | Centralized log and metric store |
| Diagnostic Settings | `diag-storage-to-law` | Routes storage logs to Log Analytics |
| Logic App Workflow | `la-backup-confirm-[yourname]` | Daily confirmation email at 08:00 |
| Monitor Action Group | `ag-backup-[yourname]` | Email notification target |
| Monitor Alert Rule | `alert-no-backup-writes` | Fires if no writes detected in 24 hours |

---

## Prerequisites

### Tools Required

| Tool | Version | Purpose |
|---|---|---|
| Terraform | `>= 1.3` | Infrastructure provisioning |
| Azure CLI | Latest | Authentication and blob upload |
| An Azure subscription | — | Target environment |
| An Office 365 / Outlook account | — | Logic App email connector |

### Install on macOS

```bash
# Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Terraform
brew tap hashicorp/tap && brew install hashicorp/tap/terraform
terraform --version

# Azure CLI
brew install azure-cli
az login
az account set --subscription "Azure subscription 1"
```

### Install on Windows (PowerShell)

Download [Terraform](https://developer.hashicorp.com/terraform/install) and the [Azure CLI](https://aka.ms/installazurecliwindows), then:

```powershell
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\terraform", "User")
az login
az account set --subscription "Azure subscription 1"
```

---

## Project Structure

```
backup-system-001/
├── main.tf           # All resource definitions
├── variables.tf      # Input variable declarations
├── outputs.tf        # Output values (storage name, connection string, etc.)
└── terraform.tfvars  # Your personal variable values (not committed to source control)
```

### Create the Project Folder

**macOS:**
```bash
mkdir ~/backup-system-001
cd ~/backup-system-001
touch main.tf variables.tf outputs.tf terraform.tfvars
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Path "$HOME\backup-system-001"
cd "$HOME\backup-system-001"
New-Item -ItemType File main.tf, variables.tf, outputs.tf, terraform.tfvars
```

---

## Step-by-Step Deployment

### Step 1 — variables.tf

```hcl
variable "yourname" {
  description = "Your name, lowercase, no spaces. Used to make resource names unique."
  type        = string
}

variable "location" {
  type    = string
  default = "East US"
}

variable "alert_email" {
  description = "Email address to receive daily backup confirmation."
  type        = string
}

variable "tags" {
  type = map(string)
  default = {
    project     = "backup-system"
    environment = "dev"
    managed_by  = "terraform"
  }
}
```

---

### Step 2 — terraform.tfvars

```hcl
yourname    = "dane"
location    = "East US"
alert_email = "your.email@example.com"
```

> **Note:** Do not commit `terraform.tfvars` to source control — it contains personal configuration values. Add it to `.gitignore`.

---

### Step 3 — main.tf

#### Provider block

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

data "azurerm_client_config" "current" {}
```

#### Resource group

```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-backup-${var.yourname}"
  location = var.location
  tags     = var.tags
}
```

#### Storage account

`account_replication_type = "GRS"` (Geo-Redundant Storage) automatically replicates your data to a secondary Azure region. If the primary region goes offline, your backup data still exists. This is the correct replication type for a backup system — it provides protection against regional failures, not just hardware failures within a single building.

`versioning_enabled = true` is what makes this a real backup system. Every time a file is overwritten or deleted, Azure retains the previous version. A user who accidentally deletes a folder or saves a corrupted file over a good one can restore to any previous point in time.

`delete_retention_policy` with `days = 30` keeps deleted blobs in a soft-deleted state for 30 days before permanent removal — an additional safety net on top of versioning.

```hcl
resource "azurerm_storage_account" "backup" {
  name                     = "stbackup${var.yourname}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = var.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  min_tls_version          = "TLS1_2"

  blob_properties {
    versioning_enabled = true

    delete_retention_policy {
      days = 30
    }

    container_delete_retention_policy {
      days = 30
    }
  }

  tags = var.tags
}
```

#### Storage containers

Separating data by type matters enormously during incident recovery. Searching through a mixed pile of documents, database dumps, and application files under pressure is error-prone. Three containers keeps each data type cleanly isolated.

`container_access_type = "private"` means no public internet access. Files can only be accessed by authenticated Azure identities or connection strings.

```hcl
resource "azurerm_storage_container" "documents" {
  name                  = "documents"
  storage_account_name  = azurerm_storage_account.backup.name
  container_access_type = "private"
}

resource "azurerm_storage_container" "database_exports" {
  name                  = "database-exports"
  storage_account_name  = azurerm_storage_account.backup.name
  container_access_type = "private"
}

resource "azurerm_storage_container" "application_files" {
  name                  = "application-files"
  storage_account_name  = azurerm_storage_account.backup.name
  container_access_type = "private"
}
```

#### Lifecycle management policy

Azure has four storage tiers — Hot, Cool, Cold, and Archive. Each is progressively cheaper to store but more expensive to retrieve. This policy moves files between tiers automatically based on age, keeping costs under control without manual intervention.

- `base_blob` rule: applies to the current (live) version of each file
- `version` rule: applies to superseded versions — kept 30 days, then deleted

```hcl
resource "azurerm_storage_management_policy" "lifecycle" {
  storage_account_id = azurerm_storage_account.backup.id

  rule {
    name    = "backup-lifecycle"
    enabled = true

    filters {
      blob_types   = ["blockBlob"]
      prefix_match = ["documents/", "database-exports/", "application-files/"]
    }

    actions {
      base_blob {
        tier_to_cool_after_days_since_modification_greater_than    = 30
        tier_to_archive_after_days_since_modification_greater_than = 90
        delete_after_days_since_modification_greater_than          = 365
      }

      version {
        delete_after_days_since_creation = 30
      }
    }
  }
}
```

#### Log Analytics workspace

```hcl
resource "azurerm_log_analytics_workspace" "main" {
  name                = "law-backup-${var.yourname}"
  location            = var.location
  resource_group_name = azurerm_resource_group.main.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
  tags                = var.tags
}
```

#### Diagnostic settings

Routes all storage activity logs to Log Analytics. `StorageWrite` records every file write — the signal that backups are landing. Together with `StorageRead` and `StorageDelete`, this produces a complete audit trail of everything that has happened to your backup data.

```hcl
resource "azurerm_monitor_diagnostic_setting" "storage_logs" {
  name                       = "diag-storage-to-law"
  target_resource_id         = "${azurerm_storage_account.backup.id}/blobServices/default"
  log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id

  enabled_log { category = "StorageRead"   }
  enabled_log { category = "StorageWrite"  }
  enabled_log { category = "StorageDelete" }

  metric {
    category = "Transaction"
    enabled  = true
  }
}
```

#### Action group and Logic App

```hcl
resource "azurerm_monitor_action_group" "backup_alerts" {
  name                = "ag-backup-${var.yourname}"
  resource_group_name = azurerm_resource_group.main.name
  short_name          = "backupalert"

  email_receiver {
    name                    = "owner-email"
    email_address           = var.alert_email
    use_common_alert_schema = true
  }

  tags = var.tags
}

resource "azurerm_logic_app_workflow" "backup_confirmation" {
  name                = "la-backup-confirm-${var.yourname}"
  location            = var.location
  resource_group_name = azurerm_resource_group.main.name
  tags                = var.tags
}
```

#### Monitor alert — detect if backups stop

This alert fires if the storage account receives zero write transactions in a 24-hour window. The `dimension` filter on `ApiName` scopes the transaction count to only `PutBlob` and `PutBlock` operations — actual file writes — so the alert does not fire on quiet read-only periods.

```hcl
resource "azurerm_monitor_metric_alert" "no_writes" {
  name                = "alert-no-backup-writes"
  resource_group_name = azurerm_resource_group.main.name
  scopes              = [azurerm_storage_account.backup.id]
  description         = "Fires if no files have been written to backup storage in 24 hours."
  severity            = 2
  frequency           = "PT1H"
  window_size         = "P1D"

  criteria {
    metric_namespace = "Microsoft.Storage/storageAccounts"
    metric_name      = "Transactions"
    aggregation      = "Total"
    operator         = "LessThan"
    threshold        = 1

    dimension {
      name     = "ApiName"
      operator = "Include"
      values   = ["PutBlob", "PutBlock"]
    }
  }

  action {
    action_group_id = azurerm_monitor_action_group.backup_alerts.id
  }

  tags = var.tags
}
```

---

### Step 4 — outputs.tf

```hcl
output "storage_account_name" {
  value = azurerm_storage_account.backup.name
}

output "storage_account_connection_string" {
  value     = azurerm_storage_account.backup.primary_connection_string
  sensitive = true
}

output "log_analytics_workspace_id" {
  value = azurerm_log_analytics_workspace.main.id
}

output "logic_app_endpoint" {
  value = azurerm_logic_app_workflow.backup_confirmation.access_endpoint
}
```

> `sensitive = true` on the connection string prevents Terraform from printing it in plain text. To view it: `terraform output -raw storage_account_connection_string`

---

### Step 5 — Deploy

```bash
terraform init
terraform plan
terraform apply
```

Expect **11 resources** to be created. Deployment takes approximately 2–3 minutes.

---

### Step 6 — Configure the Daily Confirmation Logic App

The Logic App shell is provisioned by Terraform. Its trigger and actions are configured in the Azure Portal.

1. In the portal, navigate to `la-backup-confirm-[yourname]`
2. Click **Logic app designer**
3. Click **Add a trigger** → search for `Recurrence` → select **Recurrence**
4. Set **Frequency** to `Day`, **Interval** to `1`, and **At these hours** to `8` (08:00 AM)
5. Click **+ New step** → search `Azure Blob Storage` → select **List blobs**
6. Paste the connection string from `terraform output -raw storage_account_connection_string`
7. Set the container to `documents`
8. Click **+ New step** → **Office 365 Outlook** → **Send an email (V2)**
9. Fill in the email fields:

| Field | Value |
|---|---|
| To | your alert email address |
| Subject | `Daily Backup Confirmation — @{formatDateTime(utcNow(), 'yyyy-MM-dd')}` |
| Body | `Backup system status: Active. Files in documents container: @{length(body('List_blobs')?['value'])}. All backup containers are protected and healthy.` |

10. Click **Save**

---

### Step 7 — Upload a Test File and Verify Versioning

Upload an initial file:

**macOS:**
```bash
echo "Backup test file created $(date)" > /tmp/backup_test.txt

az storage blob upload \
  --account-name stbackupdane \
  --container-name documents \
  --name test/backup_test.txt \
  --file /tmp/backup_test.txt \
  --auth-mode login
```

**Windows (PowerShell):**
```powershell
"Backup test file created $(Get-Date)" | Out-File -FilePath "$env:TEMP\backup_test.txt" -Encoding utf8

az storage blob upload `
  --account-name stbackupdane `
  --container-name documents `
  --name test/backup_test.txt `
  --file "$env:TEMP\backup_test.txt" `
  --auth-mode login
```

Overwrite the file to create a second version:

**macOS:**
```bash
echo "Updated content — second version $(date)" > /tmp/backup_test.txt

az storage blob upload \
  --account-name stbackupdane \
  --container-name documents \
  --name test/backup_test.txt \
  --file /tmp/backup_test.txt \
  --auth-mode login \
  --overwrite
```

**Windows (PowerShell):**
```powershell
"Updated content — second version $(Get-Date)" | Out-File -FilePath "$env:TEMP\backup_test.txt" -Encoding utf8

az storage blob upload `
  --account-name stbackupdane `
  --container-name documents `
  --name test/backup_test.txt `
  --file "$env:TEMP\backup_test.txt" `
  --auth-mode login `
  --overwrite
```

List all versions to confirm both exist:

**macOS:**
```bash
az storage blob list \
  --account-name stbackupdane \
  --container-name documents \
  --include v \
  --auth-mode login \
  --output table
```

**Windows (PowerShell):**
```powershell
az storage blob list `
  --account-name stbackupdane `
  --container-name documents `
  --include v `
  --auth-mode login `
  --output table
```

You should see **two rows** for `test/backup_test.txt` — the current version and one previous version. This confirms versioning is working correctly.

---

## Verification Checklist

- [ ] Storage account `stbackup[yourname]` visible in the Azure Portal
- [ ] **Data management → Versioning** shows `Enabled`
- [ ] **Data management → Lifecycle management** shows the `backup-lifecycle` rule
- [ ] Three containers exist: `documents`, `database-exports`, `application-files`
- [ ] Logic App `la-backup-confirm-[yourname]` shows a Recurrence trigger in the designer
- [ ] Alert rule `alert-no-backup-writes` visible under **Monitor → Alerts**
- [ ] Test file upload produced two versions in blob list output

---

## Troubleshooting

| Error | Cause | Resolution |
|---|---|---|
| `StorageErrorCode: BlobAccessTierNotSupported` | Archive tier not available for GRS in some regions | Increase `tier_to_archive_after_days` or remove the archive rule temporarily |
| Logic App blob connection fails | Incorrect connection string | Run `terraform output -raw storage_account_connection_string` and paste the full string |
| Alert fires immediately after deploy | No write activity yet | Upload a file using Step 7 — the alert evaluates a 24-hour window |
| Two versions not visible in the portal | Portal hides versions by default | In the container view, toggle **Show versions** |

---

## Teardown

To destroy all provisioned resources and avoid ongoing costs:

```bash
terraform destroy
```

> Confirm with `yes` when prompted. All resources within `rg-backup-[yourname]` will be permanently deleted.

---

## Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Geo-redundant storage | `account_replication_type = "GRS"` |
| Blob versioning | `versioning_enabled = true` inside `blob_properties` |
| Automated cost management | `azurerm_storage_management_policy` lifecycle rules |
| Centralised logging | Diagnostic settings routing to Log Analytics |
| Proactive alerting | `azurerm_monitor_metric_alert` watching write transactions |
| Event-driven automation | Logic App with Recurrence trigger and Outlook connector |
| Infrastructure as Code | All resources defined and deployed via Terraform |

---

## Resources

- [Azure Blob Storage documentation](https://learn.microsoft.com/en-us/azure/storage/blobs/)
- [Blob versioning overview](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview)
- [Storage lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
- [Azure Logic Apps documentation](https://learn.microsoft.com/en-us/azure/logic-apps/)
- [Azure Monitor metric alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-metric)
- [Terraform AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
