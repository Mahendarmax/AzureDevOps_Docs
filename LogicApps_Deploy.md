# 🚀 Logic App Standard CI/CD Pipeline --- Azure DevOps

This repository contains the Azure DevOps pipeline used to **build and
deploy a Logic App Standard** along with its **API Connections**.

The pipeline uses the official marketplace extension:

**Azure Logic Apps (Standard) DevOps Tasks**\
https://marketplace.visualstudio.com/items?itemName=ms-logicapps-ado.azure-logic-apps-devops-tasks

## 📌 Pipeline Workflow

  -----------------------------------------------------------------------------------------------------
  Step                 Task                                              Purpose
  -------------------- ------------------------------------------------- ------------------------------
  **1. Build**         `AzureLogicAppsStandardBuild@0`                   Compiles workflow files and
                                                                         generates build artifacts +
                                                                         ZIP

  **2. Deploy          `AzureLogicAppsStandardConnectionsDeployment@0`   Deploys `connections.json` &
  Connections**                                                          connection parameters

  **3. Release**       `AzureLogicAppsStandardRelease@0`                 Deploys the Logic App Standard
                                                                         ZIP to Azure
  -----------------------------------------------------------------------------------------------------

## 🧩 Folder Structure

    repo/
     ├── src/
     │    ├── workflow.json
     │    ├── workflow.parameters.json
     │    └── workflows/
     ├── connections.json
     ├── connections.parameters.json
     └── azure-pipelines.yml

## 🧪 Complete Pipeline YAML

``` yaml
trigger:
  - main

pool:
  vmImage: 'windows-latest'

variables:
  serviceConnection: 'My-Service-Connection'
  resourceGroup: 'my-rg'
  logicAppName: 'my-logicapp'
  buildOutput: 'logicapp_build'
  zippedOutput: 'logicapp_package.zip'

steps:
- task: AzureLogicAppsStandardBuild@0
  displayName: "Build Logic App Standard Artifacts"
  inputs:
    sourceFolder: 'src'
    deploymentFolder: '$(buildOutput)'
    archiveFile: '$(zippedOutput)'
    deploymentWorkflowParametersFile: 'workflow.parameters.json'

- task: AzureLogicAppsStandardConnectionsDeployment@0
  displayName: "Deploy Logic App API Connections"
  inputs:
    connectedServiceNameARM: '$(serviceConnection)'
    subscriptionId: '<YOUR_SUBSCRIPTION_ID>'
    resourceGroupName: '$(resourceGroup)'
    appName: '$(logicAppName)'
    armTemplatePath: '$(System.DefaultWorkingDirectory)/**/connections.json'
    armTemplateParametersPath: '$(System.DefaultWorkingDirectory)/**/connections.parameters.json'

- task: AzureLogicAppsStandardRelease@0
  displayName: "Deploy Logic App Standard to Azure"
  inputs:
    connectedServiceNameARM: '$(serviceConnection)'
    resourceGroupName: '$(resourceGroup)'
    appName: '$(logicAppName)'
    package: '$(System.DefaultWorkingDirectory)/**/$(zippedOutput)'
    appSettings: |
      [
        {
          "name": "WEBSITE_RUN_FROM_PACKAGE",
          "value": "1"
        }
      ]
```


## 📝 Note on `WEBSITE_RUN_FROM_PACKAGE`

**If using Blob Storage:**
```yaml
appSettings: |
  [
    {
      "name": "WEBSITE_RUN_FROM_PACKAGE",
      "value": "https://<storage-account>.blob.core.windows.net/<container>/<package>.zip?<SAS-token>"
    }
  ]
```
- App runs directly from Blob Storage.
- Best for production, multiple slots, fast deployments, and rollback.

**If NOT using Blob Storage:**
```yaml
appSettings: |
  [
    {
      "name": "WEBSITE_RUN_FROM_PACKAGE",
      "value": "1"
    }
  ]
```
- Package is uploaded directly to App Service.
- Simple for small apps or testing, slower for large packages.

**Summary:**
- Blob used? → Use blob URL
- No Blob? → Use "1"

So basically:

Without Blob: ZIP goes directly to the app’s storage.

With Blob: ZIP goes to Blob first and the app runs from there.



## 🚀 Pipeline Stages — Short & Clear Explanation

### 1️⃣ Build Stage — `AzureLogicAppsStandardBuild@0`
**Purpose:**
- Compiles the Logic App Standard project and prepares it for deployment.

**Why Needed:**
- Logic Apps Standard runs on Azure Functions runtime.
- Workflows must be built & packaged before deployment.

**What It Produces:**
- A build folder
- A ZIP package used for release
- Updated workflow parameters

### 2️⃣ Connections Deployment — `AzureLogicAppsStandardConnectionsDeployment@0`
**Purpose:**
- Deploys or updates the API Connections (e.g., Office 365, SQL, Service Bus).

**Why Needed:**
- Logic App workflows depend on connection references.
- Without deploying connections first → your Logic App will fail at runtime.

**What It Deploys:**
- `connections.json`
- `connections.parameters.json`
- Creates/updates API connections inside Azure

### 3️⃣ Release Stage — `AzureLogicAppsStandardRelease@0`
**Purpose:**
- Deploys the final ZIP package into the Logic App Standard App.

**Why Needed:**
- Pushes your compiled workflows into Azure and updates the application runtime.

**What It Does:**
- Deploys ZIP package
- Updates workflows
- Applies app settings
- Finalizes deployment on Azure Function-based Logic App

---

## 📦 Pipeline Flow Summary

```
BUILD  →  CONNECTION DEPLOY  →  RELEASE
```

**Steps:**
1. Build Logic App project
2. Deploy API connections
3. Deploy Logic App runtime package

**This ensures:**
- Your workflows compile correctly
- Your API connections are configured
- Your Logic App deploys smoothly to Azure


