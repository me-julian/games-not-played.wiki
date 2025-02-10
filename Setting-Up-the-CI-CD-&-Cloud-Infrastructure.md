## Services Used
- [Github Actions](https://docs.github.com/en/actions)  

**Amazon Web Services**  
- [Elastic Beanstalk](https://docs.aws.amazon.com/elastic-beanstalk/) (EB)  
    Services managed by Elastic Beanstalk:
    - [Elastic Compute Cloud](https://docs.aws.amazon.com/ec2/) (EC2)
    - [Simple Storage Service](https://docs.aws.amazon.com/s3/) (S3)
    - [Virtual Private Cloud](https://docs.aws.amazon.com/vpc/) (VPC)
    - [CloudWatch](https://docs.aws.amazon.com/cloudwatch/)
- [EC2 Elastic Block Storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html) (EBS)
- [Elastic Container Registry](https://docs.aws.amazon.com/ecr/) (ECR)
- [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
- [Identity and Access Management](https://docs.aws.amazon.com/iam/) (IAM)

### Overview of Steps
1. AWS Pre-deployment
    1. Create an AWS Account for the app
    2. Create required custom IAM roles
    3. Create Secrets
    4. Create a security group for the app to allow required inbound traffic
    5. Create an ECR repository for the app images
    6. Create an EBS volume in the availability zone you will host the app (us-east-2a)
2. Setup Github Actions
    1. Setup AWS OpenID Identity Provider
    2. Add environment variables/secrets to repository
3. Build the app
   1. Run the *Build* Github Actions workflow to build the Elastic Beanstalk app package and ECR api image
   2. Download the eb-package.zip artifact from the workflow run
   3. Extract it so you have games-not-played.zip
4. AWS Deployment
    1. Launch your Elastic Beanstalk environment using the latest games-not-played.zip package
    2. Run *CI build and deploy* to migrate the database

## AWS

### Elastic Beanstalk
#### Environment Configuration
The app mostly uses defaults created through the Environment creation wizard in AWS.

- **Environment Tier**: Web server environment
- **Environment name**: games-not-played-env
- **Domain**: games-not-played
- **Platform**: Managed; Docker.
- **Platform Branch**: Docker running on 64bit Amazon Linux 2023
- **Platform Version**: 4.0.*
- **Application Code**: Use "Upload your code" or "Existing version" with the latest games-not-played.zip app config.
- **Configuration Presets**: Single instance (free tier eligible)
- **Service Access**: Create and use new service role + EC2 instance profile and ed25519 key pair
- **VPC**: Default ( _ )
- **Database**: None
- **Instance metadata service (IMDS)**: IMDSv1 Deactivated; Select the custom security group you created in [VPC](#VPC)
- **Capacity**: Single instance; On-Demand instance; arm64 Architecture; t4g.micro Instance type
- **Health reporting**: Basic
- **Managed platform updates**: Deactivated
- **Platform Software**: Nginx Proxy server; Log streaming enabled (default retention of 7 days and keep after terminating environment)
- **Platform Software Environment Properties**: [[ See here | CI/CD and Hosting#Environment Variables ]]

#### Availability Zones
Availability zones allow the app to be hosted in one of a number of "zones" within the same region. By default EB will seem to choose one by random.

Due to Elastic Block Storage volumes being locked to one availability zone, we force the app to deploy to the same availability zone in the ebextensions configuration. Note that this is a compromise for simplicity as our app has no backup if the chosen zone goes down.

Include the following in elastic-beanstalk/.ebextensions/elastic-beanstalk.config.
>   option_settings:  
>   &ensp; aws:autoscaling:asg:  
>   &ensp;&ensp; Custom Availability Zones: us-east-2a

This is also the reason you should launch your EB environment with the actual app instead of a sample application, as the sample application doesn't include this configuration. Unfortunately, there doesn't seem to be a way to put this configuration in the EB environment config.

### EC2/EBS
The app requires one EBS volume for the database which must be created manually.

- **Volume type**: General Purpose SSD (gp3)
- **Size (GiB)**: 10
- **IOPS**: 3000 (Default/Minimum)
- **Throughput (MiB/s)**: 125 (Default/Minimum)
- **Availability Zone**: [Match to app](#availability-zones) (currently us-east-2a)

If you ever create a new volume, make sure to update the DATA_VOLUME_ID environment variable in Elastic Beanstalk.

### VPC
Using the default VPC when you set up Elastic Beanstalk should be fine. However, you'll need to create a security group for your EC2 instance in order to open ports to the internet.

Create a new security group for the app (games-not-played) and add the following inbound rules.
For each select the predefined "Type" listed below and allow on "Anywhere-IPv4" for source (0.0.0.0/0) to allow all incoming traffic on that port.
- MySQL/Aurora (Port 3306)
- SSH (Port 22)
- HTTP (Port 80)
- HTTPS (Port 443)
- Custom UDP (Port 123)

I haven't had issues without adding the Port 123 rule, but [this doc](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/vpc.html) mentions not including it could cause issues, so I've added it to be safe.

In outbound rules you can allow all traffic.

### ECR
A repository must be created for the app. Create new repository named "games-not-played-api" with private visibility and leave the rest default. The name is hardcoded into the **Build** Github Workflow to populate the latest version in the Docker Compose file, so the name needs to match.

### Secrets Manager

There are three secrets used by the app:
- games-not-played-rawg-api-token, with a key of "token"
- games-not-played-mysql-worker-password, with a key of "password"
- games-not-played-jwt-secret, with a key of "value"

Create secrets with these names and keys and remember to [[ set the environment variables | CI/CD and Hosting#Environment Variables ]] and [create the IAM access policies](#custom-policies-to-create-and-add) to retrieve them.

### IAM
#### Setting up a role for Github Actions
In order for Github Actions to be able to authenticate with AWS and interface with your services, you'll need to setup an AWS OpenID Identity Provider for the repo. [See Docs](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

Create a new role for Github Actions' permissions. I created "GithubActionsAutomator."

AWS Policies to add:  
1. **AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy**  
2. **AWSElasticBeanstalkWebTier**  

Custom Policies to create and add:  

1. **ElasticContainerRegistryAutomation** - Gives general access to ECR so it can push the app image.

#### Elastic Beanstalk EC2 Service Role
The EC2 Service Role should be pre-generated on going through the Elastic Beanstalk environment creation wizard. However, there are some custom permissions we need to assign it.

##### Pre-Assigned Policies:
1. **AWSElasticBeanstalkMulticontainerDocker**
2. **AWSElasticBeanstalkWebTier**
3. **AWSElasticBeanstalkWorkerTier**
##### AWS Policies to add:
1. **AmazonEC2ContainerRegistryReadOnly** - Allow Docker Compose to retrieve the app's image. 
##### Custom Policies to create and add:
1. **EC2AttachDetachVolumes** - Allow the instance to check and attach the database volume to itself.
Create a custom policy giving access to the following actions on EC2:  
    - "ec2:AttachVolume"
    - "ec2:DetachVolume"
    - "ec2:DescribeVolumeAttribute"
    - "ec2:DescribeVolumes"
    - "ec2:DescribeVolumesModifications"
    - "ec2:DescribeVolumeStatus"

2. **GetGamesNotPlayed${SecretName}** - Allow the instance to retrieve secrets from Secrets Manager to pass to the API during Elastic Beanstalk deployment.  
Create a custom policy for each secret, restricted to that secret's ARN, on the Secrets Manager service. It should only have the following action:
    - "secretsmanger:GetSecretValue"