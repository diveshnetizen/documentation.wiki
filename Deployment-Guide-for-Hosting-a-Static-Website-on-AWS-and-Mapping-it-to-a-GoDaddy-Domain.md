
---

# **Deployment Guide for Hosting a Static Website on AWS and Mapping it to a GoDaddy Domain**

This guide explains the step-by-step process to host a static website on an S3 bucket, enable SSL with AWS Certificate Manager (ACM), configure CloudFront as the CDN, and map the domain managed in GoDaddy (e.g., `abc.com`) to your hosted website.

---

## **Step 1: Create an S3 Bucket**
1. Log in to the AWS Management Console.
2. Navigate to the **S3 Service**.
3. Create a new bucket:
   - **Bucket Name**: `www.abc.com` → `www.domainname` (this is necessary for proper functionality).
   - Ensure **"Block all public access"** is unchecked.
   - Confirm the settings and create the bucket.
4. **Add a Bucket Policy**:
   - Go to the **Permissions** tab of the bucket.
   - Add the following policy to make the bucket content publicly accessible (replace `'abc.com'` with your domain):

     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Sid": "PublicReadGetObject",
           "Effect": "Allow",
           "Principal": "*",
           "Action": "s3:GetObject",
           "Resource": "arn:aws:s3:::www.abc.com/*"
         }
       ]
     }
     ```

5. **Enable Static Website Hosting**:
   - Go to the **Properties** tab of the bucket.
   - Under **Static website hosting**, enable the option and specify:
     - **Index document**: `index.html`
     - **Error document**: `error.html`
   - Note the **Bucket website endpoint** (e.g., `http://abc.com.s3-website.ap-south-1.amazonaws.com`).

---

## **Step 2: Request an SSL Certificate in ACM**
1. Go to the **AWS Certificate Manager (ACM)**.
2. Click **Request a Public Certificate**.
3. Enter the domain names:
   - `www.abc.com`
4. Choose **DNS Validation** and click **Request**.
5. **Add DNS Records in GoDaddy**:
   - ACM will provide **CNAME records** for validation.
   - Log in to your **GoDaddy** account and navigate to **DNS Management** for `abc.com`.
   - Under `abc.com`, go to **DNS** and add a new record using the provided certificate CNAME records.
   - Wait for validation (can take a few minutes).
   - The status should change to **Issued**.

---

## **Step 3: Create a CloudFront Distribution**
1. Navigate to the **CloudFront Service** in AWS.
2. **Create a new distribution**:
   - **Origin Domain Name**: Enter your **S3 bucket website endpoint** (e.g., `abc.com.s3-website.ap-south-1.amazonaws.com`).
   - Select **Use website endpoint**.
   - **Origin Access Control**: Leave as default.
   - **Viewer Protocol Policy**: Set to **Redirect HTTP to HTTPS**.
   - **Enable WAF** (optional).
3. **Add a Custom Domain Name**:
   - Under the **Settings** section, add the domain names:
     - `www.abc.com`
   - Attach the **SSL certificate** created in ACM.
4. **Deploy the Distribution**:
   - Click **Create Distribution**.
   - Note the **CloudFront Domain Name** (e.g., `dxxxxxxxxx.cloudfront.net`).

---

## **Step 4: Update DNS Settings in GoDaddy**
1. Log in to your **GoDaddy** account and navigate to **DNS Management** for `abc.com`.
2. **Add a CNAME Record for `www`**:
   - **Type**: CNAME
   - **Name**: `www`
   - **Value**: **CloudFront Domain Name** (e.g., `dxxxxxxxxx.cloudfront.net`).
3. **Set Up Forwarding for Root Domain**:
   - Scroll down to the **Forwarding** section.
   - Set up **domain forwarding**:
     - Forward `abc.com` to `https://www.abc.com`.
     - Choose **301 Permanent Redirect**.

---

## **Step 5: Test Your Configuration**
1. Wait for **DNS changes** to propagate (can take up to 24 hours).
2. Visit `www.abc.com` to ensure the website is served via **CloudFront**.
3. Verify that `abc.com` **redirects** to `www.abc.com`.

---

### **Notes:**
- Ensure your **S3 bucket permissions** and **CloudFront distribution settings** are properly configured for **public access**.
- Use **HTTPS** for better security by configuring the **Viewer Protocol Policy** in CloudFront.
- Monitor your **CloudFront distribution** for any errors during deployment.
- If there is already a `www` **CNAME record**, consult with the relevant team before removing it.

---
