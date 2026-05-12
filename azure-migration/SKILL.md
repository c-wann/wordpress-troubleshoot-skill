---
name: azure-migration
description: "Azure resource and subscription migration. Covers cross-subscription resource moves, VM recreation from OS disk snapshots, App Gateway migration, VNet/NIC/PIP dependency ordering, Marketplace VM handling, and provider registration. USE FOR: migrate resource group, move resources to another subscription, cross-subscription migration, move VMs, recreate VMs from snapshot, move App Gateway, move PIP, move VNet, detach PIP before move, provider registration, unmovable resources, Marketplace plan VMs, Azure migration playbook."
---

# Azure Cross-Subscription Migration

## Quick Decision Table

| Resource Type | Moveable Cross-Sub? | Strategy |
|---|---|---|
| Virtual Machine | ✅ (if no Marketplace plan) | Move; detach PIPs first |
| Managed Disk | ✅ | Move with VM |
| NIC | ✅ | Move with VM (after PIP detach) |
| VNet / NSG | ✅ | Move with VM batch (if no App GW) |
| Standard PIP (detached) | ✅ | Detach → move → reattach |
| Snapshot | ✅ | Move first (separate batch) |
| Storage Account | ✅ | Move in first batch |
| App Gateway | ❌ MoveNotSupported | Delete → recreate in target |
| WAF Policy | ❌ MoveNotSupported | Delete → recreate in target |
| B2C Directory | ❌ | Leave in source |
| Marketplace plan VM | ❌ ResourceMoveValidationFailed | Snapshot → recreate in target |

---

## Phase 0 — Prepare

```bash
# 1. List all resources in source RG
az resource list \
  --subscription <SOURCE_SUB> \
  -g <SOURCE_RG> \
  --query "[].{name:name,type:type,id:id}" -o table

# 2. Create target RG
az group create \
  --subscription <TARGET_SUB> \
  -n <TARGET_RG> \
  -l <LOCATION>

# 3. Register required providers in target sub
for provider in Microsoft.Compute Microsoft.Network Microsoft.Storage \
  Microsoft.KeyVault Microsoft.Web Microsoft.Sql; do
  az provider register --subscription <TARGET_SUB> -n $provider
done

# 4. Validate move (dry-run)
az resource invoke-action \
  --action validateMoveResources \
  --ids $(az group show --subscription <SOURCE_SUB> -g <SOURCE_RG> --query id -o tsv) \
  --request-body "{\"resources\":[\"<RESOURCE_ID>\"],\"targetResourceGroup\":\"<TARGET_RG_ID>\"}"
```

---

## Phase 1 — Classify Resources

**Always separate into batches by dependency order:**

| Batch | Contents | Why First |
|---|---|---|
| 1 | Snapshots, Storage Accounts | No dependencies |
| 2 | VMs + Disks + NICs + VNets + NSGs | Core batch (PIPs must be detached first) |
| 3 | PIPs (Standard SKU, detached) | After NICs are in target |
| ∞ | App GW, WAF Policy, B2C | Cannot move — handle separately |

---

## Phase 2 — Handle PIPs Before Moving VMs

Standard SKU PIPs **cannot be moved while attached** to NICs.

```bash
# Detach PIP from NIC
NIC_ID=$(az vm nic show --subscription <SUB> -g <RG> --vm-name <VM> --nic <NIC> --query id -o tsv)

az network nic ip-config update \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  --nic-name <NIC_NAME> -n ipconfig1 \
  --remove publicIpAddress

# After VMs+NICs are moved to target, move PIP separately
PIP_ID=$(az network public-ip show --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <PIP_NAME> --query id -o tsv)
az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids "$PIP_ID"

# Reattach PIP in target
az network nic ip-config update \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  --nic-name <NIC_NAME> -n ipconfig1 \
  --public-ip-address <PIP_NAME>
```

---

## Phase 3 — Move Resources

```bash
# Build space-separated resource ID list
IDS=$(az resource list --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  --query "[?type=='Microsoft.Compute/virtualMachines' || type=='Microsoft.Compute/disks' || type=='Microsoft.Network/networkInterfaces' || type=='Microsoft.Network/virtualNetworks' || type=='Microsoft.Network/networkSecurityGroups'].id" \
  -o tsv | tr '\n' ' ')

az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids $IDS
```

> ⚠️ **`NotificationAfterMoveFailed`** — ARM may report failure even when resources ARE moved. Always verify actual location with `az resource show` before retrying.

> ⚠️ **`ResourcesBeingMoved` lock** — ARM locks source RG during any active move. No other write ops until lock clears (30–90 min for large VM batches). Poll with:
> ```bash
> az resource list --subscription <SOURCE_SUB> -g <SOURCE_RG> --query "[].resourceGroup" -o tsv | head -1
> ```

---

## Phase 4 — Recreate Unmovable VMs (Marketplace or App GW–blocked)

### 4a — Create OS Disk Snapshots in Source

```bash
# Deallocate VM first (best practice for consistency)
az vm deallocate --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <VM_NAME> --no-wait

# Get OS disk name
DISK=$(az vm show --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <VM_NAME> \
  --query storageProfile.osDisk.name -o tsv)

# Snapshot it
az snapshot create \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  -n snap-osdisk-<VM_NAME>-$(date +%Y%m%d%H%M) \
  --source "$DISK" \
  --sku Standard_LRS
```

### 4b — Move Snapshots to Target

```bash
SNAP_IDS=$(az snapshot list --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  --query "[].id" -o tsv | tr '\n' ' ')

az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids $SNAP_IDS
```

### 4c — Create Managed Disks from Snapshots in Target

```bash
SNAP_ID=$(az snapshot show --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <SNAP_NAME> --query id -o tsv)

az disk create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n osdisk-<VM_NAME> \
  --source "$SNAP_ID" \
  --sku Premium_LRS \
  --zone 1
```

### 4d — Recreate Network (VNet → NSG → PIP → NIC)

```bash
# VNet
az network vnet create --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <VNET_NAME> -l <LOCATION> --address-prefix 10.x.0.0/16

az network vnet subnet create --subscription <TARGET_SUB> -g <TARGET_RG> \
  --vnet-name <VNET_NAME> -n <SUBNET_NAME> --address-prefix 10.x.y.0/24

# NSG + rules
az network nsg create --subscription <TARGET_SUB> -g <TARGET_RG> -n <NSG_NAME> -l <LOCATION>
az network nsg rule create --subscription <TARGET_SUB> -g <TARGET_RG> --nsg-name <NSG_NAME> \
  -n AllowSSH --priority 300 --protocol Tcp --destination-port-ranges 22 --access Allow

# Standard Zone PIP
az network public-ip create --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <PIP_NAME> -l <LOCATION> --sku Standard --zone 1 --allocation-method Static

# NIC (same private IP)
az network nic create --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <NIC_NAME> -l <LOCATION> \
  --vnet-name <VNET_NAME> --subnet <SUBNET_NAME> \
  --network-security-group <NSG_NAME> \
  --public-ip-address <PIP_NAME> \
  --private-ip-address 10.x.y.z
```

### 4e — Recreate VM from OS Disk

```bash
# Standard (non-Marketplace) VM
az vm create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <VM_NAME> -l <LOCATION> \
  --size <VM_SIZE> \
  --zone 1 \
  --nics <NIC_NAME> \
  --attach-os-disk osdisk-<VM_NAME> \
  --os-type Linux

# Marketplace plan VM — MUST include --plan-* flags even with --attach-os-disk
az vm create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <VM_NAME> -l <LOCATION> \
  --size <VM_SIZE> \
  --zone 1 \
  --nics <NIC_NAME> \
  --attach-os-disk osdisk-<VM_NAME> \
  --os-type Linux \
  --plan-name <PLAN_NAME> \
  --plan-product <PRODUCT> \
  --plan-publisher <PUBLISHER>
```

> 💡 Accept Marketplace terms in target sub first:
> ```bash
> az vm image terms accept \
>   --subscription <TARGET_SUB> \
>   --publisher <PUBLISHER> --offer <PRODUCT> --plan <PLAN_NAME>
> ```

---

## Phase 5 — App Gateway Migration (Delete & Recreate)

App Gateways are **never moveable** (`MoveNotSupported`). Migrate by:

### 5a — Export config from source
```bash
az network application-gateway show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  -n <AGW_NAME> -o json > agw-config.json

az network application-gateway waf-policy show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  -n <WAF_POLICY_NAME> -o json > waf-policy.json
```

### 5b — Delete source (frees PIP + VNet subnet)
```bash
# Remove delete lock first if any
az lock delete --name <LOCK_NAME> \
  --resource-group <SOURCE_RG> \
  --resource-name <PIP_NAME> \
  --resource-type Microsoft.Network/publicIPAddresses \
  --subscription <SOURCE_SUB>

az network application-gateway delete \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <AGW_NAME>

az network application-gateway waf-policy delete \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <WAF_POLICY_NAME>
```

### 5c — Move PIP to target
```bash
PIP_ID=$(az network public-ip show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <PIP_NAME> --query id -o tsv)
az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids "$PIP_ID"
```

### 5d — Recreate WAF Policy in target
```bash
az network application-gateway waf-policy create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <WAF_POLICY_NAME> -l <LOCATION> \
  --type OWASP --version 3.2

# Apply settings via REST (PUT is more reliable than CLI for full config)
az rest --method put \
  --url "https://management.azure.com/subscriptions/<TARGET_SUB>/resourceGroups/<TARGET_RG>/providers/Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies/<WAF_POLICY_NAME>?api-version=2024-05-01" \
  --body @waf-policy-body.json
```

### 5e — Recreate App Gateway in target via REST PUT

```bash
# Create skeleton first (gets AGW infrastructure ready)
az network application-gateway create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <AGW_NAME> -l <LOCATION> \
  --sku WAF_v2 --capacity 1 --zones 1 2 3 \
  --public-ip-address <PIP_NAME> \
  --subnet "<TARGET_VNET_SUBNET_ID>" \
  --waf-policy "<WAF_POLICY_ID>" \
  --servers <ANY_IP> \
  --frontend-port 80 \
  --priority 100

# Upload SSL certs
az network application-gateway ssl-cert create \
  --subscription <TARGET_SUB> -g <TARGET_RG> --gateway-name <AGW_NAME> \
  -n <CERT_NAME> --cert-file ./cert.pfx --cert-password <PASSWORD>

# Apply full config via single REST PUT (fastest — avoids per-change 5-min wait)
az rest --method put \
  --url "https://management.azure.com/subscriptions/<TARGET_SUB>/resourceGroups/<TARGET_RG>/providers/Microsoft.Network/applicationGateways/<AGW_NAME>?api-version=2024-05-01" \
  --body @agw-full-config.json
```

> ⚠️ **SSL Certificate private keys are NOT recoverable from ARM API** — `publicCertData` is public cert only. You must provide original PFX files. Use self-signed placeholders if needed:
> ```bash
> openssl req -x509 -newkey rsa:2048 -keyout cert.key -out cert.crt -days 365 -nodes \
>   -subj "/CN=yourdomain.com" -addext "subjectAltName=DNS:yourdomain.com"
> openssl pkcs12 -export -out cert.pfx -inkey cert.key -in cert.crt -passout pass:TempPass123
> ```

---

## Common Gotchas

| Issue | Cause | Fix |
|---|---|---|
| `NotificationAfterMoveFailed` but resources moved | ARM reports failure; resources actually moved | Always verify with `az resource show` |
| `ResourcesBeingMoved` lock | Another move is in progress | Wait 30–90 min for ARM to release lock |
| Standard PIP move fails | PIP still attached to NIC | Detach PIP → move VM+NIC → move PIP → reattach |
| VNet can't move | App GW references a subnet | Delete App GW first or recreate in target |
| Marketplace VM move fails | `ResourceMoveValidationFailed` — plan cross-sub | Snapshot + recreate with `--plan-*` flags |
| `az vm wait --deallocated` fails on macOS | Bash 3.x / old CLI | Poll with `az vm get-instance-view` |
| VM create from disk fails (`VMMarketplaceInvalidInput`) | Missing `--plan-*` flags | Add `--plan-name/product/publisher` |
| App Gateway PUT fails `FrontendIpConfigurationNameCannotBeChanged` | Renaming frontend IP config | Keep original name (don't use name from source) |
| Frontend port 80 rule priority error | WAF_v2 requires priority on all rules from API 2021-08-01+ | Add `--priority <N>` flag |
| Bash associative arrays fail | macOS ships Bash 3.x (no `declare -A`) | Use sequential individual commands |

---

## Polling Patterns

```bash
# Poll VM deallocation (macOS-safe)
until az vm get-instance-view \
  --subscription <SUB> -g <RG> -n <VM> \
  --query "instanceView.statuses[?starts_with(code,'PowerState')].displayStatus" \
  -o tsv | grep -q "deallocated"; do
  echo "Waiting for deallocation..."; sleep 15
done

# Poll resource move completion
until az resource show --ids <RESOURCE_ID> \
  --subscription <TARGET_SUB> &>/dev/null; do
  echo "Waiting for resource in target..."; sleep 30
done

# Poll App Gateway provisioning
until [ "$(az network application-gateway show \
  --subscription <SUB> -g <RG> -n <AGW> \
  --query provisioningState -o tsv 2>&1)" = "Succeeded" ]; do
  echo "AGW provisioning..."; sleep 30
done
```

---

## References

- [VM Recreation Playbook](references/vm-recreation.md)
- [App Gateway Migration Playbook](references/appgw-migration.md)
- [Resource Moveability Matrix](references/moveability-matrix.md)
