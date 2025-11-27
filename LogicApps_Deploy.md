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
# -------------------------------
# 1. Build Logic App Standard
# -------------------------------
- task: AzureLogicAppsStandardBuild@0
  displayName: "Build Logic App Standard Artifacts"
  inputs:
    sourceFolder: 'src'                       # Logic App code folder
    deploymentFolder: '$(buildOutput)'        # Output build folder
    archiveFile: '$(zippedOutput)'            # Creates final ZIP package
    deploymentWorkflowParametersFile: 'workflow.parameters.json'

# -------------------------------
# 2. Deploy Logic App Connections (API Connections)
# -------------------------------
- task: AzureLogicAppsStandardConnectionsDeployment@0
  displayName: "Deploy Logic App API Connections"
  inputs:
    connectedServiceNameARM: '$(serviceConnection)'
    subscriptionId: '<YOUR_SUBSCRIPTION_ID>'
    resourceGroupName: '$(resourceGroup)'
    appName: '$(logicAppName)'
    armTemplatePath: '$(System.DefaultWorkingDirectory)/**/connections.json'   # from repo
    armTemplateParametersPath: '$(System.DefaultWorkingDirectory)/**/connections.parameters.json'

# -------------------------------
# 3. Release / Deploy Logic App Standard
# -------------------------------
- task: AzureLogicAppsStandardRelease@0
  displayName: "Deploy Logic App Standard to Azure"
  inputs:
    connectedServiceNameARM: '$(serviceConnection)'
    resourceGroupName: '$(resourceGroup)'
    appName: '$(logicAppName)'
    package: '$(System.DefaultWorkingDirectory)/**/$(zippedOutput)'   # built ZIP package
    appSettings: |
      [
        {
          "name": "WEBSITE_RUN_FROM_PACKAGE",
          "value": "1"
        }
      ]
