# DevOps Lifecycle Project

This project implements a CI/CD pipeline using Jenkins, Docker, GitHub, and Ansible.

## Steps Implemented
1. Provisioned 3 EC2 instances (Master, Test, Prod).
2. Installed Ansible on Master and configured slaves.
3. Created playbook to install Jenkins (Master) and Docker (Slaves).
4. Forked GitHub repo and added Dockerfile.
5. Configured Jenkins pipeline with jobs:
   - Job1: Build
   - Job2: Test
   - Job3: Prod
6. Automated deployment:
   - Commits to `develop` → Build & Test only
   - Commits to `master` → Build, Test & Deploy to Prod

## Usage
- Clone repo: `git clone https://github.com/<your-username>/DevOps_Project.git`
- Run Ansible playbook: `ansible-playbook play.yml`
- Jenkins will handle build/test/deploy automatically.

## 📂 Project Structure

DevOps_Project/
├── Dockerfile
├── Jenkinsfile
├── play.yml
├── master.sh
├── slave.sh
└── README.md
