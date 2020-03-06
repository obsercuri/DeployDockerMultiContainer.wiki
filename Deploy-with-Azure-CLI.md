# Deploy a multi-container App in Azure App Service

First of all create a File with your Docker Compose File.

```yaml
version: '3.3'

services:
  vs-mysql:
    image: mysql:5.7.28
    volumes:
      - ${WEBAPP_STORAGE_HOME}/vs-mysql-db:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: vs4tw
      MYSQL_DATABASE: vs1
      MYSQL_USER: dbuser
      MYSQL_PASSWORD: dbuser

  vs-payara:
    image: hftm/vs-payara-example
    ports:
      - 80:8080
      - 443:4848 
    depends_on:
      - vs-mysql
```

Now you need to create a docker-compose file. 
```bash
mkdir tutorial
cd tutorial
touch DockerCompose.yml
vim DockerCompose.yml
```

If you are using Cloud Shell you can start right away. Should you want to deploy from a diffrent machine log into Azure.

```bash
az login
```

Choose your subscription (if you only have one, this step is not necessary)
```bash
az account set --subscription <subscription name>
```

Create a Resource Group to structure your resource deployments
```bash
az group create --name <name of resource group> --location "West Europe"
```

Create an app Service plan this is the virtual instance which your app service will be running in
> NOTE: This will take some time. If you choose the SKU S1 it will be faster, but generates cost. The Free Tier (F1) is free but shared CPU for only
```bash
az appservice plan create --name <app-service plan name> --resource-group $resourceGrp --sku F1 --is-linux
```

Deploys an webapplicaiton app with multi container
>may take up to 10min
```bash
az webapp create --resource-group <resource-group-name> --plan <app service plan name> --name <app service name> --multicontainer-config-type compose --multicontainer-config-file DockerCompose.yml
```

Configure local Storage for persistent data
```bash
az webapp config appsettings set --resource-group <resource-group-name> --name <app service plan name> --settings WEBSITES_ENABLE_APP_SERVICE_STORAGE=TRUE
```

> NOTE: The creation of the app service is probably fast, but until you may access the service it could take quite a long time.

