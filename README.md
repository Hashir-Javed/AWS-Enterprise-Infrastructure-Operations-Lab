# AWS-Enterprise-Operations-Lab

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

## 2. Configuration & Verification Results
Upon execution of the network build, the core foundation successfully verified the following components:

**VPC Topology Active:** The top-level Core-VPC (10.0.0.0/16) successfully provisioned.

**Subnet Routing Verification:** Custom route tables mapped public subnets to the Internet Gateway and private subnets exclusively to the NAT Gateway.

#

**VPC Resource Map:**
![VPC](Images/vpc.png)








