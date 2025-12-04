## 04 – Creating the Network Layer with CodePipeline

## Goal
Deploy the network foundation through CodePipeline using Git commits.

## Steps
1. Duplicate template and rename:
 ```bash
    cp templates/template1.yaml templates/cafe-network.yaml
 ```
2. Description: Network layer for the cafe
3. Commit and push:
 ```bash
    git add templates/cafe-network.yaml
    git commit -m "initial commit of network template"
    git push
 ```
![Architecture Diagram](screenshots/4A-create-network-layer-1.png)
 
4. CodePipeline run automatically

![Architecture Diagram](screenshots/4B-create-network-layer-2.png)

