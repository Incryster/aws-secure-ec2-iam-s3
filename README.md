
# Secure EC2 Instance with IAM Roles

**AWS Cloud Security Project | EC2 · IAM · S3 · Linux**

Implemented secure access from an Amazon EC2 instance to a private S3 bucket using IAM Role-based authentication, without storing permanent AWS credentials.

## Architecture

![AWS Architecture](architecture/architecture-diagram.png)

## What I Built

- Created an IAM Role with S3 read-only permissions.
- Launched an Amazon Linux EC2 instance and attached the role.
- Configured a private S3 bucket with Block Public Access enabled.
- Connected EC2 to S3 using AWS CLI and temporary IAM credentials.
- Verified successful read operations and denied write access.

## Security Validation

| Operation | Result |
|---|---|
| IAM authentication | ✅ Success |
| List S3 objects | ✅ Success |
| Download S3 object | ✅ Success |
| Upload S3 object | ❌ Access Denied (Expected) |

## Tech Stack

`AWS EC2` `AWS IAM` `Amazon S3` `AWS STS` `AWS CLI` `Amazon Linux` `SSH` `Git`

## Screenshots

| IAM Role | EC2 Instance |
|---|---|
| ![IAM Role](screenshots/01-iam-role/01-iam-role-created.png) | ![EC2](screenshots/02-ec2-instance/04-ec2-instance-running.png) |

| S3 Bucket | Access Denied |
|---|---|
| ![S3](screenshots/03-s3-bucket/06-s3-bucket-created.png) | ![Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png) |

## Key Takeaway

Hands-on experience with AWS IAM roles, EC2-to-S3 integration, temporary credentials, and permission-based security validation.

---

**Author:** [Incryster](https://github.com/Incryster)

**Project Repository:** [aws-secure-ec2-iam-s3](https://github.com/Incryster/aws-secure-ec2-iam-s3)
