# 🚀 n8n SmartATS — AI Resume Builder

> 🤖 An AI-powered ATS resume automation workflow built with **n8n + OpenAI** that transforms candidate information and a target job description into a professional, job-tailored resume.

---

## 📌 Overview

**SmartATS — AI Resume Builder** is an AI-powered automation project designed to simplify and automate the resume creation process.

Instead of manually analyzing a job description, rewriting resume content, formatting the resume, converting it to PDF, uploading it to cloud storage, and sending confirmation emails, SmartATS connects these steps into a single automated workflow.

The system uses **ONE SINGLE FORM** to collect both candidate information and target job details.

### 🎯 Main Goal

Create a professional, ATS-friendly resume tailored to a specific target role while keeping the candidate's information truthful and relevant.

---

## ✨ Key Features

### 📝 One Single Form

The candidate provides all required information through one form:

- 👤 Full Name
- 📧 Email
- 📱 Phone Number
- 📍 Location
- 🎯 Career Category
- 💼 Target Role
- 🏢 Target Company
- 📋 Job Description
- 🔗 LinkedIn URL
- 💻 GitHub URL
- 🌐 Portfolio URL
- 📝 Professional Summary
- 🛠️ Technical Skills
- 🤝 Soft Skills
- 👨‍💼 Leadership / Positions of Responsibility
- 🏆 Achievements / Awards
- 🎓 Education
- 🚀 Projects
- 💼 Experience / Internship
- 📜 Certifications

---

## ⚙️ Workflow

```text
📝 ONE SINGLE FORM
        ↓
🔍 Validate & Prepare Input
        ↓
🤖 OpenAI Job & Resume Analysis
        ↓
🎯 Job-Tailored ATS Resume
        ↓
📄 Generate Resume HTML
        ↓
📑 Convert HTML → PDF
        ↓
☁️ Upload to Google Drive
        ↓
📧 Send Confirmation Email
        ↓
✅ Final Result
