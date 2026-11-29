# 🔐 Secure EC2 Instance with IAM Roles – AWS Cloud Project

[![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)](https://aws.amazon.com/)
[![EC2](https://img.shields.io/badge/Compute-EC2-blue)](https://aws.amazon.com/ec2/)
[![S3](https://img.shields.io/badge/Storage-Amazon%20S3-green)](https://aws.amazon.com/s3/)
[![IAM](https://img.shields.io/badge/Security-IAM-red)](https://aws.amazon.com/iam/)
[![Linux](https://img.shields.io/badge/OS-Linux-black?logo=linux)](https://aws.amazon.com/linux/)

A hands-on AWS Cloud Security project demonstrating how to securely connect an Amazon EC2 Linux instance to Amazon S3 using IAM Roles, without storing permanent AWS access keys on the server.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [AWS Architecture](#-aws-architecture)
- [AWS Services Used](#-aws-services-used)
- [Project Implementation](#-project-implementation)
  - [Step 1 – Create IAM Role](#step-1--create-iam-role)
  - [Step 2 – Launch EC2 Instance](#step-2--launch-ec2-instance)
  - [Step 3 – Create S3 Bucket](#step-3--create-s3-bucket)
  - [Step 4 – Connect EC2 to S3](#step-4--connect-ec2-to-s3)
  - [Step 5 – Test Read and Write Permissions](#step-5--test-read-and-write-permissions)
- [Testing Results](#-testing-results)
- [Security Implementation](#-security-implementation)
- [Repository Structure](#-repository-structure)
- [Cleanup – Avoid AWS Charges](#-cleanup--avoid-aws-charges)
- [Key Learnings](#-key-learnings)

---

## 📖 Project Overview

In this project, I deployed a Linux-based Amazon EC2 instance and configured it to securely access an Amazon S3 bucket using an AWS IAM Role.

Instead of storing AWS Access Keys and Secret Keys inside the EC2 instance, I used an IAM Role to provide temporary credentials automatically.

I also tested the permissions to demonstrate that the EC2 instance could read and download S3 objects but could not upload new objects.

**The main goal was to understand IAM Roles, EC2 instance profiles, AWS CLI, S3 access, and the principle of least privilege.**

## ❗ Problem Statement

Applications running on cloud servers often need to access other AWS services.

A common but insecure approach is to store AWS access keys directly inside application code or server configuration files.

This creates security risks because credentials can be exposed, leaked, or misused.

### My Solution

I implemented an IAM Role-based authentication approach.

- Created an IAM Role trusted by EC2.
- Attached an S3 read-only permission policy.
- Associated the role with an EC2 instance.
- Used AWS CLI to access S3 without manually configuring permanent access keys.
- Verified that unauthorized write operations were denied.

## 🎯 Project Objectives

- Understand AWS IAM Roles and trust relationships.
- Launch and configure a Linux EC2 instance.
- Attach an IAM Role to EC2.
- Create an Amazon S3 bucket.
- Upload a test object to S3.
- Access S3 from EC2 using AWS CLI.
- Verify temporary IAM Role credentials.
- Test read and write permissions.
- Demonstrate secure cloud resource access.

---

## 🏗️ AWS Architecture

The following architecture represents the infrastructure implemented in this project.

```mermaid
flowchart TD
    A["AWS Management Console"] --> B["Create IAM Role"]
    B --> C["Trust Policy: EC2"]
    B --> D["AmazonS3ReadOnlyAccess"]
    C --> E["EC2 Instance Profile"]
    D --> E
    E --> F["Amazon EC2 - Linux"]
    F --> G["AWS CLI"]
    G --> H["Temporary IAM Credentials"]
    H --> I["Amazon S3 Bucket"]
    I --> J["test.txt"]
    G --> K["Read Operations: ALLOWED"]
    G --> L["Write Operations: ACCESS DENIED"]
```

### Architecture Explanation

1. An IAM Role is created with EC2 as its trusted service.
2. The S3 read-only policy is attached to the role.
3. The role is associated with the EC2 instance through an instance profile.
4. EC2 obtains temporary security credentials.
5. AWS CLI uses those credentials to communicate with S3.
6. Read operations succeed, while write operations are denied.

---

## 🛠️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the Linux virtual machine |
| AWS IAM | Manages roles, trust relationships, and permissions |
| Amazon S3 | Stores the test file |
| AWS STS | Provides temporary security credentials |
| AWS CLI | Executes AWS operations from the Linux terminal |

### Other Tools

- Visual Studio Code
- Git and GitHub
- SSH
- Amazon Linux

---

# 🚀 Project Implementation

## Step 1 – Create IAM Role

### Objective

Create an IAM Role that allows an EC2 instance to access Amazon S3.

### Configuration

| Setting | Value |
|---|---|
| Role Name | `ec2-s3-readonly-role` |
| Trusted Entity | AWS Service |
| Service | EC2 |
| Permission Policy | AmazonS3ReadOnlyAccess |

### Implementation

1. Open AWS IAM Console.
2. Navigate to Roles.
3. Select Create Role.
4. Choose AWS Service as the trusted entity.
5. Select EC2 as the use case.
6. Attach `AmazonS3ReadOnlyAccess`.
7. Name the role `ec2-s3-readonly-role`.
8. Create the role.

### Why IAM Role?

IAM Roles allow AWS services such as EC2 to obtain temporary credentials without storing permanent access keys on the server.

### Verification

Verified that:
- The IAM Role was successfully created.
- EC2 was configured as the trusted service.
- AmazonS3ReadOnlyAccess was attached.

### Screenshots

![IAM Role Created](screenshots/01-iam-role/01-iam-role-created.png)

*IAM Role created successfully.*

![IAM Trust Relationship](screenshots/01-iam-role/02-iam-trust-relationship.png)

*EC2 is the trusted entity.*

![IAM S3 Read Only Policy](screenshots/01-iam-role/03-iam-s3-readonly-policy.png)

*S3 read-only permission attached.*

---

## Step 2 – Launch EC2 Instance

### Objective

Launch a Linux-based EC2 instance and associate the IAM Role created in Step 1.

### Configuration

| Setting | Value |
|---|---|
| Instance Name | `project1-secure-ec2` |
| Operating System | Amazon Linux |
| Instance Type | Micro instance |
| Storage | 8 GiB gp3 (if configured as specified) |
| SSH Port | 22 |
| SSH Access | My IP |
| IAM Role | `ec2-s3-readonly-role` |

### Implementation

1. Open Amazon EC2 Console.
2. Select Launch Instance.
3. Enter the instance name.
4. Choose Amazon Linux.
5. Select an eligible micro instance type.
6. Create or select an SSH key pair.
7. Configure the security group to allow SSH from your IP.
8. Under Advanced Details, select `ec2-s3-readonly-role` as the IAM instance profile.
9. Launch the instance.

### Why Attach an IAM Role?

Attaching an IAM Role allows EC2 to obtain temporary AWS credentials automatically.

This eliminates the need to configure permanent AWS credentials manually.

### Verification

- EC2 instance successfully launched.
- Instance status checks passed.
- IAM Role attached successfully.
- SSH access configured.

### Screenshots

![EC2 Instance Running](screenshots/02-ec2-instance/04-ec2-instance-running.png)

*EC2 instance running successfully.*

![EC2 IAM Role Attached](screenshots/02-ec2-instance/05-ec2-iam-role-attached.png)

*IAM Role associated with EC2.*

---

## Step 3 – Create Amazon S3 Bucket

### Objective

Create an S3 bucket and upload a test file that the EC2 instance will access.

### Configuration

| Setting | Value |
|---|---|
| Bucket Type | General Purpose |
| Bucket Name | Your unique S3 bucket name |
| Public Access | Blocked |
| Object Ownership | ACLs Disabled |
| Encryption | SSE-S3 |
| Test File | `test.txt` |

### Implementation

1. Open Amazon S3 Console.
2. Select Create Bucket.
3. Enter a globally unique bucket name.
4. Select the same AWS Region used by EC2.
5. Keep Block All Public Access enabled.
6. Keep default encryption enabled.
7. Create the bucket.
8. Upload `test.txt`.

### Test File

The uploaded file contains a short description of this project and is used to verify S3 download permissions.

### Why Keep the Bucket Private?

The purpose is to demonstrate controlled access through IAM instead of allowing public access to S3 objects.

### Verification

- Bucket successfully created.
- Public access blocked.
- Default encryption enabled.
- `test.txt` uploaded successfully.

### Screenshots

![S3 Bucket Created](screenshots/03-s3-bucket/06-s3-bucket-created.png)

*Amazon S3 bucket created.*

![S3 Test File Uploaded](screenshots/03-s3-bucket/07-s3-test-file-uploaded.png)

*Test file uploaded to S3.*

---

## Step 4 – Connect EC2 to S3 Using AWS CLI

### Objective

Verify that EC2 can access S3 using the attached IAM Role.

### 1. Connect to EC2 through SSH

From the local Windows terminal:

```bash
ssh -i "project1-ec2-key.pem" ec2-user@YOUR_PUBLIC_IP
```

### 2. Verify AWS CLI

```bash
aws --version
```

### 3. Verify IAM Role Authentication

```bash
aws sts get-caller-identity
```

The output showed an assumed-role ARN similar to:

```text
arn:aws:sts::ACCOUNT_ID:assumed-role/ec2-s3-readonly-role/INSTANCE_ID
```

This confirmed that the EC2 instance was using the attached IAM Role.

### 4. Check Credential Source

```bash
aws configure list
```

The credentials were sourced from the EC2 IAM Role.

### 5. List S3 Bucket Contents

```bash
aws s3 ls s3://YOUR_BUCKET_NAME/
```

Expected result:

```text
test.txt
```

### 6. Download the S3 Object

```bash
aws s3 cp s3://YOUR_BUCKET_NAME/test.txt /tmp/test.txt
```

### 7. Read the Downloaded File

```bash
cat /tmp/test.txt
```

### Verification

- SSH connection successful.
- AWS CLI available.
- IAM Role authentication successful.
- S3 listing successful.
- S3 file download successful.
- No manually configured permanent AWS access keys required.

### Screenshots

Add your actual terminal screenshots showing SSH, IAM identity, S3 listing, and download results in:

`screenshots/04-access-testing/`

---

## Step 5 – Test IAM Read-Only Permissions

### Objective

Verify that the EC2 instance can read S3 objects but cannot upload new objects.

This test demonstrates the difference between allowed and denied IAM actions.

### Test 1 – Read Operation

```bash
aws s3 ls s3://YOUR_BUCKET_NAME/
```

**Result: SUCCESS**

EC2 successfully listed the contents of the S3 bucket.

### Test 2 – Download Operation

```bash
aws s3 cp s3://YOUR_BUCKET_NAME/test.txt /tmp/test.txt
```

**Result: SUCCESS**

EC2 successfully downloaded the test file.

### Test 3 – Write Operation

Create a local file:

```bash
echo "test" > /tmp/write-test.txt
```

Attempt to upload it:

```bash
aws s3 cp /tmp/write-test.txt s3://YOUR_BUCKET_NAME/write-test.txt
```

**Result: ACCESS DENIED – EXPECTED**

AWS returned:

```text
AccessDenied

not authorized to perform: s3:PutObject

because no identity-based policy allows
the s3:PutObject action
```

### Why Did the Upload Fail?

The IAM Role has S3 read-only permissions and does not have permission to upload objects.

Therefore, AWS correctly denied the `s3:PutObject` operation.

This is the expected security behavior.

---

## 📊 Testing Results

| Test Case | Expected Result | Actual Result |
|---|---|---|
| IAM Role Authentication | Success | SUCCESS |
| S3 Bucket Listing | Success | SUCCESS |
| S3 Object Download | Success | SUCCESS |
| S3 Object Upload | Access Denied | ACCESS DENIED |

### Final Test Conclusion

The project successfully demonstrated that an EC2 instance can access Amazon S3 using IAM Role-based authentication.

Read operations were successful, while the write operation was denied.

No permanent AWS access keys were required on the EC2 instance.

---

## 🔒 Security Implementation

The following security measures were implemented:

1. **IAM Role Authentication:** Used an IAM Role instead of storing permanent AWS access keys on EC2.
2. **Temporary Credentials:** EC2 obtained temporary credentials through its instance role.
3. **Read-Only Permissions:** Used AmazonS3ReadOnlyAccess to prevent S3 write operations.
4. **Private S3 Bucket:** Kept S3 Block Public Access enabled.
5. **SSH Restriction:** Restricted SSH access to my IP address.
6. **Default Encryption:** Kept S3 default encryption enabled.

### Security Improvement

The AWS-managed `AmazonS3ReadOnlyAccess` policy grants read access broadly across S3 resources.

For a stricter production implementation, replace it with a custom IAM policy that permits only the required `s3:ListBucket` and `s3:GetObject` actions on the specific project bucket.

---

## 📁 Repository Structure

```text
aws-secure-ec2-iam-s3/
│
├── architecture/
│   └── architecture-diagram.png
│
├── documentation/
│   ├── project-overview.md
│   ├── implementation-steps.md
│   ├── testing-results.md
│   └── cleanup.md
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

---

## 🧹 Cleanup – Avoid AWS Charges

After completing the project and collecting all required screenshots, clean up the AWS resources.

1. Terminate the EC2 instance.
2. Delete the S3 test object and any additional objects.
3. Delete the S3 bucket.
4. Delete the IAM role after it is no longer attached to EC2.
5. Remove the associated instance profile if one was created separately and is no longer needed.

**Important:** Check for other resources you created, such as EBS volumes or Elastic IP addresses, and remove unused chargeable resources where appropriate.

Do not delete your GitHub documentation or screenshots during AWS cleanup.

---

## 🎓 Key Learnings

Through this project, I gained practical experience with:

- Creating and configuring AWS IAM Roles.
- Understanding IAM trust relationships.
- Launching Amazon EC2 Linux instances.
- Associating IAM Roles with EC2 instances.
- Understanding temporary AWS security credentials.
- Working with Amazon S3 buckets and objects.
- Using AWS CLI from a Linux server.
- Performing S3 read and write permission tests.
- Understanding IAM policy enforcement.
- Applying cloud security and least-privilege concepts.

---

## 👨‍💻 Author

**Incryster**

GitHub: [@Incryster](https://github.com/Incryster)

---

⭐ If you found this project useful, feel free to explore the repository and learn from the implementation.
