# CI/CD Pipeline Demo 🚀

## Overview
A complete CI/CD pipeline using GitHub Actions and Docker for a Node.js application.

## Pipeline Flow
Code Push → GitHub Actions Triggered → Install & Test → Docker Build → Deploy ✅

## Pipeline Stages
| Stage | Tool | Description |
|-------|------|-------------|
| Build | Node.js 18 | Install dependencies |
| Test | Node.js | Run automated tests |
| Docker Build | Docker | Create container image |
| Health Check | curl | Verify app is running |

## How to Run Locally
```bash
npm install
npm start
```
Visit: http://localhost:3000

## Docker
```bash
docker build -t cicd-demo .
docker run -p 3000:3000 cicd-demo
```

## Tech Stack
- Node.js + Express
- Docker
- GitHub Actions (CI/CD)
  
