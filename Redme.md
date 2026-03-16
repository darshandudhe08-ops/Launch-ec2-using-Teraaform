#  Launch EC2 Instance Using Terraform

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazon-aws)
![Region](https://img.shields.io/badge/Region-ap--south--1-blue?style=for-the-badge&logo=amazon-aws)
![Status](https://img.shields.io/badge/Instance-Running-success?style=for-the-badge)

> A beginner-friendly Terraform project to provision an AWS EC2 instance in the **Mumbai (ap-south-1)** region using Infrastructure as Code. Successfully launched and verified on AWS Console.

---

##  Project Output (Live Proof)

| Field | Value |
|-------|-------|
| **Instance Name** | `terraform_server` |
| **Instance ID** | `i-07694726c893961b1` |
| **Instance Type** | `t3.micro` |
| **AMI ID** | `ami-0f559c3642608c138` |
| **Region** | `ap-south-1` (Mumbai) |
| **Availability Zone** | `ap-south-1a` |
| **Instance State** |  Running |

---

##  Project Architecture
![Archirecture.png](images/Architecture.png)
```

```

---

##  Terraform Configuration (`ec2.tf`)

This is the exact configuration used to launch the EC2 instance:

```hcl
provider "aws" {
  region = "ap-south-1"
}

# practical 1
resource "aws_instance" "first_server" {
  ami           = "ami-0f559c3642608c138"
  instance_type = "t3.micro"

  tags = {
    Name = "terraform_server"
  }
}
```

---

##  Prerequisites

| Tool | Purpose |
|------|---------|
| [Terraform](https://developer.hashicorp.com/terraform/downloads) | Infrastructure provisioning |
| [AWS CLI](https://aws.amazon.com/cli/) | AWS authentication |
| AWS Account with EC2 access | Cloud provider |
| VS Code + HashiCorp Terraform Extension | Code editor (used in this project) |

---

##  AWS Credentials Setup

```bash
aws configure
```

Provide:
- **AWS Access Key ID**
- **AWS Secret Access Key**
- **Default region:** `ap-south-1`
- **Output format:** `json`

---

##  Step-by-Step Execution

### Step 1 — Initialize Terraform

Downloads the AWS provider plugin into `.terraform/` directory.

```bash
terraform init
```

Expected output:
```
Terraform has been successfully initialized!
```

---

### Step 2 — Plan the Infrastructure

Preview what resources will be created before applying.

```bash
terraform plan
```

Expected output (as seen in screenshot):
```
Plan: 1 to add, 0 to change, 0 to destroy.
```
![plan.png](images/plan.png)
> ℹ️ Note: Some attributes like `secondary_network_interface` and `root_block_device`
> will be **known after apply** — this is normal Terraform behavior.
![plan.png](images.p)
---

### Step 3 — Apply and Launch EC2

Deploy the EC2 instance to AWS.

```bash
terraform apply
```

When prompted:
```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes
```

Type `yes` and press Enter.

Expected output:
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```
![apply.png](images/apply.png)
---

### Step 4 — Verify on AWS Console

After apply completes:

1. Open [AWS Console → EC2 → Instances](https://ap-south-1.console.aws.amazon.com/ec2/home?region=ap-south-1#Instances:)
2. Select region: **Asia Pacific (Mumbai) — ap-south-1**
3. You should see your instance:

```
Name              Instance ID              State      Type
terraform_server  i-07694726c893961b1      Running    t3.micro
```

✅ **Instance confirmed Running** as verified on AWS Console.
![ec2 launched.png](images/ec2%20launched.png)
---

##  Destroy the Instance

To terminate the EC2 instance and avoid AWS charges:

```bash
terraform destroy
```

Type `yes` when prompted.

```
Destroy complete! Resources: 1 destroyed.
```

---

##  Important Files Explained

| File | Description |
|------|-------------|
| `ec2.tf` | Main config — provider + EC2 resource |
| `.terraform/` | Auto-generated provider binaries (do not edit) |
| `.terraform.lock.hcl` | Locks provider versions for consistency |
| `terraform.tfstate` | Tracks real-world state of your infrastructure |
| `terraform.tfstate.lock.info` | Prevents concurrent state modifications |

> ⚠️ **Never delete `terraform.tfstate`** — Terraform uses it to track what's deployed.

---

##  AMI Details

| Field | Value |
|-------|-------|
| **AMI ID** | `ami-0f559c3642608c138` |
| **Region** | `ap-south-1` (Mumbai) |
| **OS** | Amazon Linux 2 |

> ℹ️ AMI IDs are **region-specific**. This AMI ID only works in `ap-south-1`.

---

##  Security Best Practices

- ✅ Never commit `terraform.tfstate` to a public GitHub repo
- ✅ Never hardcode AWS credentials inside `.tf` files
- ✅ Add `.terraform/` and `*.tfstate` to `.gitignore`
- ✅ Use IAM roles with least-privilege EC2 permissions
- ✅ For production, store state remotely in S3 + DynamoDB locking

---



---


