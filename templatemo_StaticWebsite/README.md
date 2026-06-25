# AWS Static Website Hosting Documentation

## Project Overview

This project demonstrates how to host a static website on AWS using Amazon S3.

---

## Step 1: Download a Web Application Template

Download a web application template from the **TemplateMo** website.

### Screenshot

![Create Bucket](screenshot/template.png)

---

## Step 2: Create an Amazon S3 Bucket

1. Open the AWS Management Console.
2. Navigate to the **Amazon S3** service.
3. Click the **Create bucket** button.
4. Enter a unique bucket name.
5. Select your preferred AWS Region.
6. Click **Create bucket**.

### Screenshot

![Create Bucket](screenshot/create_bucket1.png)
![Create Bucket](screenshot/create_bucket2.png)

---

## Step 3: Upload Website Files

1. Open the newly created S3 bucket.
2. Click **Upload**.
3. Select **Add folder** and choose the website files.
4. Click **Upload** to upload the files to the bucket.

### Screenshot

![Create Bucket](screenshot/upload_object.png)
---

## Step 4: Enable Static Website Hosting

1. Open the S3 bucket.
2. Navigate to the **Properties** tab.
3. Scroll down to **Static website hosting**.
4. Click **Edit**.
5. Enable **Static website hosting**.
6. Specify the **Index document** (for example, `index.html`).
7. Specify the **Error document** if applicable.
8. Click **Save changes**.

### Screenshot

![Create Bucket](screenshot/static_website_hosting.png)
---

## Step 5: Configure Public Access

1. Go to the **Permissions** tab.
2. Disable **Block all public access**.
3. Save the changes.
4. Add a bucket policy to allow public read access.
5. Replace the bucket name in the policy with your own bucket name.

### Screenshot

*Insert a screenshot showing the public access settings and bucket policy.*
![Create Bucket](screenshot/off_public_static_website.png)
![Create Bucket](screenshot/bucket_policy.png)
---

## Step 6: Access the Hosted Website

1. Navigate to the **Properties** tab.
2. Scroll down to **Static website hosting**.
3. Copy the **Bucket website endpoint URL**.
4. Open the URL in a web browser to view the hosted website.

### Screenshot

![Create Bucket](screenshot/website_page.png)
---

## Project Outcome

The static website was successfully deployed and hosted using Amazon S3.
