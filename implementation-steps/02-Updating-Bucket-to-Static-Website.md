## 02-Updating-Bucket-to-Static-Website.md**

## Goal
Update S3 bucket to:
- Enable static website hosting
- Retain bucket on deletion
- Add outputs
- Upload static website files

## Steps

1. Download website files
```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/.../static-website.zip
unzip static-website.zip -d static
cd static
```

2. Configure required bucket permissions
```bash
aws s3api put-bucket-ownership-controls ...
aws s3api put-public-access-block ...
aws s3 cp --recursive . s3://YOUR_BUCKET/ --acl public-read
```

3. Update CloudFormation template:
```yaml
DeletionPolicy: Retain
Properties:
  WebsiteConfiguration:
    IndexDocument: index.html
```

4. Add output:
```yaml
Outputs:
  WebsiteURL:
    Value: !GetAtt S3Bucket.WebsiteURL
```

5. Update stack:
```bash
Outputs:
  WebsiteURL:
    Value: !GetAtt S3Bucket.WebsiteURL
```

![Architecture Diagram](screenshots/02-Updating-Bucket-to-Static-Website.png)
