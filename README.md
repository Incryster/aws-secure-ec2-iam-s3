
# 🔐 Secure EC2-to-S3 Access Using IAM Roles

**AWS Cloud Security Project | EC2 · IAM · S3 · STS · Linux**

Implemented secure access from an Amazon EC2 Linux instance to a private Amazon S3 bucket using IAM Role-based authentication, without storing permanent AWS access keys on the instance.

## 🏗️ Architecture

<p align="center">
  <img src="architecture/architecture-diagram.png" alt="AWS EC2 to S3 Architecture" width="85%" />
</p>

**Workflow:** EC2 → IAM Instance Profile → Temporary Credentials → Amazon S3

## ⚙️ Implementation

- Created an IAM Role trusted by the EC2 service.
- Attached the AWS-managed `AmazonS3ReadOnlyAccess` policy.
- Launched an Amazon Linux EC2 instance and attached the role.
- Configured a private S3 bucket with Block Public Access enabled.
- Used AWS CLI to access S3 without hardcoded credentials.
- Tested read and write permissions from EC2.

## 🧪 Testing Results

| Test | Result |
|---|---|
| IAM identity verification | ✅ Success |
| S3 object listing | ✅ Success |
| S3 object download | ✅ Success |
| S3 object upload | ❌ Access Denied (Expected) |

## 📸 Project Screenshots

<details>
<summary><b>IAM Role Configuration (3 screenshots)</b></summary>

![IAM Role Created](screenshots/01-iam-role/01-iam-role-created.png)

![IAM Trust Relationship](screenshots/01-iam-role/02-iam-trust-relationship.png)

![IAM S3 Read-only Policy](screenshots/01-iam-role/03-iam-s3-readonly-policy.png)

</details>

<details>
<summary><b>EC2 Instance Deployment (2 screenshots)</b></summary>

![EC2 Instance Running](screenshots/02-ec2-instance/04-ec2-instance-running.png)

![IAM Role Attached](screenshots/02-ec2-instance/05-ec2-iam-role-attached.png)

</details>

<details>
<summary><b>Amazon S3 Configuration (2 screenshots)</b></summary>

![S3 Bucket Created](screenshots/03-s3-bucket/06-s3-bucket-created.png)

![Test File Uploaded](screenshots/03-s3-bucket/07-s3-test-file-uploaded.png)

</details>

<details>
<summary><b>EC2-to-S3 Access Testing (5 screenshots)</b></summary>

![SSH Connected](screenshots/04-access-testing/08-ec2-ssh-connected.png)

![IAM Role Identity](screenshots/04-access-testing/09-iam-role-identity.png)

![S3 List Success](screenshots/04-access-testing/10-s3-list-success.png)

![S3 Download Success](screenshots/04-access-testing/11-s3-download-success.png)

![S3 Write Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png)

</details>

## 🛠️ Technologies

`Amazon EC2` `AWS IAM` `Amazon S3` `AWS STS` `AWS CLI` `Amazon Linux` `SSH` `Git` `GitHub`

## 🔒 Security Note

This project uses the AWS-managed `AmazonS3ReadOnlyAccess` policy. For production, a custom policy restricted to the required S3 bucket would provide tighter permissions.

## 🎯 Key Learning

Hands-on experience with IAM roles, EC2 instance profiles, temporary credentials, S3 access management, Linux and AWS CLI security testing.

---

**Author:** [Incryster](https://github.com/Incryster)

**Repository:** [aws-secure-ec2-iam-s3](https://github.com/Incryster/aws-secure-ec2-iam-s3)
