# App Gateway Migration Playbook

Application Gateways and WAF Policies are **permanently unmovable** across subscriptions (`MoveNotSupported`). The only path is delete-and-recreate.

## Prerequisites

Before deleting source App Gateway, **export full config**:

```bash
az network application-gateway show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <AGW_NAME> \
  -o json > agw-config.json

az network application-gateway waf-policy show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <WAF_POLICY_NAME> \
  -o json > waf-policy.json
```

Parse key info for recreation:
```bash
python3 -c "
import json,sys
d = json.load(open('agw-config.json'))
print('SSL Certs:', [c['name'] for c in d.get('sslCertificates',[])])
print('Backend Pools:', [(p['name'], [a.get('ipAddress') for a in p.get('backendAddresses',[])]) for p in d.get('backendAddressPools',[])])
print('Listeners:', [(l['name'], l.get('protocol'), l.get('hostNames') or l.get('hostName')) for l in d.get('httpListeners',[])])
print('Rules:', [(r['name'], r.get('httpListener',{}).get('id','').split('/')[-1]) for r in d.get('requestRoutingRules',[])])
"
```

## ⚠️ SSL Certificate Limitation

**Private keys are NEVER returned by ARM API.** `publicCertData` = public cert chain only.

Options:
1. **Use real PFX** — provide original certificate files to upload after recreation
2. **Use Key Vault** — store cert in KV and reference via `--key-vault-secret-id`
3. **Use self-signed placeholder** — create gateway config first, replace cert after

```bash
# Generate self-signed placeholder PFX
openssl req -x509 -newkey rsa:2048 -keyout /tmp/cert.key -out /tmp/cert.crt \
  -days 365 -nodes -subj "/CN=yourdomain.com" \
  -addext "subjectAltName=DNS:yourdomain.com,DNS:*.yourdomain.com" 2>/dev/null
openssl pkcs12 -export -out /tmp/cert.pfx \
  -inkey /tmp/cert.key -in /tmp/cert.crt -passout pass:TempPass123
```

## Migration Steps

### Step 1 — Remove Delete Lock (if any)
```bash
az lock delete --name <LOCK_NAME> \
  --resource-group <SOURCE_RG> \
  --resource-name <PIP_NAME> \
  --resource-type Microsoft.Network/publicIPAddresses \
  --subscription <SOURCE_SUB>
```

### Step 2 — Delete App Gateway + WAF Policy
```bash
az network application-gateway delete \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <AGW_NAME>
# Poll until deleted (10-15 min for WAF_v2)
until az network application-gateway show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <AGW_NAME> \
  2>&1 | grep -qi "not found"; do
  echo "Deleting..."; sleep 30
done

az network application-gateway waf-policy delete \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <WAF_POLICY_NAME>
```

### Step 3 — Move PIP to Target
```bash
PIP_ID=$(az network public-ip show \
  --subscription <SOURCE_SUB> -g <SOURCE_RG> -n <PIP_NAME> --query id -o tsv)
az resource move \
  --destination-group <TARGET_RG> \
  --destination-subscription-id <TARGET_SUB> \
  --ids "$PIP_ID"
```

### Step 4 — Create WAF Policy in Target
```bash
az network application-gateway waf-policy create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <WAF_POLICY_NAME> -l <LOCATION> \
  --type OWASP --version 3.2

# Full WAF config via REST PUT (supports custom rules, exclusions, policy settings)
az rest --method put \
  --url "https://management.azure.com/subscriptions/<TARGET_SUB>/resourceGroups/<TARGET_RG>/providers/Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies/<WAF_POLICY_NAME>?api-version=2024-05-01" \
  --body '{
    "location": "<LOCATION>",
    "properties": {
      "policySettings": {"state": "Enabled", "mode": "Detection"},
      "customRules": [
        {
          "name": "<RULE_NAME>",
          "priority": 100,
          "ruleType": "MatchRule",
          "action": "Allow",
          "state": "Enabled",
          "matchConditions": [{
            "matchVariables": [{"variableName": "RequestUri"}],
            "operator": "BeginsWith",
            "matchValues": ["<VALUE>"]
          }]
        }
      ],
      "managedRules": {
        "managedRuleSets": [{"ruleSetType": "OWASP", "ruleSetVersion": "3.2", "ruleGroupOverrides": []}],
        "exclusions": []
      }
    }
  }'
```

### Step 5 — Create App Gateway Skeleton
```bash
az network application-gateway create \
  --subscription <TARGET_SUB> -g <TARGET_RG> \
  -n <AGW_NAME> -l <LOCATION> \
  --sku WAF_v2 --capacity 1 --zones 1 2 3 \
  --public-ip-address <PIP_NAME> \
  --subnet "<VNET_SUBNET_ID>" \
  --waf-policy "<WAF_POLICY_ID>" \
  --servers <PLACEHOLDER_IP> \
  --frontend-port 80 \
  --priority 100
# Poll: ~10-15 min
```

### Step 6 — Upload SSL Certs
```bash
az network application-gateway ssl-cert create \
  --subscription <TARGET_SUB> -g <TARGET_RG> --gateway-name <AGW_NAME> \
  -n <CERT_NAME> --cert-file ./cert.pfx --cert-password TempPass123
```

### Step 7 — Apply Full Config via REST PUT

Build ARM JSON with all components and PUT in one shot (avoids 5-min wait per CLI change):

```json
{
  "location": "<LOCATION>",
  "zones": ["1","2","3"],
  "properties": {
    "sku": {"name": "WAF_v2", "tier": "WAF_v2"},
    "autoscaleConfiguration": {"minCapacity": 0, "maxCapacity": 2},
    "firewallPolicy": {"id": "<WAF_POLICY_ID>"},
    "gatewayIPConfigurations": [{"name": "appGatewayFrontendIP",
      "properties": {"subnet": {"id": "<SUBNET_ID>"}}}],
    "frontendIPConfigurations": [{"name": "appGatewayFrontendIP",
      "properties": {"publicIPAddress": {"id": "<PIP_ID>"}}}],
    "sslCertificates": [
      {"name": "<CERT_NAME>", "id": "<AGW_BASE_ID>/sslCertificates/<CERT_NAME>"}
    ],
    "frontendPorts": [
      {"name": "port-http-01",  "properties": {"port": 80}},
      {"name": "port-https-01", "properties": {"port": 443}}
    ],
    "backendAddressPools": [
      {"name": "<POOL_NAME>", "properties": {"backendAddresses": [{"ipAddress": "<IP>"}]}}
    ],
    "backendHttpSettingsCollection": [
      {"name": "<SETTINGS_NAME>", "properties": {"port": 80, "protocol": "Http", "requestTimeout": 120, "pickHostNameFromBackendAddress": true}}
    ],
    "httpListeners": [
      {"name": "<LISTENER_NAME>", "properties": {
        "frontendIPConfiguration": {"id": "<AGW_BASE_ID>/frontendIPConfigurations/appGatewayFrontendIP"},
        "frontendPort": {"id": "<AGW_BASE_ID>/frontendPorts/port-https-01"},
        "protocol": "Https",
        "sslCertificate": {"id": "<AGW_BASE_ID>/sslCertificates/<CERT_NAME>"},
        "hostNames": ["yourdomain.com", "www.yourdomain.com"]
      }}
    ],
    "requestRoutingRules": [
      {"name": "<RULE_NAME>", "properties": {
        "ruleType": "Basic",
        "priority": 10,
        "httpListener": {"id": "<AGW_BASE_ID>/httpListeners/<LISTENER_NAME>"},
        "backendAddressPool": {"id": "<AGW_BASE_ID>/backendAddressPools/<POOL_NAME>"},
        "backendHttpSettings": {"id": "<AGW_BASE_ID>/backendHttpSettingsCollection/<SETTINGS_NAME>"}
      }}
    ]
  }
}
```

```bash
az rest --method put \
  --url "https://management.azure.com/subscriptions/<TARGET_SUB>/resourceGroups/<TARGET_RG>/providers/Microsoft.Network/applicationGateways/<AGW_NAME>?api-version=2024-05-01" \
  --body @agw-full-config.json
```

> ⚠️ `frontendIPConfigurations` name **cannot be changed** on WAF_v2 after creation. Use the auto-assigned name (`appGatewayFrontendIP`), not the name from the source config.

## After Migration

- Update DNS to new PIP IP address
- Replace self-signed certs with real PFX:
  ```bash
  az network application-gateway ssl-cert update \
    --subscription <TARGET_SUB> -g <TARGET_RG> --gateway-name <AGW_NAME> \
    -n <CERT_NAME> --cert-file ./real-cert.pfx --cert-password <PASSWORD>
  ```
- Test health probes and backend connectivity
- Add delete lock to new PIP if desired:
  ```bash
  az lock create --name <LOCK_NAME> --lock-type CanNotDelete \
    --resource-group <TARGET_RG> \
    --resource-name <PIP_NAME> \
    --resource-type Microsoft.Network/publicIPAddresses \
    --subscription <TARGET_SUB>
  ```
