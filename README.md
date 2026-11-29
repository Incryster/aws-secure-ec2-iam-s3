
# 🔐 Secure EC2 Instance with IAM Roles

**AWS Cloud Project | EC2 · IAM · S3 · Linux**

Implemented secure EC2-to-S3 access using IAM Role-based authentication, without storing permanent AWS credentials on the EC2 instance.

## 🏗️ Architecture

<p align="center">
  <img src="architecture/architecture-diagram.png" alt="AWS EC2 IAM S3 Architecture" width="90%" />
</p>

## ⚙️ What I Built

- Created an IAM Role with S3 read-only permissions.
- Launched an Amazon Linux EC2 instance and attached the IAM Role.
- Configured a private S3 bucket with Block Public Access enabled.
- Connected EC2 to S3 using AWS CLI and temporary credentials.
- Verified successful read operations and denied write access.

## 🧪 Testing Results

| Test | Result |
|---|---|
| IAM authentication | ✅ Success |
| S3 object listing | ✅ Success |
| S3 object download | ✅ Success |
| S3 object upload | ❌ Access Denied (Expected) |

## 📸 Project Screenshots

**IAM Role Configuration**

![IAM Role Created](screenshots/01-iam-role/01-iam-role-created.png)
![IAM Trust Relationship](screenshots/01-iam-role/02-iam-trust-relationship.png)
![IAM S3 Read-only Policy](screenshots/01-iam-role/03-iam-s3-readonly-policy.png)

**EC2 Instance Deployment**

![EC2 Instance Running](screenshots/02-ec2-instance/04-ec2-instance-running.png)
![IAM Role Attached](screenshots/02-ec2-instance/05-ec2-iam-role-attached.png)

**Amazon S3 Configuration**

![S3 Bucket Created](screenshots/03-s3-bucket/06-s3-bucket-created.png)
![Test File Uploaded](screenshots/03-s3-bucket/07-s3-test-file-uploaded.png)

**EC2 to S3 Access Testing**

![SSH Connected](screenshots/04-access-testing/08-ec2-ssh-connected.png)
![IAM Role Identity](screenshots/04-access-testing/09-iam-role-identity.png)
![S3 List Success](screenshots/04-access-testing/10-s3-list-success.png)
![S3 Download Success](screenshots/04-access-testing/11-s3-download-success.png)
![S3 Write Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png)

## 🛠️ Technologies

`Amazon EC2` `AWS IAM` `Amazon S3` `AWS STS` `AWS CLI` `Amazon Linux` `SSH` `GitHub`

---

**Author:** [Incryster](https://github.com/Incryster)

**Project:** [aws-secure-ec2-iam-s3](https://github.com/Incryster/aws-secure-ec2-iam-s3)
