# terraform-docs


## 🧩 What is **Terraform**?

**Terraform** is an **Infrastructure as Code (IaC)** tool created by **HashiCorp**.
It lets you define, provision, and manage infrastructure — like **EC2 instances, VPCs, S3 buckets, etc.** — using configuration files written in **HCL (HashiCorp Configuration Language)**.

Instead of manually creating resources in the AWS console, you write code, run a few commands, and Terraform handles the rest.

---

## ⚙️ How Terraform Works (Simple Overview)

1. **Write** → Define your infrastructure in `.tf` files.
2. **Initialize** → Run `terraform init` to set up providers (like AWS).
3. **Plan** → Run `terraform plan` to see what will be created or changed.
4. **Apply** → Run `terraform apply` to actually create the resources.
5. **Destroy** → Run `terraform destroy` to remove everything.

---

## 🧱 Example: Create an AWS EC2 Instance with Terraform

### 1️⃣ Create a directory

```bash
mkdir terraform-ec2-demo
cd terraform-ec2-demo
```

---

### 2️⃣ Create a file named `main.tf`

```hcl
# Specify the AWS provider
provider "aws" {
  region = "ap-south-1"   # (Mumbai region)
}

# Create a key pair (optional, or use existing one)
resource "aws_key_pair" "demo_key" {
  key_name   = "demo-key"
  public_key = file("~/.ssh/id_rsa.pub")  # path to your public key
}

# Create a security group to allow SSH and HTTP access
resource "aws_security_group" "demo_sg" {
  name        = "demo-sg"
  description = "Allow SSH and HTTP"
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Create an EC2 instance
resource "aws_instance" "demo_ec2" {
  ami             = "ami-06fa3f12191aa3337"  # Amazon Linux 2 AMI (for ap-south-1)
  instance_type   = "t3.micro"
  key_name        = aws_key_pair.demo_key.key_name
  security_groups = [aws_security_group.demo_sg.name]

  tags = {
    Name = "terraform-demo-ec2"
    Env  = "dev"
  }
}
```

---

### 3️⃣ Initialize Terraform

```bash
terraform init
```

This downloads the **AWS provider plugin** and prepares your working directory.

---

### 4️⃣ Check what Terraform will do

```bash
terraform plan
```

You’ll see an output showing that Terraform will create:

* A key pair
* A security group
* An EC2 instance

---

### 5️⃣ Apply (Create the resources)

```bash
terraform apply -auto-approve
```

✅ Terraform will create your EC2 instance in AWS within a few seconds.

---

### 6️⃣ Verify

Go to your **AWS Console → EC2 → Instances**, and you’ll see `terraform-demo-ec2` running.

---

### 7️⃣ Clean up (Destroy everything)

```bash
terraform destroy -auto-approve
```

Terraform will delete all resources it created (EC2, SG, Key Pair).

---

## 🧠 Summary

| Command             | Purpose                              |
| ------------------- | ------------------------------------ |
| `terraform init`    | Initialize Terraform directory       |
| `terraform plan`    | Preview what will happen             |
| `terraform apply`   | Apply (create/update) infrastructure |
| `terraform destroy` | Delete infrastructure                |

---

Perfect 👍 — parameterizing Terraform is a **best practice** because it lets you reuse the same code for **multiple environments** (like `dev`, `sit`, `uat`, `prod`) just by changing input variables.

Let’s build on the EC2 example step by step 👇

---

## 🧱 Project Folder Structure

```
terraform-ec2-demo/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── outputs.tf
```

---

## 🗂 1️⃣ main.tf — Main Terraform Configuration

```hcl
provider "aws" {
  region = var.aws_region
}

# Create key pair
resource "aws_key_pair" "demo_key" {
  key_name   = var.key_name
  public_key = file(var.public_key_path)
}

# Security group
resource "aws_security_group" "demo_sg" {
  name        = "${var.env_name}-sg"
  description = "Allow SSH and HTTP for ${var.env_name}"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# EC2 instance
resource "aws_instance" "demo_ec2" {
  ami             = var.ami_id
  instance_type   = var.instance_type
  key_name        = aws_key_pair.demo_key.key_name
  security_groups = [aws_security_group.demo_sg.name]

  tags = {
    Name = "${var.env_name}-ec2"
    Env  = var.env_name
  }
}
```

---

## ⚙️ 2️⃣ variables.tf — Define Variables

```hcl
variable "aws_region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "ap-south-1"
}

variable "ami_id" {
  description = "AMI ID for EC2 instance"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "key_name" {
  description = "Name for key pair"
  type        = string
}

variable "public_key_path" {
  description = "Path to your public SSH key"
  type        = string
  default     = "~/.ssh/id_rsa.pub"
}

variable "env_name" {
  description = "Environment name (e.g., dev, sit, prod)"
  type        = string
}
```

---

## 🔧 3️⃣ terraform.tfvars — Define Environment Values

You can have **different .tfvars files per environment**, for example:

### 👉 terraform-dev.tfvars

```hcl
env_name        = "dev"
ami_id          = "ami-06fa3f12191aa3337"
key_name        = "dev-key"
instance_type   = "t3.micro"
```

### 👉 terraform-sit.tfvars

```hcl
env_name        = "sit"
ami_id          = "ami-06fa3f12191aa3337"
key_name        = "sit-key"
instance_type   = "t3a.medium"
```

### 👉 terraform-prod.tfvars

```hcl
env_name        = "prod"
ami_id          = "ami-06fa3f12191aa3337"
key_name        = "prod-key"
instance_type   = "t3a.large"
```

---

## 🧾 4️⃣ outputs.tf — Print Useful Info

```hcl
output "instance_public_ip" {
  value = aws_instance.demo_ec2.public_ip
}

output "instance_id" {
  value = aws_instance.demo_ec2.id
}
```

---

## 🚀 5️⃣ Commands to Deploy

### Initialize once

```bash
terraform init
```

### Create for dev

```bash
terraform apply -var-file="terraform-dev.tfvars" -auto-approve
```

### Create for SIT

```bash
terraform apply -var-file="terraform-sit.tfvars" -auto-approve
```

### Create for PROD

```bash
terraform apply -var-file="terraform-prod.tfvars" -auto-approve
```

---

## 🧠 Pro Tip: Backend per environment (optional)

You can store separate **state files** in S3 or local folders for each environment:

```hcl
backend "s3" {
  bucket = "my-terraform-states"
  key    = "ec2/${var.env_name}/terraform.tfstate"
  region = "ap-south-1"
}
```

This ensures each environment (`dev`, `sit`, `prod`) has its **own isolated state**.

---

## ✅ Summary

| Concept                | Purpose                             |
| ---------------------- | ----------------------------------- |
| `variables.tf`         | Define reusable input variables     |
| `terraform.tfvars`     | Provide environment-specific values |
| `outputs.tf`           | Display key details after apply     |
| `-var-file`            | Switch between environments easily  |
| Separate backend/state | Keep environments isolated          |

---

Yes — ✅ **`var.` is fixed** in Terraform syntax.

It’s the **built-in prefix** used to reference **input variables** that you define in `variables.tf` (or anywhere in your configuration).

---

### 🧩 Think of it like this:

| Type of item      | How you reference it     | Example                  |
| ----------------- | ------------------------ | ------------------------ |
| **Variable**      | `var.<name>`             | `var.min_size`           |
| **Local value**   | `local.<name>`           | `local.instance_name`    |
| **Resource**      | `<resource_type>.<name>` | `aws_instance.web.id`    |
| **Module output** | `module.<name>.<output>` | `module.network.vpc_id`  |
| **Data source**   | `data.<type>.<name>`     | `data.aws_ami.ubuntu.id` |

---

### 🧠 Example:

```hcl
variable "min_size" {
  type    = number
  default = 2
}

resource "aws_autoscaling_group" "asg" {
  min_size = var.min_size   # ← must use "var." prefix
}
```

You **can’t omit** the `var.` —
Terraform would not know whether `min_size` refers to a variable, local, or attribute otherwise.

---

### ✅ Summary:

* `var.` → always required to access declared variables
* It’s part of Terraform’s standard syntax (not customizable)
* Similar fixed prefixes exist: `local.`, `data.`, `module.`, etc.


---

## 🌳 Common Terraform Branching Strategies (for multiple apps)

When you manage **multiple applications (e.g., eureka-demo, gateway-demo, etc.)**, you want a branching strategy that helps you:

* Keep environments (dev, sit, uat, prod) isolated.
* Avoid breaking shared infrastructure.
* Enable independent deployment pipelines per app.

---

### **Option 1: Environment-based Branching (most common)**

**Structure:**

```
terraform-repo/
├── apps/
│   ├── eureka-demo/
│   │   ├── dev/
│   │   ├── sit/
│   │   ├── uat/
│   │   └── prod/
│   └── gateway-demo/
│       ├── dev/
│       ├── sit/
│       ├── uat/
│       └── prod/
├── modules/
│   ├── ec2/
│   ├── vpc/
│   └── s3/
```

**Branching Strategy:**

* `main` → contains production-ready code.
* `develop` → contains the latest changes under testing (SIT/UAT).
* Feature branches → created per application or feature.

**Example Flow:**

1. Create a branch → `feature/eureka-add-lb`
2. Merge to `develop` → triggers Terraform plan/apply for SIT.
3. Merge to `main` → triggers Terraform apply for PROD.

**Advantages:**
✅ Each environment is isolated.
✅ Easy rollback and clear promotion flow (dev → sit → prod).
✅ Works great with CI/CD (GitHub Actions, GitLab CI, CodePipeline).

**Best For:**
Small-to-medium teams where each app can share modules but have isolated state files.

---

### **Option 2: Application-based Branching (for large orgs)**

**Structure:**

* Separate repository per application:

  ```
  terraform-eureka-demo/
  terraform-gateway-demo/
  terraform-shared-network/
  ```

Each repo has:

```
├── environments/
│   ├── dev/
│   ├── sit/
│   ├── uat/
│   └── prod/
└── modules/
```

**Branching Strategy:**

* `main` → production infra for that app.
* `develop` → non-prod environments.
* `feature/*` → new infra features.

**Advantages:**
✅ Each app fully isolated — easier for scaling teams.
✅ Separate state files, pipelines, and permissions per app.

**Best For:**
Large environments or when apps are deployed by different teams.

---

### **Option 3: Mono-repo with Directory-Based Isolation**

Keep all apps and modules in one repo but isolate by directory.
Each app’s Terraform backend (state) is separate.

Example:

```
terraform/
├── apps/
│   ├── eureka-demo/
│   ├── gateway-demo/
│   ├── auth-service/
├── envs/
│   ├── dev/
│   ├── sit/
│   ├── uat/
│   └── prod/
```

**CI/CD logic:**

* Detect which directory changed → run Terraform plan/apply for only that path.
* Example in GitLab or GitHub Actions:

  ```yaml
  paths:
    - 'apps/eureka-demo/**'
  ```

**Advantages:**
✅ Single repo, single CI/CD pipeline, but isolated state.
✅ Modules easily shared across all apps.

**Best For:**
Teams managing multiple related microservices but want one source of truth.

---

## 🪜 Recommended Git Flow

For most teams:

```
main        → Production infra
develop     → SIT/UAT infra
feature/*   → New resources or changes
hotfix/*    → Urgent fixes to prod
```

Then use **Terraform workspaces** or **separate state files** for each environment:

```bash
terraform workspace new dev
terraform workspace select sit
```

Or define remote state files like:

```hcl
backend "s3" {
  bucket = "my-terraform-states"
  key    = "apps/eureka-demo/dev/terraform.tfstate"
  region = "ap-south-1"
}
```

---

## ⚙️ Bonus — CI/CD Integration Example (GitLab)

```yaml
stages:
  - validate
  - plan
  - apply

validate:
  script:
    - terraform init
    - terraform validate

plan:
  script:
    - terraform plan -out=tfplan
  only:
    - merge_requests

apply:
  script:
    - terraform apply -auto-approve tfplan
  only:
    - main
```

---

