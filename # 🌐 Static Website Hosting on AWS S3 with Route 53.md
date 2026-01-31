# 🌐 Static Website Hosting on AWS S3 bucket with Route 53


This project demonstrates how to host a *static portfolio website* using *Amazon S3* and configure a *custom domain* using *Amazon Route 53*.  
The website is live and accessible via my domain *sayali.cloud*.

---

## 🚀 Project Overview

In this project
- Created a static website using *HTML, CSS, and JavaScript*
- Hosted the website on *Amazon S3*
- Enabled *static website hosting*
- Configured *Amazon Route 53* for DNS management
- Connected the S3 website endpoint to a *custom domain*

---

## 🛠️ AWS Services Used

- *Amazon S3* – Static website hosting  
- *Amazon Route 53* – Domain name & DNS routing  
- *IAM* – Secure access management  

---

## 🧱 Architecture

User →

 Route 53 (DNS) →

 S3 Static Website Endpoint →
 
 Portfolio Website

---

## 📂 Project Structure

configure-static-website/

│
├── index.html

├── style.css

├── script.js

├── assets/

│ ├── images/

│ └── icons

---

## ⚙️ Step-by-Step Implementation

### 1️⃣ Create an S3 Bucket
- Bucket name: sayali.cloud
- Region: As per requirement
- Disable *Block all public access*

---

### 2️⃣ Upload Website Files
- Upload index.html, CSS, JS, and assets
- Ensure correct folder structure

---

### 3️⃣ Enable Static Website Hosting
- Go to *Properties*
- Enable *Static website hosting*
- Set:
  - Index document: index.html
  - Error document: error.html (optional)

---


### 5️⃣ Configure Route 53

- Create a **Hosted Zone** for `sayali.cloud`
- Create an **A Record**
- Enable **Alias**
- Point the record to:
  - **S3 Static Website Endpoint**

---

## 🌍 Live Website

🔗 **URL:** https://sayali.cloud

---

## 🔐 Security Best Practices

- Use **IAM roles** instead of root account access  
- Grant **least privilege permissions**  
- Enable **S3 bucket versioning** (optional)

---

## 📌 Key Learnings

- Hosting static websites on **AWS S3**
- DNS configuration using **Amazon Route 53**
- Working with **S3 bucket policies**
- Real-world **cloud deployment**

---

## 📚 References

- AWS S3 Documentation  
- AWS Route 53 Documentation  
