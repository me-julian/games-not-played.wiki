## Services Used
- [Github Actions](https://docs.github.com/en/actions)
    #### Amazon Web Services
- Elastic Beanstalk (EB/ELB)  
    Services managed by Elastic Beanstalk:
    - Elastic Compute Cloud (EC2)
    - Elastic Block Storage (EBS)
    - Simple Storage Service (S3)
    - Virtual Private Cloud (VPC)
    - CloudWatch
- Elastic Container Registry (ECR)
- Secret Manager
- Identity and Access Management (IAM)

## Github Actions


# AWS

### AWS IAM
### Setting up a role for Github Actions
In order for Github Actions to be able to authenticate with AWS and interface with your services, you'll need to setup an AWS OpenID Identity Provider for the repo. [See Docs](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

Create a new role for Github Actions' permissions. I created "GithubActionsAutomator."
Give it the AWS provided permissions policies  
**AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy**  
**AWSElasticBeanstalkWebTier**  
and create a custom policy that gives access to ECR so it can push the app image.

### Elastic Beanstalk EC2 Service Role
The EC2 Service Role should be pre-generated on going through the Elastic Beanstalk app creation wizard. However, there are some custom permissions we need to assign it.
- ECR
The AWS provided policy  
**AmazonEC2ContainerRegistryReadOnly**  
is necessary for docker compose to access the app's image.
- Volumes
Create a custom policy giving access to the following actions on EC2:  
    - **AttachVolume**
    - **DetachVolume**
    - **DescribeVolumeAttribute**
    - **DescribeVolumes**
    - **DescribeVolumesModifications**
    - **DescribeVolumeStatus**

- Secrets
In this app the EC2 instance needs to get secrets from AWS Secret Manager during deployment of ELB.
For each secret it needs access to give it a custom policy with the  
**secretsmanger:GetSecretValue**  
action permission limited to the secret's ARN.