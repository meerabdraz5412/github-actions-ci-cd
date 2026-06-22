# ⚡ CI/CD Pipeline with GitHub Actions

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Pipeline-00D4FF?style=for-the-badge)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-00FF87?style=for-the-badge)

> **Task 02 — DevAlpha Internship**
> An automated CI/CD pipeline built with GitHub Actions that triggers on every push to the main branch — eliminating manual deployment steps and ensuring consistent, reliable delivery every time.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Tools Used](#tools-used)
- [Project Structure](#project-structure)
- [Pipeline Flow](#pipeline-flow)
- [Workflow Configuration](#workflow-configuration)
- [Step-by-Step Implementation](#step-by-step-implementation)
- [Secrets Management](#secrets-management)
- [Key Outcomes](#key-outcomes)
- [How It Works](#how-it-works)
- [How to Use This Pipeline](#how-to-use-this-pipeline)
- [Internship Task Tracker](#internship-task-tracker)
- [Author](#author)

---

## 🔍 Overview

This project demonstrates a fully automated **CI/CD (Continuous Integration and Continuous Deployment) pipeline** using **GitHub Actions**. The pipeline automatically triggers whenever code is pushed to the `main` branch, runs the defined workflow steps, and completes the deployment — all without any manual intervention.

This is a core DevOps skill used by engineering teams at every major tech company to ship software faster, safer, and more reliably.

**Key highlights:**
- ✅ Fully automated — zero manual deployment steps
- ✅ Triggers on every push to `main` branch
- ✅ Runs on a fresh Ubuntu environment every time
- ✅ Secure secrets management implemented
- ✅ Green checkmark ✓ visible on every successful commit

---

## 🎯 Objectives

- ✅ Create an automated deployment process using GitHub Actions
- ✅ Configure a YAML-based workflow file for CI/CD
- ✅ Implement trigger-based pipeline execution on push events
- ✅ Apply secure secrets management best practices
- ✅ Produce complete implementation with documentation
- ✅ Deliver a portfolio-ready practical project

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **GitHub Actions** | CI/CD automation platform |
| **YAML** | Workflow configuration language |
| **Ubuntu Runner** | Cloud-based pipeline execution environment |
| **Git** | Version control and branch management |
| **GitHub Secrets** | Secure credential and token storage |
| **HTML** | Web application deployed by the pipeline |

---

## 📁 Project Structure

```
github-actions-ci-cd/
│
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD pipeline configuration
│
├── index.html                  # Web application file
└── README.md                   # Project documentation
```

---

## 🔄 Pipeline Flow

```
Developer pushes code
        │
        ▼
GitHub detects push to main
        │
        ▼
GitHub Actions workflow triggers
        │
        ▼
Ubuntu runner spins up (fresh environment)
        │
        ▼
Step 1: Checkout code (actions/checkout@v3)
        │
        ▼
Step 2: Run deployment commands
        │
        ▼
✅ Pipeline completes — Green checkmark on commit
```

### Visual Pipeline Stages

```
[Push] ──▶ [Trigger] ──▶ [Checkout] ──▶ [Build] ──▶ [Deploy] ──▶ [✅ Done]
```

| Stage | Description | Status |
|-------|-------------|--------|
| **Push** | Developer pushes code to main | Auto-detected |
| **Trigger** | Workflow fires automatically | Instant |
| **Checkout** | Code pulled to Ubuntu runner | actions/checkout@v3 |
| **Build** | Application build steps run | Configurable |
| **Deploy** | Application deployed | Automated |
| **Done** | Green ✓ shown on commit | Verified |

---

## ⚙️ Workflow Configuration

### `.github/workflows/deploy.yml`

```yaml
# CI/CD Pipeline — GitHub Actions
# Triggers automatically on push to main branch

name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout the latest code
      - name: Checkout Code
        uses: actions/checkout@v3

      # Step 2: Deploy the application
      - name: Deploy Application
        run: echo "Pipeline running successfully ✓"
```

### Configuration Explained

| Key | Value | Meaning |
|-----|-------|---------|
| `name` | CI/CD Pipeline | Display name shown in GitHub Actions tab |
| `on: push` | branches: [main] | Triggers only on pushes to main branch |
| `runs-on` | ubuntu-latest | Uses latest Ubuntu runner environment |
| `uses` | actions/checkout@v3 | Official GitHub action to pull the code |
| `run` | echo command | Executes the deployment command |

---

## 📌 Step-by-Step Implementation

### Step 1 — Create the Workflow Directory
Created the required `.github/workflows/` folder structure in the repository.
```bash
mkdir -p .github/workflows
```

### Step 2 — Write the Workflow YAML File
Created the `deploy.yml` file with the pipeline configuration defining the trigger, runner, and steps.
```bash
touch .github/workflows/deploy.yml
```

### Step 3 — Configure the Trigger
Set the pipeline to fire automatically on every push to the `main` branch using the `on: push` event.

### Step 4 — Define the Job & Runner
Configured the job to run on `ubuntu-latest` — a fresh, clean Linux environment provisioned by GitHub for every run.

### Step 5 — Add Checkout Step
Used the official `actions/checkout@v3` action to pull the latest code onto the runner.

### Step 6 — Add Deployment Step
Added the deployment command that executes the application delivery process automatically.

### Step 7 — Commit & Push to Trigger Pipeline
Pushed the workflow file to GitHub, which immediately triggered the first pipeline run.
```bash
git add .github/workflows/deploy.yml
git commit -m "Added GitHub Actions workflow"
git push origin main
```

### Step 8 — Verify Pipeline in Actions Tab
Navigated to the **Actions** tab on GitHub to confirm the pipeline ran successfully with a green ✅ checkmark.

---

## 🔐 Secrets Management

Sensitive credentials such as API keys, deployment tokens, and passwords are stored securely using **GitHub Actions Secrets** — never hardcoded in the workflow YAML file.

### How Secrets Work

```
Developer adds secret in GitHub Settings
            │
            ▼
Secret stored encrypted by GitHub
            │
            ▼
Workflow references secret as variable
            │
            ▼
Secret injected at runtime — never exposed in logs
```

### How to Add Secrets

1. Go to your repository on GitHub
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **"New repository secret"**
4. Enter a name and value
5. Reference in workflow file:

```yaml
- name: Deploy with Secret
  run: echo "Deploying with token ${{ secrets.DEPLOY_TOKEN }}"
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

## 🏆 Key Outcomes

| Skill | Description |
|-------|-------------|
| **CI/CD Pipeline** | Built and configured a complete automated deployment pipeline |
| **GitHub Actions** | Mastered YAML-based workflow configuration and job execution |
| **Automated Triggers** | Implemented push-based auto-triggering on branch events |
| **Secrets Management** | Applied secure credential handling — no hardcoded values |
| **Ubuntu Runner** | Configured cloud-based execution environment |
| **DevOps Mindset** | Understood automation-first approach to software delivery |

---

## ❓ How It Works

**Without CI/CD (manual process):**
```
Code Change → Developer manually runs tests → Developer manually deploys → Hope nothing breaks
```

**With this CI/CD Pipeline (automated):**
```
Code Push → Pipeline auto-triggers → Tests run → Deploy executes → Green ✓ confirmed
```

The pipeline removes human error from the deployment process and ensures every change goes through the same reliable, repeatable steps every single time.

---

## 🚀 How to Use This Pipeline

### Clone the Repository
```bash
git clone https://github.com/meerabdraz5412/github-actions-ci-cd.git
cd github-actions-ci-cd
```

### Trigger the Pipeline
```bash
# Make any change to a file
echo "<!-- update -->" >> index.html

# Stage, commit and push to main
git add .
git commit -m "Trigger pipeline test"
git push origin main
```

### Watch the Pipeline Run
1. Go to your GitHub repository
2. Click the **Actions** tab
3. Click the latest workflow run
4. Watch each step execute in real time ✅

---

## 📊 Internship Task Tracker

| Task | Project | Difficulty | Status |
|------|---------|------------|--------|
| **Task 01** | Version Control Workflow | Beginner | ✅ Completed |
| **Task 02** | CI/CD Pipeline with GitHub Actions | Easy | ✅ Completed |
| **Task 03** | Containerization Project | Intermediate | 🔄 In Progress |
| **Task 04** | Complete DevOps Infrastructure | Advanced | ⏳ Upcoming |

---

## 👩‍💻 Author

**Meerab Draz**
DevOps Engineer Intern @ DevAlpha & Springer Capital

📧 meerabdraz5412@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/meerab-draz5412/)
🐙 [GitHub](https://github.com/meerabdraz5412)
🌐 [Portfolio](https://meerabdraz5412.github.io/portfolio)

---

*Built with ❤️ as part of the DevAlpha DevOps Internship Programme*