Here you'll find information on how the continuous delivery and hosting works and how to use it.

If you want more information on how to configure and set up the infrastructure that makes this possible, see [[Setting Up the CD & Cloud Infrastructure]].

#### Overview of the CD automation workflow
1. Changes are pushed to the repository
2. Github Actions
    1. Build Job
    - Apply versioning based on current date and time
    - Build the app code
    - Package the AWS Elastic Beanstalk config files
    - Package database migrations
    - Build and the app code into an image in AWS Elastic Container Registry
    2. Deploy Job
    - Retrieve packages from the Build job
    - Run migrations against the database in AWS
    - Deploy app config package to AWS Elastic Beanstalk
        - Upload config to AWS S3 Storage
        - Create and start attempted deployment of new version
3. AWS Elastic Beanstalk Deployment
    1. Extract new config package into staging directory on the app's EC2 instance
    2. Run ELB predeploy hooks
    - Mount Elastic Block Storage database volume to the instance
    - Update Nginx config files with environment variables and copy to correct directories
    - Retrieve secrets from AWS Secret Manager and append to app .env file
    3. Deploy app 
    - Extract app into deployment directory and start docker compose
    - Start Nginx server for SSL ACME challenge
    4. Run ELB postdeploy hooks
    - Validate/Request SSL Certificate
    - Enable HTTPS proxy server with up-to-date certs, restart Nginx

## Initializing or Rebuilding the App
Elastic Beanstalk will take care of updating the app when you push a new version through Github Actions. It will also rebuild the app on changing configuration such as environment variables.

However, you may come across some of these situations:
- **You're deploying the app for the first time.**
- Github Actions deployment failing due to breaking changes in the app configuration.
- Elastic Beanstalk's deployment fails and it reverts to a previous version.
- Changes of certain ELB environment variables or secrets.
- You need to update the Platform version.
- You want to rebuild the environment/EC2 instance for some other reason.

In any of these situations you may need or want to manually update the app with the latest package so your app is up to date and Github Actions will work properly.

1. The first step will be to push your changes to the repo or run the **Build client and server source** workflow in Github Actions.
2. Once you've built the version of the app you need to deploy, go to that run in Github Actions and download **api-package** from the artifacts section at the bottom.
3. Extract **api-package.zip** in order to gain access to **games-not-played-api.zip** inside. Keep this file zipped.
4. Go to the Elastic Beanstalk environment and select **Upload and deploy**.
5. Upload **games-not-played-api.zip** and apply a label. The convention is "games-not-played-YYYY-MM-DD-hh-mm-ss".
6. Hopefully Elastic Beanstalk is able to deploy your app successfully and you can run the full **Build and Deploy** workflow in Github Actions if needed, e.g. for database migrations.

## Amazon Web Services
### Elastic Beanstalk
#### Mounting the EBS Volume to the EC2 Instance
The first predeploy hook attaches and mounts the database data EBS volume to the instance.

Working with the volume should be left to the automated script, as there are only minor safeguards in place for unexpected states.

If the volume is already attached on deployment it's assumed that nothing else need be done and the script ends. Checking to create a filesystem on the volume and mount the device is only done if the volume is newly attached.

Similarly, it is expected that the volume should never be attached to a different instance, and the script will exit early if it is.

Note: AWS creates `/dev/sdh` as a symlink to another device (something like `/dev/nvme0n1`). Because of this, calling mount while already mounted will error as it believes the directory is mounted to different device. As such the mount command is wrapped in a conditional, just in case.

#### Passing Secrets to the Elastic Beanstalk App
ELB has no built-in support for AWS Secret Manager.

In both the regular ELB platform hooks and confighooks is a predeploy script to retrieve secrets. The confighook will run when others won't, like when environment variables are changed in ELB. This script uses AWS Environment Variables of the desired secret's ARN to retrieve them and append it to the app's .env file.

The .env file appended to is in `/var/app/staging` as in predeploy we haven't moved our latest files to `/var/app/current` yet.

For each secret the ELB EC2 role needs the secretsmanger:GetSecretValue permission.

### Nginx Proxy
Elastic Beanstalk uses an Nginx proxy server for the app.

In `elastic-beanstalk/.platform/nginx` is the configuration. Some of this configuration must be populated by hooks.

By default, the server only accepts connections on port 80 for the SSL certification ACME challenge and redirects all other traffic to the actual https protected proxy on port 443.

However, this https proxy is not initially enabled. Once the app is initially deployed and ELB has started the Nginx server, a postdeploy hook runs GetSSL to request the SSL certificate from Let's Encrypt if it's not present or expiring automatically. Afterwards, the Nginx config is populated with a snippet containing the https proxy server using the SSL certs and Nginx is restarted.

#### SSL Certification
[GetSSL](https://github.com/srvrco/getssl) is used to request free SSL certificates from [Let's Encrypt.](https://letsencrypt.org/)

GetSSL is run as a postdeploy script as it requires access to `/.well-known/acme-challenge` on port 80 to certify domain ownership.

The script will automatically download and install GetSSL. It then uses it to generate default config files for the SSL certification and request, then populates them with the correct information. It then checks for existing SSL certificates according to the configuration and if they are expired, near expiry or non-existent will make the request. Finally, it sets up a cron job to automatically renew any expiring certs every Sunday.

Finally the script will create a scheduled cron job to renew any expiring certs and restart Nginx every Sunday. By default this will renew any cert expiring within 30 days.

If you're deploying with a fresh instance and view the logs on requesting the ssl certificate you may see this warning:  
`getssl: api.gamesnotplayed.mejulian.dev - rsa certificate obtained but certificate on server is different from the new certificate`  
This is because getssl checks whether the server is now using that certificate and we haven't run the enable-https-server.sh postdeploy script to start our https server using the certificate.

### Servicing the EC2 Instance
If you SSH into the EC2 instance, here are some useful directories to know.

`/var/app/current` - Where ELB deploys the app's docker-compose.yml and .env file.  
Note that while predeploy hooks are running the latest version will be in `/var/app/staging`.  
`/etc/nginx` - Nginx configuration.  
`/root/.getssl` - GetSSL configuration.  
`/dev/sdh` - Database's EBS Volume device. Note that this is actually a symlink to a device ELB makes, something like `/dev/nvme0n1`.  
`/data` - Mount point for the Database's EBS Volume.  

#### Accessing the MySQL Database
Go to the app location.  
`ls /var/app/current`  
Find the MySQL root password. It should be generated when the container is created, found in the logs.  
`docker compose logs`  
Enter the MySQL container.  
`docker exec -it db /bin/sh`  
Log in to the MySQL CLI.  
`mysql -u root -p${rootpassword}`  

## Environment Variables

### AWS Elastic Beanstalk Environment Variables/Secrets
WARNING: If changing any env vars/secrets in Elastic Beanstalk, make sure you check for corresponding Github values below and update them.

#### Variables
- API_DOMAIN - DNS name of the API.
- API_PORT - Port the API runs on (BEHIND the proxy).
- CLIENT_DOMAIN - DNS name of the client.
- DATA_VOLUME_ID - ID of the EBS volume used for storing the database.
- MYSQL_DATABASE - Name of the MySQL database.
- MYSQL_IMAGE - Docker image used for MySQL (must be ARM compatible)
- MYSQL_USER - Username for the app and migrations to modify the database.
- RAWG_URL - URL to the RAWG.io api.  
  
The following three are ARNs used to retrieve secret values on deployment.
- JWT_SECRET_ARN
- MYSQL_PASS_ARN
- RAWG_API_TOKEN_ARN

#### Secrets
- games-not-palayed-rawg-api-token - RAWG.io API Token.
- games-not-played-mysql-worker-password - Password to the MySQL user used by the app/migrations.
- games-not-played-jwt-secret - Secret value for signing JWT tokens in the API.

### Github Actions Environment Variables/Secrets
WARNING: These vars/secrets are all copies of what's in AWS Elastic Beanstalk/AWS Secret Manager. You need to make any changes in both Github and AWS.

#### Variables
- API_DOMAIN - DNS name of the API to run migrations against.
- MYSQL_NAME - Name of the database schema in MySQL.
- MYSQL_USER - Name of the worker user in MySQL.

#### Secrets
- MYSQL_USER_PASSWORD - Password to access the database and run migrations.
