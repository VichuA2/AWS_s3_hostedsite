markdown# 🟢 Ben 10 Cloud — AWS Static Website Hosting

> *"It's Hero Time!"* — A Ben 10 themed static website hosted on AWS, live at [vichubro.online](http://www.vichubro.online)

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFront%20%7C%20Route53-orange?style=flat-square&logo=amazonaws)
![SSL](https://img.shields.io/badge/SSL-ACM%20Free%20Cert-green?style=flat-square&logo=letsencrypt)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square)

---

## 🌐 Live Site

👉 [http://vichubro.online](http://vichubro.online)

---

## 📖 About

A visually themed static website built around **Ben 10** characters, used to demonstrate end-to-end **AWS static website hosting** — from S3 storage to global CDN delivery with a custom domain and free SSL.

Each Ben 10 alien represents a core AWS service:

| Alien | AWS Service | Superpower |
|-------|-------------|------------|
| 🔴 NRG | Amazon S3 | 99.999999999% durable storage |
| ⚡ Feedback | CloudFront CDN | 400+ edge locations, lightning speed |
| 🐯 Rath | Route 53 + ACM SSL | DNS routing & HTTPS protection |

---

## 🏗️ AWS Architecture
User → Route 53 (DNS) → CloudFront (CDN) → S3 Bucket (Origin)
↑
ACM SSL Certificate (HTTPS)

---

## 🚀 Deployment — 5-Step Transformation

1. **Create S3 Bucket** — Name it after your domain (e.g. `vichubro.online`). Enable *Static Website Hosting* under Properties.
2. **Upload Files** — Upload `index.html`, CSS, JS, and assets. Set bucket policy to allow `s3:GetObject` for public read.
3. **CloudFront CDN** — Create a distribution pointing to your S3 endpoint. Set `index.html` as the default root object.
4. **SSL via ACM** — Request a free certificate in AWS Certificate Manager (`us-east-1` region). Attach to CloudFront for HTTPS.
5. **Route 53 DNS** — Create an A-record alias pointing your domain to the CloudFront URL. You're live worldwide! 🌍

---

## ⚙️ AWS Superpowers Used

- ⚡ Global CDN (CloudFront)
- 🔒 Free SSL / HTTPS (ACM)
- 📦 S3 Object Storage
- 🌍 400+ Edge Locations
- 💸 Pay-as-you-go pricing
- 🛡️ 99.999999999% S3 Durability
- 🌐 Custom Domain (Route 53)
- 🔄 CI/CD Ready
- ⚙️ IAM Access Control

---

## 📁 Project Structure
AWS_s3_hosted/
├── index.html          # Main Ben 10 themed page
├── images/
│   ├── omnitrix.png    # Omnitrix logo
│   ├── ben10-art.png   # Hero background art
│   ├── nrg.png         # NRG alien (S3)
│   ├── feedback.png    # Feedback alien (CloudFront)
│   └── rath.png        # Rath alien (Route 53)
└── README.md

---

## 👤 Author

**Vichu** — [github.com/VichuA2](https://github.com/VichuA2)

---

*Powered by the Omnitrix 🟢 | AWS Static Hosting*
