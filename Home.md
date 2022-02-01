# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part I
## 1. Go to VPC to Create VPC
### 1.1 VPC Settings
        name tag: bootcamp-heroes-vpc
        IPv4 CIDR: 10.1.0.0/16

## 2. Create Subnet to VPC above
### 2.1 Subnet settings
        Subnet name: bootcamp-a
        Availability Zone:  us-east-1a
        IPv4 CIDR block: 10.1.1.0/24

### 2.2 Subnet settings
        Subnet name: bootcamp-b
        Availability Zone:  us-east-1b
        IPv4 CIDR block: 10.1.2.0/24

### 2.3 Create all subnets available
**Attention**: after create all subnets, checks if all is correct

## 3. Create a Internet Gateway
        Name: bootcamp-ig
### 3.1 Attach new gateway to VPC

## 4. Go back to the VPC
        Actions Button -> Edit DNS hostnames -> Enable DNS hostnames (Save)
        Actions Button -> Edit DNS resolution -> Enable DNS hostnames (Save)

## 5. Select Route Tables
### 5.1 Select Route Table of your VPC -> Edit Routes
        Add Route to: 0.0.0.0/0 to bootcamp-ig  ( Gateway )

## 6. Security Group
### 6.1 Create a Security Group
         Name: api-bootcamp-sg
         VPC: bootcamp-heroes-vpc
         Inbound: 8443
         Source: 0.0.0.0/0

### 6.1 Create a Security Group
         Name: ssh-bootcamp-sg
         VPC: bootcamp-heroes-vpc
         Inbound: 22
         Source: 0.0.0.0/0

# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part II

## 1. Create Roles
### 1.1 Create Role to CodeDeploy Access EC2
         Create Role -> EC2 -> AmazonEC2RoleforAWSCodeDeploy -> -> Name: BootCamp-EC2-Role (Save)

### 1.2 Create Role to CodeDeploy Access EC2
         Create Role -> EC2 -> AmazonEC2FullAccess,
                               AWSCodeDeployFullAccess,
                               AdministratorAccess,
                               AWSCodeDeployRole -> -> Name: BootCamp-EC2-CodeDeploy (Save)

### 1.3 Edit the BootCamp-EC2-CodeDeploy Role, edit Trust relationships:

~~~
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
       
        "Service": [
          "codedeploy.ap-southeast-2.amazonaws.com",
          "codedeploy.eu-west-2.amazonaws.com",
          "codedeploy.eu-west-1.amazonaws.com",
          "codedeploy.ap-east-1.amazonaws.com",
          "codedeploy.eu-central-1.amazonaws.com",
          "codedeploy.us-west-1.amazonaws.com",
          "codedeploy.ap-northeast-1.amazonaws.com",
          "codedeploy.eu-west-3.amazonaws.com",
          "codedeploy.us-east-1.amazonaws.com",
          "codedeploy.ca-central-1.amazonaws.com",
          "codedeploy.us-west-2.amazonaws.com",
          "codedeploy.ap-south-1.amazonaws.com",
          "codedeploy.us-east-2.amazonaws.com",
          "codedeploy.sa-east-1.amazonaws.com",
          "codedeploy.ap-northeast-2.amazonaws.com",
          "codedeploy.ap-southeast-1.amazonaws.com"
        ]
       
       
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
~~~

# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part III
## 1. Create EC2 Instance
### 1.1 Launch Instances:
           Step 1. Amazon Linux 2 AMI (HVM) - Kernel 5.10, SSD Volume Type

           Step 2. t2.medium

           Step 3. Choose correct VPC   (bootcamp-vpc)
                   Choose subnet bootcamp-a
                   Assing Public IP (enable)
                   IAM role: BootCamp-EC2-Role 
                   Data:
                         #!/bin/bash  
                         sudo yum update
                         sudo yum install -y ruby
                         sudo yum install wget
                         wget https://aws-codedeploy-us-east-1.s3.us-east-1.amazonaws.com/latest/install
                         chmod +x ./install
                         sudo ./install auto
                         sudo service codedeploy-agent start 
                         sudo amazon-linux-extras install docker -y
                         sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
                         chmod +x /usr/local/bin/docker-compose
                         sudo service docker start
                         sudo usermod -a -G docker ec2-user
                         sudo chmod 666 /var/run/docker.sock
                         sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
                         sudo systemctl enable docker.service
                         sudo systemctl enable containerd.service
                         sudo service docker start

           Step 4. 

           Step 5. Add Tag: bootcamp_codedeploy   
                   Pay attention, this tag will be use by CodeDeploy.

           Step 6. Select two security groups:
                   api-bootcamp-sg
	           api-bootcamp-sg
           
           Finish and choose a new ssh key pair if it doens not exist.
                   Name: api-bootcamp
           

# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part IV

## 1. Create CodeDeploy Service
### 1.1 Create new Application
                  Name: api-bootcamp
                  Plataform: EC2/On-primeses

### 1.2 Go to Deployment Groups -> Create Deployment Group
                  Name: api-bootcamp-dg

### 1.3 Service Role:
                  Role: BootCamp-EC2-CodeDeploy
                
### 1.4 Deployment type: In-Place.

### 1.5 Environment configuration:
                  Select Amazon EC2 Instance
                  Tag Group: bootcamp_codedeploy

### 1.6 Deploy Settuings:
        OneAtTime
            
### 1.7 LoadBalancer: None (for while)


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part V
## 1. Testing Deploy Group
### 1.1  Select de deploy group: api-bootcamp-dg,  Select "Create Deployment" button

### 1.2 Deployment setting:
             Revision Type: My applicatin is stored in Github
             If you dont have GitHub Token, create one in GitHub
             Paste token in GitHub token name
             Select the repository: glaucotodesco/abutua-bch-backend
             Select commit Id. Go to GitHub and get the last Commit Id

### 1.3 Additional deployment behavior
             Mark: overwrite the content

### 1.4 Wait complete the deploy

### 1.5 Get the public ip of EC2 and test: https://52.90.66.182:8443/actuator
~~~
{
"_links": {
"self": {
"href": "https://52.90.66.182:8443/actuator",
"templated": false
},
"health-path": {
"href": "https://52.90.66.182:8443/actuator/health/{*path}",
"templated": true
},
"health": {
"href": "https://52.90.66.182:8443/actuator/health",
"templated": false
}
}
}
~~~

# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part VI

## 1. Using GitHub Action 

### 1.1 In the repository there are some files:

              Dockerfile                      : to dockerfile of application.
              appspec.yml                     : used by code deploy to manage the deployment process.
              setup.sh                        : will install docker and docker-compose.
              run.sh                          : to docker-compose up.  
              .github/workflows/main.yml      : the gitghub action project.

### 1.2 Verify if in main.yml the:
                    --deployment-group-name is correct: api-bootcamp-dg
                    --application-name api-bootcamp 


### 1.3 It is necessary create three Action SECRETS in GitHub, this will be use in main.yml
        Go to the AWS IAM do create the keys:

              AWS_ACCESS_KEY_ID = 
              AWS_REGION = us-east-1
              AWS_SECRET_ACCESS_KEY = 


### 1.4 Test the GitHub Action


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part VII
## 1. Create API certificate
### 1.1 Go to de Certificate Manager
### 1.2 Create a new certicate
           Fully qualified domain name: api.bootcamp.abutua.com
           Email validation: See admin@abutua.com to confirmn


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part VIII
### 1.1 Create Target Group
### 1.1 Basic configuration
           Choose a target type: Instances
           Target group name: api-bootcamp
           VPC: bootcamp-vpc
           HTTPS: 8443   (This is the port of SpringBoot Application)

### 1.2 Health Check
Health check path: /actuator

### 1.3 Next

### 1.4 Register targets:
           The EC2 instance must be list.
           Select this instance and click "Include as pending below"
                   
### 1.5 Create target Group


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part IX
### 1.1 Create Load Balancing
### 1.1 Basic configuration
           Load balancer name: api-bootcamp-lb

### 1.2 Networking mapping
           VPC: bootcamp-vpc
           Select all subnets

### 1.3 Security Group
           Create a new security group
           Name: api-bootcamp-lb-sg
           VPC: bootcamp-vpc
           Inboud: HTTP and HTTPS, IPV4, ANY WHERE.

### 1.4 Apply Security Group

### 1.5 Listeners and routing
           HTTP   80  - forward: api-bootcamp
           HTTPS  443 - forward: api-bootcamp

### 1.6 Secure listener settings Info
           EBLSEcurityPolicy-2016-08
           FROM ACM
           Choose the certiificate: api.bootcamp.abutua.com

### 1.7 Create Load Balancing:

### 1.8 Wait until the provisition finish:

            Get the loadbalancer url and test:
            http://api-bootcamp-lb-1089415156.us-east-1.elb.amazonaws.com/actuator 



# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part X
## 1. DNS CNAME
### 1.1 Go to Locaweb DNS, add new CNAME Entry:
          api.bootcamp = api-bootcamp-lb-1089415156.us-east-1.elb.amazonaws.com

### 1.2 Wait until DNS propagation finish and test:
           https://api.bootcamp.abutua.com/actuator 


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part XI
## 1. Create Image
### 1.1 Go to the EC2 Instance
### 1.2 Actions -> Image and templates -> Create Image
             Image name: api-bootcamp
             Create Image Button
### 1.3 See Images -> AMIs


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part XII
## 1. Lauch Templates (Create)
### 1.1 Launch template name and description
            Name: api-bootcamp
            Select: Provide guidance to help me set up a template that I can use with EC2 Auto Scaling

### 1.2 Application and OS Images (Amazon machine Image) - required
            Select api-bootcamp image created

### 1.3 Instance type:
            t2.medium

### 1.4 Key pair             
            api-bootcamp

### 1.5 Networking settings
            Firewall security Group: ssh-bootcamp-sg and api-bootcamp-sg

### 1.6 Resource tags
            name = api-bootcamp-auto           

### 1.7 Create Lauch Template


# How to Deploy AWS EC2 - Load Balancing and Auto Scale - Part XIII
## 1. AutoScaling
### 1.1 Create launch configuration
           Name: api-bootcamp

### 1.2 Lauch template
           Name: api-bootcamp             
           Version: Latest

### 1.3 Networking
           VPC: bootcamp-vpc
           AZ and subnets:  all

### 1.4 Load Balancing
        Attach to an existing, choose: api-bootcamp-lb

### 1.5 Load BalancingHealth checks - optional
        Select ELB

### 1.6 Group size - optional
        Capacity: 1, 1, 3

### 1.7 Scaling policies - optional
        Target tracking scaling policy
        Target value: 75
        Instances need: 400


### 1.8 Create Auto Scaling Group



# References:
 [Link 1](https://dev.to/ankushbehera/a-complete-guide-to-deploy-github-project-on-amazon-ec2-using-github-actions-and-aws-codedeploy-3f0b#create-iam-role)
 [Link 2](https://www.youtube.com/watch?v=WMsADIgy4ms&list=PLOF5f9_x-OYUaqJar6EKRAonJNSHDFZUm&index=6)

        


