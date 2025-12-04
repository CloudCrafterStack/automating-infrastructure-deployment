01 – Creating an S3 CloudFormation Template

## Goal
Create CloudFormation template (`S3.yaml`) to deploy an S3 bucket.

## Steps
1. AWS Cloud9 → create new file: `S3.yaml`
2. Add minimal CloudFormation boilerplate:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: cafe S3 template

   Resources:
     S3Bucket:
       Type: AWS::S3::Bucket
   ```
3. Save the file.
4. Create the CloudFormation stack:
   ```bash
   aws cloudformation create-stack \
   --stack-name CreateBucket \
   --template-body file://S3.yaml
   ```
5. Check stack in CloudFormation console.
6. Verify S3 bucket exists.

![Architecture Diagram](screenshots/01-Creating-S3-CloudFormation-Template.png)
