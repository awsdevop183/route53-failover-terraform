# AWS Route 53 Failover with Terraform

Multi-region disaster recovery setup with automatic failover using Route 53, ACM (HTTPS), and Application Load Balancers.

## 🏗️ Architecture

```
                    Route 53 (Failover Policy)
                        aws365.shop
                            │
                      HTTPS (443)
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
      us-east-1 (Primary)            us-west-2 (Secondary)
            │                               │
         VPC                             VPC
      10.1.0.0/16                     10.2.0.0/16
            │                               │
    ACM Certificate              ACM Certificate
            │                               │
    ALB (HTTPS:443)              ALB (HTTPS:443)
            │                               │
           EC2                             EC2
     (GREEN page)                    (RED page)
```

## 📦 Resources Created

**Per Region:**
- 1 VPC with 2 public subnets
- 1 Internet Gateway
- 1 Route Table
- 1 EC2 Instance (t2.micro)
- 1 Application Load Balancer
- 1 Target Group
- 1 ACM Certificate
- 2 Security Groups (ALB + EC2)

**Global (Route 53):**
- 1 Health Check
- 2 Failover Records (Primary + Secondary)

## 🚀 Quick Start

```bash
# 1. Initialize Terraform
terraform init

# 2. Review the plan
terraform plan

# 3. Deploy
terraform apply

# 4. Access your site
# https://aws365.shop
```

## 🧪 Test Failover

**Simulate failure:**
```bash
# Stop primary EC2 instance
aws ec2 stop-instances --instance-ids <PRIMARY_INSTANCE_ID> --region us-east-1
```

**Watch failover:**
1. Go to Route 53 → Health checks
2. Watch status change to "Unhealthy"
3. Refresh https://aws365.shop
4. Page changes from GREEN (Primary) to RED (Secondary)

**Recover:**
```bash
# Start primary EC2 instance
aws ec2 start-instances --instance-ids <PRIMARY_INSTANCE_ID> --region us-east-1
```

## 📋 Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `project_name` | Project name prefix | `failover` |
| `environment` | Environment name | `demo` |
| `domain_name` | Route 53 hosted zone | - |
| `subdomain` | Subdomain for demo | `demo` |
| `instance_type` | EC2 instance type | `t2.micro` |

## 💰 Cost Estimate

Running for 1 day (~$2-3):
- 2x EC2 t2.micro: ~$0.50
- 2x ALB: ~$1.00
- Route 53 Health Check: ~$0.50
- Route 53 Hosted Zone: ~$0.02

**Tip:** Destroy same day to minimize costs!

## 🧹 Cleanup

```bash
terraform destroy
```

## 📝 Notes

- ACM certificates use DNS validation (automatic via Route 53)
- Health check interval: 10 seconds
- Failover happens in ~30-60 seconds
- HTTP automatically redirects to HTTPS

## 🎥 Video Tutorial

Watch the full tutorial: https://youtu.be/mxiacWDiJoM
