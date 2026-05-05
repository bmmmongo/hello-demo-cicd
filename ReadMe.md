# Hello Demo CI/CD Setup Guide

This repository contains everything needed to spin up a fully automated Jenkins CI/CD pipeline for the [hello-demo](https://github.com/Quashed/hello-demo) Spring Boot application on your local machine using Docker.

---

## How It Works

```
Push to brandon-branch on GitHub
        ↓
GitHub sends webhook to ngrok public URL
        ↓
ngrok tunnels it to Jenkins on localhost:8080
        ↓
Jenkins triggers the pipeline automatically
        ↓
Jenkins clones the repo, builds the jar, builds Docker image
        ↓
App is running at http://localhost:8081 ✅
```

---

## Project Structure

```
hello-demo-cicd/
├── docker-compose.yml            - Defines Jenkins and app services
├── Dockerfile.jenkins            - Custom Jenkins image with Docker CLI + plugins
├── plugins.txt                   - Jenkins plugins to install
├── casc.yml                      - Jenkins Configuration as Code (JCasC)
├── .env                          - Your credentials (never committed to Git)
├── .env.example                  - Template for .env file
├── .dockerignore                 - Files excluded from Docker build context
├── .gitignore                    - Files excluded from Git
└── init.groovy.d/
    └── fix-docker-socket.groovy  - Fixes Docker socket permissions on startup
```

---

## Prerequisites

Make sure the following are installed before starting:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)
- [ngrok](https://ngrok.com/download)

Verify Docker is installed:
```powershell
docker --version
docker compose version
```

---

## Step 1: Clone This Repository

```powershell
git clone <your-cicd-repo-url>
cd hello-demo-cicd
```

---

## Step 2: Create Your `.env` File

The `.env` file stores your credentials. It is never committed to Git.

Copy the example file:
```powershell
cp .env.example .env
```

Open `.env` and fill in your values:
```env
JENKINS_ADMIN_ID=admin
JENKINS_ADMIN_PASSWORD=yourpasswordhere
JENKINS_NGROK_URL=https://your-ngrok-url-here.ngrok-free.dev
```

> ⚠️ Never commit the `.env` file to Git.

---

## Step 3: Set Up ngrok

ngrok creates a temporary public URL so GitHub can send webhooks to your local Jenkins.

### 3a. Sign up and authenticate
1. Create a free account at [https://ngrok.com](https://ngrok.com)
2. Get your auth token from the ngrok dashboard
3. Run:
```powershell
ngrok config add-authtoken <your-token>
```

### 3b. Start the tunnel (in a separate terminal — keep it running)
```powershell
ngrok http 8080
```

You will see output like:
```
Forwarding  https://abc123.ngrok-free.dev -> http://localhost:8080
```

### 3c. Copy the Forwarding URL and update your `.env`
```env
JENKINS_NGROK_URL=https://abc123.ngrok-free.dev
```

> ⚠️ Every time ngrok restarts it gives you a new URL on the free plan.
> When that happens update `JENKINS_NGROK_URL` in your `.env` and re-add the webhook on GitHub.

---

## Step 4: Add Webhook on GitHub

1. Go to [https://github.com/Quashed/hello-demo](https://github.com/Quashed/hello-demo)
2. Click **Settings → Webhooks → Add webhook**
3. Fill in:

| Field | Value |
|-------|-------|
| Payload URL | `https://your-ngrok-url.ngrok-free.dev/github-webhook/` |
| Content type | `application/json` |
| Which events | `Just the push event` |
| Active | ✅ ticked |

4. Click **Add webhook**

---

## Step 5: Build the Jenkins Image

```powershell
docker build --no-cache -t my-jenkins -f Dockerfile.jenkins .
```

This builds a custom Jenkins image with:
- Docker CLI installed
- All required plugins pre-installed
- Jenkins configuration pre-loaded from `casc.yml`
- Setup wizard skipped

---

## Step 6: Start Jenkins

```powershell
docker compose up -d jenkins
```

---

## Step 7: Fix Docker Socket Permissions

```powershell
docker exec -it --user root jenkins chmod 666 /var/run/docker.sock
```

> ⚠️ This needs to be run each time the Jenkins container is restarted.

---

## Step 8: Access Jenkins

Open your browser and go to:
```
http://localhost:8080
```

Log in with the credentials from your `.env` file.

The **hello-demo** pipeline is already created and ready to run.

---

## Step 9: Test the Pipeline

### First Time Setup Note
After starting Jenkins for the first time, manually trigger
the pipeline once by clicking Build Now. All subsequent pushes
to brandon-branch will trigger automatically via webhook.

Push a commit to `brandon-branch` on the hello-demo repo:
```powershell
git commit -m "test pipeline trigger" --allow-empty
git push origin brandon-branch
```

Jenkins should trigger the pipeline automatically within seconds.

---

## Step 10: Access the Application

Once the pipeline finishes successfully:
```
http://localhost:8081
```

---

## Useful Commands

```powershell
# Rebuild Jenkins image after config changes
docker build --no-cache -t my-jenkins -f Dockerfile.jenkins .

# Start Jenkins
docker compose up -d jenkins

# Start the app (after pipeline has run at least once)
docker compose up -d hello-demo

# Stop everything
docker compose down

# View Jenkins logs
docker logs jenkins

# Fix Docker socket permissions
docker exec -it --user root jenkins chmod 666 /var/run/docker.sock

# Start fresh (removes all data)
docker compose down -v
docker volume rm hello-demo-cicd_jenkins_home
docker build --no-cache -t my-jenkins -f Dockerfile.jenkins .
docker compose up -d jenkins
```

---

## Troubleshooting

### Jenkins container starts then immediately stops
Check the logs:
```powershell
docker logs jenkins
```

If you see `UnknownAttributesException: jenkins: Invalid configuration elements : unclassified` — the old volume has a stale `casc.yml`. Fix it:
```powershell
docker compose down -v
docker volume rm hello-demo-cicd_jenkins_home
docker compose up -d jenkins
```

### Pipeline fails with `docker: not found`
Fix the Docker socket permissions:
```powershell
docker exec -it --user root jenkins chmod 666 /var/run/docker.sock
docker restart jenkins
```

### Webhook not triggering the pipeline
- Make sure ngrok is still running in a separate terminal
- Check GitHub: **Settings → Webhooks** — look for a green tick ✅ next to the webhook
- If the ngrok URL changed, update `.env` and the GitHub webhook URL

### App not accessible at `http://localhost:8081`
The `hello-demo` Docker image only exists after the pipeline has run at least once. Run the pipeline first, then:
```powershell
docker compose up -d hello-demo
```

### Port 8080 already in use
Another container is using port 8080. Find and stop it:
```powershell
docker ps | Select-String "8080"
docker stop <container-name>
```

---

## Port Reference

| Port | Service |
|------|---------|
| 8080 | Jenkins |
| 8081 | Hello Demo App |
| 50000 | Jenkins Agent |

---

## Notes

- Jenkins configuration is persisted in a Docker volume (`jenkins_home`) — your setup survives container restarts
- The `.env` file must be created manually on each new machine — it is intentionally excluded from Git
- ngrok free tier gives a new URL on every restart — update `.env` and the GitHub webhook each time
- The `hello-demo` Docker image is built by the Jenkins pipeline — it does not exist until the pipeline runs at least once