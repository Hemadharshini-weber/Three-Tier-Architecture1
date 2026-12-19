# AWS Three-Tier Architecture on AWS

## Project Overview

This project demonstrates the design, deployment, and validation of a three-tier web application architecture using Amazon Web Services (AWS).

The application follows a three-tier architecture consisting of a Web Tier, Application Tier, and Database Tier. Each tier is separated to improve security, scalability, and maintainability.

## Architecture Diagram

![AWS Three-Tier Architecture](AWS-Three-Tier-Architecture/AWS-Three-Tier-Architecture.png)

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public and Private Subnets | Network segmentation |
| Internet Gateway | Internet connectivity for public resources |
| NAT Gateway | Outbound internet access for private resources |
| Amazon EC2 | Hosts web and application tiers |
| Application Load Balancer | Distributes incoming application traffic |
| Amazon RDS (MySQL) | Managed relational database |
| Security Groups | Instance-level network access control |
| Network ACLs | Subnet-level network access control |
| AWS Systems Manager | Secure EC2 administration using Session Manager |

## Architecture Components

### 1. Web Tier
- Amazon EC2 running Amazon Linux 2023.
- Nginx configured as the web server.
- Internet-facing Application Load Balancer handles incoming HTTP traffic.
- Nginx forwards API requests to the internal Application Load Balancer.

### 2. Application Tier
- Amazon EC2 running Python Flask.
- Internal Application Load Balancer routes requests to the application.
- Flask processes feedback submissions and communicates with the database.

### 3. Database Tier
- Amazon RDS for MySQL.
- Database name: `feedbackdb`.
- Stores submitted feedback records.
- Database access is restricted to the application tier.

## Application Traffic Flow

```text
Client
  |
  v
Internet-facing ALB
  |
  v
Web EC2 (Nginx)
  |
  v
Internal ALB
  |
  v
Application EC2 (Flask)
  |
  v
Amazon RDS (MySQL)
```

## Project Validation

The following tests were completed successfully:

- Web Application Load Balancer target health verified.
- Internal Application Load Balancer target health verified.
- Nginx web server availability verified.
- Flask application health endpoint tested successfully.
- API request forwarded through the Nginx reverse proxy.
- Feedback submitted through the public application endpoint.
- Submitted feedback records verified in the MySQL database.

## Repository Structure

```text
Three-Tier-Architecture/
│
├── application-code/
├── AWS-Three-Tier-Architecture/
├── Documentation/
└── Screenshots/
```

## Documentation and Evidence

- **Project Report:** `Documentation/Project01_Report.docx`
- **Architecture Diagram:** `AWS-Three-Tier-Architecture/AWS-Three-Tier-Architecture.png`
- **Implementation Screenshots:** `Screenshots/Screenshots.docx`

## AWS Region

Asia Pacific (Sydney) — `ap-southeast-2`

## High Availability Note

The two Application Load Balancers are configured across two Availability Zones. This implementation uses one EC2 instance in each compute tier and a Single-AZ RDS database. Therefore, it demonstrates load-balancer subnet distribution but does not provide full instance-level or database high availability.

## Skills Demonstrated

- AWS Cloud Infrastructure
- VPC and Subnet Configuration
- Routing and Network Security
- Amazon EC2 Administration
- Application Load Balancer Configuration
- Nginx Reverse Proxy
- Python Flask
- Amazon RDS and MySQL
- AWS Systems Manager
- Application Deployment and Troubleshooting

## Author

**Hemadharshini K.**

GitHub: https://github.com/Hemadharshini-weber
