# aws-3tier-web-architecture
Secure High-Availability 3-Tier Web Architecture on AWS
# Secure High-Availability 3-Tier Web Architecture on AWS

## Overview
A highly available, fault-tolerant 3-tier VPC architecture designed and deployed on AWS Cloud, 
following AWS Well-Architected Framework principles. This project demonstrates secure network 
segmentation, high availability across multiple Availability Zones, and controlled traffic flow 
between application tiers.

## Architecture Components

**1. Networking (VPC Design)**
- Custom VPC spanning multiple Availability Zones (AZs) for high availability
- Public subnets for web tier (internet-facing)
- Private subnets for application tier
- Isolated private subnets for RDS database tier
- NAT Gateways for secure outbound internet access from private subnets

**2. Security**
- Custom Security Groups configured per tier (web, app, database) to restrict traffic 
  to only what is required
- Network Access Control Lists (NACLs) for subnet-level traffic filtering
- Database tier fully isolated from direct internet access

**3. High Availability & Load Balancing**
- Elastic Load Balancer (ELB) distributing incoming traffic evenly across 
  backend EC2 instances
- Resources deployed across multiple AZs to ensure fault tolerance
- Auto Scaling-ready design for handling variable traffic loads

## AWS Services Used
- Amazon VPC (Subnets, Route Tables, Internet Gateway, NAT Gateway)
- Amazon EC2
- Amazon RDS
- Elastic Load Balancing (ELB)
- Security Groups & NACLs
- Amazon Route 53

## Key Learnings
- Designing multi-AZ architectures for fault tolerance and high availability
- Implementing defense-in-depth security using Security Groups + NACLs together
- Isolating sensitive resources (database) using private subnet architecture
- Applying AWS Well-Architected Framework pillars (Security, Reliability, Performance)

## Author
**Rejish C.S.**  
AWS Certified Solutions Architect – Associate | CCNA Certified  
[LinkedIn](https://linkedin.com/in/rejish-cs-712590240)