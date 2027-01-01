# Deploying a Confidential Container on Azure Container Instances

## Objective

Deploy a confidential container group on Azure Container Instances in East US with Log Analytics diagnostics, then validate the running workload in a browser.

## Resources Created

- Container group `instancecontainer`, Confidential SKU, Linux, 1 vCPU and 1.5 GB memory, East US
- Container image `mcr.microsoft.com/aci/aci-confidential-helloworld:v1` on public port 80
- Public IP address `20.75.147.247`
- Log Analytics workspace `analyticsWorkspace`, pay-as-you-go, 30 day retention

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the Log Analytics workspace

Created `analyticsWorkspace` in East US for container diagnostics and confirmed its operational status was OK for log ingestion.

![Log Analytics workspace](images/02-log-analytics-workspace.png)

### 2. Deploy the confidential container group

Created `instancecontainer` with the Confidential SKU and Linux OS type, 1 CPU and 1.5 GB memory, the confidential hello world image on public port 80, and diagnostic settings sending logs to `analyticsWorkspace`. The container group reached Running status with Succeeded provisioning state.

![Confidential container group](images/03-confidential-container-group.png)

## Validation

Browsed to `http://20.75.147.247` and received the Welcome to Confidential containers on Azure Container Instances page, confirming the confidential workload was running and reachable.

![Validate confidential container](images/04-validate-confidential-container.png)

## Key Learnings

- Confidential computing on Azure Container Instances
- Hardware-isolated container groups with memory encryption
- Container CPU and memory sizing
- Sending container diagnostics to Log Analytics
- Validating a container workload through its public IP
