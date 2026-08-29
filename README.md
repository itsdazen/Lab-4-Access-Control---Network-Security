# IKB42603 Lab 4 – Access Control & Network Security

---

## 📌 Project Overview

This repository contains the work completed for **IKB42603 Cloud Computing Security Essentials – Lab 4: Access Control & Network Security**.

The laboratory demonstrates how access control and network security mechanisms can be implemented to protect cloud-based and containerized environments.

The lab focuses on authentication, authorization, multi-factor authentication (MFA), role-based access control (RBAC), network segmentation, firewall rules, and container hardening using Docker and Kubernetes.

The practical activities demonstrate how security controls can reduce unauthorized access, limit network exposure, and reduce the attack surface of containerized applications.

---

## 🎯 Objectives

The main objectives of this laboratory are:

- Distinguish between authentication and authorization
- Implement password-based authentication for a web service
- Implement and validate Multi-Factor Authentication (MFA) using TOTP
- Configure Role-Based Access Control (RBAC) in Kubernetes
- Enforce least-privilege authorization
- Implement network segmentation using Docker networks
- Configure default-deny firewall rules
- Harden containers using security best practices
- Run vulnerability scanning against a container image
- Understand how access control and network security reduce security risks

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Docker | Container runtime and network isolation |
| Kubernetes | Container orchestration and access control |
| kind | Local Kubernetes cluster creation |
| kubectl | Kubernetes cluster administration |
| Nginx | Web service and authentication testing |
| Redis | Database/service used for network segmentation |
| Alpine Linux | Lightweight container environment |
| oathtool | TOTP/MFA code generation and validation |
| Trivy | Container image vulnerability scanning |
| iptables | Firewall rule configuration |

---

## 🧪 Lab Environment

The laboratory consists of two main sessions:

### Session A – Authentication & Authorization

The first session focuses on controlling **WHO can access a service and WHAT they are allowed to do**.

```text
Session A
│
├── Task 1 – Password-Protected Service
│   └── HTTP Basic Authentication
│
├── Task 2 – Multi-Factor Authentication
│   └── TOTP Verification
│
└── Task 3 – Kubernetes RBAC
    └── Developer Role & Permission Enforcement
```
---
```
Session B
│
├── Task 4 – Network Segmentation
│   ├── Frontend Network
│   ├── Backend Network
│   └── Database Network Access
│
├── Task 5 – Firewall Rules
│   └── Default-Deny + Explicit Allow
│
└── Task 6 – Container Hardening
    ├── Non-Root User
    ├── Read-Only Filesystem
    ├── Dropped Capabilities
    ├── No-New-Privileges
    └── Trivy Vulnerability Scan
