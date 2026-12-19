# ShopSmart – Production-Grade AWS EC2 Project: Highly Available Web Application

## Project Overview

ShopSmart is a production-style, highly available web application infrastructure built using Amazon Web Services (AWS).

The objective of this project is to design and deploy a secure, scalable, and reliable web application using AWS networking, compute, load balancing, auto scaling, monitoring, and backup services.

The architecture uses an internet-facing Application Load Balancer to distribute incoming traffic across EC2 application servers deployed in private subnets across multiple Availability Zones.

The infrastructure also incorporates Golden AMIs, Launch Templates, Auto Scaling Groups, Amazon CloudWatch, Amazon SNS, Amazon EBS, and Amazon Data Lifecycle Manager.

## Architecture Diagram

The following diagram represents the intended ShopSmart production architecture.

```mermaid
flowchart TB
    U["Users / Customers"] --> IGW["Internet Gateway"]

    subgraph VPC["ShopSmart VPC — 10.30.0.0/16"]
        subgraph PUBLIC["Public Subnets"]
            ALB["Application Load Balancer"]
            B["Bastion Host"]
            NAT1["NAT Gateway A"]
            NAT2["NAT Gateway B"]
        end

        subgraph PRIVATE["Private Application Subnets"]
            subgraph AZA["Availability Zone A"]
                EC2A["EC2 App Server A"]
                EBS1[("EBS Volume A")]
                EC2A --- EBS1
            end

            subgraph AZB["Availability Zone B"]
                EC2B["EC2 App Server B"]
                EBS2[("EBS Volume B")]
                EC2B --- EBS2
            end
        end

        ALB --> EC2A
        ALB --> EC2B
        B -.-> EC2A
        B -.-> EC2B
        EC2A -.-> NAT1
        EC2B -.-> NAT2
    end

    IGW --> ALB
    IGW --> B
    NAT1 --> IGW
    NAT2 --> IGW

    subgraph DEPLOY["Deployment Management"]
        AMI["Golden AMIs"]
        LT["Launch Template"]
        ASG["Auto Scaling Group"]
        AMI --> LT --> ASG
        ASG --> EC2A
        ASG --> EC2B
    end

    subgraph BACKUP["Backup Management"]
        DLM["Data Lifecycle Manager"]
        SNAP["EBS Snapshots"]
        RESTORE["Volume Restoration"]
        DLM --> SNAP --> RESTORE
    end

    EBS1 -.-> DLM
    EBS2 -.-> DLM

    subgraph MONITOR["Monitoring"]
        CW["Amazon CloudWatch"]
        SNS["Amazon SNS"]
        EMAIL["Email Notifications"]
        CW --> ASG
        CW --> SNS --> EMAIL
    end

    EC2A -.-> CW
    EC2B -.-> CW
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Creates an isolated network environment |
| Subnets | Separates public and private resources |
| Internet Gateway | Provides internet connectivity to public resources |
| NAT Gateway | Provides outbound internet connectivity to private resources |
| Amazon EC2 | Hosts the ShopSmart web application |
| Amazon EBS | Provides persistent block storage |
| Amazon Machine Image | Creates reusable server images |
| EC2 Launch Templates | Defines instance launch configurations |
| Application Load Balancer | Distributes incoming application traffic |
| Auto Scaling Group | Maintains and scales EC2 instances |
| Amazon CloudWatch | Monitors application and infrastructure metrics |
| Amazon SNS | Sends scaling notifications |
| Data Lifecycle Manager | Automates EBS snapshot creation and retention |
| Security Groups | Controls inbound and outbound traffic |
| Network ACLs | Provides subnet-level network traffic filtering |

## Network Architecture

### VPC Configuration

| Resource | Name | CIDR |
|---|---|---|
| VPC | shopsmart-vpc | 10.30.0.0/16 |
| Public Subnet A | shopsmart-public-a | 10.30.1.0/24 |
| Public Subnet B | shopsmart-public-b | 10.30.2.0/24 |
| Private App Subnet A | shopsmart-app-a | 10.30.11.0/24 |
| Private App Subnet B | shopsmart-app-b | 10.30.12.0/24 |

### Network Components

- Created a custom VPC for the ShopSmart application.
- Configured two public subnets across separate Availability Zones.
- Configured two private application subnets across separate Availability Zones.
- Attached an Internet Gateway to the VPC.
- Configured public and private route tables.
- Configured NAT Gateway connectivity for private-subnet outbound traffic.
- Deployed an internet-facing Application Load Balancer in public subnets.
- Deployed application EC2 instances in private subnets.

## EC2 and Golden AMI Management

An initial EC2 instance was used to install and configure the Ubuntu operating system, Nginx web server, and ShopSmart application.

A Golden AMI was created to capture the configured server environment.

### AMI Versions

| AMI | Description |
|---|---|
| shopsmart-ami-v1 | Initial ShopSmart application image |
| shopsmart-ami-v2 | Updated ShopSmart application image |

The second AMI version contains the updated website heading:

**ShopSmart Version 2**

Keeping multiple AMI versions provides the ability to launch instances using an earlier known configuration if a newer version has problems.

## Application Load Balancer

An internet-facing Application Load Balancer distributes incoming HTTP requests across the application instances.

### Configuration

| Setting | Value |
|---|---|
| Load Balancer | shopsmart-alb |
| Scheme | Internet-facing |
| Listener | HTTP : 80 |
| Target Group | shopsmart-tg |
| Target Type | Instances |
| Target Port | 80 |
| Health Check Path | /health |

The ALB forwards incoming traffic only to healthy registered targets.

## Auto Scaling Group

The Auto Scaling Group maintains the desired number of application instances and automatically adjusts capacity based on configured scaling policies.

### Configuration

| Setting | Value |
|---|---|
| Auto Scaling Group | shopsmart-asg |
| Launch Template | shopsmart-lt-v1 |
| Minimum Capacity | 2 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |
| Subnets | Private App Subnet A and B |
| Health Check | EC2 and ELB |
| Scaling Policy | Target Tracking |
| Example CPU Target | 50% |

The Auto Scaling Group launches replacement instances when required and can increase or decrease capacity based on demand.

## Security Configuration

Security groups are configured to restrict access between infrastructure components.

### Application Load Balancer Security Group

- Allows HTTP traffic on port 80 from the internet.
- Allows HTTPS on port 443 only when HTTPS is configured with a certificate.
- Allows outbound application traffic to the application instances.

### Application EC2 Security Group

- Allows HTTP traffic on port 80 only from the ALB security group.
- Allows SSH on port 22 only from the bastion host security group when SSH administration is required.
- Does not expose application instances directly to the public internet.

### Bastion Host

The bastion host provides a controlled administrative entry point for accessing private EC2 instances.

Private application instances do not require public IPv4 addresses.

Private SSH access should use the bastion host and an authorized SSH key.

## EBS Storage and Data Lifecycle Manager

Amazon EBS provides persistent block storage for EC2 instances.

The project also demonstrates automated snapshot backups using Amazon Data Lifecycle Manager.

### DLM Policy Configuration

| Setting | Configuration |
|---|---|
| Policy Type | EBS Snapshot Policy |
| Target Resource | EBS Volumes |
| Resource Tag | Backup=ShopSmart |
| Daily Schedule | Daily |
| Daily Retention | 7 snapshots |
| Weekly Schedule | Weekly |
| Weekly Retention | 4 snapshots |

The lifecycle policy automatically creates snapshots for matching tagged EBS volumes and applies the configured retention settings.

Snapshots can be used to create new EBS volumes for recovery.

**Note:** Each EC2 instance has its own EBS volume. These volumes are not shared between instances.

## Monitoring and Notifications

Amazon CloudWatch is used to monitor infrastructure metrics and support Auto Scaling decisions.

Monitoring includes:

- EC2 CPU utilization.
- Auto Scaling Group activity.
- Instance health.
- Load Balancer target health.
- Scaling events.

Amazon SNS is configured to send email notifications for relevant Auto Scaling events.

This helps administrators track instance launches, terminations, and scaling activity.

## Repository Structure

```text
AWS-Highly-Available-ShopSmart-Web-Application/
│
├── README.md
│
├── Architecture/
│   ├── architecture-diagram.png
│   └── architecture-diagram.mmd
│
├── Documentation/
│   ├── 01-Project-Overview.md
│   ├── 02-VPC-and-Subnet-Configuration.md
│   ├── 03-Internet-Gateway-and-Routing.md
│   ├── 04-NAT-Gateway.md
│   ├── 05-EC2-Instance-Configuration.md
│   ├── 06-EBS-Storage-Management.md
│   ├── 07-Golden-AMI-Management.md
│   ├── 08-Image-Builder-and-DLM.md
│   ├── 09-Security-Configuration.md
│   ├── 10-Launch-Template.md
│   ├── 11-Application-Load-Balancer.md
│   ├── 12-Auto-Scaling-Group.md
│   ├── 13-CloudWatch-and-SNS.md
│   └── 14-Cost-Optimization-and-Cleanup.md
│
├── Screenshots/
│   ├── 01-VPC/
│   ├── 02-Subnets/
│   ├── 03-Routing/
│   ├── 04-EC2/
│   ├── 05-EBS/
│   ├── 06-AMI/
│   ├── 07-DLM/
│   ├── 08-Security/
│   ├── 09-Load-Balancer/
│   ├── 10-Auto-Scaling/
│   └── 11-Monitoring/
│
├── Application/
│   └── index.html
│
└── Scripts/
    ├── install-nginx.sh
    └── user-data.sh
```

## Deployment Workflow

1. Create the ShopSmart VPC.
2. Create public and private subnets across two Availability Zones.
3. Attach the Internet Gateway.
4. Configure public and private route tables.
5. Configure NAT Gateway connectivity.
6. Launch the initial Ubuntu EC2 instance.
7. Install Nginx and deploy the ShopSmart website.
8. Configure and test EBS storage.
9. Create the first Golden AMI.
10. Launch a second EC2 instance from the first AMI to validate it.
11. Update the original application and create Golden AMI version 2.
12. Configure automated EBS snapshots using DLM.
13. Configure security groups and the bastion host.
14. Create the Launch Template.
15. Create the Application Load Balancer and Target Group.
16. Create the Auto Scaling Group across two private subnets.
17. Configure CloudWatch monitoring and scaling.
18. Configure SNS notifications.
19. Validate application availability, scaling, and backup recovery.

## Validation and Testing

The following tests are used to validate the infrastructure:

- Verify VPC, subnet, and route table configuration.
- Verify that the ALB is accessible through its DNS name.
- Verify that the target group reports healthy application instances.
- Verify that the ShopSmart website loads through the ALB.
- Verify that private EC2 instances do not have public IPv4 addresses.
- Verify that the Auto Scaling Group maintains its desired capacity.
- Verify that scaling policies respond to configured metrics.
- Verify that SNS email notifications are received.
- Verify that DLM creates EBS snapshots.
- Verify that a new EBS volume can be restored from a snapshot.

## Security Best Practices

- Keep production application instances in private subnets.
- Restrict SSH access to the bastion host.
- Allow application traffic only from the ALB security group.
- Use IAM roles instead of storing AWS access keys on EC2 instances.
- Never upload private SSH keys or AWS credentials to GitHub.
- Keep security group rules as restrictive as practical.
- Review snapshots and backup retention settings before deleting resources.

## Cost Optimization

AWS resources can generate charges even when they are not actively being used.

Cost optimization practices include:

- Terminate temporary EC2 testing instances when no longer required.
- Delete unused EBS volumes.
- Review EBS snapshot storage.
- Delete unused NAT Gateways and release their associated Elastic IP addresses.
- Remove unused Load Balancers.
- Review Auto Scaling Group capacity.
- Remove unnecessary AMIs and their associated snapshots only after confirming they are no longer needed.
- Clean up unused resources after completing the lab.

**Important:** NAT Gateways, public IPv4 addresses, EBS volumes, snapshots, and load balancers can incur charges. Check current AWS pricing and your account's Free Tier or credit eligibility.

## Limitations and Project Scope

This project demonstrates a production-style AWS architecture for learning and portfolio purposes.

The following points should be considered:

- HTTPS requires a valid TLS certificate and appropriate listener configuration.
- NAT Gateway availability across two Availability Zones increases resilience but also increases cost.
- EBS snapshots are storage backups, not shared storage for multiple EC2 instances.
- A production application requiring shared user uploads or shared application data may need a suitable shared storage or managed database service.
- A production deployment should also consider database high availability, application secrets management, patching, logging, and disaster recovery.

## Conclusion

The ShopSmart project demonstrates the practical implementation of a highly available and scalable web application infrastructure using AWS services.

Through this project, I gained hands-on experience with:

- AWS VPC and subnet design.
- Public and private network routing.
- Internet Gateway and NAT Gateway.
- EC2 instance management.
- EBS storage and snapshots.
- Golden AMI creation and versioning.
- Data Lifecycle Manager.
- Security Groups and network security.
- Application Load Balancer.
- Launch Templates and Auto Scaling Groups.
- CloudWatch monitoring.
- SNS notifications.
- Infrastructure cost management.

This project helped strengthen my understanding of AWS infrastructure design, deployment, networking, security, monitoring, and backup management.

---

**Project:** ShopSmart – Production-Grade AWS EC2 Project: Highly Available Web Application

**Cloud Platform:** Amazon Web Services (AWS)

**Operating System:** Ubuntu Linux

**Web Server:** Nginx

**Region:** Asia Pacific (Mumbai) – ap-south-1

**Project Type:** AWS Cloud Infrastructure / Hands-on Learning Project
