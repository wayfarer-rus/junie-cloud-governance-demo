variable "db_username" {
  description = "RDS master username"
  type        = string
}

variable "db_password" {
  description = "RDS master password"
  type        = string
  sensitive   = true
}

resource "aws_vpc" "jetbrains_main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "jetbrains-main-prod-vpc"
  }
}

resource "aws_subnet" "private_az_a" {
  vpc_id            = aws_vpc.jetbrains_main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"
  tags = {
    Name = "jetbrains-private-az-a"
  }
}

resource "aws_security_group" "allow_web" {
  name        = "allow_web_traffic"
  description = "Allow HTTP/HTTPS inbound traffic"
  vpc_id      = aws_vpc.jetbrains_main.id

  ingress {
    description = "HTTPS from VPC"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.jetbrains_main.cidr_block]
  }

  ingress {
    description = "HTTP from VPC"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.jetbrains_main.cidr_block]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "allow_web"
  }
}

resource "aws_instance" "api_server" {
  ami                    = "ami-0c0b74d29acd0cd67"
  instance_type          = "m5.2xlarge"
  subnet_id              = aws_subnet.private_az_a.id
  vpc_security_group_ids = [aws_security_group.allow_web.id]

  tags = {
    Name        = "jetbrains-api-server-prod"
    Environment = "production"
  }
}

resource "aws_instance" "dev_testing" {
  ami                    = "ami-0c0b74d29acd0cd67"
  instance_type          = "t3.medium"
  subnet_id              = aws_subnet.private_az_a.id
  vpc_security_group_ids = [aws_security_group.allow_web.id]

  tags = {
    Name              = "jetbrains-dev-testing"
    Environment       = "dev"
    Schedule          = "business-hours"
    "Schedule-Enabled" = "true"
  }
}

resource "aws_ebs_volume" "api_data" {
  availability_zone = "us-east-1a"
  size              = 100
  type              = "gp3"

  tags = {
    Name = "api-server-data"
  }
}

resource "aws_volume_attachment" "api_attach" {
  device_name = "/dev/sdh"
  volume_id   = aws_ebs_volume.api_data.id
  instance_id = aws_instance.api_server.id
}


resource "aws_s3_bucket" "application_logs" {
  bucket = "jetbrains-app-logs-prod-2024"

  tags = {
    Name        = "jetbrains-app-logs"
    Environment = "production"
  }
}

resource "aws_s3_bucket" "historical_logs_2022" {
  bucket = "jetbrains-historical-logs-2022"
  tags = {
    Name = "historical-logs-2022"
  }
}

resource "aws_db_instance" "production_database" {
  identifier          = "jetbrains-prod-db"
  allocated_storage   = 500
  engine              = "mysql"
  engine_version      = "8.0"
  instance_class      = "db.m5.2xlarge"
  username            = var.db_username
  password            = var.db_password
  publicly_accessible = false
  skip_final_snapshot = false

  tags = {
    Name = "jetbrains-production-database"
  }
}

resource "aws_db_instance" "reporting_replica" {
  identifier          = "jetbrains-reporting-replica"
  instance_class      = "db.m5.large"
  replicate_source_db = aws_db_instance.production_database.identifier
  publicly_accessible = false

  tags = {
    Name = "jetbrains-reporting-replica"
  }
}

resource "aws_lb" "api_load_balancer" {
  name               = "jetbrains-api-lb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.allow_web.id]
  subnets            = [aws_subnet.private_az_a.id]
  idle_timeout       = 30

  tags = {
    Name = "jetbrains-api-load-balancer"
  }
}

# S3 lifecycle configurations to reduce storage costs per report 44
resource "aws_s3_bucket_lifecycle_configuration" "application_logs" {
  bucket = aws_s3_bucket.application_logs.id

  rule {
    id     = "logs-to-ia-then-glacier"
    status = "Enabled"

    filter {}

    transition {
      days          = 60
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 365
      storage_class = "GLACIER"
    }
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "historical_logs_2022" {
  bucket = aws_s3_bucket.historical_logs_2022.id

  rule {
    id     = "historical-to-ia-then-glacier"
    status = "Enabled"

    filter {}

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 365
      storage_class = "GLACIER"
    }
  }
}
