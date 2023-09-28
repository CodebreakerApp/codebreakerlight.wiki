# Part 4 - Azure Services

Create Azure services and host the games application.

## Resource Group

Create a new resource group named `codebreakerlight` to contain all the Codebreaker resources.

## Azure Cosmos DB

Create a new **Azure Cosmos DB** resource.

* Select the API *Azure Cosmos DB for NoSQL*.
* Select a region in your area.
* Select *provisioned throughput*.
* Apply for the free tier if it's available in your subscription.
* Limit the total amount of throughput.

All other settings can stay with the default values.

Create the resource. This takes about 2 minutes, but you can continue with the next steps before continuing here.

### Create the database and container

Open the *Data Explorer* with Azure Cosmos DB.

* Create a new database named *codebreaker*.
* Select provisioned throughtput with a value of 400 (this is the minimum that can be used).
* Create a new container named *GamesV3* with the partition key */PartitionKey*.

## Azure Container Registry

Create a new **Azure Container Registry** (ACR) resource.

* Select your test subscription.
* Select the created resource group.
* Define a unique registry name (e.g. Codebreakerlight-{anumber})
* Select a region in your area.
* Select *Basic* as SKU.

Create the resource.

## Configure Azure Container Registry

With the registry, open the settings "Access Keys". Enable the Admin user, and copy the username and password.

## Build and tag the Docker images

Build the Docker images for the games and bot services (see Part 2).

### Games Service

* `docker build . -t codebreakerlight/gamesapi:3.6.1 codebreakerlight/gamesapi:basta
* docker login <use your ACR>

Use the copied username and password to login to the ACR.

Tag the Docker image with the ACR name and version.

* docker tag codebreakerlight/gamesapi:3.6.1 <your ACR>.azurecr.io/codebreakerlight/gamesapi:3.6.1
* docker tag codebreakerlight/gamesapi:3.6.1 <your ACR>.azrecr.io/codebreakerlight/gamesapi:basta
* docker tag codebreakerlight/gamesapi:3.6.1 <your ACR>.azrecr.io/codebreakerlight/gamesapi:latest

Push the Docker image to the ACR.

* docker push <your ACR>.azurecr.io/codebreakerlight/gamesapi:3.6.1
* docker push <your ACR>.azrecr.io/codebreakerlight/gamesapi:latest

### Bot Service

Build, tag, and publish the Docker image to the ACR.

With the Bot service project file, add the Docker configuration:

```xml	
  <PropertyGroup>
    <ContainerRegistry>{your ACR}.azurecr.io</ContainerRegistry>
    <ContainerRepository>codebreaker/bot</ContainerRepository>
    <ContainerImageTags>3.6.1;basta;latest</ContainerImageTags>
  </PropertyGroup>
```

Login to Azure

* az login

Login to the ACR

* az acr login -n <your ACR>

dotnet publish Codebreaker.Bot.csproj --os linux --arch x64 /t:PublishContainer -c Release

Verify the ACR registry. The images are now available in the ACR.

## Azure Container Apps

### Games Container

Create a new Azure Container Apps resource.

* Select the subscription.
* Select the existing resource group.
* Specify a container app name for the games, e.g. *codebreakergames*.
* Select the region for the environment.

On creating the Azure Container Apps environment, select *Consumption only*, and with the monitoring configuration, *Azure Log Analytics*. Networking, don't select any VNET.

![Container App Environment](images/ContainerApps-CreateEnvironment.png)

Configuring the container

* Select the ACR
* Select the registry
* Select the image
* Select the image tag *latest* or *basta*
* Select 0.25 CPU and 0.5 Gi memory
* Set the envrionment variable *DataStorage* to the value *Cosmos*.

![Container App](images/ContainerApps-CreateGamesApp.png)

As the connection to Cosmos contains a secret, we cannot configure this at this point.

Enable the Ingress controller to accept traffic from everywhere, and to route to the port 8080.

### Secrets

Azure Container Apps support storing secrets.

Get the connection string from the Azure Cosmos database, select *Keys* and copy the *Primary Connection String*.

After the Container App is created, open *Secrets* within *Settings*.

* Open Secrets
* Create a new secret
* Select *Container Apps Secret*
* Specify the key named *cosmos-connection*
* Paste the connection string as value

Create an environment variable to reference the secret.

Use the Azure CLI to update the container app by adding an envrionemnt variable referencing the secret.

```bash
az containerapp update -n codebreakergames -g codebreakerlight --set-env-vars ConnectionStrings__GamesCosmosConnection=secretref:cosmos-connection
```

### Bot Container

Create the container app for the bot similar. First, copy the link to the games container app to set the link with the bot with the environment variable *APIBase*.

```bash