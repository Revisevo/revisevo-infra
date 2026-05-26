# revisevo-infra

> Infrastructure, Docker Compose, Terraform and CI/CD for the Revisevo platform.

Everything needed to run Revisevo locally and deploy it to AWS.

## Local Development

Start the full infrastructure with one command:

```bash
cp .env.example .env
docker-compose up -d
```

This starts:
- PostgreSQL 16 on port `5432`
- MongoDB on port `27017`
- Redis on port `6379`
- MinIO (S3-compatible) on port `9000`
- pgAdmin on port `5050` (optional)
- Mongo Express on port `8081` (optional)

### Makefile

```bash
make up       # Start all infrastructure services
make down     # Stop all services
make clean    # Stop and remove all volumes
make logs     # Tail logs from all services
make ps       # Show running containers
make db       # Connect to PostgreSQL CLI
make redis    # Connect to Redis CLI
```

## AWS Infrastructure (Terraform)

Located in `terraform/`.

### Resources provisioned

- VPC with public and private subnets
- ECR repositories for each service
- ECS Fargate cluster and task definitions
- RDS PostgreSQL (Multi-AZ in production)
- ElastiCache Redis
- DocumentDB (MongoDB-compatible)
- S3 bucket + CloudFront for frontend
- Application Load Balancer
- Route 53 hosted zone
- ACM certificates (SSL/TLS)
- Secrets Manager for all secrets

### Deploying

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

## CI/CD (GitHub Actions)

Each service repository has its own pipeline triggered on push to `main`:

```
test → build → push to ECR → deploy to ECS
```

Authentication between GitHub Actions and AWS uses OIDC — no static credentials stored in GitHub secrets.

## Environment Variables

```env
# PostgreSQL
POSTGRES_USER=revisevo
POSTGRES_PASSWORD=your_password
POSTGRES_DB=revisevo

# MongoDB
MONGO_INITDB_ROOT_USERNAME=revisevo
MONGO_INITDB_ROOT_PASSWORD=your_password

# Redis
REDIS_PASSWORD=your_password

# MinIO
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin
```

## Directory Structure

```
revisevo-infra/
├── docker-compose.yml
├── .env.example
├── Makefile
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── vpc.tf
│   ├── ecs.tf
│   ├── rds.tf
│   ├── elasticache.tf
│   ├── s3.tf
│   └── route53.tf
└── .github/
    └── workflows/
        └── terraform.yml
```
