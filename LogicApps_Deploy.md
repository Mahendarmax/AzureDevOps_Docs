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

## ⚙️ Requirements

-   Azure Service Connection with **Contributor** role\
-   Logic App Standard must already exist in Azure\
-   Install marketplace extension:\
    *Azure Logic Apps (Standard) DevOps Tasks*

## 🎯 Benefits

-   Fully automated deployment\
-   Deploys workflows + API connections\
-   Uses ZIP-based reliable deployment
