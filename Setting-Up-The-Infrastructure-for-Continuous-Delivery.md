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
- Secrets Manager
- Identity and Access Management (IAM)

## Github Actions


## AWS

### AWS IAM
#### Setting up a role for Github Actions
In order for Github Actions to be able to authenticate with AWS and interface with your services, you'll need to setup an AWS OpenID Identity Provider for the repo. [See Docs](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

Create a new role for Github Actions' permissions. I created "GithubActionsAutomator."

AWS Policies to add:  
1. **AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy**  
2. **AWSElasticBeanstalkWebTier**  

Custom Policies to create and add:  

1. **ElasticContainerRegistryAutomation** - Gives general access to ECR so it can push the app image.

#### Elastic Beanstalk EC2 Service Role
The EC2 Service Role should be pre-generated on going through the Elastic Beanstalk app creation wizard. However, there are some custom permissions we need to assign it.

Pre-Assigned Policies:

1. **AWSElasticBeanstalkMulticontainerDocker**
2. **AWSElasticBeanstalkWebTier**
3. **AWSElasticBeanstalkWorkerTier**

AWS Policies to add:

1. **AmazonEC2ContainerRegistryReadOnly** - Allow Docker Compose to retrieve the app's image. 

Custom Policies to create and add:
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