**BUILD Application**

1) Azure pipeline file is created  is created and pushed to the branch master. The same pipeline file needs to be used in the solution file to build the application. You can use azure artifacts feed to restore the solution or using nuget config files.
2) Create a pipeline called Fastcarz_CI by selecting the pipeline file . Pass the required parameters to build the application.
3) Once the build is passed the artifacts will be published .

**Create Release Pipelines: Visual Designer**

1.Create a release pipeline named as Fast carz deployment 
2.Add the artifacts from the selected Build Fastcarz_CI using the option from selcting specific branch with tags where will will select to pick the 
     artifacts from master branch builds.
3.Create three different Stages Dev,QA,Prod. 
   ![](https://user-images.githubusercontent.com/32663037/92229296-dd2ef980-eec6-11ea-89de-8c11eacc6e4a.png)
4. After every release the deployment to development environment will be happening automatically using the trigger after release option.
   ![](https://user-images.githubusercontent.com/32663037/92230238-6d217300-eec8-11ea-9f79-2f268b3c23de.png)
5) Deployment to QA and Prod will be happening through approval process. The deployment life cycle will be DEV--->QA--->Prod
   ![](https://user-images.githubusercontent.com/32663037/92230658-208a6780-eec9-11ea-9b21-eaa2a7ff372e.png)
   ![](https://user-images.githubusercontent.com/32663037/92230963-91318400-eec9-11ea-8014-38cb8e24a688.png)
6) In the deployment steps we can add app service deployment tasks one for web and one for the api deployment. We can manage the application 
   configuration and the endpoints by using different variable group specific to environments.
   ![](https://user-images.githubusercontent.com/32663037/92232949-0b173c80-eecd-11ea-894f-9ac86ed39b6e.png)
   ![](https://user-images.githubusercontent.com/32663037/92233102-4c0f5100-eecd-11ea-8dea-38026471b113.png)

**Create Release Pipelines: YAML Approach**

1) Create a release in the pipeline section of the azure devops using the azure-pipelines-release.yml file. This file will make a call to template file 
   deploy.yml which has all the deployment tasks .
2) Pipeline file has the stages and dependency on environments .
3) Variables can be managed in azure devops library section for multiple environments. 
4) manual approval checks are supported on environments using the below steps.
   ![](https://user-images.githubusercontent.com/32663037/92237630-4fa6d600-eed5-11ea-8815-59ed0314799e.png)
  
  
   
 
  
