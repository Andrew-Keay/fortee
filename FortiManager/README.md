# FortiManager — single NIC on an existing network

Deploys a single FortiManager VM onto an **existing** virtual network and subnet with a **static private IP** and **no public IP**. There is no VNET, NSG, or public IP created by this template — only the VM, its NIC, and data disks.

## Deploy

Both buttons use the same [`azuredeploy.json`](azuredeploy.json); they differ only in the custom UI used to select the network.

| Network picker | Behaviour | Deploy |
|----------------|-----------|--------|
| **Resource selector** _(recommended)_ | VNET is chosen from a dropdown of existing VNETs; the subnet dropdown is populated from the selected VNET. No "create new" option. | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiManager%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiManager%2FcreateUiDefinition.resourceselector.json) |
| **VNET combo** | Standard `VirtualNetworkCombo`. Toggle to "Use existing" to pick an existing VNET/subnet. A "Create new" option is shown but is **not** supported by this template. | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiManager%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiManager%2FcreateUiDefinition.json) |

[![Visualize](https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/1-CONTRIBUTION-GUIDE/images/visualizebutton.svg?sanitize=true)](http://armviz.io/#/?load=https%3A%2F%2Fraw.githubusercontent.com%2FAndrew-Keay%2Ffortee%2Fmain%2FFortiManager%2Fazuredeploy.json)

> **Note:** the buttons load the template directly from `raw.githubusercontent.com`, so the files must be pushed to the `main` branch of `Andrew-Keay/fortee` and be publicly readable. If you fork, rename, or move the repo, update the URLs in this README.

## Prerequisites

- An **existing virtual network and subnet** in the same region and subscription you deploy into. The VNET may live in a different resource group — its resource group is resolved automatically.
- A **free static IPv4 address** within the chosen subnet's range.
- The FortiManager Marketplace image terms must be accepted once per subscription:
  ```bash
  az vm image terms accept --publisher fortinet --offer fortinet-fortimanager --plan fortinet-fortimanager
  ```
- For BYOL licensing, a `.lic` file from <https://support.fortinet.com> (optional — leave blank for PAYG).

## What gets deployed

- `Microsoft.Network/networkInterfaces` — single NIC, static private IP, attached to the existing subnet. No NSG, no public IP.
- `Microsoft.Compute/virtualMachines` — the FortiManager VM, plus the configured number of data disks.

## Key parameters

| Parameter | Description |
|-----------|-------------|
| `adminUsername` / `adminPassword` | FortiManager admin credentials. |
| `namePrefix` | Prefix for deployed resource names (VM becomes `<prefix>-FMG-A`). |
| `imageVersion` | FortiManager version (`6.4.6`–`7.0.3` or `latest`). |
| `instanceType` | VM size. |
| `vnetName` / `vnetResourceGroup` | Existing VNET and its resource group. |
| `subnet1Name` | Existing subnet for the FortiManager. |
| `subnet1IPAddress` | Static private IP to assign to the NIC. |
| `dataDiskCount` / `dataDiskSize` / `diskType` | Log/data disk configuration. |
| `additionalCustomData` | Extra FortiManager CLI config appended to the provisioning config. |
| `fortiManagerLicenseBYOL` | BYOL license content (leave empty for PAYG). |

## Connectivity

With no public IP, the FortiManager is only reachable over the private network — via VPN, ExpressRoute, a jump host, or peered networks.

## Files

| File | Purpose |
|------|---------|
| [`azuredeploy.json`](azuredeploy.json) | ARM template (shared by both UIs). |
| [`azuredeploy.parameters.json`](azuredeploy.parameters.json) | Example parameter file for CLI/PowerShell deployment. |
| [`createUiDefinition.resourceselector.json`](createUiDefinition.resourceselector.json) | Portal UI — existing networks only (resource selector + ARM-API subnet dropdown). |
| [`createUiDefinition.json`](createUiDefinition.json) | Portal UI — `VirtualNetworkCombo` variant. |
