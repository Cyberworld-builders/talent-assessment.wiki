# Deployment Guide

## 🚀 AWS Deployment

### Prerequisites
- AWS CLI configured with appropriate permissions
- Terraform installed (version 1.0+)
- Domain name configured for DNS management
- SSH key pair for EC2 access

### Quick Deployment

#### 1. Clone and Configure
```bash
git clone https://github.com/Cyberworld-builders/talent-assessment.git
cd talent-assessment/infrastructure
```

#### 2. Configure Variables
```bash
# Edit terraform.tfvars with your settings
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars
```

#### 3. Deploy Infrastructure
```bash
terraform init
terraform plan
terraform apply
```

#### 4. Access the Application
```bash
# Get deployment information
terraform output

# SSH to the instance
ssh -i ~/.ssh/dev-key ubuntu@<public-ip>

# Access the application
https://talent-aws.cyberworldbuilders.dev
```

## 🐳 Docker Setup

### Local Development

#### 1. Environment Setup
```bash
# Copy environment file
cp .env.example .env

# Configure environment variables
nano .env
```

#### 2. Start Development Environment
```bash
# Build and start containers
docker-compose up -d

# Run migrations and seed data
docker-compose exec app php artisan migrate --seed

# Access the application
http://localhost:8000
```

### Production Deployment

#### 1. Build Production Images
```bash
# Build optimized production images
docker-compose -f docker-compose.prod.yml build --no-cache
```

#### 2. Deploy to Production
```bash
# Start production stack
docker-compose -f docker-compose.prod.yml up -d

# Verify deployment
docker-compose -f docker-compose.prod.yml ps
```

## 🔧 Environment Configuration

### Required Environment Variables

#### Database Configuration
```bash
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=talent_assessment
DB_USERNAME=root
DB_PASSWORD=password
```

#### AWS Configuration
```bash
AWS_REGION=us-east-2
AWS_S3_BUCKET=talent-assessment-development-uploads-abc123
AWS_CLOUDFRONT_DOMAIN=d1234567890abc.cloudfront.net
```

#### Application Configuration
```bash
APP_NAME="Talent Assessment Platform"
APP_ENV=production
APP_KEY=base64:your-app-key-here
APP_DEBUG=false
APP_URL=https://talent-aws.cyberworldbuilders.dev
```

#### Mail Configuration
```bash
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@talent-aws.cyberworldbuilders.dev
MAIL_FROM_NAME="Talent Assessment Platform"
```

## 📊 Infrastructure Components

### AWS Resources Created
- **EC2 Instance**: Ubuntu 22.04 LTS on t3.small
- **VPC**: Custom VPC with public subnet
- **Security Groups**: HTTP (80), HTTPS (443), SSH (22), Traefik (8080)
- **S3 Bucket**: Private bucket for file uploads
- **CloudFront Distribution**: CDN for content delivery
- **IAM Role**: Instance permissions for S3 access

### Docker Services
- **Traefik**: Reverse proxy with SSL termination
- **Laravel App**: PHP 7.4 with Apache
- **MySQL**: Database server
- **Redis**: Session and cache storage

## 🔐 Security Configuration

### SSL/TLS Setup
Traefik automatically manages SSL certificates using Let's Encrypt:

```yaml
# Traefik configuration
certificatesresolvers:
  letsencrypt:
    acme:
      email: admin@cyberworldbuilders.dev
      storage: /acme.json
      httpchallenge:
        entrypoint: web
```

### S3 Security
- **Private Bucket**: No direct public access
- **CloudFront OAI**: Secure access through CDN only
- **IAM Roles**: No long-lived access keys

### Network Security
- **VPC Isolation**: Private network with controlled access
- **Security Groups**: Firewall rules for specific ports
- **HTTPS Enforcement**: All traffic encrypted

## 📈 Monitoring & Logs

### Traefik Dashboard
```bash
# Access Traefik dashboard
http://your-server-ip:8080

# View API endpoints
curl http://your-server-ip:8080/api/http/routers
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

### AWS CloudWatch
- **EC2 Metrics**: CPU, memory, disk usage
- **S3 Metrics**: Request counts and errors
- **CloudFront Metrics**: Cache hit rates and performance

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
- **Horizontal Scaling**: Add more EC2 instances behind load balancer
- **Database Scaling**: Implement read replicas for read-heavy workloads
- **CDN Optimization**: Configure CloudFront for better caching
- **Auto Scaling**: Set up CloudWatch alarms and auto-scaling groups

## 🚨 Troubleshooting

### Common Issues

#### Application Not Accessible
```bash
# Check container status
docker-compose ps

# Check Traefik configuration
docker-compose logs traefik

# Verify DNS resolution
nslookup talent-aws.cyberworldbuilders.dev
```

#### SSL Certificate Issues
```bash
# Check certificate status
docker-compose exec traefik traefik healthcheck

# View certificate details
docker-compose exec traefik cat /acme.json
```

#### Database Connection Issues
```bash
# Test database connectivity
docker-compose exec app php artisan tinker
DB::connection()->getPdo();

# Check MySQL status
docker-compose exec mysql mysqladmin ping
```

#### File Upload Issues
```bash
# Test S3 connectivity
docker-compose exec app php artisan tinker
Storage::disk('s3')->put('test.txt', 'Hello World');

# Check IAM permissions
aws sts get-caller-identity
```

## 📚 Additional Resources

- [Terraform Documentation](https://www.terraform.io/docs)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Laravel Deployment Guide](https://laravel.com/docs/deployment)

---

**Next:** [Development Guide](Development-Guide) | [Troubleshooting](Troubleshooting)
