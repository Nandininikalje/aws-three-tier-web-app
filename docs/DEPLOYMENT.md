# AWS Three-Tier Web Application Deployment

## Project Overview
Deployed a three-tier web application using Amazon Web Services (AWS).

## Architecture
1. Web Tier – React.js and Nginx on EC2.
2. Application Tier – Node.js backend on EC2.
3. Database Tier – Amazon RDS with MySQL.

## AWS Services Used
- Amazon VPC
- Amazon EC2
- Amazon RDS
- Application Load Balancer
- Security Groups
- Nginx

## Implementation
- Created VPC and configured subnets.
- Deployed frontend and backend on separate EC2 instances.
- Configured MySQL database on RDS.
- Connected frontend and backend through an internal Load Balancer.
- Configured Nginx reverse proxy.

## Testing
- Backend health check successful.
- Load Balancer target healthy.
- Add, Read and Delete transactions tested.
- Data persistence verified after refresh.

## Original Repository
https://github.com/iamtejasmane/aws-three-tier-web-app
