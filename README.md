<div align="center">

# 🌐 Custom AWS VPC — Network Architecture

### Public/Private subnet design with isolated network segmentation

[![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/vpc/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 📌 Overview

A custom Virtual Private Cloud built entirely from scratch — no default VPC used. This project demonstrates the public/private subnet pattern found in real production architectures, where backend resources like databases stay fully isolated from direct internet access, reachable only through a controlled internet-facing layer.

---

## 🏗️ Architecture

![VPC Architecture Diagram](assets/architecture-diagram.svg)


```
my-custom-vpc (10.0.0.0/16)
│
├── public-subnet (10.0.1.0/24)
│   └── Route Table → 0.0.0.0/0 → Internet Gateway
│   └── Verified live with a test EC2 instance (public IP assigned)
│
└── private-subnet (10.0.2.0/24)
    └── No internet route — fully isolated
    └── Reserved for backend resources (e.g. RDS)
```
---

## 🧠 Why This Architecture

| Component | Purpose |
|---|---|
| **Custom VPC** | Full control over IP addressing and network isolation, instead of relying on the AWS default VPC |
| **Public Subnet** | Hosts internet-facing resources (web servers, load balancers) |
| **Private Subnet** | Hosts backend resources (databases) — never directly reachable from the internet |
| **Internet Gateway** | The single controlled path in/out of the VPC to the public internet |
| **Route Table** | Explicitly decides which subnet can reach the internet, and which cannot |

This mirrors the standard production pattern: **databases should never be publicly exposed.** Only the application layer talks to the internet; the application layer talks to the database internally, over the private network.

---

## ✅ Verification

A test EC2 instance was launched in the public subnet to confirm the network path end-to-end, then terminated afterward to avoid ongoing costs.

| Check | Result |
|---|---|
| Public IPv4 assigned | ✅ Confirmed |
| Private IPv4 within subnet range | ✅ Confirmed |
| Instance state | ✅ Running |

This confirmed the full chain — VPC → Subnet → Internet Gateway → Route Table — was correctly wired together.

> **Note on screenshots:** Console screenshots from the build process aren't included in this repo, as they contain AWS account identifiers. The diagram above represents the same architecture without exposing account-level details — a small but deliberate security practice.

---

## 💡 Key Concepts Demonstrated

- VPC and CIDR block design (`/16` VPC, `/24` subnets)
- Public vs. private subnet architecture
- Internet Gateway attachment and routing
- Route table configuration and explicit subnet associations
- Network isolation as a security boundary, not just a networking detail

---

## 🔮 Future Improvements

- [ ] Add a NAT Gateway so the private subnet can reach the internet outbound-only (e.g. for OS updates) without ever being publicly reachable
- [ ] Deploy an RDS instance into the private subnet to complete the pattern
- [ ] Recreate this exact architecture using Terraform (Infrastructure as Code)

---

## 👤 Author

**Abdul Muqsit Sayed**
CSE (AI/ML) Student | Cloud Computing Enthusiast
[GitHub](https://github.com/sayedabdulmuqsit) • [Portfolio](http://muqsit-portfolio-site.s3-website.eu-north-1.amazonaws.com)
