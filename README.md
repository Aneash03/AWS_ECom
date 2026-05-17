# 📚 Book Store E-Commerce Website

A scalable and cloud-based **Book Store E-Commerce Website** infrastructure deployed using AWS services. This project demonstrates how to build a secure, highly available, and scalable architecture using AWS networking and compute services.

---

# 🚀 Project Overview

This project focuses on deploying an e-commerce bookstore application using AWS cloud infrastructure components such as:

- VPC
- Public & Private Subnets
- EC2 Instances
- Auto Scaling Group
- Launch Templates
- NAT Gateway
- Internet Gateway
- Amazon RDS
- MariaDB

The architecture is designed for scalability, security, and high availability.

---

# 🛠️ AWS Services Used

- Amazon VPC
- EC2
- Auto Scaling Group
- Launch Templates
- Internet Gateway
- NAT Gateway
- Route Tables
- Amazon RDS
- Security Groups
- MariaDB

---

# 🏗️ Architecture Components

- 1 VPC
- 2 Public Subnets
- 2 Private Subnets
- Public Route Table
- Private Route Tables
- Internet Gateway
- NAT Gateway
- EC2 Instances
- Auto Scaling Group
- RDS Database

---

# ⚙️ Implementation Steps

## Step 1: Create VPC

Created a custom VPC for the application infrastructure.

![VPC](images/vpc.png)

---

## Step 2: Create Subnets

Configured:
- 2 Public Subnets
- 2 Private Subnets

![Subnets](images/subnets.png)

---

## Step 3: Create Route Tables

Created:
- 1 Public Route Table
- 2 Private Route Tables

![Route Table](images/route.png)

---

## Step 4: Configure Internet Gateway

Attached Internet Gateway to provide internet access for public subnets.

![Internet Gateway](images/internetgateway.png)

![Internet Gateway Private](images/internetgatewayprivate.png)

---

## Step 5: Configure NAT Gateway

Created NAT Gateway for internet access in private subnets.

---

## Step 6: Create Launch Template

Configured launch template for EC2 instances.

![Creating Template](images/creatingtemplate.png)

![EC2 Template](images/ec2template.png)

![Attach Template](images/Attachthetemplate.png)

---

## Step 7: Launch EC2 Instances

Created EC2 instances using the launch template.

![EC2 Instance](images/ec2.png)

![Running EC2 Instances](images/Runmyec2instances.png)

---

## Step 8: Configure Auto Scaling

Configured Auto Scaling Group for automatic instance management.

![Auto Scaling](images/autoscaling.png)

![Auto Scaling 1](images/autoscalin1.png)

![My Auto Scaling Groups](images/MyAutoScalingGroups.png)

---

## Step 9: Create RDS Database

Created Amazon RDS instance for database storage.

![RDS](images/rds.png)

![Database](images/database.png)

---

## Step 10: Install MariaDB

Installed MariaDB client on EC2 instance.

![MariaDB](images/mariadb.png)

---

## Step 11: Check MySQL Packages

Verified MySQL packages and dependencies.

![Check MySQL](images/checkingthewhatprovidesmysql.png)

---

## Step 12: Verify Database Connection

Verified database connection successfully.

![Output](images/output.png)

---

# 📊 Architecture Diagram

![Architecture Diagram](images/architecturediagram.png)

---

# 🎯 Key Features

- Scalable Cloud Infrastructure
- Secure Network Architecture
- High Availability
- Automated Scaling
- Database Integration
- AWS Best Practices

---

# 💻 Technologies Used

- AWS Cloud
- Linux
- MariaDB
- MySQL

---

# 📈 Project Outcome

Successfully deployed a secure and scalable e-commerce bookstore infrastructure using AWS cloud services.

---

# 👩‍💻 Author

**Aneash**
