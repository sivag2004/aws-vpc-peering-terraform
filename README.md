#  AWS VPC Peering using Terraform

##  Overview

This project demonstrates how to create a **cross-region VPC peering connection** using Terraform.
It enables secure **private communication between EC2 instances** without using the public internet.

---

##  Architecture

* Two VPCs in different AWS regions
* EC2 instances in each VPC
* VPC Peering connection established
* Route tables configured for communication

---

##  Tech Stack

* AWS (VPC, EC2, Route Tables, Peering)
* Terraform
* SSH

---

##  Features

* Infrastructure as Code (IaC) using Terraform
* Cross-region VPC connectivity
* Secure communication between EC2 instances
* Fully automated setup

---

##  Key Learnings

* Difference between `security_groups` and `vpc_security_group_ids`
* Handling Terraform provider version conflicts
* Region-specific AWS resources (Key Pairs)
* Debugging real-world AWS errors

---

##  Setup Instructions

### 1. Clone the repo

```
git clone https://github.com/your-username/aws-vpc-peering-terraform.git
cd aws-vpc-peering-terraform
```

### 2. Initialize Terraform

```
terraform init
```

### 3. Apply configuration

```
terraform apply
```

---

##  Output

* EC2 instances communicate across regions using private IP
  <img width="1157" height="663" alt="image" src="https://github.com/user-attachments/assets/0e4b40e9-b8ec-4e43-b1f2-bbe965cf0ccb" />

 

* Successful ping between instances
   <img width="2527" height="1251" alt="image" src="https://github.com/user-attachments/assets/890e6a9a-756c-42ba-9e9a-c1bd720edd10" />

  <img width="2549" height="1232" alt="image" src="https://github.com/user-attachments/assets/d87552bd-1d50-48c6-82ed-b60dc23a9173" />

---

##  Future Improvements

* Add Auto Scaling
* Integrate Load Balancer
* CI/CD pipeline using GitHub Actions

---

##  Author

Sivaganesh T
