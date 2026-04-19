# 🚀 CI/CD Deployment to VPS with GitHub Actions + Docker + Optional Nginx

---

## 📁 Project Structure You'll Need

```
your-project/
├── .github/
│   └── workflows/
│       └── deploy.yml        # CI/CD pipeline
├── docker-compose.prod.yml   # Production compose file
├── Dockerfile                # Your existing Dockerfile
├── nginx/
│   └── default.conf          # Optional Nginx config
└── ...rest of your app
```

---

## 🔐 Step 1 — Add GitHub Secrets

Go to your GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

Add all of these:

| Secret Name | Value |
|---|---|
| `VPS_HOST` | Your VPS IP e.g. `161.118.176.204` |
| `VPS_USER` | Your VPS username e.g. `root` or `ubuntu` |
| `VPS_SSH_KEY` | Your **private** SSH key (see Step 2) |
| `VPS_PORT` | SSH port, usually `22` |
| `REGISTRY_URL` | e.g. `ghcr.io/your-github-username` |
| `DATABASE_URL` | Your real DB URL |
| `DIRECT_URL` | Your real direct DB URL |
| `JWT_SECRET` | Your real JWT secret |
| `REDIS_HOST` | Your Redis host |
| `REDIS_PORT` | Your Redis port |
| `REDIS_PASSWORD` | Your Redis password |

---

## 🔑 Step 2 — Set Up SSH Key for GitHub → VPS Access

Run this **on your local machine** (not VPS):

```bash
# Generate a dedicated deploy key
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_deploy_key -N ""

# This creates two files:
# ~/.ssh/github_deploy_key       ← PRIVATE KEY (goes to GitHub Secrets as VPS_SSH_KEY)
# ~/.ssh/github_deploy_key.pub   ← PUBLIC KEY  (goes to your VPS)
```

Copy public key to your VPS:

```bash
ssh-copy-id -i ~/.ssh/github_deploy_key.pub your-user@your-vps-ip

# OR manually:
cat ~/.ssh/github_deploy_key.pub
# then SSH into VPS and paste into:
# echo "PASTE_KEY_HERE" >> ~/.ssh/authorized_keys
```

Copy private key content to GitHub:

```bash
cat ~/.ssh/github_deploy_key
# Copy the ENTIRE output including -----BEGIN and -----END lines
# Paste into GitHub Secret: VPS_SSH_KEY
```

---

## 🐳 Step 3 — Create `docker-compose.prod.yml`

```yaml
version: "3.8"

services:
  app:
    image: ghcr.io/${GITHUB_REPOSITORY}:latest
    container_name: momentum_pakistan
    restart: unless-stopped
    expose:
      - "3000"          # Only expose internally (Nginx will proxy)
    # ports:
    #   - "3000:3000"   # ← Uncomment ONLY if you are NOT using Nginx
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - DIRECT_URL=${DIRECT_URL}
      - JWT_SECRET=${JWT_SECRET}
      - REDIS_HOST=${REDIS_HOST}
      - REDIS_PORT=${REDIS_PORT}
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    networks:
      - app_network

  # ── Optional: Nginx ──────────────────────────────────────────────
  nginx:
    image: nginx:alpine
    container_name: nginx_proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro    # For SSL certs (Step 6)
    depends_on:
      - app
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

---

## ⚙️ Step 4 — Create the GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: 🚀 Build & Deploy to VPS

on:
  push:
    branches:
      - main          # Triggers on push to main
  workflow_dispatch:  # Allows manual trigger from GitHub UI

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}   # e.g. your-username/momentum-pakistan

jobs:
  # ══════════════════════════════════════════════════════════════
  # JOB 1 — Build multi-arch image and push to GitHub Registry
  # ══════════════════════════════════════════════════════════════
  build:
    name: 🐳 Build & Push Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write       # Needed to push to ghcr.io

    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}

    steps:
      - name: 📥 Checkout Code
        uses: actions/checkout@v4

      # ── Login to GitHub Container Registry ──────────────────
      - name: 🔐 Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # Auto-provided by GitHub

      # ── Set up QEMU for ARM emulation ───────────────────────
      - name: 🔧 Set up QEMU
        uses: docker/setup-qemu-action@v3

      # ── Set up Docker Buildx for multi-arch builds ──────────
      - name: 🔧 Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # ── Extract metadata for tagging ────────────────────────
      - name: 🏷️ Extract Docker Metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-             # e.g. sha-a1b2c3d
            type=raw,value=latest            # always tag latest too

      # ── Build & Push multi-arch image ───────────────────────
      - name: 🏗️ Build and Push
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64   # Both architectures
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha                 # GitHub Actions cache
          cache-to: type=gha,mode=max

  # ══════════════════════════════════════════════════════════════
  # JOB 2 — SSH into VPS and deploy
  # ══════════════════════════════════════════════════════════════
  deploy:
    name: 🚀 Deploy to VPS
    runs-on: ubuntu-latest
    needs: build          # Only runs AFTER build job succeeds
    environment: production

    steps:
      - name: 📥 Checkout Code
        uses: actions/checkout@v4

      # ── Copy docker-compose.prod.yml to VPS ─────────────────
      - name: 📤 Copy Compose File to VPS
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          port: ${{ secrets.VPS_PORT }}
          source: "docker-compose.prod.yml,nginx/"
          target: "/opt/momentum-pakistan"      # Folder on your VPS

      # ── SSH in and run deploy commands ──────────────────────
      - name: 🚀 SSH & Deploy
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          port: ${{ secrets.VPS_PORT }}
          script: |
            set -e   # Exit on any error

            echo "📁 Moving to project directory..."
            cd /opt/momentum-pakistan

            echo "🔐 Logging into GitHub Container Registry..."
            echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io \
              -u ${{ github.actor }} \
              --password-stdin

            echo "📥 Pulling latest image..."
            docker pull ghcr.io/${{ github.repository }}:latest

            echo "✍️ Writing .env file..."
            cat > .env << 'EOF'
            DATABASE_URL=${{ secrets.DATABASE_URL }}
            DIRECT_URL=${{ secrets.DIRECT_URL }}
            JWT_SECRET=${{ secrets.JWT_SECRET }}
            REDIS_HOST=${{ secrets.REDIS_HOST }}
            REDIS_PORT=${{ secrets.REDIS_PORT }}
            REDIS_PASSWORD=${{ secrets.REDIS_PASSWORD }}
            NODE_ENV=production
            GITHUB_REPOSITORY=${{ github.repository }}
            EOF

            echo "♻️ Restarting containers..."
            docker compose -f docker-compose.prod.yml --env-file .env up -d --pull always --remove-orphans

            echo "🧹 Cleaning up old images..."
            docker image prune -f

            echo "✅ Deployment complete!"
```

---

## 🌐 Step 5 (Optional) — Nginx Config

Create `nginx/default.conf`:

```nginx
# ── Redirect HTTP → HTTPS ──────────────────────────────────────
server {
    listen 80;
    server_name momentumpakistan.com www.momentumpakistan.com;

    # For Let's Encrypt SSL verification (Step 6)
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# ── HTTPS Server ───────────────────────────────────────────────
server {
    listen 443 ssl;
    server_name momentumpakistan.com www.momentumpakistan.com;

    # SSL Certs (from Step 6)
    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    # Security headers
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    add_header          X-Frame-Options "SAMEORIGIN";
    add_header          X-Content-Type-Options "nosniff";
    add_header          Referrer-Policy "strict-origin-when-cross-origin";

    # Proxy settings
    client_max_body_size 50M;

    # ── Proxy to Next.js app ─────────────────────────────────
    location / {
        proxy_pass         http://app:3000;    # 'app' = docker service name
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection 'upgrade';
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;
    }

    # ── Cache static assets ──────────────────────────────────
    location /_next/static/ {
        proxy_pass http://app:3000;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🔒 Step 6 (Optional) — Free SSL with Let's Encrypt on VPS

SSH into your VPS and run:

```bash
# Install Certbot
sudo apt update && sudo apt install certbot -y

# Get certificate (stop nginx first if running on port 80)
docker stop nginx_proxy

sudo certbot certonly --standalone \
  -d momentumpakistan.com \
  -d www.momentumpakistan.com \
  --non-interactive \
  --agree-tos \
  -m your@email.com

# Copy certs to your project folder
mkdir -p /opt/momentum-pakistan/nginx/certs
cp /etc/letsencrypt/live/momentumpakistan.com/fullchain.pem /opt/momentum-pakistan/nginx/certs/
cp /etc/letsencrypt/live/momentumpakistan.com/privkey.pem   /opt/momentum-pakistan/nginx/certs/

# Restart your stack
cd /opt/momentum-pakistan
docker compose -f docker-compose.prod.yml up -d
```

Auto-renew SSL (add to cron):

```bash
sudo crontab -e

# Add this line — renews at 3am on 1st of every month
0 3 1 * * certbot renew --quiet && \
  cp /etc/letsencrypt/live/momentumpakistan.com/fullchain.pem /opt/momentum-pakistan/nginx/certs/ && \
  cp /etc/letsencrypt/live/momentumpakistan.com/privkey.pem /opt/momentum-pakistan/nginx/certs/ && \
  docker restart nginx_proxy
```

---

## 🖥️ Step 7 — First-Time VPS Setup (One Time Only)

SSH into your VPS and run these once:

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Install Docker Compose plugin
sudo apt install docker-compose-plugin -y

# Create project directory
sudo mkdir -p /opt/momentum-pakistan
sudo chown $USER:$USER /opt/momentum-pakistan

# Verify
docker --version
docker compose version
```

---

## 🔁 Complete Flow Diagram

```
You push to main
       │
       ▼
GitHub Actions triggers
       │
       ├─── JOB 1: Build ──────────────────────────────────────┐
       │     │                                                  │
       │     ├── Checkout code                                  │
       │     ├── Login to ghcr.io                              │
       │     ├── Setup QEMU + Buildx                           │
       │     ├── Build for linux/amd64 + linux/arm64           │
       │     └── Push → ghcr.io/your-user/momentum:latest ─────┘
       │
       └─── JOB 2: Deploy (after build succeeds) ─────────────┐
             │                                                  │
             ├── SCP docker-compose.prod.yml → VPS            │
             ├── SSH into VPS                                  │
             ├── docker pull latest image                      │
             ├── Write .env with real secrets                  │
             ├── docker compose up -d                          │
             └── docker image prune -f ──────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │  VPS (your server)    │
              │  ┌─────────────────┐  │
              │  │  Nginx :80/443  │  │
              │  └────────┬────────┘  │
              │           │ proxy     │
              │  ┌────────▼────────┐  │
              │  │  Next.js :3000  │  │
              │  └─────────────────┘  │
              └───────────────────────┘
```

---

## 📋 Final Checklist

| Step | Task | Done |
|---|---|---|
| 1 | Add all secrets to GitHub repo | ⬜ |
| 2 | Generate SSH key + copy to VPS | ⬜ |
| 3 | Create `docker-compose.prod.yml` | ⬜ |
| 4 | Create `.github/workflows/deploy.yml` | ⬜ |
| 5 | Create `nginx/default.conf` (optional) | ⬜ |
| 6 | Get SSL cert on VPS (optional) | ⬜ |
| 7 | Run first-time VPS setup | ⬜ |
| 8 | Push to `main` and watch Actions tab 🎉 | ⬜ |

> 💡 **Tip:** Watch your deployment live at `github.com/your-username/your-repo/actions`
