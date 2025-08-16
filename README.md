# Web Application on AWS

## Deployment of a Scalable Web Application on AWS

---

## Table of Contents
- [Overview](#overview)  
- [Architecture Diagram](#architecture-diagram)  
- [Steps](#steps)  

---

## Overview
This example deploys a **highly available, scalable, and monitored web application infrastructure** on AWS.  
It leverages core AWS services like **EC2, Application Load Balancer (ALB), Auto Scaling, RDS, IAM, CloudWatch, and SNS** to ensure performance, resilience, and operational visibility.

---

## Architecture Diagram
The architecture is designed for **high availability, scalability, and resilience** using AWS core services.  

It begins with an **Application Load Balancer (ALB)** deployed in a public subnet that receives incoming traffic and distributes it across EC2 instances that host the dynamic web application.  

The EC2 instances are deployed across **two Availability Zones** as part of an **Auto Scaling Group (ASG)** to ensure fault tolerance and automatically adjust capacity based on demand, helping maintain performance during traffic spikes and optimize costs during low usage.  

Security groups are configured as follows:
- **ALB Security Group** → allows inbound HTTP/HTTPS traffic from the internet.  
- **EC2 Security Group** → allows inbound traffic only from the ALB Security Group.  
- **DB Security Group** → allows inbound MySQL/Aurora traffic only from the EC2 Security Group.  

The backend uses an **Amazon RDS database with Multi-AZ deployment** to ensure availability and failover protection.  

An **IAM role** securely manages EC2 access to database credentials stored in **AWS Secrets Manager**.  

**CloudWatch** monitors system metrics like CPU and memory, integrated with **SNS** to send email alerts when thresholds are breached.  

### Diagram:
![Architecture Diagram]<img width="1520" height="1550" alt="manara" src="https://github.com/user-attachments/assets/7f873672-d2bc-4ce5-af24-9f16dde26d81" />


---

## Steps

### 1. Network Environment
- Create required subnets and the Internet Gateway.  
- Create route tables and associate them with the proper subnets.  
<img width="1920" height="1032" alt="VPC 1" src="https://github.com/user-attachments/assets/c784c469-93bb-4eb9-b5af-69342be63b2d" />

### 2. Security
- **ALB Security Group**: allow HTTP/HTTPS traffic from anywhere.
- <img width="1920" height="702" alt="alb-sg" src="https://github.com/user-attachments/assets/b0643b7b-eb65-4512-80f2-40fb7ed87658" />
- **EC2 Security Group**: allow HTTP/HTTPS traffic only from the ALB SG.
- ![ec2-sg](https://github.com/user-attachments/assets/facbed7f-b89f-4bc1-99ec-d226804e83b6)
- **DB Security Group**: allow MySQL/Aurora traffic only from the EC2 SG.
- ![db-sg](https://github.com/user-attachments/assets/24d8f753-0d4c-42b7-8284-419c02678d5a)
- Create an **IAM role** with:
  - `SecretsManagerReadWrite`
![role-sm](https://github.com/user-attachments/assets/2544b307-a1f1-4a80-bb71-765b1c0f5060)

### 3. Launch Template
- AMI: Amazon Linux 2  
- Instance Type: t2.micro  
- Security Group: EC2-SG  
- IAM Profile: role created above  
- User Data: install Apache and deploy application files  
<img width="1656" height="168" alt="lt" src="https://github.com/user-attachments/assets/954c2616-3cbc-42dc-8bfe-4d905946a02c" />

### 4. Auto Scaling Group
- Use the Launch Template.  
- Deploy across private subnets.  
- Attach to the ALB.  
- Configure group size and scaling policies.  
<img width="1857" height="228" alt="asg" src="https://github.com/user-attachments/assets/33efcf1d-9f84-4d47-8e4b-045122c8fe9f" />
<img width="1623" height="193" alt="asg-ec2" src="https://github.com/user-attachments/assets/213363d8-cd76-4f9e-b1c2-3025732129e1" />

### 5. Load Balancer
- Create a **Target Group** for the application and link it to the ALB.
- <img width="1569" height="760" alt="tg" src="https://github.com/user-attachments/assets/d07b12f2-612b-4530-8396-9adac62b38ed" />
- Create an **Application Load Balancer** (internet-facing).  
- Select public subnets.  
- Attach ALB-SG.  
<img width="1661" height="174" alt="lb" src="https://github.com/user-attachments/assets/021fc817-b453-4390-8a9c-fedc741894f7" />
 
### 6. Database
- Create a DB subnet group (private subnets).  
- Deploy a **Multi-AZ RDS (MySQL)** instance.
- <img width="1530" height="689" alt="db-multi-az" src="https://github.com/user-attachments/assets/e14a643b-a873-4944-bd4c-e00cf778719c" />
- Store DB credentials in **Secrets Manager**.
- <img width="1513" height="567" alt="db-sm" src="https://github.com/user-attachments/assets/46f44678-8efc-4ee8-af6a-e4b01e0e2b8f" />
- Attach DB-SG.  
<img width="1620" height="204" alt="db" src="https://github.com/user-attachments/assets/e0862a08-8ad6-4a43-9159-0e7ad8877917" />

### 7. Monitoring & Alerts
- Create an SNS topic (`alarm`) and subscribe via email.
- <img width="1544" height="522" alt="sns" src="https://github.com/user-attachments/assets/e49ca32d-277c-43b8-8148-3bd2f75303c8" />
- In CloudWatch, create an alarm for Auto Scaling metrics (cpu utilization > 50%).  
- Link the alarm to the SNS topic for notifications.  
<img width="1628" height="154" alt="alarm" src="https://github.com/user-attachments/assets/7eb2ffc0-94ac-42f3-aad0-02db1347ff15" />

---

## Final Note
We are now ready to host a **dynamic application and its database** with high availability, auto-scaling, and proactive monitoring on AWS.
