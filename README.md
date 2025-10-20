# Terraform State Backend

This Terraform configuration creates the necessary AWS resources to host remote Terraform state files with state locking.

## Resources Created

- **S3 Bucket**: Stores Terraform state files
  - Versioning enabled for state recovery
  - Server-side encryption (AES256)
  - Public access blocked
  
- **DynamoDB Table**: Provides state locking to prevent concurrent modifications
  - Pay-per-request billing mode
  - Hash key: `LockID`

## Prerequisites

1. AWS CLI configured with appropriate credentials
2. Terraform installed (>= 1.0)
3. AWS permissions to create S3 buckets and DynamoDB tables

## Usage

### 1. Customize Variables

Edit `variables.tf` or create a `terraform.tfvars` file:

```hcl
aws_region         = "us-east-1"
state_bucket_name  = "your-unique-bucket-name"  # Must be globally unique
lock_table_name    = "terraform-state-lock"
environment        = "production"
```

### 2. Initialize and Apply

```bash
# Initialize Terraform
terraform init

# Review the plan
terraform plan

# Apply the configuration
terraform apply
```

### 3. Use in Other Projects

After creating these resources, configure your other Terraform projects to use this backend:

```hcl
terraform {
  backend "s3" {
    bucket         = "your-unique-bucket-name"
    key            = "path/to/your/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}
```

The exact backend configuration will be output after running `terraform apply`.

## Important Notes

- **Bucket Name**: Must be globally unique across all AWS accounts
- **Initial State**: This configuration itself will store state locally. After creation, you can optionally migrate this state to the created S3 bucket.
- **Cleanup**: Be careful when destroying these resources - ensure no other projects are using them for state storage

## Outputs

After applying, you'll get:
- S3 bucket name and ARN
- DynamoDB table name and ARN
- Ready-to-use backend configuration block

## Security Features

- Versioning enabled for state file recovery
- Encryption at rest (AES256)
- Public access completely blocked
- State locking prevents concurrent modifications
