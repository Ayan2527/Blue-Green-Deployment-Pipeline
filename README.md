<div align="center">

# Blue-Green Deployment Pipeline

**Push code to GitHub, and a fully automated pipeline builds, ships, verifies and goes live with zero downtime. If anything looks wrong, it rolls itself back.**

[![CI/CD](https://github.com/Ayan2527/Blue-Green-Deployment-Pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Ayan2527/Blue-Green-Deployment-Pipeline/actions/workflows/ci.yml)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?logo=slack&logoColor=white)

[How it works](#how-it-works) | [Pipeline](#the-pipeline) | [Quick start](#quick-start) | [Try it](#try-it-yourself) | [Troubleshooting](#troubleshooting) | [Roadmap](#roadmap)

</div>

---

## What is this?

Blue-green deployment keeps **two identical environments**. One serves real users (live), the other sits idle. A new release is deployed to the idle side, health-checked, and only then does traffic switch over. The old version stays running, so going back takes seconds.

This project builds that whole flow from scratch on a single Ubuntu VM, with no Kubernetes and no managed platform, using plain Docker, Nginx, Bash and GitHub Actions.

| | Blue | Green |
|---|---|---|
| Container | `blue` | `green` |
| Port | `8080` | `8081` |
| Role | live or idle, alternating | live or idle, alternating |

Nginx listens on port **80** and forwards to whichever side is live.

---

## How it works

```mermaid
flowchart LR
  Dev["Developer<br/>git push"] --> Repo["GitHub repo<br/>main"]
  Repo --> B

  subgraph GHA["GitHub Actions (ci.yml)"]
    B["build-and-push<br/>tag = commit SHA"] --> D["deploy"]
    D --> V["verify"]
    V -->|fails| R["rollback"]
    V --> N["notify"]
    R --> N
  end

  B -->|docker push| DH[("Docker Hub")]
  DH -->|docker pull| DS
  D -->|ssh| DS

  subgraph VM["Ubuntu VM"]
    DS["deploy.sh"] -->|run + health check| BL["blue :8080"]
    DS -->|switch upstream| NG["Nginx :80"]
    NG --> GR["green :8081"]
    NG -.-> BL
  end

  V -->|curl| NG
  R -->|ssh rollback.sh| NG
  N -->|webhook| SL["Slack #deployments"]
```

**Who does what**

| Component | Role |
|---|---|
| **GitHub Actions** | The factory. It builds the image, tags it, and tells the VM exactly what to deploy. |
| **Docker Hub** | The warehouse. It stores one image per commit, tagged with the full commit SHA. |
| **Ubuntu VM** | The shop. It pulls the image, runs the containers and switches traffic. |
| **Nginx** | The traffic switch. One config file decides which side is live. |
| **Slack** | The messenger. It reports success, failure or rollback for every run. |

---

## The pipeline

Every push that changes `Dockerfile`, `index.html` or `green/**` on `main` starts the workflow. You can also start it by hand with the **Run workflow** button.

| Job | What it does | If it fails |
|---|---|---|
| `build-and-push` | Builds the image, tags it with the commit SHA, pushes it to Docker Hub | Nothing is deployed |
| `deploy` | SSHes into the VM and runs `deploy.sh` with that exact tag | The old version stays live |
| `verify` | Checks the site from outside the VM with `curl` | Triggers `rollback` |
| `rollback` | Runs only if `verify` fails. Flips Nginx back to the previous side | Run stays red on purpose |
| `notify` | Always runs. Posts the result to Slack | Skipped quietly if no webhook is set |

<details>
<summary><b>Why does the SHA never get mixed up?</b></summary>

The build job publishes its own commit SHA as an output. The deploy job reads that value, so the image that was pushed and the image that is deployed always come from the same run. The VM never asks git or Docker Hub which tag is "latest".

Every image also carries the commit as a label, so you can prove where it came from:

```bash
docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}' ayan2502/blue-green-app:<tag>
```

Because the workflow has a `paths:` filter, commits that don't touch the app files never produce an image or a deploy.
</details>

<details>
<summary><b>How does the deploy decide which side to use?</b></summary>

`deploy.sh` reads the active port from the Nginx upstream file and picks the other side:

| Active now | New release goes to |
|---|---|
| Blue (`8080`) | Green (`8081`) |
| Green (`8081`) | Blue (`8080`) |

No one picks a color by hand.
</details>

<details>
<summary><b>What does <code>deploy.sh</code> do, step by step?</b></summary>

1. Detect the active side from `/etc/nginx/conf.d/blue-green-upstream.conf`.
2. Pull the requested image from Docker Hub.
3. Replace the idle container with the new image.
4. Health-check the new container directly on its port.
5. Back up the Nginx config, point the upstream to the new side, validate with `nginx -t`, and reload.
6. Health-check again through Nginx on port 80.
7. If steps 4, 5 or 6 fail, restore the previous configuration and exit with an error.

A bad image never receives traffic, because step 4 stops the script before Nginx is touched.
</details>

<details>
<summary><b>What does <code>rollback.sh</code> do?</b></summary>

It finds the live side, checks that the **other** side is healthy, and flips Nginx back to it. If the other side is unhealthy, it refuses to flip, so a rollback can never land on a dead container.
</details>

---

## Project structure

```text
blue-green-deployment-platform/
├── .github/
│   └── workflows/
│       └── ci.yml              # build, push, deploy, verify, rollback, notify
├── Dockerfile                  # nginx:alpine + index.html
├── index.html                  # the demo app
├── green/
│   ├── Dockerfile
│   └── index.html
└── scripts/
    ├── deploy.sh               # detect, pull, replace, health check, switch, verify
    ├── rollback.sh             # flip traffic back to the previous side
    ├── health_check.sh         # curl -f a URL, exit 0 or 1
    └── detect_active.sh        # print the active environment
```

---

## Quick start

### What you need

- An Ubuntu VM with Docker and Nginx installed
- A Docker Hub account and repository (`blue-green-app`)
- A GitHub repository with Actions enabled
- A Slack workspace (optional, for notifications)

### 1. Prepare Nginx on the VM

The upstream file holds the live port:

```nginx
# /etc/nginx/conf.d/blue-green-upstream.conf
upstream blue_green_backend {
    server 127.0.0.1:8080;
}
```

Your server block then uses `proxy_pass http://blue_green_backend;`. Switching traffic is one edit plus a graceful reload.

### 2. Clone the repo on the VM

```bash
git clone https://github.com/Ayan2527/Blue-Green-Deployment-Pipeline.git ~/blue-green-deployment-platform
```

### 3. Add the GitHub secrets

Go to **Settings, Secrets and variables, Actions** and add:

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub access token with Read and Write permission |
| `VM_HOST` | The VM's public IP or DNS name |
| `VM_USER` | The SSH user, for example `ubuntu` |
| `VM_SSH_KEY` | The full private key, from the BEGIN line to the END line |
| `SLACK_WEBHOOK_URL` | A Slack Incoming Webhook URL |

> **Never** commit tokens, keys or webhook URLs. They belong only in GitHub Secrets. A leaked webhook lets anyone post to your channel, so revoke and recreate it if that happens.

<details>
<summary><b>Setting up the Slack webhook</b></summary>

1. Create a channel such as `#deployments`.
2. Go to <https://api.slack.com/apps>, choose **Create New App**, then **From scratch**.
3. Open **Incoming Webhooks** and switch it on.
4. Click **Add New Webhook to Workspace**, pick the channel and click **Allow**.
5. Test it from a terminal:

   ```bash
   curl -X POST -H 'Content-type: application/json' --data '{"text":"Test"}' 'YOUR_WEBHOOK_URL'
   ```

   It should print `ok` and the message should appear in the channel.
6. Save the URL as the `SLACK_WEBHOOK_URL` secret.
</details>

### 4. Open the firewall

- Port **22** must be reachable by GitHub's runners for the SSH deploy.
- Port **80** must be reachable from the internet so the `verify` job can check the site.

---

## Try it yourself

**Ship a release.** Change the page and push:

```bash
sed -i 's/Version 5/Version 6/' index.html
git commit -am "Update page to version 6"
git push
```

Then open the **Actions** tab and watch the jobs go green. Slack gets a message, and the page now says Version 6.

**Check what is live** (on the VM):

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
curl -s http://127.0.0.1/ | grep Version
grep -oE '127\.0\.0\.1:[0-9]+' /etc/nginx/conf.d/blue-green-upstream.conf
```

**Deploy by hand:**

```bash
cd ~/blue-green-deployment-platform/scripts
bash deploy.sh ayan2502/blue-green-app:<full-sha>
```

**Roll back by hand:**

```bash
bash rollback.sh
```

---

## Safety nets

| Situation | What happens |
|---|---|
| New container fails its health check | `deploy.sh` stops before touching Nginx. The old version stays live. |
| Nginx rejects the new config | The previous config is restored and Nginx is not reloaded. |
| Site is unhealthy after the switch | The previous config is restored automatically. |
| Site is unreachable from outside | The `rollback` job flips traffic back to the previous side. |
| Two pushes arrive close together | The `concurrency` group queues them. Deploys never overlap. |
| The image tag does not exist | `docker pull` fails first and nothing is replaced. |

---

## Troubleshooting

<details>
<summary><code>ssh: no key found</code> in the deploy job</summary>

The `VM_SSH_KEY` secret does not contain a readable private key. Common causes: the secret name has a typo, the pasted text lost its `-----BEGIN` or `-----END` line, extra text from a terminal prompt was copied along with the key, or the key is in `.ppk` format. Re-copy the key with `cat` and save the secret again, then re-run the failed job.
</details>

<details>
<summary><code>push access denied</code> or <code>insufficient_scope</code> when pushing to Docker Hub</summary>

Check that the repository exists, that the token has Read and Write permission, and that you logged in with the same user that runs `docker push` (`sudo docker login` if you push with `sudo`).
</details>

<details>
<summary>The workflow did not start after my push</summary>

The `paths:` filter only starts the workflow when `Dockerfile`, `index.html` or `green/**` change. Changes to the workflow file or the scripts alone do not trigger it. Use the **Run workflow** button to start it manually.
</details>

<details>
<summary>The page still shows the old version right after a rollback</summary>

An Nginx reload is graceful, so an old worker can answer one more request. `rollback.sh` waits one second before its final check for this reason. Request the page again and it should be correct.
</details>

---

## Roadmap

- [x] Blue and green containers behind an Nginx reverse proxy
- [x] Automatic detection of the active environment
- [x] Deploy to the idle side with a health check before the switch
- [x] Automatic rollback in `deploy.sh`
- [x] Docker Hub integration with commit-SHA image tags
- [x] GitHub Actions: build, push and deploy in one workflow
- [x] Manual `rollback.sh`
- [x] External `verify` job and automatic `rollback` job
- [x] Slack notifications
- [ ] Demo of a failed deploy that never reaches users
- [ ] Bind container ports to `127.0.0.1` so only Nginx can reach them
- [ ] Keep the previous release running during a failed deploy
- [ ] Dedicated deploy key restricted to `deploy.sh`
- [ ] Manual rollback to a chosen SHA with `workflow_dispatch`
- [ ] Deployment history file on the VM
- [ ] Self-hosted runner for VMs that are not reachable from the internet

---

## What I learned

- Why blue-green gives instant rollback: the old version never stops running.
- How to make the commit SHA the single source of truth, from build to deploy.
- Why a green pipeline run is not proof of a healthy release, and why external verification matters.
- How to handle secrets properly, and what to do when one is exposed.
- How Nginx reloads work, including the short window where an old worker still answers.

---

<div align="center">

Built by **Ayan** as a hands-on DevOps project.

If you found this useful, a star on the repo is appreciated.

</div>
