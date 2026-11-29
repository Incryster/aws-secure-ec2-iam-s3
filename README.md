
# 🔐 Secure EC2-to-S3 Access Using IAM Roles

**AWS Cloud Security Project | EC2 · IAM · S3 · STS · Linux**

Configured an Amazon EC2 Linux instance to access a private Amazon S3 bucket securely using an IAM role and temporary credentials — without storing AWS access keys on the instance.

## Architecture

![AWS EC2 IAM S3 Architecture](architecture/architecture-diagram.png)

**Flow:** EC2 Instance → IAM Role → Temporary credentials through STS → Private S3 Bucket

- Read access: Allowed
- Write access: Denied

## What I Built

- Created an IAM role with EC2 as its trusted service.
- Attached `AmazonS3ReadOnlyAccess` to the role.
- Launched an Amazon Linux EC2 instance and attached the IAM role.
- Created a private S3 bucket with Block Public Access enabled.
- Uploaded a test file and accessed it from EC2 using AWS CLI.

## IAM Permissions

The project uses the AWS-managed policy `AmazonS3ReadOnlyAccess`.

It allows read operations on S3 resources and does not grant write operations such as `s3:PutObject`.

**Example of a tighter bucket-specific policy (recommended improvement):**

The following is an alternative policy for restricting access to this project's bucket. It is not the AWS-managed policy currently attached to the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::aws-project1-youruniqueid"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::aws-project1-youruniqueid/*"
    }
  ]
}
```

This alternative grants listing and downloading only for the specified bucket.

## Testing Results

| Test | Result |
|---|---|
| `aws sts get-caller-identity` | Successful |
| `aws s3 ls` | Successful |
| Download S3 object | Successful |
| Upload object to S3 | Access Denied (expected) |

## Implementation Commands

```bash
# Verify the IAM role identity
aws sts get-caller-identity

# List objects in the bucket
aws s3 ls s3://aws-project1-youruniqueid/

# Download an object
aws s3 cp s3://aws-project1-youruniqueid/test.txt /tmp/test.txt

# Test write access (expected to fail)
aws s3 cp /tmp/test.txt s3://aws-project1-youruniqueid/
```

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
<summary><strong>4. Access Testing</strong></summary>

![EC2 SSH Connected](screenshots/04-access-testing/08-ec2-ssh-connected.png)

![IAM Role Identity](screenshots/04-access-testing/09-iam-role-identity.png)

![S3 List Success](screenshots/04-access-testing/10-s3-list-success.png)

![S3 Download Success](screenshots/04-access-testing/11-s3-download-success.png)

![S3 Write Access Denied](screenshots/04-access-testing/12-s3-write-access-denied.png)

</details>

## Troubleshooting

During setup, SSH access initially failed because the EC2 security group did not have an inbound SSH rule configured for my IP address. I resolved this by allowing TCP port 22 from my IP.

## Technologies

`AWS EC2` `AWS IAM` `Amazon S3` `AWS STS` `AWS CLI` `Linux` `SSH`

## Repository Structure

```text
aws-secure-ec2-iam-s3/
├── architecture/
│   └── architecture-diagram.png
├── documentation/
│   ├── implementation-steps.md
│   └── testing-results.md
├── screenshots/
│   ├── 01-iam-role/
│   ├── 02-ec2-instance/
│   ├── 03-s3-bucket/
│   └── 04-access-testing/
├── scripts/
│   └── test.txt
└── README.md
```

**GitHub:** https://github.com/Incryster/aws-secure-ec2-iam-s3
