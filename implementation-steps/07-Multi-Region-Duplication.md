## 07 – Multi-Region Deployment

## Goal
Duplicate the network and application architecture into **us-west-2**.

## Steps

1. Create network stack in Oregon:
```bash
aws cloudformation create-stack \
  --stack-name update-cafe-network \
  --template-body file://cafe-network.yaml \
  --region us-west-2
```

2. Create key pair: 'cafe-oregon'

3. Upload template to S3:
```bash
aws s3 cp templates/cafe-app.yaml s3://YOUR_REPO_BUCKET/
```

4. Deploy app stack manually:
   - CloudFormation → Create Stack → S3 URL
   - InstanceType: t3.micro

5. Test the café website in us-west-2.

![Architecture Diagram](screenshots/7A-cafe-website-in-us-west-2.png)
