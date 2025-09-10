# AWS CI/CD Pipeline for Automated Deployment

This project demonstrates the implementation of a **Continuous Integration and Continuous Deployment (CI/CD) pipeline** on AWS using **CodePipeline, CodeBuild, CodeDeploy, and S3**. It automates the process of building, testing, and deploying applications to a cloud environment, ensuring faster delivery and high availability.

---

## 🚀 Features
- Fully automated CI/CD pipeline on AWS
- Integration with **CodeCommit** as the source repository
- **CodeBuild** for automated builds and testing
- **CodeDeploy** for application deployment to EC2
- **S3 bucket** for storing artifacts and static assets
- Versioned deployments with rollback support

---

## 🏗️ Architecture
1. **Developer pushes code** to AWS CodeCommit repository  
2. **CodePipeline** triggers and runs the stages:  
   - **Source** → fetches code from CodeCommit  
   - **Build** → CodeBuild compiles & packages application  
   - **Deploy** → CodeDeploy releases application on EC2 instances  
3. **S3** stores build artifacts  
4. Users access the deployed application through a public endpoint  

---

## ⚙️ Deployment Steps
1. Create and configure a **CodeCommit** repository  
2. Set up **CodePipeline** with Source, Build, and Deploy stages  
3. Configure **CodeBuild** project with `buildspec.yml`  
4. Set up **CodeDeploy** with EC2 instances and IAM roles  
5. Store build artifacts in **S3**  
6. Push code changes → Pipeline automatically deploys to EC2  

---

## 📸 Screenshots
- CodePipeline execution flow  
- CodeBuild logs  
- CodeDeploy deployment success  
- Application running on EC2  

(Add screenshots inside `/screenshots` folder)

---

## 🛠️ Skills Demonstrated
- CI/CD automation with **AWS DevOps Services**
- **CodePipeline, CodeBuild, CodeDeploy, CodeCommit, S3**
- Infrastructure automation & deployment
- Cloud-native DevOps practices

---

## 👨‍💻 Author
**S. S. Rohan**  
[GitHub Profile](https://github.com/ssrohan24)
