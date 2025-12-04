## 05– Updating the Network Stack with Exported Outputs

## Goal
Allow the application stack to import:
- VPC ID
- Subnet ID

## Steps

1. Add this to `cafe-network.yaml`:
```yaml
Outputs:
  PublicSubnet:
    Value: !Ref PublicSubnet
    Export:
      Name: !Sub "${AWS::StackName}-SubnetID"

  VpcId:
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcID"
```

2. Commit & push:
```bash
git add templates/cafe-network.yaml
git commit -m "add exports"
git push
```


![Architecture Diagram](screenshots/5A-update-network-layer.png)



