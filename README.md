
# XccessProduct — Modern Essentials

**XccessProduct** is a modern, responsive e-commerce website designed to bring together useful, stylish, and everyday products in one place.

The website features a clean editorial design, attractive product categories, interactive shopping bag, product search, and filtering functionality.
## 🏗️ Architecture Diagram
<img width="1536" height="1024" alt="AWS S3 Website Deployment Architecture" src="https://github.com/user-attachments/assets/2e930c15-cc3d-42f5-8bfb-a83ccb15c630" />


**Architecture flow:**

```mermaid
flowchart LR
    A["👤 User"] --> B["🌐 Browser"]
    B --> C["☁️ Amazon S3"]
    C --> D["🛍️ XccessProduct Website"]
```




## 🌐 Live Website

**Visit XccessProduct:**  
http://xccessproduct.s3-website-us-east-1.amazonaws.com

## 🖥️ Website Preview

XccessProduct offers a thoughtfully designed shopping experience with a modern layout, elegant typography, and a minimal color palette.

<img width="1917" height="990" alt="Screenshot 2026-12-29 100654" src="https://github.com/user-attachments/assets/f0b2928a-7d0f-4f15-b37f-a09ce43ebbb2" />

<img width="1917" height="912" alt="Screenshot 2026-12-29 100707" src="https://github.com/user-attachments/assets/49245eb8-43c1-4250-acba-e6f4eddf8e38" />


<img width="1917" height="903" alt="Screenshot 2026-12-29 100718" src="https://github.com/user-attachments/assets/16c37b2c-f9a5-4763-9e74-dda2bcd5e1d4" />

<img width="1916" height="910" alt="Screenshot 2026-12-29 100731" src="https://github.com/user-attachments/assets/9e03e53d-d212-414d-8c37-54c155b6b6c7" />


<img width="1917" height="916" alt="Screenshot 2026-12-29 100747" src="https://github.com/user-attachments/assets/d692f049-d830-4b82-a961-012be38a713b" />

<img width="1917" height="917" alt="Screenshot 2026-12-29 100757" src="https://github.com/user-attachments/assets/13788a0c-8001-43bb-9e7d-3a2d2798b4cb" />


## ✨ Website Features

- Modern and clean user interface
- Responsive design for desktop, tablet, and mobile
- Six product categories
- Product search functionality
- Category-based product filtering
- Product sorting by price
- Interactive shopping bag
- Add and remove products
- Increase and decrease product quantities
- Automatic subtotal calculation
- Demo checkout functionality
- Newsletter subscription interface
- Mobile navigation menu

## 🛍️ Product Categories

| Category | Description |
|---|---|
| Tech & Gadgets | Smart ideas and useful technology |
| Home & Living | Everyday home essentials |
| Style & Accessories | Fashion and lifestyle accessories |
| Beauty & Wellness | Personal care and wellness products |
| Sports & Outdoors | Sports and outdoor essentials |
| Books & Creativity | Books and creative products |

## 🛠️ Technologies Used

- **HTML5** – Website structure
- **CSS3** – Styling, layouts, and responsive design
- **JavaScript** – Interactive website functionality
- **Google Fonts** – Typography
- **Unsplash** – Product and background images
- **Amazon S3** – Static website hosting

## 📂 Project Structure

```text
XccessProduct/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## ☁️ AWS Deployment Details

The XccessProduct website is deployed using **Amazon S3 Static Website Hosting**.

**AWS Configuration:**

| Configuration | Details |
|---|---|
| AWS Service | Amazon S3 |
| Bucket Name | xccessproduct |
| Region | US East (N. Virginia) |
| Region Code | us-east-1 |
| Hosting Type | Static Website Hosting |
| Index Document | index.html |
| Access | Public Read |
| Website Endpoint | http://xccessproduct.s3-website-us-east-1.amazonaws.com |

### AWS Deployment Steps

1. Created an S3 bucket named `xccessproduct`.
2. Uploaded the website files (`index.html`, `style.css`, and `script.js`).
3. Enabled Static Website Hosting.
4. Configured `index.html` as the index document.
5. Disabled Block Public Access for the bucket to allow public website access.
6. Added a bucket policy to allow public read access.
7. Accessed the deployed website using the S3 static website endpoint.

### S3 Bucket Policy

The following bucket policy allows public read access to objects inside the `xccessproduct` bucket.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::xccessproduct/*"
        }
    ]
}
```

**Policy Explanation:**

- `Version`: Specifies the IAM policy language version.
- `Effect`: Allows the specified action.
- `Principal`: `*` means any user can access the objects.
- `Action`: `s3:GetObject` allows users to read/download objects.
- `Resource`: Applies the permission to all objects inside the `xccessproduct` bucket.

**Note:** This policy makes the bucket objects publicly readable. Use it only when public access is intended.

## 🎯 Project Objective

The objective of this project was to develop a modern e-commerce website and gain practical experience in frontend development, AWS S3 configuration, static website hosting, and cloud deployment.

## 👨‍💻 Developed By

**Shubham Dahake**

**Live Project:** http://xccessproduct.s3-website-us-east-1.amazonaws.com

---

*XccessProduct — Everyday essentials. Unexpected discoveries.*
