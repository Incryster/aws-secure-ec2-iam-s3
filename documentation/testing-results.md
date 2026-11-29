# Testing Results

## Test 1: IAM Authentication

**Command:**
```bash
aws sts get-caller-identity
```

**Result:** SUCCESS

EC2 successfully assumed the `ec2-s3-readonly-role` IAM role.

## Test 2: S3 Bucket Listing

**Command:**
```bash
aws s3 ls s3://aws-project1-youruniqueid/
```

**Result:** SUCCESS

EC2 successfully listed objects in the S3 bucket.

## Test 3: S3 Object Download

**Command:**
```bash
aws s3 cp s3://aws-project1-youruniqueid/test.txt /tmp/test.txt
```

**Result:** SUCCESS

EC2 successfully downloaded test.txt.

## Test 4: S3 Object Upload

**Command:**
```bash
echo "test" > /tmp/write-test.txt

aws s3 cp /tmp/write-test.txt s3://aws-project1-youruniqueid/write-test.txt
```

**Result:** ACCESS DENIED (EXPECTED)

AWS denied the PutObject operation because the IAM role does not have permission to upload objects.

## Conclusion

The project successfully demonstrates secure EC2-to-S3 access using IAM roles.

Read operations are permitted, while write operations are denied.

No hardcoded AWS access keys are required.