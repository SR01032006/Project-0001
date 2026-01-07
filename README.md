# QuickServe CI/CD Case Study  
## The Never-Ending Deployment Loop

### 📌 Overview
QuickServe is an online food delivery application deployed using Docker and a CI/CD pipeline. During deployments, the pipeline frequently failed with errors such as **“Environment variable not found”** and **“Port already in use”**. In some cases, older containers continued running even after new deployments, leading to inconsistent versions in production.

This case study explains what went wrong and how proper containerization, environment variable handling, and CI/CD configuration can solve these issues.

---

## ❌ Problems Observed

### 1. Environment Variable Errors
- Environment variables were available locally but missing in CI/CD or production.
- `.env` files were not injected during cloud deployment.
- Secrets were not managed centrally.

### 2. Port Already in Use
- Old containers were not stopped before starting new ones.
- Multiple containers tried to bind to the same application port.

### 3. Old Containers Still Running
- No automated container replacement strategy.
- Manual `docker run` commands caused leftover containers.
- No version control for deployed images.

---

## 🧠 Root Cause Analysis
The deployment pipeline did not maintain a proper **chain of trust** between stages:

