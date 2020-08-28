# Deploy a multi-container App in Azure App Service

First of all create a File with your Docker Compose File.

```yaml
version: '3.3'

services:
   db:
     image: mysql:5.7
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress
volumes:
    db_data:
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

