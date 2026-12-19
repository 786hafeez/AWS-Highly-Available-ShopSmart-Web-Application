# ShopSmart - Highly Available AWS EC2 Web Application

## 1. Project Overview

ShopSmart is a production-style, highly available
e-commerce web infrastructure deployed using AWS EC2.

The project demonstrates automated server provisioning,
load balancing, auto scaling, persistent storage,
backup management and monitoring.

## 2. Objectives

- Deploy an Ubuntu EC2 web server.
- Host a ShopSmart website using Nginx.
- Configure EBS volumes and snapshots.
- Create reusable Golden AMIs.
- Configure EC2 Launch Templates.
- Deploy an Application Load Balancer.
- Configure an Auto Scaling Group across two AZs.
- Implement SNS notifications.
- Monitor infrastructure using CloudWatch.
- Implement security and cost optimization.

## 3. AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon EBS
- Amazon Machine Images
- EC2 Image Builder
- Application Load Balancer
- Auto Scaling Groups
- Amazon SNS
- Amazon CloudWatch
- IAM
- Systems Manager

## 4. Architecture

![ShopSmart Architecture](Architecture/architecture.png)

## 5. Network Configuration

VPC CIDR: 10.30.0.0/16

Public Subnet A: 10.30.1.0/24
Public Subnet B: 10.30.2.0/24

Private Subnet A: 10.30.11.0/24
Private Subnet B: 10.30.12.0/24

## 6. High Availability

The application runs on EC2 instances
distributed across two Availability Zones.

An Application Load Balancer distributes
incoming requests to healthy targets.

An Auto Scaling Group maintains the
required number of instances.

## 7. Security

- Separate ALB and application security groups.
- Application instances deployed in private subnets.
- Restricted administrative access.
- IAM roles for EC2.
- Systems Manager Session Manager.

## 8. Monitoring and Notifications

CloudWatch monitors application infrastructure.

SNS sends notifications for Auto Scaling events.

## 9. Troubleshooting

Documented incidents include:

- Nginx service failure.
- Unhealthy ALB targets.
- Auto Scaling failures.
- Private subnet connectivity problems.
- Application deployment rollback.

## 10. Cost Optimization

Document EC2 purchasing choices,
EBS snapshot retention and cleanup
of temporary AWS resources.

## 11. Screenshots

Refer to the Screenshots directory
for implementation and validation evidence.

## 12. Conclusion

This project demonstrates the design and
implementation of a highly available,
automated and scalable AWS web infrastructure.
