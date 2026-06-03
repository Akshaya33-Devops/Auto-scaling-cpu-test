# 🚀 AWS Project 29 - Auto Scaling CPU Stress Test

## 🎯 Objective
To test AWS Auto Scaling Group by generating high CPU load and observing automatic scaling of EC2 instances.

---

## 🏗️ Architecture

VPC (alb-vpc)
│
├── EC2 Instances (Auto Scaling Group)
│   ├── Instance 1 (High CPU load test)
│   ├── Instance 2
│   └── New instances added automatically
│
├── Application Load Balancer (ALB)
│
└── Target Group

---

## 🛠️ Services Used

- Amazon EC2
- Auto Scaling Group
- Launch Template
- Application Load Balancer (ALB)
- Amazon CloudWatch (metrics used internally)

---

## ⚙️ Steps Performed

### 1. Verify Auto Scaling Setup
- Confirmed ASG running with desired capacity = 2
- Connected to ALB and Target Group

---

### 2. Install Stress Tool
On EC2 instance:
```bash
sudo apt update -y
sudo apt install stress -y