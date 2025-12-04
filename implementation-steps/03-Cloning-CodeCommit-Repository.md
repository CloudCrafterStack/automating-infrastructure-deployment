## 03- Cloning the CodeCommit Repository

## Goal
Clone the repository that stores the CloudFormation templates.

## Steps
1. CodeCommit → repo `CFTemplatesRepo`
2. HTTPS clone URL
3. In Cloud9:
   ```bash
   git clone <URL>
   cd CFTemplatesRepo
   git status
   ```
   
The repository now exists locally and is ready for CI/CD automation.


![Architecture Diagram](screenshots/03-Cloning-CodeCommit-Repository.png)
