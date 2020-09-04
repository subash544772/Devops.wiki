**BUILD Template**
1) Create a git repo which will have the templates,parameters and azure pipeline file.(azuredeploy.json,azuredeploy.parameters.json,azure-pipelines- 
   template.yml)
2) Build the ARM template using the azure devops build pipeline using azure-pipelines- 
   template.yml file .
3) Build the template project using yaml approach and publish the artifacts which will have the template and parameters file.
4) Build and deploy also can be done through azure cli and powershell scripts.(deployresourcegroup.ps1 file added)
