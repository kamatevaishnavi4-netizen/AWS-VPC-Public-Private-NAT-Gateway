# AWS VPC with Public and Private Subnets using NAT Gateway

## Project Overview
This project demonstrates an AWS VPC with separate public and private subnets. The public subnet uses an Internet Gateway (IGW) for internet connectivity. The private subnet uses a NAT Gateway for outbound internet access, while the private EC2 instance has no public IPv4 address.

## Architecture Diagram
![AWS VPC architecture with public and private route tables](architecture.png)

The diagram shows the two route-table paths:
- **Public route table:** `0.0.0.0/0` routes to the Internet Gateway.
- **Private route table:** `0.0.0.0/0` routes to the NAT Gateway.
- Both route tables also contain a local route for communication within the VPC.

*Note: The CIDR block shown in the diagram is illustrative. Refer to the AWS console screenshots for the actual resources and configuration.*

## AWS Resources
- **VPC:** `Test-VPC`
- **Public subnet:** `Public-subnet`
- **Private subnet:** `Private-subnet`
- **Public route table:** `Public-rt`
- **Private route table:** `Private-rt`
- **Internet Gateway:** `Test-igw`
- **NAT Gateway:** `Test-NAT`
- **EC2 instances:** One public instance and one private instance

## Network Design

### Public subnet
- Contains the public EC2 instance and NAT Gateway.
- Its route table (`Public-rt`) sends internet-bound traffic (`0.0.0.0/0`) to the Internet Gateway.

### Private subnet
- Contains the private EC2 instance.
- Its route table (`Private-rt`) sends outbound internet traffic (`0.0.0.0/0`) to the NAT Gateway.
- The private EC2 instance has no public IPv4 address in the supplied EC2 screenshot.

## Implementation Steps
1. Created the custom VPC `Test-VPC`.
2. Created `Public-subnet` and `Private-subnet`.
3. Attached the Internet Gateway `Test-igw` to the VPC.
4. Created the NAT Gateway `Test-NAT`.
5. Created `Public-rt` and `Private-rt` and associated them with their respective subnets.
6. Launched one public EC2 instance and one private EC2 instance.
7. Connected from the public EC2 instance to the private EC2 instance using SSH.
8. Tested internet connectivity from the private instance using `ping google.com`.

## Testing Results
- The EC2 console screenshot shows the running private instance with private IPv4 address `10.0.1.113` and no public IPv4 address.
- The terminal screenshot shows an SSH connection from the public instance (`10.0.0.165`) to the private instance (`10.0.1.113`).
- The terminal screenshot shows successful `ping google.com` replies from the private instance, demonstrating outbound internet connectivity through the NAT Gateway.

## Screenshots

### VPC
![VPC list](screenshots/vpc.png)

### Subnets
![Subnets](screenshots/subnets.png)

### Route Tables
![Route tables](screenshots/route-tables.png)

### Internet Gateway
![Internet Gateway](screenshots/internet-gateway.png)

### NAT Gateway
![NAT Gateway](screenshots/nat-gateway.png)

### EC2 Instances
![EC2 instances](screenshots/instances.png)

### SSH and Internet Connectivity Test
![Terminal test](screenshots/terminal-connectivity.png)

## Key Learnings
- Creating a VPC and separating public and private subnets
- Configuring route tables and subnet associations
- Using an Internet Gateway and NAT Gateway
- Accessing a private EC2 instance through SSH from a public EC2 instance
- Verifying outbound internet connectivity from a private instance
