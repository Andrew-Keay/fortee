# FortiAnalyzer — single NIC on an existing network

Deploys a single FortiAnalyzer VM onto an **existing** virtual network and subnet with a **static private IP** and **no public IP**. There is no VNET, NSG, or public IP created by this template — only the VM, its NIC, and data disks.

## Deploy

The portal UI ([`createUiDefinition.json`](createUiDefinition.json)) uses a standard `VirtualNetworkCombo` to select the network. Toggle to "Use existing" to pick an existing VNET/subnet. A "Create new" option is shown but is **not** supported by this template.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiAnalyzer%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiAnalyzer%2FcreateUiDefinition.json)

[![Visualize](https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/1-CONTRIBUTION-GUIDE/images/visualizebutton.svg?sanitize=true)](http://armviz.io/#/?load=https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiAnalyzer%2Fazuredeploy.json)

> **Note:** the button loads the template directly from `raw.githubusercontent.com`, so the files must be pushed to the `main` branch of `Andrew-Keay/fortee` and be publicly readable. If you fork, rename, or move the repo, update the URLs in this README.

## Prerequisites

- An **existing virtual network and subnet** in the same region and subscription you deploy into. The VNET may live in a different resource group — its resource group is resolved automatically.
- A **free static IPv4 address** within the chosen subnet's range.
- The FortiAnalyzer Marketplace image terms must be accepted once per subscription:
  ```bash
  az vm image terms accept --publisher fortinet --offer fortinet-fortianalyzer --plan fortinet-fortianalyzer
  ```
- For BYOL licensing, a `.lic` file from <https://support.fortinet.com> (optional — leave blank for PAYG).

## What gets deployed

- `Microsoft.Network/networkInterfaces` — single NIC, static private IP, attached to the existing subnet. No NSG, no public IP.
- `Microsoft.Compute/virtualMachines` — the FortiAnalyzer VM, plus a single log/data disk.

## Key parameters

| Parameter | Description |
|-----------|-------------|
| `adminUsername` / `adminPassword` | FortiAnalyzer admin credentials. |
| `fazName` | Full name for the FortiAnalyzer VM (NIC becomes `<fazName>-nic01`). |
| `imageVersion` | FortiAnalyzer version (`8.0.0`–`7.2.10`, or `latest`). |
| `instanceType` | VM size. |
| `vnetName` / `vnetResourceGroup` | Existing VNET and its resource group. |
| `subnet1Name` | Existing subnet for the FortiAnalyzer. |
| `subnet1IPAddress` | Static private IP to assign to the NIC. |
| `dataDiskSize` / `diskType` | Size and type of the single log/data disk. |
| `additionalCustomData` | Extra FortiAnalyzer CLI config appended to the provisioning config. |
| `fortiAnalyzerLicenseBYOL` | BYOL license content (leave empty for PAYG). |

## Connectivity

With no public IP, the FortiAnalyzer is only reachable over the private network — via VPN, ExpressRoute, a jump host, or peered networks.

## Files

| File | Purpose |
|------|---------|
| [`azuredeploy.json`](azuredeploy.json) | ARM template. |
| [`azuredeploy.parameters.json`](azuredeploy.parameters.json) | Example parameter file for CLI/PowerShell deployment. |
| [`createUiDefinition.json`](createUiDefinition.json) | Portal UI — `VirtualNetworkCombo` variant. |
