# ☁️ Static Website Hosting on AWS S3

[![GitHub License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![AWS](https://img.shields.io/badge/AWS-S3-orange?style=flat-square&logo=amazonaws)](https://aws.amazon.com/s3/)
[![GitHub Repo](https://img.shields.io/badge/github-repo-black?style=flat-square&logo=github)](https://github.com/phanindra267/Cloud-Computing-Assignment-Submission-Static-Website-Hosting-on-AWS-S3)

---

## ✨ Overview

This project demonstrates hosting a static website using Amazon Web Services (AWS) Simple Storage Service (S3)! S3 is an object storage service that offers industry-leading scalability, data availability, security, and performance.

🌐 **Live URL**: http://my-bucket-810890578006-eu-north-1-an.s3-website.eu-north-1.amazonaws.com/

## 📋 Features

- Static website hosting on AWS S3
- Publicly accessible website
- Low-cost hosting solution
- High availability and scalability

## 🚀 How to Host a Static Website on AWS S3

### Step 1: Create an S3 Bucket
1. Go to [AWS S3 Console](https://console.aws.amazon.com/s3/)
2. Click "Create bucket"
3. Enter a unique bucket name (must be globally unique)
4. Select a region
5. Uncheck "Block all public access" (we'll enable it selectively later)
6. Click "Create bucket"

### Step 2: Enable Static Website Hosting
1. Go to your bucket's properties
2. Scroll down to "Static website hosting"
3. Click "Edit"
4. Select "Enable"
5. Enter your index document (usually `index.html`)
6. Enter error document (optional, e.g., `error.html`)
7. Click "Save changes"

### Step 3: Configure Bucket Policy
1. Go to your bucket's permissions
2. Click "Bucket policy"
3. Add the following policy (replace `your-bucket-name`):
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::your-bucket-name/*"
        }
    ]
}
```

### Step 4: Upload Your Website Files
1. Go to your bucket
2. Click "Upload"
3. Select your static website files (HTML, CSS, JS, images, etc.)
4. Click "Upload"

## 📁 Project Structure

```
Cloud-Computing-Assignment-Submission-Static-Website-Hosting-on-AWS-S3/
├── README.md
└── phani.pdf
```

## 📝 License

MIT License
