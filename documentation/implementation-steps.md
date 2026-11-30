# Implementation Steps

## Step 1: IAM Role Creation

### Objective
Create an IAM role that allows an EC2 instance to
access Amazon S3 without storing AWS credentials.

### Configuration

- Role Name: ec2-s3-readonly-role
- Trusted Entity: AWS EC2
- Permission Policy: AmazonS3ReadOnlyAccess

### Why IAM Role?

IAM roles provide temporary credentials to EC2
instances without requiring hardcoded access keys.

### Verification

- IAM role successfully created.
- EC2 configured as trusted entity.
- S3 read-only policy attached.

### Screenshots

- 01-iam-role-created.png
- 02-iam-trust-relationship.png
- 03-iam-s3-readonly-policy.png


## Step 2: EC2 Instance Launch

### Objective
Launch a Linux EC2 instance and attach the IAM role.

### Configuration

- Instance Name: project1-secure-ec2
- Operating System: Amazon Linux 2023
- Instance Type: Selected eligible micro instance
- Storage: 8 GiB gp3
- SSH Port: 22
- SSH Access: My IP
- IAM Role: ec2-s3-readonly-role

### Security Configuration

SSH access is restricted to my IP address.

The IAM role provides temporary AWS credentials
to the EC2 instance without storing access keys.

### Verification

- EC2 instance is running.
- Status checks passed.
- IAM role is attached successfully.

### Screenshots

- 04-ec2-instance-running.png
- 05-ec2-iam-role-attached.png

## Step 3: S3 Bucket Creation

### Objective
Create an Amazon S3 bucket to store a test
configuration file for EC2 access testing.

### Configuration

- Bucket Type: General Purpose
- Bucket Name: aws-project1-youruniqueid
- Region: Same as EC2
- Block Public Access: Enabled
- Object Ownership: ACLs Disabled
- Encryption: SSE-S3
- Test Object: test.txt

### Security Configuration

The S3 bucket remains private.

Public access is blocked to ensure that objects
are not exposed to unauthorized users.

### Verification

- S3 bucket successfully created.
- Public access blocking enabled.
- Default encryption enabled.
- test.txt successfully uploaded.

### Screenshots

- 06-s3-bucket-created.png
- 07-s3-test-file-uploaded.png

## Step 4: EC2 to S3 Integration

### Objective
Verify that EC2 can securely access Amazon S3
using its attached IAM role.

### Tools Used
- SSH
- AWS CLI
- AWS STS
- Amazon S3

### Implementation

1. Connected to EC2 using SSH.
2. Verified AWS CLI installation.
3. Executed aws sts get-caller-identity.
4. Verified IAM role credential sourcing.
5. Listed S3 bucket objects.
6. Downloaded test.txt from S3.

### Verification Commands

aws sts get-caller-identity

aws configure list

aws s3 ls s3://aws-project1-youruniqueid/

aws s3 cp s3://aws-project1-youruniqueid/test.txt /tmp/test.txt

cat /tmp/test.txt

### Expected Results

- EC2 uses IAM role credentials.
- S3 bucket listing succeeds.
- S3 object download succeeds.
- No hardcoded AWS credentials required.

### Screenshots

- 08-ec2-ssh-connected.png
- 09-iam-role-identity.png
- 10-s3-list-success.png
- 11-s3-download-success.png

## Step 5: CloudTrail Logging & Monitoring

### Objective

Implement AWS CloudTrail to monitor object-level activity in the project's private S3 bucket and store CloudTrail logs in a separate S3 bucket.

### Configuration

- Trail Name: cloudtrail-logs-youruniqueid
- Region: Asia Pacific (Mumbai)
- Multi-Region Trail: Enabled
- Log Storage Bucket: cloudtrail-logs-youruniqueid
- Log File Validation: Enabled
- Log File SSE-KMS Encryption: Disabled
- S3 Data Events: Enabled
- Monitored Bucket: aws-project1-youruniqueid
- Read Events: Enabled
- Write Events: Enabled
- Event Aggregation: Not Configured

### Security Configuration

- S3 data event monitoring is restricted to the project bucket.
- Both Read and Write event selection are enabled.
- CloudTrail logs are stored in a separate S3 bucket.
- Log file validation is enabled.
- The EC2 instance continues to use its read-only IAM role.

### Implementation

1. Opened AWS CloudTrail in the Mumbai region.
2. Created a multi-region CloudTrail trail.
3. Configured a separate S3 bucket for CloudTrail log storage.
4. Enabled S3 data event logging.
5. Selected the project S3 bucket for monitoring.
6. Enabled Read and Write event selection.
7. Created the CloudTrail trail.
8. Verified that trail logging was enabled.
9. Generated S3 read and write activity from the EC2 instance.
10. Verified successful CloudTrail log delivery to the S3 log storage bucket.

### Testing Commands

**Verify EC2 IAM Identity**

```bash
aws sts get-caller-identity
```

**Test S3 Object Download**

```bash
aws s3 cp s3://aws-project1-youruniqueid/test.txt /tmp/test.txt
```

Expected Result: S3 object download successful.

**Test S3 Object Upload**

```bash
aws s3 cp /tmp/test.txt s3://aws-project1-youruniqueid/
```

Expected Result: AccessDenied because the EC2 IAM role has read-only permissions.

### Verification Results

- CloudTrail trail created successfully.
- Trail logging enabled.
- S3 Read and Write data events configured for the project bucket.
- EC2 successfully downloaded the S3 object.
- EC2 upload attempt was denied with AccessDenied.
- CloudTrail JSON log file successfully delivered to the separate S3 log bucket.

### CloudTrail Log File

The downloaded CloudTrail JSON log is stored in:

```text
cloudtrail-logs/
└── 191433824761_CloudTrail_ap-south-1_20261130T1625Z_AnQb7SA1Rlt1BfNY.json
```

### Screenshots

- `screenshots/05-cloudtrail-monitoring/15-cloudtrail-log-files-delivered.png`
- `screenshots/05-cloudtrail-monitoring/17-ec2-s3-write-denied.png`