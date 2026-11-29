
# 🔐 Secure EC2 Instance with IAM Roles – AWS Cloud Project

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud%20Project-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Amazon-EC2-blue" />
  <img src="https://img.shields.io/badge/Amazon-S3-green" />
  <img src="https://img.shields.io/badge/Security-IAM-red" />
  <img src="https://img.shields.io/badge/OS-Linux-black?logo=linux" />
</p>

<p align="center">
  <b>Implementing secure EC2-to-S3 communication using IAM Role-based authentication without hardcoded AWS credentials.</b>
</p>

---

## 📌 Project Overview

This project demonstrates secure access to Amazon S3 from an Amazon EC2 Linux instance using AWS IAM Roles.

The implementation eliminates the need to store permanent AWS access keys on the EC2 instance by using temporary credentials provided through an attached IAM Role.

The project also validates IAM permissions by successfully performing S3 read operations while confirming that unauthorized write operations are denied.

## 🏗️ AWS Architecture

<p align="center">
  <img src="architecture/architecture-diagram.png" alt="AWS EC2 IAM S3 Architecture" width="90%" />
</p>

### Architecture Components

- **Amazon EC2:** Hosts the Linux environment.
- **AWS IAM Role:** Provides secure, temporary AWS credentials.
- **EC2 Instance Profile:** Makes the IAM Role available to EC2.
- **Amazon S3:** Stores the project test object.
- **AWS STS:** Supports temporary credential-based identity verification.
- **AWS CLI:** Performs S3 operations from the EC2 terminal.

## 🛠️ Technologies & Services

| Technology | Usage |
|---|---|
| Amazon EC2 | Linux virtual server |
| AWS IAM | Role-based access management |
| Amazon S3 | Object storage |
| AWS STS | Identity verification |
| AWS CLI | AWS service interaction |
| Amazon Linux | Server operating system |
| SSH | Secure remote connection |
| Git & GitHub | Version control and project showcase |

## ⚙️ Implementation Highlights

### 1. IAM Role Configuration

- Created an IAM Role named `ec2-s3-readonly-role`.
- Configured EC2 as the trusted AWS service.
- Attached the `AmazonS3ReadOnlyAccess` managed policy.
- Configured role-based authentication for the EC2 instance.

### 2. EC2 Instance Deployment

- Launched an Amazon Linux EC2 instance.
- Configured SSH access through a security group.
- Restricted SSH access to my IP address.
- Attached the IAM Role to the instance.

### 3. Amazon S3 Configuration

- Created a private S3 bucket.
- Enabled S3 Block Public Access.
- Kept default server-side encryption enabled.
- Uploaded a test object named `test.txt`.

### 4. EC2 and S3 Integration

- Connected to EC2 using SSH.
- Verified AWS CLI installation.
- Verified the IAM identity using AWS STS.
- Listed S3 bucket contents.
- Successfully downloaded the test object.
- Verified that the EC2 instance used IAM Role credentials.

### 5. IAM Security Validation

Tested read and write operations to verify that the configured IAM permissions were enforced.

---

## 🧪 Testing & Results

| Test | Command / Operation | Result |
|---|---|---|
| IAM Authentication | `aws sts get-caller-identity` | ✅ Success |
| Credential Source | `aws configure list` | ✅ IAM Role |
| S3 Bucket Listing | `aws s3 ls` | ✅ Success |
| S3 Object Download | `aws s3 cp` | ✅ Success |
| S3 Object Upload | `aws s3 cp` | ❌ Access Denied (Expected) |

### Security Test Evidence

**Successful S3 Read Operation**

The EC2 instance successfully listed and downloaded objects from the S3 bucket.

**Denied S3 Write Operation**

The attempted upload returned:

```text
AccessDenied

not authorized to perform: s3:PutObject

because no identity-based policy allows
the s3:PutObject action
```

This confirms that the attached IAM permissions prevented unauthorized object uploads.

## 📸 Project Screenshots

### IAM Configuration

| IAM Role Created | IAM Trust Relationship |
|---|---|
| ![IAM Role](screenshots/01-iam-role/01-iam-role-created.png) | ![Trust Policy](screenshots/01-iam-role/02-iam-trust-relationship.png) |

### EC2 Deployment

| EC2 Instance Running | IAM Role Attached |
|---|---|
| ![EC2 Running](screenshots/02-ec2-instance/04-ec2-instance-running.png) | ![IAM Attached](screenshots/02-ec2-instance/05-ec2-iam-role-attached.png) |

### S3 Configuration

| S3 Bucket Created | Test File Uploaded |
|---|---|
| ![S3 Bucket](screenshots/03-s3-bucket/06-s3-bucket-created.png) | ![S3 Upload](screenshots/03-s3-bucket/07-s3-test-file-uploaded.png) |

### EC2 to S3 Access Testing

| IAM Identity Verification | S3 Listing |
|---|---|
| ![IAM Identity](screenshots/04-access-testing/09-iam-role-identity.png) | ![S3 Listing](screenshots/04-access-testing/10-s3-list-success.png) |

| S3 Download | Write Access Denied |
|---|---|
| ![S3 Download](screenshots/04-access-testing/11-s3-download-success.png) | ![Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png) |

## 🔒 Security Features

- IAM Role-based authentication instead of hardcoded credentials.
- Temporary credentials provided to the EC2 instance.
- S3 public access blocked.
- Read-only S3 permissions.
- SSH access restricted to a specific IP address.
- Default S3 encryption enabled.
- Unauthorized S3 write operations denied.

**Note:** The project uses the AWS-managed `AmazonS3ReadOnlyAccess` policy. A bucket-specific custom policy would provide tighter resource-level access for a production deployment.

## 📂 Repository Structure

```text
aws-secure-ec2-iam-s3/
│
├── architecture/
│   └── architecture-diagram.png
│
├── documentation/
│   ├── implementation-steps.md
│   └── testing-results.md
│
├── screenshots/
│   ├── 01-iam-role/
│   ├── 02-ec2-instance/
│   ├── 03-s3-bucket/
│   └── 04-access-testing/
│
├── scripts/
│   └── test.txt
│
├── .gitignore
└── README.md
```

## 🎯 Key Learnings

Through this hands-on project, I gained practical experience in:

- AWS IAM Roles and trust relationships.
- EC2 instance profiles.
- Temporary AWS security credentials.
- Amazon S3 bucket and object management.
- AWS CLI and STS.
- Linux server administration and SSH.
- IAM permission testing and troubleshooting.
- AWS cloud security and least-privilege principles.

## 👨‍💻 Author

**Incryster**

GitHub: [@Incryster](https://github.com/Incryster)

**Project Repository:**  
[aws-secure-ec2-iam-s3](https://github.com/Incryster/aws-secure-ec2-iam-s3)

---

<p align="center">
  <b>Built as a hands-on AWS Cloud Security project.</b>
</p>
