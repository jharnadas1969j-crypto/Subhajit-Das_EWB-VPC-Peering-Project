# Subhajit-Das_EWB-VPC-Peering-Project
AWS VPC Peering project connecting VPC-A (10.10.0.0/16) and VPC-B (10.20.0.0/16) via private peering. 1 Bastion + 2 private EC2, custom route tables &amp; security groups. Verified with baseline failure, two-way ping, private SSH &amp; controlled failure. Cleaned up after test.


# AWS VPC Peering Project

## Project Overview
This project demonstrates private network connectivity between two Amazon Virtual Private Clouds (VPCs) using VPC Peering.

## Project Objectives
- Create and configure two separate AWS VPCs.
- Configure public and private subnets.
- Establish VPC Peering between the two VPCs.
- Configure route tables and security groups.
- Verify private communication between EC2 instances.
## Architecture Diagram

![AWS VPC Peering Architecture](01-Architecture/aws-vpc-peering-architecture.png)

The project uses two VPCs connected through VPC Peering:

- **VPC A:** `10.10.0.0/16`
- **VPC B:** `10.20.0.0/16`
- **Bastion Host:** Provides SSH access to private instances.
- **App-A and App-B:** Private EC2 instances used for connectivity testing.
## AWS Services Used
- Amazon VPC
- VPC Peering
- EC2 Instances
- Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Network ACLs
  
## Prerequisites

- An AWS account with permission to create the required resources.
- Access to the AWS Management Console.
- Basic knowledge of VPCs, subnets, route tables, and security groups.
- An SSH client, such as Windows OpenSSH, for connecting through the Bastion host.
## Step-by-Step Configuration

1. Create VPC A and VPC B with non-overlapping CIDR blocks.
2. Create the required public and private subnets.
3. Configure the Internet Gateway and public route table for the Bastion host.
4. Launch the Bastion host and private EC2 instances.
5. Configure the required security group rules for SSH and ICMP traffic.
6. Create and accept the VPC Peering connection.
7. Add the required routes to both VPC route tables.
8. Test connectivity between the private instances using ICMP.
9. Verify SSH access to App-B through the Bastion host.
10. Perform a controlled ICMP failure test and restore the required rule.
## Connectivity Testing
The following tests were performed:

- Bastion to App-A connectivity.
- Bastion to App-B connectivity.
- App-A to App-B private connectivity.
- App-B to App-A reverse connectivity.
- SSH access to App-B through the Bastion host.
- Controlled ICMP failure and successful restoration.

## Results
Private connectivity between the two VPCs was successfully verified through ICMP testing. The controlled ICMP restriction test also confirmed that security group rules control network access.

## Documentation
Architecture diagrams, AWS configuration screenshots, connectivity test evidence, and the final project report are included in this repository.

## Cleanup Instructions

To avoid unnecessary AWS charges after completing the project:

1. Terminate the EC2 instances created specifically for this lab.
2. Check and remove associated lab EBS volumes and any Elastic IP addresses created.
3. Delete the VPC Peering connection and remove its associated routes.
4. Delete the lab security groups, subnets, and custom route tables after removing their dependencies.
5. Detach and delete the lab Internet Gateway.
6. Delete both lab VPCs after all dependencies have been removed.
7. Verify that no unwanted lab resources remain in the AWS Region.

**Note:** Verify each resource before deleting it. Do not delete resources belonging to other projects.

## Security Note
No AWS passwords, access keys, private SSH keys, or other credentials are included in this repository.

---
**Project:** AWS VPC Peering — Connect Two VPCs and Prove Private Connectivity  
**Internship:** EWB Courses
