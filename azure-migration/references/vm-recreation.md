# VM Recreation Playbook

Use this when VMs **cannot be moved** cross-subscription (Marketplace plan VMs, or VNet blocked by App Gateway).

## Step-by-Step

### 1. Collect VM config before deletion

```bash
# For each VM, capture: size, zone, OS type, NIC names, private IPs, NSG rules
az vm show --subscription <SUB> -g <RG> -n <VM> \
  --query "{size:hardwareProfile.vmSize,zone:zones[0],osType:storageProfile.osDisk.osType,osDisk:storageProfile.osDisk.name,nics:networkProfile.networkInterfaces[].id}" -o json

# Get NIC private IP + PIP association
az network nic show --subscription <SUB> -g <RG> -n <NIC> \
  --query "{privateIp:ipConfigurations[0].privateIPAddress,pip:ipConfigurations[0].publicIPAddress.id,subnet:ipConfigurations[0].subnet.id}" -o json

# Get NSG rules
az network nsg show --subscription <SUB> -g <RG> -n <NSG> \
  --query "securityRules[].{name:name,priority:priority,direction:direction,access:access,protocol:protocol,src:sourceAddressPrefix,srcPort:sourcePortRange,dst:destinationAddressPrefix,dstPort:destinationPortRange}" -o table
```

### 2. Deallocate VMs

```bash
az vm deallocate --subscription <SUB> -g <RG> -n <VM> --no-wait

# Poll (macOS-safe — no `az vm wait`)
until az vm get-instance-view --subscription <SUB> -g <RG> -n <VM> \
  --query "instanceView.statuses[?starts_with(code,'PowerState')].displayStatus" -o tsv \
  | grep -q "deallocated"; do sleep 15; done
```

### 3. Snapshot OS disks

```bash
DISK=$(az vm show --subscription <SUB> -g <RG> -n <VM> \
  --query storageProfile.osDisk.name -o tsv)

az snapshot create \
  --subscription <SUB> -g <RG> \
  -n snap-osdisk-<VM>-$(date +%Y%m%d%H%M) \
  --source "$DISK" --sku Standard_LRS
```

### 4. Move snapshots to target

```bash
SNAP_IDS=$(az snapshot list --subscription <SOURCE_SUB> -g <SOURCE_RG> \
  --query "[].id" -o tsv | tr '\n' ' ')
az resource move --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> --ids $SNAP_IDS
```

### 5. Create OS disks from snapshots in target

```bash
SNAP_ID=$(az snapshot show --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <SNAP_NAME> --query id -o tsv)

az disk create --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n osdisk-<VM> -l <LOCATION> \
  --source "$SNAP_ID" --sku Premium_LRS --zone 1
```

> ⚠️ Wait for snapshot move ARM lock to clear before creating disks in same RG.

### 6. Delete source VMs (keep disks + NICs)

```bash
az vm delete --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <VM> --yes
# Disks and NICs are retained by default
```

### 7. Create VMs in target

```bash
# Accept Marketplace terms if needed
az vm image terms accept --subscription <TARGET_SUB> \
  --publisher <PUBLISHER> --offer <PRODUCT> --plan <PLAN>

# Create VM from OS disk
az vm create --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <VM> -l <LOCATION> \
  --size <SIZE> --zone 1 \
  --nics <NIC_NAME> \
  --attach-os-disk osdisk-<VM> \
  --os-type Linux \
  --plan-name <PLAN> --plan-product <PRODUCT> --plan-publisher <PUBLISHER>
  # Omit --plan-* for non-Marketplace VMs
```

## Marketplace Plan Discovery

```bash
# Get plan info from existing VM
az vm show --subscription <SUB> -g <RG> -n <VM> \
  --query "plan" -o json
# Returns: {"name": "...", "product": "...", "publisher": "..."}
```

## Known Marketplace Plans

| Image | publisher | product | plan |
|---|---|---|---|
| OpenLiteSpeed WordPress | litespeedtechnologies | openlitespeed-wordpress | wordpress-2023 |
| Ubuntu Pro | canonical | 0001-com-ubuntu-pro-jammy | pro-22_04-lts |
| RHEL | redhat | rhel | 9-lvm-gen2 |
