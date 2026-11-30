# 🔐 Secure EC2-to-S3 Access Using IAM Roles

**AWS Cloud Security Project | EC2 · IAM · S3 · STS · CloudTrail · Linux**

Configured an Amazon EC2 Linux instance to securely access a private Amazon S3 bucket using an IAM role and temporary credentials — without storing AWS access keys on the instance.

Implemented AWS CloudTrail to monitor S3 object-level activity and deliver audit logs to a separate S3 bucket.

## Project Screenshots

<details>
<summary><strong>1. IAM Role Configuration</strong></summary>

![IAM Role Created](screenshots/01-iam-role/01-iam-role-created.png)

![Trust Relationship](screenshots/01-iam-role/02-iam-trust-relationship.png)

![S3 Read Only Policy](screenshots/01-iam-role/03-iam-s3-readonly-policy.png)

</details>

<details>
<summary><strong>2. EC2 Instance Configuration</strong></summary>

![EC2 Running](screenshots/02-ec2-instance/04-ec2-instance-running.png)

![IAM Role Attached](screenshots/02-ec2-instance/05-ec2-iam-role-attached.png)

</details>

<details>
<summary><strong>3. S3 Bucket Configuration</strong></summary>

![S3 Bucket Created](screenshots/03-s3-bucket/06-s3-bucket-created.png)

![Test File Uploaded](screenshots/03-s3-bucket/07-s3-test-file-uploaded.png)

</details>

<details>
<summary><strong>4. EC2-to-S3 Access Testing</strong></summary>

![S3 Download Success](screenshots/04-access-testing/11-s3-download-success.png)

**S3 Write Access Denied (Expected Result)**

The EC2 instance successfully downloaded the S3 object using its IAM role. When I attempted to upload an object, AWS returned an `AccessDenied` error because the attached `AmazonS3ReadOnlyAccess` policy does not allow write operations such as `s3:PutObject`.

This confirms that the IAM role enforces read-only access permissions and prevents unauthorized uploads.

![S3 Write Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png)

</details>

<details>
<summary><strong>5. CloudTrail Logging & Monitoring</strong></summary>

Implemented AWS CloudTrail to monitor object-level activity in the project's private S3 bucket.

**Monitoring configuration:**
- Created a multi-region CloudTrail trail.
- Enabled S3 data event logging.
- Restricted monitoring to the project bucket.
- Enabled Read and Write event selection.
- Configured a separate S3 bucket for CloudTrail log storage.
- Enabled log file validation.
- Verified successful CloudTrail log delivery.

**CloudTrail log delivery:**

![CloudTrail Log Files Delivered](screenshots/05-cloudtrail-monitoring/15-cloudtrail-log-files-delivered.png)

**EC2 S3 Write Access Denied:**

![EC2 S3 Write Denied](screenshots/05-cloudtrail-monitoring/17-ec2-s3-write-denied.png)

**CloudTrail JSON Log:**

The delivered CloudTrail JSON log is stored in the repository under:

`cloudtrail-logs/`

</details>

## Architecture

![AWS EC2 IAM S3 Architecture](architecture/architecture-diagram.png)

**Access Flow:**

EC2 Instance → IAM Role → Temporary Credentials through STS → Private S3 Bucket

- Read access: Allowed
- Write access: Denied

## What I Built

- Created an IAM role with EC2 as its trusted service.
- Attached `AmazonS3ReadOnlyAccess` to the role.
- Launched an Amazon Linux EC2 instance and attached the IAM role.
- Created a private S3 bucket with Block Public Access enabled.
- Uploaded a test file and accessed it from EC2 using AWS CLI.
- Configured AWS CloudTrail for S3 object-level activity monitoring.
- Configured a separate S3 bucket for CloudTrail log storage.
- Verified CloudTrail log delivery.

## IAM Permissions

The project uses the AWS-managed policy `AmazonS3ReadOnlyAccess`.

It allows read operations on S3 resources and does not grant write operations such as `s3:PutObject`.

**Example of a tighter bucket-specific policy (recommended improvement):**

This is an alternative policy, not the AWS-managed policy currently attached to the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::aws-project1-youruniqueid"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::aws-project1-youruniqueid/*"
    }
  ]
}
```

## Testing Results

| Test | Result |
|---|---|
| `aws sts get-caller-identity` | Successful |
| `aws s3 ls` | Successful |
| Download S3 object | Successful |
| Upload object to S3 | Access Denied (expected) |
| CloudTrail trail creation | Successful |
| CloudTrail S3 data event configuration | Successful |
| CloudTrail log delivery to S3 | Successful |

## CloudTrail Log Storage

CloudTrail logs are stored in a separate S3 bucket:

`cloudtrail-logs-youruniqueid`

The downloaded JSON log is included in this repository under `cloudtrail-logs/`.

## Implementation Commands

```bash
# Verify IAM role identity
aws sts get-caller-identity

# List S3 objects
aws s3 ls s3://aws-project1-youruniqueid/

# Download an object
aws s3 cp s3://aws-project1-youruniqueid/test.txt /tmp/test.txt

# Test write access (expected to fail)
aws s3 cp /tmp/test.txt s3://aws-project1-youruniqueid/
```

## Troubleshooting

During setup, SSH access initially failed because the EC2 security group did not have an inbound SSH rule configured for my IP address.

I resolved this by allowing TCP port 22 from my IP.

## Technologies

`AWS EC2` `AWS IAM` `Amazon S3` `AWS STS` `AWS CloudTrail` `AWS CLI` `Linux` `SSH`

## Repository Structure

```text
aws-secure-ec2-iam-s3/
├── architecture/
│   └── architecture-diagram.png
├── cloudtrail-logs/
│   └── 191433824761_CloudTrail_ap-south-1_20261130T1625Z_AnQb7SA1Rlt1BfNY.json
├── documentation/
│   ├── implementation-steps.md
│   └── testing-results.md
├── screenshots/
│   ├── 01-iam-role/
│   ├── 02-ec2-instance/
│   ├── 03-s3-bucket/
│   ├── 04-access-testing/
│   └── 05-cloudtrail-monitoring/
│       ├── 15-cloudtrail-log-files-delivered.png
│       └── 17-ec2-s3-write-denied.png
├── scripts/
│   └── test.txt
├── .gitignore
└── README.md
```

**GitHub Repository:** https://github.com/Incryster/aws-secure-ec2-iam-s3