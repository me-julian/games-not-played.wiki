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