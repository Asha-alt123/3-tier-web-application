Secure 3-Tier Web Application on AWS

Project Overview

Designed and deployed a secure 3-tier web application using AWS services. The project demonstrates VPC networking, public and private subnet architecture, EC2 hosting, and Amazon RDS (MySQL) database connectivity.

AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway (IGW)
- NAT Gateway (if configured and operational)
- Amazon EC2
- Amazon RDS (MySQL)
- Security Groups
- Route Tables

Architecture

The application is deployed inside a custom VPC with three subnets:

1. Public Subnet: Hosts the web application on an EC2 instance and provides internet access through the Internet Gateway.
2. Private Subnet 1: Used for private network resources.
3. Private Subnet 2: Used for database subnet architecture and high availability configuration.

Amazon RDS MySQL is configured in private subnets to keep the database inaccessible directly from the public internet.

Project Workflow

1. Created a custom VPC.
2. Created one public subnet and two private subnets.
3. Attached an Internet Gateway to the VPC.
4. Configured route tables for public and private subnets.
5. Launched an EC2 instance in the public subnet.
6. Created an Amazon RDS MySQL database.
7. Connected the EC2 application to the RDS database.
8. Created a web form to collect user information.
9. Submitted user information through the form and verified the records in MySQL.

Key Features

- Custom VPC network architecture.
- Separation of public and private resources.
- EC2 and RDS connectivity.
- MySQL database integration.
- User form data storage.
- Security Group-based access control.

Screenshots

Screenshots included:

- VPC Overview
- Subnet Configuration
- Route Tables
- Security Groups
- EC2 Instance
- RDS Database
- Web Application Form
- MySQL Database Records

Skills Demonstrated

AWS Networking | VPC | EC2 | RDS | MySQL | Linux | Security Groups | Cloud Architecture

Author

Cloud Computing / AWS Hands-on Project
