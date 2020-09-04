**BUILD Template**
1) Create a git repo which will have the templates,parameters and azure pipeline file.(azuredeploy.json,azuredeploy.parameters.json,azure-pipelines- 
   template.yml)
2) Build the ARM template using the azure devops build pipeline using azure-pipelines- 
   template.yml file .
3) Build the template project using yaml approach and publish the artifacts which will have the template and parameters file.
4) Build and deploy also can be done through azure cli and powershell scripts.(deployresourcegroup.ps1 file added)

**Create Release Pipelines: Visual Designer**

1) We will create a key vault and add a secret to it, so that you can retrieve the secret while deploying the template.
2) We can create the key vault manually in portal,powershell and using arm template as well.
3)key vault should be enabled with enabledForTemplateDeployment property. This property must be true before the template deployment process can access the 
  secrets that are defined in the key vault.
4) Adds a secret to the key vault. The secret stores the VM administrator password.
   ex: 
       **az keyvault create --location eastus --name subashtest --resource-group subashtest --enabled-for-template-deployment true**

       **az keyvault secret set --name AdminPassword --vault-name subashtest --value 12345dhdsghzdx**

5) Create a release pipeline called template deployment and add the artifacts from the build pipeline on the above step.
   ![](https://user-images.githubusercontent.com/32663037/92257136-55f77b00-eef2-11ea-83dd-f6891581f5bd.png)
6) Add the deployment tasks as resource group deployment.
7) ARM template deployment supports Incremental and complete Mode . Generally we will be using Incremental mode deployment. With Complete mode it will 
  remove all the resources and recreates it .With Incremental mode it will check for the new addition along with the existing one if not present creates 
  those resources. 
8) We can pass the admin password as a parameters in template parameters file or else we can create a variable group linking to the key vault . For 
   multiple environment deployment we can manage it using multiple parameters file or variable groups.
   ![](https://user-images.githubusercontent.com/32663037/92258121-f8642e00-eef3-11ea-8002-25be257b9404.png)

9) The password can be accessed from the keyvault using the below value from the template parameter file.

   "adminPassword": {
      "reference": {
        "keyVault": {
        "id": "/subscriptions/******************/resourceGroups/keyvaultrg/providers/Microsoft.KeyVault/vaults/subashtest"
        },
        "secretName": "AdminPassword"
    }
10) Using variable groups and mapping the variable group to the release pipleine.
   ![](https://user-images.githubusercontent.com/32663037/92261661-7544d700-eef7-11ea-8277-e5a463b5779b.png)
   ![](https://user-images.githubusercontent.com/32663037/92261841-cc4aac00-eef7-11ea-88b2-089005dbb98e.png)

**Create Release Pipelines: YAML Approach**

1)Create a release in the pipeline section of the azure devops using the azure-pipelines-releasetemplate.yml file. This file will make a call to template 
     file deploytemplate.yml which has all the deployment tasks .

2)Pipeline file has the stages and dependency on environments .

3)Variables can be managed in azure devops library section for multiple environments.

