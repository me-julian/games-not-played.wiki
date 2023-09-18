This project is setup for basic continuous delivery to deploy into an AWS Elastic Beanstalk application environment.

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
    - Retrieve secrets from AWS Secrets Manager and append to app .env file
    3. Deploy app 
    - Extract app into deployment directory and start docker compose
    - Start Nginx server for SSL ACME challenge
    4. Run ELB postdeploy hooks
    - Validate/Request SSL Certificate
    - Enable HTTPS proxy server with up-to-date certs, restart Nginx

## Amazon Web Services

### Elastic Beanstalk

#### Mounting the EBS Volume to the EC2 Instance

The first predeploy hook attaches and mounts the database data EBS volume to the instance.

Working with the volume should be left to the automated script, as there are only minor safeguards in place for unexpected states.

If the volume is already attached on deployment it's assumed that nothing else need be done and the script ends. Checking to create a filesystem on the volume and mount the device is only done if the volume is newly attached.

Similarly, it is expected that the volume should never be attached to a different instance, and the script will exit early if it is.

Note: AWS creates /dev/sdh as a symlink to another device (something like /dev/nvme0n1). Because of this, calling mount while already mounted will error as it believes the directory is mounted to different device. As such the mount command is wrapped in a conditional, just in case.
