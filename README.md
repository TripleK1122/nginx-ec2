# 🚀 Terraform AWS CI/CD Project

## 📘 Overview
Infrastructure-as-Code project that deploys an **Nginx web server on AWS EC2** using **Terraform** with a **GitHub Actions CI/CD pipeline**.  
The workflow automatically initializes, plans, and applies Terraform configurations on every push to the `main` branch.

---

## ⚙️ Tech Stack
- **Terraform** — Infrastructure as Code  
- **AWS EC2, Security Groups**  
- **GitHub Actions** — CI/CD automation  
- **Nginx** — Web server  
- **GitHub Secrets** — Secure AWS credentials

---

## 🧩 Workflow
1. Push code to `main` branch  
2. GitHub Actions runs:
   - `terraform init`
   - `terraform plan`
   - `terraform apply -auto-approve`
3. AWS creates an EC2 instance with Nginx  
4. Output:  
http://<public-ip>

yaml
Копировать код

---

## 🛠️ Setup
1. Add repository secrets:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION` = `us-east-1`
2. Commit and push to trigger CI/CD  
3. After workflow success → open `http://<instance-public-ip>`

---

## 🧹 Clean Up
```bash
terraform destroy -auto-approve
