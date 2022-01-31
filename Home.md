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
         Inbound: 8443
         Source: 0.0.0.0/0








