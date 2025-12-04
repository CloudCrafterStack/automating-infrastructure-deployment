## 06 – Deploying the Application Layer

## Goal
Deploy an EC2 instance running the café PHP application via CloudFormation.

## Steps

1. Duplicate and rename template:
```bash
   cp templates/template2.yaml templates/cafe-app.yaml
```
2. Add 'InstanceTypeParam'
3. Add 'CafeInstance' EC2 resource
   (AMI lookup, InstanceType, KeyName, IAM Profile, NetworkInterfaces, UserData)
4. Validate and push:
```bash
aws cloudformation validate-template --template-body file://cafe-app.yaml

git add templates/cafe-app.yaml
git commit -m "add app layer"
git push
```

# Result :
- CodePipeline → Succeeded
![Architecture Diagram](screenshots/6A-codepipeline-succeeded.png)

- Stack: update-cafe-app created

- Website loads via http://<PublicIP>/cafe
