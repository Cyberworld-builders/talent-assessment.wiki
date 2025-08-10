# Troubleshooting

## 🚨 Common Issues and Solutions

### Application Issues

#### **404 Errors on Domain Access**
**Symptoms:** Application accessible via IP but not domain name
**Root Cause:** Traefik configuration issues or missing labels

**Solution:**
```bash
# Check Traefik configuration
docker-compose exec traefik cat /etc/traefik/traefik.yml

# Verify service labels
docker-compose exec app cat docker-compose.yml | grep -A 10 "traefik"

# Check Traefik logs
docker-compose logs traefik

# Verify DNS resolution
nslookup talent-aws.cyberworldbuilders.dev
```

#### **Assessment Submission Fails**
**Symptoms:** Users cannot submit assessments, file upload errors
**Root Cause:** S3 configuration or IAM permissions

**Solution:**
```bash
# Test S3 connectivity
docker-compose exec app php artisan tinker
Storage::disk('s3')->put('test.txt', 'Hello World');

# Check IAM permissions
aws sts get-caller-identity

# Verify S3 bucket policy
aws s3api get-bucket-policy --bucket your-bucket-name

# Check CloudFront distribution
aws cloudfront get-distribution --id E1234567890ABCD
```

#### **Database Connection Issues**
**Symptoms:** Database errors, connection timeouts
**Root Cause:** MySQL service down or configuration issues

**Solution:**
```bash
# Check MySQL status
docker-compose exec mysql mysqladmin ping

# View MySQL logs
docker-compose logs mysql

# Test database connection
docker-compose exec app php artisan tinker
DB::connection()->getPdo();

# Check database configuration
docker-compose exec app cat .env | grep DB_
```

### Infrastructure Issues

#### **EC2 Instance Not Accessible**
**Symptoms:** Cannot SSH to instance, application not responding
**Root Cause:** Security group, network, or instance issues

**Solution:**
```bash
# Check instance status
aws ec2 describe-instances --instance-ids i-1234567890abcdef0

# Verify security groups
aws ec2 describe-security-groups --group-ids sg-1234567890abcdef0

# Check route tables
aws ec2 describe-route-tables --route-table-ids rtb-1234567890abcdef0

# Test connectivity
ping your-server-ip
telnet your-server-ip 22
```

#### **SSL Certificate Issues**
**Symptoms:** HTTPS errors, certificate warnings
**Root Cause:** Let's Encrypt certificate problems

**Solution:**
```bash
# Check certificate status
docker-compose exec traefik traefik healthcheck

# View certificate details
docker-compose exec traefik cat /acme.json

# Check Traefik logs for certificate errors
docker-compose logs traefik | grep -i certificate

# Verify domain DNS
dig talent-aws.cyberworldbuilders.dev
```

#### **S3 Upload Failures**
**Symptoms:** File uploads fail, 403 errors
**Root Cause:** IAM permissions or bucket configuration

**Solution:**
```bash
# Test S3 access
aws s3 ls s3://your-bucket-name

# Check IAM role permissions
aws iam get-role --role-name talent-assessment-ec2-role

# Verify bucket policy
aws s3api get-bucket-policy --bucket your-bucket-name

# Test upload from EC2
docker-compose exec app aws s3 cp /tmp/test.txt s3://your-bucket-name/
```

## 🔍 Debug Procedures

### Application Debugging

#### **Laravel Debug Mode**
```bash
# Enable debug mode
docker-compose exec app sed -i 's/APP_DEBUG=false/APP_DEBUG=true/' .env

# View Laravel logs
docker-compose exec app tail -f storage/logs/laravel.log

# Clear application cache
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear
docker-compose exec app php artisan route:clear
```

#### **Database Debugging**
```bash
# Enable MySQL slow query log
docker-compose exec mysql mysql -u root -p
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;

# Check slow queries
docker-compose exec mysql mysql -u root -p -e "SHOW PROCESSLIST;"

# Analyze table performance
docker-compose exec mysql mysql -u root -p talent_assessment -e "ANALYZE TABLE assessments;"
```

#### **Container Debugging**
```bash
# Check container status
docker-compose ps

# View container logs
docker-compose logs app
docker-compose logs mysql
docker-compose logs traefik

# Access container shell
docker-compose exec app bash
docker-compose exec mysql bash

# Check container resources
docker stats
```

### Network Debugging

#### **DNS Resolution**
```bash
# Test DNS resolution
nslookup talent-aws.cyberworldbuilders.dev
dig talent-aws.cyberworldbuilders.dev

# Check DNS propagation
https://www.whatsmydns.net/

# Test from different locations
curl -I https://talent-aws.cyberworldbuilders.dev
```

#### **Port Connectivity**
```bash
# Test HTTP connectivity
curl -I http://your-server-ip

# Test HTTPS connectivity
curl -I https://your-server-ip

# Test specific ports
telnet your-server-ip 80
telnet your-server-ip 443
telnet your-server-ip 8080
```

#### **Traefik Debugging**
```bash
# Check Traefik configuration
docker-compose exec traefik traefik version

# View Traefik API
curl http://your-server-ip:8080/api/http/routers
curl http://your-server-ip:8080/api/http/services

# Check Traefik logs
docker-compose logs traefik | grep -i error
```

## 📊 Performance Optimization

### Application Performance

#### **Database Optimization**
```sql
-- Check slow queries
SHOW PROCESSLIST;

-- Analyze table performance
ANALYZE TABLE assessments;
ANALYZE TABLE users;
ANALYZE TABLE assignments;

-- Check table sizes
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS 'Size (MB)'
FROM information_schema.tables 
WHERE table_schema = 'talent_assessment'
ORDER BY (data_length + index_length) DESC;

-- Optimize tables
OPTIMIZE TABLE assessments;
OPTIMIZE TABLE users;
```

#### **Laravel Performance**
```bash
# Enable OPcache
docker-compose exec app php -m | grep opcache

# Check Laravel cache
docker-compose exec app php artisan cache:status

# Optimize autoloader
docker-compose exec app composer dump-autoload --optimize

# Clear unnecessary caches
docker-compose exec app php artisan view:clear
docker-compose exec app php artisan route:cache
```

#### **Redis Optimization**
```bash
# Check Redis memory usage
docker-compose exec redis redis-cli info memory

# Monitor Redis performance
docker-compose exec redis redis-cli monitor

# Check Redis keys
docker-compose exec redis redis-cli keys "*"
```

### Infrastructure Performance

#### **EC2 Performance**
```bash
# Check CPU usage
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time 2025-08-10T00:00:00Z \
  --end-time 2025-08-10T23:59:59Z \
  --period 3600 \
  --statistics Average

# Check memory usage
docker-compose exec app free -h

# Check disk usage
docker-compose exec app df -h
```

#### **CloudFront Performance**
```bash
# Check cache hit rates
aws cloudwatch get-metric-statistics \
  --namespace AWS/CloudFront \
  --metric-name CacheHitRate \
  --dimensions Name=DistributionId,Value=E1234567890ABCD \
  --start-time 2025-08-10T00:00:00Z \
  --end-time 2025-08-10T23:59:59Z \
  --period 3600 \
  --statistics Average

# Invalidate cache if needed
aws cloudfront create-invalidation \
  --distribution-id E1234567890ABCD \
  --paths "/*"
```

## 🔧 Maintenance Procedures

### Regular Maintenance

#### **Daily Checks**
```bash
# Check application status
curl -I https://talent-aws.cyberworldbuilders.dev

# Check container health
docker-compose ps

# Check disk space
docker-compose exec app df -h

# Check application logs
docker-compose exec app tail -n 50 storage/logs/laravel.log
```

#### **Weekly Maintenance**
```bash
# Database backup
docker-compose exec mysql mysqldump -u root -p talent_assessment > backup-$(date +%Y%m%d).sql

# S3 bucket backup
aws s3 sync s3://your-bucket-name ./backup/

# Update application
git pull origin main
docker-compose build --no-cache
docker-compose up -d

# Run migrations
docker-compose exec app php artisan migrate
```

#### **Monthly Maintenance**
```bash
# Security updates
docker-compose exec app apt-get update && apt-get upgrade -y

# Performance analysis
docker-compose exec mysql mysql -u root -p -e "ANALYZE TABLE assessments;"

# Log rotation
docker-compose exec app logrotate /etc/logrotate.conf

# Cost optimization review
aws ce get-cost-and-usage \
  --time-period Start=2025-08-01,End=2025-08-31 \
  --granularity MONTHLY \
  --metrics BlendedCost
```

### Emergency Procedures

#### **Application Recovery**
```bash
# Restart application containers
docker-compose restart app

# Restart database
docker-compose restart mysql

# Restart Traefik
docker-compose restart traefik

# Check application health
curl -I https://talent-aws.cyberworldbuilders.dev
```

#### **Database Recovery**
```bash
# Restore from backup
docker-compose exec mysql mysql -u root -p talent_assessment < backup-20250810.sql

# Check database integrity
docker-compose exec mysql mysqlcheck -u root -p talent_assessment

# Repair tables if needed
docker-compose exec mysql mysqlcheck -u root -p --repair talent_assessment
```

#### **Infrastructure Recovery**
```bash
# Recreate EC2 instance
terraform destroy -target=aws_instance.dev_instance
terraform apply

# Restore from S3 backup
aws s3 sync s3://backup-bucket/ ./restore/

# Update DNS if needed
aws route53 change-resource-record-sets --hosted-zone-id Z1234567890 --change-batch file://dns-update.json
```

## 📞 Support Resources

### Documentation
- [Laravel Troubleshooting](https://laravel.com/docs/troubleshooting)
- [Docker Troubleshooting](https://docs.docker.com/config/daemon/)
- [AWS Troubleshooting](https://docs.aws.amazon.com/troubleshooting/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)

### Monitoring Tools
- **CloudWatch**: AWS service monitoring
- **Traefik Dashboard**: Real-time proxy metrics
- **Laravel Telescope**: Application debugging
- **MySQL Workbench**: Database management

### Log Analysis
```bash
# Search for errors in logs
docker-compose logs app | grep -i error
docker-compose logs mysql | grep -i error
docker-compose logs traefik | grep -i error

# Monitor real-time logs
docker-compose logs -f app
docker-compose logs -f mysql
docker-compose logs -f traefik
```

---

**Next:** [Development Guide](Development-Guide) | [Infrastructure Management](Infrastructure-Management)
