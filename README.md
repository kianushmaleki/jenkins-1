# 🚀 Simple CI/CD Practice: GitHub & Jenkins

This project is a hands-on exercise designed to demonstrate a basic **Continuous Integration (CI)** pipeline. It connects a GitHub repository to a Jenkins automation server to automate the "Build" and "Test" phases of software development.

---

## 🛠 Tech Stack
* **Version Control:** GitHub
* **Automation Server:** Jenkins
* **Environment:** Node.js / Python / Java (Edit this to match your code)
* **Webhooks:** For automatic build triggers

---

## 🏗 Pipeline Architecture
1. **Code Push:** A developer pushes code to the `main` branch.
2. **Webhook Trigger:** GitHub notifies Jenkins of the new changes.
3. **Jenkins Job:** * **Pull:** Jenkins clones the latest code.
    * **Build:** Installs dependencies.
    * **Test:** Runs unit tests to ensure stability.
4. **Feedback:** Jenkins reports a "Success" or "Failure" status back to GitHub.

---

## 🚀 Setup Instructions

### 1. Prerequisites
* Jenkins installed (locally or on a server).
* GitHub account and a repository.
* "GitHub Integration" plugin installed in Jenkins.

### 2. Jenkins Configuration
1. Create a new **Freestyle Project** or **Pipeline**.
2. Under **Source Code Management**, select Git and paste this repository URL.
3. Under **Build Triggers**, check "GitHub hook trigger for GITScm polling."
4. Add a **Build Step** (e.g., `npm install` or `python -m unittest`).

### 3. GitHub Webhook Setup
1. Go to your GitHub Repo **Settings** > **Webhooks**.
2. Add a webhook with the Payload URL: `http://<your-jenkins-ip>:8080/github-webhook/`.
3. Set Content type to `application/json`.

---
Hello This is a test #6 > test branching!
---

## 📈 Learning Objectives
* [x] Configure Jenkins to pull code from a remote repository.
* [x] Set up automated triggers via Webhooks.
* [x] Understand the feedback loop between CI tools
