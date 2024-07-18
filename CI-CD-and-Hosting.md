Here you'll find information on how the CI/CD and hosting works and how to use it.

If you want more information on how to configure and set up the infrastructure that makes this possible, see [[Setting Up the CI/CD & Cloud Infrastructure]].

## Overview of the app hosting strategy

This application is built for trunk-based development and continuous integration to a single production environment.

We use Github Actions to build and deploy our code on commit and deploy it to AWS Elastic Beanstalk using Docker Compose, a platform for managed EC2 applications.

Elastic Beanstalk further is customized during its deployment process with shell scripts to automate attachment of the database volume, generate SSL certifications, and generally assist in the deployment process with configuration.

### Outline of the CI pipeline
1. Changes are pushed to the repository
2. Github Actions
    1. Build Job
    - Apply versioning based on current date and time
    - Build the app code
    - Package the EB application including EB config and static client files
    - Package database migrations
    - Build the api code into a Docker image in AWS Elastic Container Registry
    2. Deploy Job
    - Retrieve packages from the Build job
    - Run migrations against the database in AWS
    - Deploy the EB app package to AWS Elastic Beanstalk
        - Upload config to AWS S3 Storage
        - Create and start attempted deployment of the new version
3. AWS Elastic Beanstalk Deployment
    1. Extract new app package into staging directory on the app's EC2 instance
    2. Run EB prebuild/deploy hooks
    - Retrieve secrets and environment variables and append to the app .env file
    - Mount Elastic Block Storage database volume to the instance
    - Update Nginx config files with environment variables, copy that and static web files to correct directories
    - Start nginx proxy
    3. Deploy app
    - Move app into deployment directory and start with Docker Compose
    4. Run EB postdeploy hooks
    - Validate/Request SSL Certificate
    - Enable HTTPS on the proxy server with up-to-date certs, restart Nginx

## Rebuilding or Deploying the app for the first time

You won't want to use the basic **CI build and deploy** Github Actions workflow to deploy the app if you're:
- Setting up the app for the first time
- Recreating the EB environment
- Deploying with a fresh Elastic Block Storage volume for the database

This is primarily because that workflow includes running migrations against the database and will fail if it isn't already available, as it won't be in those situations.

> **Make sure the DATA_VOLUME_ID property in the EB environment correct.**

In this case, use the **Manual deployment to fresh EB app** Github Actions workflow which will build and deploy without running migrations. You may want to manually run **Deploy updated app to AWS** in order to run the migrations afterwards.

## Manually uploading an app version
Elastic Beanstalk will take care of updating the app when you push a new version through Github Actions. It will also rebuild the app on changing configuration such as environment variables. As described above you can also use a special workflow for fresh deployments.

However, if you're having issues with Github Actions you may want to try uploading an application version without using Github Actions at all. In that case you can follow these instructions:

1. Push your changes to the repo or run the **Build** workflow in Github Actions.
2. Once you've built the version of the app you need to deploy, go to that run in Github Actions and download **eb-app-package** from the artifacts section at the bottom.
3. Extract **eb-app-package.zip** in order to gain access to **games-not-played.zip** inside. Keep this file zipped.
4. Go to the Elastic Beanstalk environment and select **Upload and deploy**.
5. Upload **games-not-played.zip** and apply a label. The convention is "games-not-played-YYYY-MM-DD-HH-mm-ss".
6. Hopefully EB is able to deploy your app successfully and you can run the full **Build and Deploy** workflow in Github Actions if needed, e.g. for database migrations.

## Amazon Web Services
### Elastic Beanstalk
#### Mounting the EBS Volume to the EC2 Instance
The first predeploy hook attaches and mounts the database data EBS volume to the instance.

Working with the volume should be left to the automated script, as there are only minor safeguards in place for unexpected states.

If the volume is already attached on deployment it's assumed that nothing else need be done and the script ends. Checking to create a filesystem on the volume and mount the device is only done if the volume is newly attached.

Similarly, it is expected that the volume should never be attached to a different instance, and the script will exit early if it is.

Note: AWS creates `/dev/sdh` as a symlink to another device (something like `/dev/nvme0n1`). Because of this, calling mount while already mounted will error as it believes the directory is mounted to different device. As such the mount command is wrapped in a conditional, just in case.

#### Passing Secrets to the Elastic Beanstalk App
EB has no built-in support for AWS Secret Manager.

In both the regular EB platform hooks and confighooks is a predeploy script to retrieve secrets. The confighook will run when others won't, like when environment variables are changed in EB. This script uses AWS Environment Variables of the desired secret's ARN to retrieve them and append it to the app's .env file.

The .env file appended to is in `/var/app/staging` as in predeploy we haven't moved our latest files to `/var/app/current` yet.

For each secret the EB EC2 role needs the secretsmanger:GetSecretValue permission.

### Nginx
Elastic Beanstalk uses Nginx to serve the api and app.

In `elastic-beanstalk/.platform/nginx` is the configuration. Some of this configuration must be populated by hooks.

By default, the server only accepts connections on port 80 for the SSL certification ACME challenge and redirects all other traffic to the actual https protected proxy on port 443.

However, this https proxy is not initially enabled. Once the app is initially deployed and EB has started the Nginx server, a postdeploy hook runs GetSSL to request the SSL certificate from Let's Encrypt if it's not present or expiring automatically. Afterwards, the Nginx config is populated with a snippet containing the https server using the SSL certs and Nginx is restarted.

The https server itself has two components. All traffic starting with `/api` will be directed by proxy to the API. All other traffic will be directed to the main index.html, at which point React Router takes over resolving the rest of the url.

#### SSL Certification
[GetSSL](https://github.com/srvrco/getssl) is used to request free SSL certificates from [Let's Encrypt.](https://letsencrypt.org/)

GetSSL is run as a postdeploy script as it requires access to `/.well-known/acme-challenge` on port 80 to certify domain ownership.

The script will automatically download and install GetSSL. It then uses it to generate default config files for the SSL certification and request, then populates them with the correct information. It then checks for existing SSL certificates according to the configuration and if they are expired, near expiry or non-existent will make the request. Finally, it sets up a cron job to automatically renew any expiring certs every Sunday.

Finally the script will create a scheduled cron job to renew any expiring certs and restart Nginx every Sunday. By default this will renew any cert expiring within 30 days.

If you're deploying with a fresh instance and view the logs on requesting the ssl certificate you may see this warning:  
`getssl: gamesnotplayed.mejulian.dev - rsa certificate obtained but certificate on server is different from the new certificate`  
This is because getssl checks whether the server is now using that certificate and we haven't run the enable-https-server.sh postdeploy script to start our https server using the certificate.

### Servicing the EC2 Instance
If you SSH into the EC2 instance, here are some useful directories to know.

`/var/app/current` - When deploying (running docker compose after prebuild and predeploy hooks) EB copies the app from staging to current. You'll find the docker compose file and .env here.  
`/var/app/staging` - This is where EB initially extracts the app package (games-not-played.zip) before deployment. Any operations on app files need to be made here during prebuild and predeploy hooks.  
Note that while predeploy hooks are running the latest version will be in `/var/app/staging`.  
`/www/gamesnotplayed.mejulian.dev` - Location of the ACME challenge and static web files.  
`/etc/nginx` - Nginx configuration.  
`/root/.getssl` - GetSSL configuration.  
`/dev/sdh` - Database's EBS Volume device. Note that this is actually a symlink to a device EB makes, something like `/dev/nvme0n1`.  
`/data` - Mount point for the Database's EBS Volume.  
`/var/spool/cron/root` - Crontab file for automated SSL re-certification

#### Accessing the MySQL Database
Go to the app location.  
`ls /var/app/current`  
Find the MySQL root password. It should be generated when the container is created, found in the logs.  
`docker compose logs`  
Enter the MySQL container.  
`docker exec -it db /bin/sh`  
Log in to the MySQL CLI.  
`mysql -u gamesnotplayed_worker -p`, enter password when prompted. 

## Environment Variables

### AWS Elastic Beanstalk
> If changing any env vars/secrets in Elastic Beanstalk, make sure you check for corresponding Github values below and update them.

#### Environment Properties
- APP_DOMAIN - DNS name of the app.
- DATA_VOLUME_ID - ID of the EBS volume used for storing the database.
- MYSQL_DATABASE - Name of the MySQL database.
- MYSQL_IMAGE - Docker image used for MySQL (must be ARM compatible)
- MYSQL_USER - Username for the app and migrations to modify the database.
- RAWG_URL - URL to the RAWG.io api.  
  
The following three are ARNs used to retrieve secret values from AWS Secrets Manager on deployment.
- JWT_SECRET_ARN
- MYSQL_PASS_ARN
- RAWG_API_TOKEN_ARN

### Github Actions
> These are all copies of what's in AWS Elastic Beanstalk/Secrets Manager. You need to make any changes in both Github and AWS.

#### Repository Variables
- APP_DOMAIN - DNS name of app to run migrations against.
- MYSQL_NAME - Name of the database schema in MySQL.
- MYSQL_USER - Name of the worker user in MySQL.

#### Repository Secrets
- MYSQL_USER_PASSWORD - Password to access the database and run migrations.
