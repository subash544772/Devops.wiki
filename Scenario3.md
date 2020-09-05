**BUILD Application**

1)Azure pipeline file (azure-pipelines-docker.yml)is created to build the application from  master branch.

2)Docker file will have necessary steps to to build the application . sample docker file has been pushed to the master branch.

3)Create a CI pipeline which will build the docker file and push the images to the container registry.

4)Will create a Azure container registry either from Portal or using azure CLI.

   az acr create --resource-group subashtest --name subashtest --sku Standard --location eastus

5)Create a service connection in azure devops to have a connection to the container registry to push the images.
  ![](https://user-images.githubusercontent.com/32663037/92301725-a5d25280-ef83-11ea-8bbd-e993adb7ced2.png)

**Deploy Application**

1) Create  a kubernates cluster either by using azure portal or by using azure cli commands .
    
    version=$(az aks get-versions -l eastus --query 'orchestrators[-1].orchestratorVersion' -o tsv)
    
    az aks create --resource-group subashtest --name subashtest --enable-addons monitoring --kubernetes-version $version --generate- 
    ssh-keys --location eastus

2)Then we have to create a role called acrpull to fetch the images from the azure container registry.Added a PS file called createroleaks to create the 
    role.

3)Needs to have the kubernetes manifest file which will have the details about the pod deployment . I have attached a sample manifest file for reference as aks-deployment.yaml.

4) Need to create service connection to the kubernetes cluster using the service connection option in azure devops. We can multipple options using kube config,service account and subscription . I have configured using azure subscription.

![](https://user-images.githubusercontent.com/32663037/92305761-d5935180-efa7-11ea-9816-8aba3ec7414b.png)

5) Create a release pipeline with the task called deploy to kubernetes.

 ![](https://user-images.githubusercontent.com/32663037/92305831-6407d300-efa8-11ea-82db-e24ddef22f3c.png)

6) We can achieve the same using helm chart deployment approach. added three different tasks helm install, helm init and helm upgrade

  ![](https://user-images.githubusercontent.com/32663037/92305944-69b1e880-efa9-11ea-98d1-556224aefa03.png)
 
  ![](https://user-images.githubusercontent.com/32663037/92306067-1db37380-efaa-11ea-8a5a-73faeabb3827.png)

7) We can create the same release process using YAML approach just by having a release yaml file.
   