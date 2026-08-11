# DevOps-Tools
# 🚀 DevOps Tools Guide

![DevOps](https://img.shields.io/badge/DevOps-Tools-blue)
![Git](https://img.shields.io/badge/Git-Version%20Control-orange)
![Docker](https://img.shields.io/badge/Docker-Containers-blue)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)
![AWS](https://img.shields.io/badge/AWS-Cloud%20Computing-orange)

> 📚 A beginner-friendly guide to five commonly used DevOps tools: Git, Docker, Jenkins, Kubernetes, and AWS.

---

## 📖 Introduction

DevOps is a software development and operations approach that helps teams build, test, deploy, and manage applications efficiently.

This repository provides a quick introduction to five important DevOps tools:

* 🔀 **Git** — Version control
* 🐳 **Docker** — Containerization
* ⚙️ **Jenkins** — Continuous Integration and Continuous Delivery
* ☸️ **Kubernetes** — Container orchestration
* ☁️ **AWS** — Cloud computing

---

## 🛠️ DevOps Tools Overview

| Tool       | Purpose                 | Official Website                     | Common Command      |
| ---------- | ----------------------- | ------------------------------------ | ------------------- |
| Git        | Version control         | [Git](https://git-scm.com/)          | `git status`        |
| Docker     | Containerization        | [Docker](https://www.docker.com/)    | `docker ps`         |
| Jenkins    | CI/CD automation        | [Jenkins](https://www.jenkins.io/)   | `jenkins --version` |
| Kubernetes | Container orchestration | [Kubernetes](https://kubernetes.io/) | `kubectl get pods`  |
| AWS        | Cloud computing         | [AWS](https://aws.amazon.com/)       | `aws --version`     |

---

# 🔀 Git

![Git Badge](https://img.shields.io/badge/Git-Version%20Control-F05032?logo=git\&logoColor=white)

## Purpose

**Git** is a distributed version control system used to track changes in source code and collaborate with other developers.

Git allows developers to:

* Track code changes
* Create branches
* Merge changes
* Work with other developers
* Maintain different versions of a project

## Official Website

[Visit the official Git website](https://git-scm.com/)

## Common Command

The following command displays the current state of a Git repository:

```bash
git status
```

The `git status` command shows modified, staged, and untracked files.

---

# 🐳 Docker

![Docker Badge](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker\&logoColor=white)

## Purpose

**Docker** is a containerization platform that packages an application together with its dependencies so it can run consistently across different environments.

Docker is commonly used for:

* Application deployment
* Development environments
* Microservices
* Testing
* Continuous Integration and Delivery

## Official Website

[Visit the official Docker website](https://www.docker.com/)

## Common Command

The following command lists running Docker containers:

```bash
docker ps
```

The `docker ps` command is useful for checking which containers are currently running.

---

# ⚙️ Jenkins

![Jenkins Badge](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins\&logoColor=white)

## Purpose

**Jenkins** is an automation server commonly used to implement Continuous Integration and Continuous Delivery/Deployment pipelines.

Jenkins can automate tasks such as:

* Building applications
* Running tests
* Deploying applications
* Running automated pipelines
* Integrating different development tools

## Official Website

[Visit the official Jenkins website](https://www.jenkins.io/)

## Common Command

A commonly used command for checking the Jenkins version is:

```bash
jenkins --version
```

This command displays the installed Jenkins version when the Jenkins command-line launcher is available.

---

# ☸️ Kubernetes

![Kubernetes Badge](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?logo=kubernetes\&logoColor=white)

## Purpose

**Kubernetes** is an open-source platform used to deploy, manage, and scale containerized applications.

Kubernetes can help with:

* Container orchestration
* Application scaling
* Service discovery
* Load balancing
* Rolling updates
* Self-healing workloads

## Official Website

[Visit the official Kubernetes website](https://kubernetes.io/)

## Common Command

The following command lists Pods in the current Kubernetes namespace:

```bash
kubectl get pods
```

The `kubectl` command-line tool is commonly used to interact with Kubernetes clusters.

---

# ☁️ AWS

![AWS Badge](https://img.shields.io/badge/AWS-Cloud%20Computing-FF9900?logo=amazonaws\&logoColor=white)

## Purpose

**Amazon Web Services (AWS)** is a cloud computing platform that provides services for computing, storage, databases, networking, security, monitoring, and many other workloads.

AWS is commonly used for:

* Hosting applications
* Cloud storage
* Databases
* Virtual machines
* Networking
* Serverless applications
* Scalable cloud infrastructure

## Official Website

[Visit the official AWS website](https://aws.amazon.com/)

## Common Command

The following command checks the installed AWS CLI version:

```bash
aws --version
```

The AWS Command Line Interface allows users to interact with AWS services from a terminal.

---

# 🔄 How These Tools Work Together

These tools can be used together in a typical DevOps workflow:

```text
Developer
    │
    ▼
   Git
    │
    ▼
 Jenkins
    │
    ▼
  Docker
    │
    ▼
Kubernetes
    │
    ▼
   AWS
```

For example:

1. A developer writes application code.
2. The code is stored and versioned using **Git**.
3. **Jenkins** automatically builds and tests the application.
4. **Docker** packages the application into a container.
5. **Kubernetes** deploys and manages the containers.
6. **AWS** provides cloud infrastructure where the application can run.

---

# 📋 Quick Reference

| Tool       | Category         | Command             | Main Use                        |
| ---------- | ---------------- | ------------------- | ------------------------------- |
| Git        | Version Control  | `git status`        | Track source code               |
| Docker     | Containerization | `docker ps`         | Manage containers               |
| Jenkins    | CI/CD            | `jenkins --version` | Automate builds and deployments |
| Kubernetes | Orchestration    | `kubectl get pods`  | Manage containers               |
| AWS        | Cloud            | `aws --version`     | Manage cloud services           |

---

## 🖼️ DevOps Workflow Image

![DevOps Workflow](https://img.shields.io/badge/DevOps-Workflow-blueviolet)

The workflow can be summarized as:

```text
Code → Build → Test → Containerize → Deploy → Monitor
```

---

# 📚 Useful Resources

* [Git Documentation](https://git-scm.com/doc)
* [Docker Documentation](https://docs.docker.com/)
* [Jenkins Documentation](https://www.jenkins.io/doc/)
* [Kubernetes Documentation](https://kubernetes.io/docs/)
* [AWS Documentation](https://docs.aws.amazon.com/)

---

## ✅ Learning Checklist

* [x] Learn Git basics
* [x] Understand Docker containers
* [x] Learn Jenkins CI/CD concepts
* [x] Understand Kubernetes basics
* [x] Explore AWS cloud services
* [x] Practice common commands
* [x] Understand how DevOps tools work together

---

> 💡 **Tip:** Start by learning Git and Docker, then move toward CI/CD, container orchestration, and cloud platforms.

---

# 🎯 Conclusion

Git, Docker, Jenkins, Kubernetes, and AWS are widely used technologies in modern DevOps workflows.

Understanding their individual purposes and how they work together provides a strong foundation for learning DevOps and cloud engineering.

**Happy Learning! 🚀**
