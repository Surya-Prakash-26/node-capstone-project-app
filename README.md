**🚀 Node.js DevOps Capstone Project**

**End-to-End CI/CD Pipeline with Monitoring & Automation**

📌**Project Overview**

This project demonstrates a complete DevOps lifecycle for a Node.js application using modern DevOps tools and cloud infrastructure.
It covers source control, CI/CD automation, containerization, cloud deployment, monitoring, alerting, and maintenance automation.

The goal of this capstone is to build a production-ready DevOps workflow from scratch.

🧩 Application Details

Application Type: Node.js Web Application

Port: 3000

Response:

Node.js Capstone App is running successfully!

🏗 Architecture Overview

Flow:

Developer → GitHub → Jenkins → Docker → Docker Hub → AWS EC2 → Monitoring (Prometheus + Grafana)

High-Level Architecture

Code pushed to GitHub triggers Jenkins pipeline

Jenkins builds Docker image and pushes it to Docker Hub

EC2 pulls the image and runs the container

Prometheus scrapes metrics from EC2 & Node Exporter

Grafana visualizes metrics and alerts

📷 Architecture diagram included in project report

🛠 Tools & Technologies Used
Category	Tools
Version Control	Git, GitHub
CI/CD	Jenkins
Containerization	Docker
Cloud	AWS EC2
Monitoring	Prometheus, Grafana
System Metrics	Node Exporter
Automation	Shell Script, Cron Jobs
OS	Ubuntu Linux
📂 Project Structure
node-capstone-app/
│
├── app.js
├── package.json
├── Dockerfile
├── Jenkinsfile
├── README.md
└── scripts/
    ├── backup.sh
    └── cleanup.sh

🔁 CI/CD Pipeline Stages (Jenkins)
1️⃣ Code Checkout

Jenkins pulls latest code from GitHub repository

2️⃣ Build

Node.js dependencies installed

Application validated

3️⃣ Docker Image Build

Docker image created using Dockerfile

4️⃣ Push to Docker Hub

Image pushed securely using Jenkins credentials

5️⃣ Deploy to AWS EC2

Old container stopped and removed

New container started from latest image

🐳 Docker Details
Docker Build
docker build -t <docker-username>/node-capstone-app:1.0 .

Docker Run
docker run -d -p 3000:3000 --name capstone-app <docker-username>/node-capstone-app:1.0

☁ AWS Deployment

Service: EC2

OS: Ubuntu

Access: Public IP

Application Access
http://<EC2-PUBLIC-IP>:3000

📊 Monitoring & Observability
Prometheus

Scrapes metrics from:

Node.js application

Node Exporter (system metrics)

Node Exporter

CPU usage

Memory usage

Disk usage

Network statistics

Grafana

Dashboards for:

EC2 system health

Application performance

Alert rules configured for high CPU / memory usage

🔔 Alerting (Optional – High Value)

Prometheus alert rules trigger when thresholds exceed

Alerts visualized in Grafana

Improves reliability and proactive monitoring

🗂 Automation: Backup & Log Cleanup
Backup Script

Shell script to back up logs/app data

Scheduled via cron job

Cron Job Example
0 2 * * * /home/ubuntu/scripts/backup.sh

Cleanup Script

Automatically deletes old log files

Reduces disk usage

📸 Screenshots Included

Jenkins pipeline execution

Docker image in Docker Hub

Running container on EC2

Prometheus targets page

Grafana dashboards

Application running in browser

⚠ Challenges & Learnings
Challenges Faced

Jenkins credentials configuration

Docker Hub authentication issues

Prometheus service configuration errors

GPG key issues in apt repositories

Learnings

Real-world CI/CD troubleshooting

Secure credential management

Monitoring production systems

Cloud-based DevOps workflows

▶ Setup Instructions (Local)
git clone <repository-url>
cd node-capstone-app
npm install
node app.js

🏁 Final Outcome

✔ Fully automated CI/CD pipeline
✔ Containerized application
✔ Cloud deployment on AWS
✔ Monitoring & alerting enabled
✔ Backup & cleanup automation
✔ Production-ready DevOps project

👨‍💻 Author

Surya Prakash L
DevOps | Cloud | CI/CD | Monitoring
