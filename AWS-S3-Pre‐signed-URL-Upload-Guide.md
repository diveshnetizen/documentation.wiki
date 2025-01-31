# AWS S3 Pre-signed URL Upload Guide

## Overview
This document provides a guide on how to generate a pre-signed URL using AWS S3 and upload a file using the generated URL. The script uses the `boto3` library to interact with AWS S3 and `requests` for the HTTP request to upload the file.

## Prerequisites
- An AWS account with S3 access.
- Install the required dependencies:
  ```sh
  pip install boto3 requests
  ```
- Replace the hardcoded AWS credentials with environment variables or IAM roles for security.

## Steps

### 1. Initialize AWS S3 Client
```python
import boto3

aws_access_key = "<YOUR_AWS_ACCESS_KEY>"
aws_secret_key = "<YOUR_AWS_SECRET_KEY>"
aws_region = "us-east-1"

s3_client = boto3.client(
    "s3",
    aws_access_key_id=aws_access_key,
    aws_secret_access_key=aws_secret_key,
    region_name=aws_region
)
```
**Note:** Hardcoding credentials is not recommended. Use environment variables or AWS IAM roles instead.

### 2. Generate a Pre-signed URL
```python
bucket_name = "aadhar-test"
file_name = "data_input/Project_RAG.csv"  # File path inside the bucket
expiration = 3600  # URL expiry time in seconds (1 hour)

presigned_url = s3_client.generate_presigned_url(
    "put_object",
    Params={"Bucket": bucket_name, "Key": file_name},
    ExpiresIn=expiration
)

print("Upload URL:", presigned_url)
```
- The `generate_presigned_url` function creates a temporary URL to upload the file.
- The URL expires after the time set in `ExpiresIn` (3600 seconds = 1 hour).

### 3. Upload a File Using the Pre-signed URL
```python
import requests

url = "PRESIGNED_URL_HERE"  # Replace with the generated URL
with open("local-file.csv", "rb") as f:
    response = requests.put(url, data=f)

print(response.status_code)
```
- Opens a local file (`local-file.csv`) in binary mode.
- Sends an HTTP `PUT` request to the pre-signed URL with the file as data.
- Prints the HTTP status code (200 indicates a successful upload).

## Security Considerations
- **Avoid hardcoding AWS credentials**: Use AWS environment variables or IAM roles.
- **Limit expiration time**: Set the shortest duration required for the upload.
- **Restrict permissions**: Use IAM policies to grant minimal privileges.

## Conclusion
This guide demonstrates how to generate a pre-signed URL for secure S3 uploads and how to upload a file using the generated URL. Always follow AWS security best practices to protect your credentials and data.

