# 🌐 Nginx Application Server - Cloud Demo

This project demonstrates how to build, containerize, and deploy a simple Nginx-based application server.  
It covers Docker, Kubernetes, and CI/CD pipeline automation.

---

## 📑 Project Overview

The application is a simple Nginx web server that serves a static HTML page:

> Hello everyone! Welcome to Cloud! [Feel free to build your own Docker Image]

This repository contains:
- **HTML page** (frontend)
- **Nginx configuration**
- **Dockerfile** for containerizing the app
- **Kubernetes manifests** (Deployment + Service)
- **Ansible playbook** to fetch deployed endpoint content
- Example **CI/CD pipeline configuration**

---

## Project Structure

```plaintext
nginx-app-server/
│
├── nginx/
│   ├── html/
│   │   └── index.html
│   └── conf.d/
│       └── default.conf
│
├── k8s/
│   ├── nginx-deployment.yaml
│   └── services.yaml
│
├── ansible/
│   └── playbook.yaml
│
├── .github/workflows/
│   └── ci-cd-pipeline.yaml   # (Optional GitHub Actions Pipeline)
│
└── Dockerfile
