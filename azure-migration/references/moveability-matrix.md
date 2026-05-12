# Azure Resource Moveability Matrix

Reference for cross-subscription resource moves via `az resource move` / ARM MoveResources API.

## Moveable Resources

| Resource Type | ARM Type | Notes |
|---|---|---|
| Virtual Machine | `Microsoft.Compute/virtualMachines` | ❌ if Marketplace plan; detach PIPs first |
| Managed Disk | `Microsoft.Compute/disks` | Move with VM |
| VM Snapshot | `Microsoft.Compute/snapshots` | Move independently |
| NIC | `Microsoft.Network/networkInterfaces` | Detach PIPs first |
| Virtual Network | `Microsoft.Network/virtualNetworks` | ❌ if App GW subnet reference |
| NSG | `Microsoft.Network/networkSecurityGroups` | Move with VNet/NIC batch |
| Standard PIP (detached) | `Microsoft.Network/publicIPAddresses` | Must be detached from NIC/LB first |
| Storage Account | `Microsoft.Storage/storageAccounts` | Move first (no deps) |
| Key Vault | `Microsoft.KeyVault/vaults` | May need access policy updates after move |
| App Service Plan | `Microsoft.Web/serverFarms` | Move with all apps in plan |
| Azure Function / Web App | `Microsoft.Web/sites` | Move with App Service Plan |
| SQL Server | `Microsoft.Sql/servers` | Move with all databases |
| SQL Database | `Microsoft.Sql/servers/databases` | Move with parent server |
| Cosmos DB | `Microsoft.DocumentDB/databaseAccounts` | ✅ |
| Container Registry | `Microsoft.ContainerRegistry/registries` | ✅ |
| AKS Cluster | `Microsoft.ContainerService/managedClusters` | ✅ (node RG moves too) |
| Service Bus | `Microsoft.ServiceBus/namespaces` | ✅ |
| Event Hub | `Microsoft.EventHub/namespaces` | ✅ |
| Log Analytics Workspace | `Microsoft.OperationalInsights/workspaces` | ✅ |

## Non-Moveable Resources

| Resource Type | ARM Type | Reason | Alternative |
|---|---|---|---|
| Application Gateway | `Microsoft.Network/applicationGateways` | Platform limit | Delete + recreate |
| WAF Policy | `Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies` | Platform limit | Delete + recreate |
| Azure AD B2C Directory | `Microsoft.AzureActiveDirectory/b2cDirectories` | Identity plane | Leave in source |
| Azure Bastion | `Microsoft.Network/bastionHosts` | Platform limit | Recreate |
| ExpressRoute Circuit | `Microsoft.Network/expressRouteCircuits` | Platform limit | Recreate |
| Azure DDoS Protection Plan | `Microsoft.Network/ddosProtectionPlans` | Platform limit | Recreate |
| Recovery Services Vault | `Microsoft.RecoveryServices/vaults` | Contains backup data | Recreate (backup data lost) |
| Marketplace plan VM | `Microsoft.Compute/virtualMachines` | Plan cross-sub restriction | Snapshot + recreate with `--plan-*` |
| PIP attached to App GW | `Microsoft.Network/publicIPAddresses` | App GW holds reference | Delete App GW first |

## Move Dependency Order

```
Batch 1 (no deps):        Snapshots, Storage Accounts
Batch 2 (core):           VMs + Disks + NICs + VNets + NSGs   (PIPs detached first)
Batch 3 (after Batch 2):  PIPs (Standard, detached)
Separate:                  App GW + WAF Policy → delete & recreate
```

## ARM Move API Limits

| Limit | Value |
|---|---|
| Max resources per move request | 800 |
| Lock duration during move | Until ARM confirms move (30–90 min for large batches) |
| Concurrent moves per RG | 1 (ARM locks RG) |
| Cross-tenant move | ❌ Not supported |
| Cross-region move | ❌ Not supported (use Azure Resource Mover for region moves) |

## CLI Quick Reference

```bash
# Move single resource
az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids "<RESOURCE_ID>"

# Move multiple resources
az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids "<ID1>" "<ID2>" "<ID3>"

# Validate before move
az resource invoke-action \
  --action validateMoveResources \
  --ids "<SOURCE_RG_ID>" \
  --request-body "{\"resources\":[\"<RESOURCE_ID>\"],\"targetResourceGroup\":\"<TARGET_RG_ID>\"}"

# Check if resources landed in target
az resource show --ids "<RESOURCE_ID>" --subscription <TARGET_SUB>
```
