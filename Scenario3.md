**BUILD Application**

1)Azure pipeline file (azure-pipelines-docker.yml)is created to build the application from  master branch.

2)Docker file will have necessary steps to to build the application . sample docker file has been pushed to the master branch.

3)Create a CI pipeline which will build the docker file and push the images to the container registry.

4)Will create a Azure container registry either from Portal or using azure CLI.

   az acr create --resource-group subashtest --name subashtest --sku Standard --location eastus

5)Create a service connection in azure devops to have a connection to the container registry to push the images.
  ![](https://user-images.githubusercontent.com/32663037/92301725-a5d25280-ef83-11ea-8bbd-e993adb7ced2.png)