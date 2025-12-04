# Automated Multi-Region Deployment (AWS CloudFormation + CI/CD)

This project builds a fully automated, multi-region deployment pipeline for a café web application using **AWS DevOps tools**:
- **CloudFormation** (Infrastructure as Code)
- **CodeCommit** (Git repository)
- **CodePipeline** (CI/CD automation)
- **EC2** (Web application host)
- **S3** (Static website hosting + template storage)

The deployment is done entirely through Git commits, without manually creating infrastructure in the AWS Console.

---

## Project Highlights

![Architecture Diagram](architecture-diagram.png)

### **Infrastructure as Code**
All network and application resources are defined in YAML CloudFormation templates.

### **Automated CI/CD**
Pushing to the CodeCommit repo triggers:
1. Source stage  
2. CloudFormation deployment  
3. Stack creation/update  

### **Layered Architecture**
The infrastructure is deployed in **two stacks**:
- **Network Layer** (VPC, Subnet, Route Table, IGW, SG exports)
- **Application Layer** (EC2, Security Group, UserData, app install)

### **Cross-Stack References**
The app stack imports:
- VPC ID 
- Public Subnet ID 
from the network stack via `Fn::ImportValue`.

### **Multi-Region Deployment**
The entire environment (network + app) is reproduced in:
- **us-east-1**
- **us-west-2**
with no template changes — only different parameters and key pairs.

## 🛠 Technologies Used

- AWS CloudFormation  
- AWS CodePipeline  
- AWS CodeCommit  
- AWS EC2  
- AWS S3  
- Bash / Git  
- YAML IaC  

---

## Project Outcomes

- Build real infrastructure via IaC
- Use CI/CD to automate deployments
- Manage multi-stack, multi-region CloudFormation systems
- Apply cross-stack communication with exports and imports
- Deploy applications via UserData automation
- Duplicate infrastructure across regions instantly
