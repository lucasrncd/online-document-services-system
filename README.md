# 📄 ODSS: Online Document Services System

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Google OAuth](https://img.shields.io/badge/Google_OAuth-4285F4?style=for-the-badge&logo=google&logoColor=white)

A full-stack, security-hardened web platform developed for the **Technological University of the Philippines – Manila (TUP Manila)** that digitizes official academic document requests, payment receipt verification, PDF generation, and real-time request tracking.

---

## 🚀 Overview

Traditional registrar workflows require students, alumni, and faculty to queue in person to submit forms, pay fees, and follow up on document status. **ODSS (Online Document Services System)** replaces manual paperwork with a centralized web portal where users can authenticate via Google OAuth, request official school documents, upload payment receipts for administrative verification, and receive automated email updates throughout processing[cite: 3].

---

## 🛡️ Security Posture & Defense-in-Depth

Engineered alongside a five-member team through structured vulnerability assessments and adversarial testing, raising the system's overall security posture from **20% to 85%** and passing **7 of 7 adversarial test cases** (SQL injection, stored XSS, unauthorized request manipulation, and malicious file uploads):

| Security Control | Implementation & Protection |
| :--- | :--- |
| **Password Security** | Strong **bcrypt** hashing for credential storage |
| **SQL Injection Defense** | Parameterized queries via **PDO / MySQLi prepared statements** |
| **File Upload Validation** | Strict server-side **MIME-type verification** to block malicious payloads |
| **XSS Mitigation** | Context-aware **HTML output encoding** across user-submitted fields |
| **Access Control (IDOR)** | **Session-bound authorization** checks preventing unauthorized record tampering |
| **Authentication Hardening** | **Brute-force login lockouts** and **Google OAuth** integration |
| **Abuse Prevention** | **24-hour request rate limiting** to mitigate spam and automated flooding |

---

## ✨ Key Features

- **Online Document Requests:** Supports digital submissions for official university records including transcripts, certificates, clearances, and diplomas.
- **Payment Receipt Verification:** Enables requesters to upload GCash and BDO e-receipts for centralized review and confirmation by registrar administrators.
- **Real-Time Status Tracking:** Provides transparent progress visibility across every stage (*Pending*, *In Progress*, *Ready for Claiming*, *Claimed*, and *Cancelled*).
- **Automated PDF & Email Workflows:** Dynamically generates formatted request slips/documents using **FPDF** and dispatches automated email notifications upon status updates.
- **Centralized Admin Dashboard:** Equips administrative personnel with tools to verify payment proofs, update request states, and maintain organized digital records[cite: 3].

---

## 🛠️ Tech Stack

- **Backend:** PHP, FPDF
- **Database:** MySQL (PDO / MySQLi)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Authentication & Security:** Google OAuth, bcrypt, Session-Based RBAC

---
- GitHub: [@lucasrncd](https://github.com/lucasrncd)  
- LinkedIn: [Luke Renacido](https://www.linkedin.com/in/luke-renacido/)  
- Email: lukerenacido@gmail.com
