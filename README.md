# ☁AWS Enterprise Operations Lab

## Project Overview

This project demonstrates the deployment and secure management of an enterprise cloud infrastructure within AWS. By architectural design, the environment enforces a zero-trust model by isolating critical Windows and Linux assets within private subnets and completely eliminating open inbound administrative ports (22 and 3389). Instead of using traditional static credential keys, secure cross-platform operations and remote administration are achieved entirely through identity-driven AWS Systems Manager (SSM) browser sessions. This lab serves as a practical implementation of cloud networking best practices, secure access controls, and modern systems administration workflows.

---

## Services used

*   **Cloud Platform:** Amazon Web Services (AWS)
*   **Networking & Infrastructure:** Amazon VPC (Virtual Private Cloud), Public & Private Subnets, Internet Gateways (IGW), NAT Gateways
*   **Compute/Operating Systems:** Amazon EC2, Microsoft Windows Server, Amazon Linux 2023
*   **Identity & Access Management:** AWS IAM (Roles, Policies, Instance Profiles)
*   **Systems Management & Security:** AWS Systems Manager (SSM), Security Groups
*   **Web Services:** Nginx (Automated deployment via EC2 User Data)

---

## Multi-Tier Network & Core Infrastructure Setup
To demonstrate a highly available corporate environment, the core infrastructure was built using an isolated multi-tier network architecture spread across two Availability Zones.

### 1. Subnet & Isolation Strategy
The network is structured to separate public-facing entry points cleanly from sensitive backend databases or directory systems:

**Public Subnets:** Hosts public-facing entry points and routing nodes.

**Private Subnets:** Completely isolated from direct internet ingress; hosts internal backend operating systems.

**NAT Gateway:** Configured in the public tier to allow one-way outbound data translation (e.g., system updates) for private assets without exposing them to incoming malicious traffic.

### 2. Configuration & Verification Results
Upon execution of the network build, the core foundation successfully verified the following components:

**VPC Topology Active:** The top-level Core-VPC (10.0.0.0/16) successfully provisioned.

**Subnet Routing Verification:** Custom route tables mapped public subnets to the Internet Gateway and private subnets exclusively to the NAT Gateway.

#

**VPC Resource Map:**
![VPC](Images/vpc.png)

---

## Compute Deployment & Security Controls
Set up security group rules and identity profiles on each device to create secure access and remove the need to rely on traditional network security.

### 1. Inbound Firewall Structure (Security Groups)
**Web Tier Security (SG-Web-Server):** Restricted strictly to standard web traffic (HTTP Port 80) from any source. Inbound administrative access (Port 22) was explicitly omitted.

**Backend Tier Security (SG-Backend-Win-Server):** Isolated entirely from the open internet. Set to accept incoming traffic only if it originates from the front-end Web-Server Security Group, preventing lateral network movement. Inbound RDP (Port 3389) was explicitly omitted.

### 2. Identity-Driven Access
Instead of provisioning static .pem key pairs or local passwords that can be lost or leaked, infrastructure access control was offloaded to AWS Identity and Access Management (IAM):

Attached the **AmazonSSMManagedInstanceCore** security policy to a custom EC2 Instance Profile.

This allows the systems to register securely with the AWS cloud backbone for administrative commands.

#

**IAM Role:**
![IAM](Images/iam-role.png)

#

**Web Server details:**
![Web](Images/web-server-details.png)

#

**Backend-Win-Server details:**
![backend-win](Images/win-server-details.png)

---

## Web Server Deployment
Leveraged EC2 User Data to bootstrap and initialize web services automatically on boot, demonstrating automated infrastructure provisioning.


### 1. The Bootstrap Payload
**Script deployed on the Web Server EC2 instance user data during creation:**

```bash
#!/bin/bash

# Updates the system packages to the latest available versions.
sudo dnf update -y

# Installs the Nginx web server.
sudo dnf install -y nginx

# Starts the Nginx service immediately.
sudo systemctl start nginx

# Configures Nginx to start automatically when the server boots.
sudo systemctl enable nginx

# Creates a simple web page that confirms the web server is running.
echo "<h1>AWS Enterprise Infrastructure Operations Lab - Web Server Up!</h1>" > /usr/share/nginx/html/index.html
```

### 2. Provisioning Verification

**Automated Package Management:** Verified successful remote installation of the Nginx binaries on the Linux platform.

**Public Ingress Functional:** Confirmed public accessibility by hitting the server's public IPv4 address externally over HTTP.

#

**Server succesfully reachable:**
![web-page](Images/web-page.png)

---

## Secure Remote Systems Administration
Demonstrated corporate systems operations by accessing and managing both nodes securely through the AWS backbone web console.

### 1. Browser-Based Secure Connection

Leveraged AWS Systems Manager (SSM) to verify both the Linux and Windows instances registered as online managed nodes.

Initiated direct terminal and PowerShell sessions to administer the operating systems.

### 2. Operational Benefits Demonstrated

Eliminated the requirement for complex bastion hosts or exposed public management gateways.

All administrator activities are routed through AWS API endpoints, creating an immutable audit trail of who accessed the systems.

#

**SSM Nodes active:**
![ssm](Images/SSM-nodes.png)

#

**Terminal session connection initiated to the Linux Web Server:**
![web-connection](Images/web-server-session.png)

#

**Powershell session connection initiated to the Backend Windows Server:**
![win-connection5](Images/win-server-session.png)

---

**Final Skills Demonstrated:**
- **`Cloud Network Architecture (VPC, Public/Private Subnets, NAT Gateways)`**
- **`Zero-Trust Security Implementation (Port Elimination, Security Group Isolation)`**
- **`Identity & Access Management (IAM Roles, Instance Profiles, Policy Attachment)`**
- **`Cross-Platform Systems Administration (Amazon Linux 2023 & Windows Server 2022)`**
- **`Automated Infrastructure Provisioning (Bash Bootstrapping / User Data)`**
- **`Cloud Troubleshooting & Verification`**
















