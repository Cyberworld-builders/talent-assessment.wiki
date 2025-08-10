# Infrastructure Management

## 🏗️ Terraform Infrastructure as Code

### Overview
The Talent Assessment Platform uses Terraform to manage all AWS infrastructure components. This provides version-controlled, reproducible infrastructure deployment.

### Infrastructure Components

#### **Core Infrastructure**
```hcl
# VPC and Networking
resource "aws_vpc" "dev_vpc" {
  cidr_block = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support = true
}

# Public Subnet
resource "aws_subnet" "dev_subnet" {
  vpc_id = aws_vpc.dev_vpc.id
  cidr_block = "10.0.1.0/24"
  availability_zone = "us-east-2a"
  map_public_ip_on_launch = true
}

# Internet Gateway
resource "aws_internet_gateway" "dev_igw" {
  vpc_id = aws_vpc.dev_vpc.id
}
```

#### **Security Configuration**
```hcl
# Security Group
resource "aws_security_group" "dev_sg" {
  name = "talent-assessment-sg"
  vpc_id = aws_vpc.dev_vpc.id

  # HTTP
  ingress {
    from_port = 80
    to_port = 80
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # HTTPS
  ingress {
    from_port = 443
    to_port = 443
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # SSH
  ingress {
    from_port = 22
    to_port = 22
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Traefik Dashboard
  ingress {
    from_port = 8080
    to_port = 8080
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

#### **EC2 Instance**
```hcl
# EC2 Instance
resource "aws_instance" "dev_instance" {
  ami = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  key_name = aws_key_pair.dev_key.key_name
  vpc_security_group_ids = [aws_security_group.dev_sg.id]
  subnet_id = aws_subnet.dev_subnet.id
  iam_instance_profile = aws_iam_instance_profile.dev_profile.name

  user_data_base64 = base64encode(templatefile("${path.module}/user_data.sh", {
    domain_name = var.domain_name
  }))

  tags = {
    Name = "${var.project_name}-${var.environment}"
    Environment = var.environment
  }
}
```

### S3 and CloudFront Configuration

#### **S3 Bucket**
```hcl
# S3 Bucket for file uploads
resource "aws_s3_bucket" "uploads_bucket" {
  bucket = "${var.project_name}-${var.environment}-uploads-${random_string.bucket_suffix.result}"
}

# Block public access
resource "aws_s3_bucket_public_access_block" "uploads_bucket_public_access" {
  bucket = aws_s3_bucket.uploads_bucket.id
  block_public_acls = true
  block_public_policy = true
  ignore_public_acls = true
  restrict_public_buckets = true
}

# Enable versioning
resource "aws_s3_bucket_versioning" "uploads_bucket_versioning" {
  bucket = aws_s3_bucket.uploads_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

#### **CloudFront Distribution**
```hcl
# CloudFront Origin Access Identity
resource "aws_cloudfront_origin_access_identity" "uploads_oai" {
  comment = "OAI for ${var.project_name}-${var.environment} uploads bucket"
}

# CloudFront Distribution
resource "aws_cloudfront_distribution" "uploads_distribution" {
  enabled = true
  is_ipv6_enabled = true
  default_root_object = "index.html"

  origin {
    domain_name = aws_s3_bucket.uploads_bucket.bucket_regional_domain_name
    origin_id = "S3-${aws_s3_bucket.uploads_bucket.bucket}"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.uploads_oai.cloudfront_access_identity_path
    }
  }

  default_cache_behavior {
    allowed_methods = ["GET", "HEAD", "OPTIONS"]
    cached_methods = ["GET", "HEAD"]
    target_origin_id = "S3-${aws_s3_bucket.uploads_bucket.bucket}"
    viewer_protocol_policy = "redirect-to-https"
    compress = true
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}
```

### IAM Configuration

#### **IAM Role and Policies**
```hcl
# IAM Role for EC2 instance
resource "aws_iam_role" "dev_role" {
  name = "${var.project_name}-ec2-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })
}

# S3 access policy
resource "aws_iam_role_policy" "s3_uploads_policy" {
  name = "${var.project_name}-s3-uploads-policy"
  role = aws_iam_role.dev_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:ListBucket"
        ]
        Resource = [
          aws_s3_bucket.uploads_bucket.arn,
          "${aws_s3_bucket.uploads_bucket.arn}/*"
        ]
      }
    ]
  })
}
```

## 🔧 Terraform Commands

### Basic Operations
```bash
# Initialize Terraform
terraform init

# Plan changes
terraform plan

# Apply changes
terraform apply

# Destroy infrastructure
terraform destroy

# Show current state
terraform show

# List resources
terraform state list
```

### Advanced Operations
```bash
# Import existing resources
terraform import aws_instance.dev_instance i-1234567890abcdef0

# Refresh state
terraform refresh

# Validate configuration
terraform validate

# Format configuration files
terraform fmt
```

## 📊 AWS Services

### EC2 (Elastic Compute Cloud)
- **Instance Type**: t3.small (2 vCPU, 2 GB RAM)
- **AMI**: Ubuntu 22.04 LTS
- **Storage**: 20 GB GP3 EBS volume
- **Network**: Public IP with internet access

### VPC (Virtual Private Cloud)
- **CIDR Block**: 10.0.0.0/16
- **Public Subnet**: 10.0.1.0/24
- **Internet Gateway**: For internet access
- **Route Tables**: Default routing to internet

### S3 (Simple Storage Service)
- **Bucket**: Private bucket for file uploads
- **Versioning**: Enabled for file history
- **Lifecycle**: Configurable retention policies
- **Encryption**: Server-side encryption enabled

### CloudFront (Content Delivery Network)
- **Distribution**: Global CDN for content delivery
- **Origin**: S3 bucket with OAI
- **Caching**: Optimized for images and documents
- **HTTPS**: Enforced for all requests

### IAM (Identity and Access Management)
- **Roles**: EC2 instance role for S3 access
- **Policies**: Least privilege access policies
- **Security**: No long-lived access keys

## 🔍 Monitoring and Observability

### CloudWatch Monitoring
```bash
# View EC2 metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time 2025-08-10T00:00:00Z \
  --end-time 2025-08-10T23:59:59Z \
  --period 3600 \
  --statistics Average
```

### Traefik Dashboard
```bash
# Access Traefik dashboard
http://your-server-ip:8080

# View API endpoints
curl http://your-server-ip:8080/api/http/routers
curl http://your-server-ip:8080/api/http/services
```

### Application Logs
```bash
# View Laravel logs
docker-compose logs app

# View MySQL logs
docker-compose logs mysql

# View Traefik logs
docker-compose logs traefik
```

## 🔄 Maintenance Procedures

### Backup Strategy
```bash
# Database backup
docker-compose exec mysql mysqldump -u root -p talent_assessment > backup.sql

# S3 bucket backup
aws s3 sync s3://your-bucket-name ./backup/

# Application files backup
docker-compose exec app tar -czf /tmp/app-backup.tar.gz /var/www
```

### Update Procedures
```bash
# Update application code
git pull origin main

# Rebuild containers
docker-compose build --no-cache

# Restart services
docker-compose down
docker-compose up -d

# Run migrations
docker-compose exec app php artisan migrate
```

### Scaling Considerations
```bash
# Horizontal scaling with load balancer
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name talent-assessment-asg \
  --min-size 1 \
  --max-size 5 \
  --desired-capacity 2 \
  --launch-template LaunchTemplateName=talent-assessment-lt

# Database read replicas
aws rds create-db-instance-read-replica \
  --db-instance-identifier talent-assessment-read-replica \
  --source-db-instance-identifier talent-assessment-primary
```

## 🚨 Troubleshooting

### Common Infrastructure Issues

#### **EC2 Instance Not Accessible**
```bash
# Check instance status
aws ec2 describe-instances --instance-ids i-1234567890abcdef0

# Check security groups
aws ec2 describe-security-groups --group-ids sg-1234567890abcdef0

# Check route tables
aws ec2 describe-route-tables --route-table-ids rtb-1234567890abcdef0
```

#### **S3 Access Issues**
```bash
# Test S3 connectivity
aws s3 ls s3://your-bucket-name

# Check IAM permissions
aws sts get-caller-identity

# Verify bucket policy
aws s3api get-bucket-policy --bucket your-bucket-name
```

#### **CloudFront Issues**
```bash
# Check distribution status
aws cloudfront get-distribution --id E1234567890ABCD

# Invalidate cache
aws cloudfront create-invalidation \
  --distribution-id E1234567890ABCD \
  --paths "/*"
```

### Performance Optimization

#### **Database Optimization**
```sql
-- Check slow queries
SHOW PROCESSLIST;

-- Analyze table performance
ANALYZE TABLE assessments;

-- Optimize table structure
OPTIMIZE TABLE assessments;
```

#### **CDN Optimization**
```bash
# Monitor cache hit rates
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name CacheHitRate \
  --dimensions Name=DistributionId,Value=E1234567890ABCD \
  --start-time 2025-08-10T00:00:00Z \
  --end-time 2025-08-10T23:59:59Z \
  --period 3600 \
  --statistics Average
```

## 📈 Cost Optimization

### Resource Optimization
- **EC2**: Use Spot instances for non-critical workloads
- **S3**: Implement lifecycle policies for cost reduction
- **CloudFront**: Optimize cache settings for better hit rates
- **RDS**: Use reserved instances for predictable workloads

### Monitoring Costs
```bash
# Get cost and usage reports
aws ce get-cost-and-usage \
  --time-period Start=2025-08-01,End=2025-08-31 \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

## 🔐 Security Best Practices

### Network Security
- **VPC**: Use private subnets for database instances
- **Security Groups**: Implement least privilege access
- **WAF**: Web Application Firewall for additional protection
- **VPN**: Secure access to private resources

### Data Security
- **Encryption**: Enable encryption at rest and in transit
- **Backup**: Regular automated backups with encryption
- **Access Control**: Implement least privilege access
- **Audit Logging**: Comprehensive logging of all access

---

**Next:** [Troubleshooting](Troubleshooting) | [Development Guide](Development-Guide)
