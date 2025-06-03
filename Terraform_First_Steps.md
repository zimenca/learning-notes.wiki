<div dir="rtl">
## 🎓 آموزش عملی Terraform بر اساس مفاهیم یادگرفته‌شده

این آموزش بر پایه‌ی مطالبی طراحی شده که در فایل "Terraform - First Steps (فارسی)" مرور کرده‌ایم. هدف این راهنما اجرای گام‌به‌گام پروژه‌ای ساده با Terraform روی AWS است.

---

### 🧱 مرحله ۱: آماده‌سازی محیط توسعه

1. **نصب Terraform** از [[terraform.io](https://developer.hashicorp.com/terraform/downloads)](https://developer.hashicorp.com/terraform/downloads)
2. **نصب AWS CLI** از [[aws.amazon.com](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
3. اجرای دستور:

   ```bash
   aws configure
   ```

   برای وارد کردن Access Key، Secret Key، Region و فرمت خروجی
4. اطمینان از کارکرد صحیح:

   ```bash
   terraform -v
   aws --version
   aws sts get-caller-identity
   ```

---

### 📁 مرحله ۲: ساخت پروژه ابتدایی

```bash
mkdir terraform-demo
cd terraform-demo
touch main.tf
```

---

### 🧾 مرحله ۳: تعریف اولین منابع

در فایل `main.tf` این کد را قرار دهید:

```hcl
provider "aws" {
  region = "eu-central-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "MyVPC"
  }
}
```

سپس دستورات زیر را اجرا کنید:

```bash
terraform init
terraform plan
terraform apply
```

---

### 🧮 مرحله ۴: استفاده از متغیرها

1. تعریف متغیر در فایل `variables.tf`:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

2. استفاده از آن در `main.tf`:

```hcl
instance_type = var.instance_type
```

---

### 🗃️ مرحله ۵: ساخت DynamoDB Table

اضافه کردن به `main.tf`:

```hcl
resource "aws_dynamodb_table" "users" {
  name         = "users-table"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "user_id"

  attribute {
    name = "user_id"
    type = "S"
  }
}
```

---

### 📂 مرحله ۶: استفاده از Backend

در فایل `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-states"
    key            = "demo/terraform.tfstate"
    region         = "eu-central-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

سپس اجرای:

```bash
terraform init -reconfigure
```

---

### ⚖️ مرحله ۷: طراحی ساختار با Multiple State

ساخت پوشه‌های جدا برای بخش‌های مختلف:

```
infra/
├── network/
│   └── main.tf (VPC, Subnet)
├── compute/
│   └── main.tf (EC2 instances)
├── storage/
│   └── main.tf (S3, DynamoDB)
```

هر کدام از این پوشه‌ها backend و state جدا دارند.

---

### 📌 مرحله ۸: توصیه‌های تکمیلی

* استفاده از فایل `terraform.tfvars` برای مقداردهی متغیرها
* استفاده از `output` برای نمایش مقادیر مهم مثل IP
* تعریف `modules` برای سازماندهی بهتر پروژه‌های بزرگ‌تر

---

اگر بخواهید این آموزش را به صورت پروژه واقعی پیاده‌سازی کنیم (مثلاً ساخت کامل یک شبکه با EC2 و S3)، کافیست بفرمایید تا قدم به قدم با هم جلو بریم ✅