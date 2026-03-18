# 🚀 Strapi Docker Stack (Production Ready)

A production-ready backend setup using:

- Strapi (Node.js 22)
- PostgreSQL
- Redis
- NGINX (Reverse Proxy)
- SSL via Certbot (Let's Encrypt)

---

## 📦 Project Structure

strapi-stack/
│
├── app/                  # Strapi application
├── docker-compose.yml
├── .env                  # Environment variables (DO NOT COMMIT)
├── nginx/
│   └── nginx.conf
├── certbot/
├── backups/              # DB backups
├── backup.sh             # Backup script
└── README.md

---

## ⚙️ Prerequisites

- Docker (official version)
- Docker Compose (v2)
- Domain pointing to server IP

---

## 🚀 Setup (Fresh Server)

git clone <your-repo>
cd strapi-stack

cp .env.example .env

docker compose up -d --build

---

## 🌐 Access

- Admin Panel: https://auth.rgbkit.com/admin
- API Base URL: https://auth.rgbkit.com

---

## 🔄 Deployment (Update Code)

git pull
docker compose up -d --build

---

## 📜 Logs

docker logs -f strapi

---

## 🧠 Strapi Schema Management

### Admin Panel (Recommended)

1. Open: https://auth.rgbkit.com/admin
2. Go to Content-Type Builder
3. Make changes
4. Click Save

---

## 💾 Database Backup

### Manual Backup

docker exec -t postgres pg_dump -U strapi strapi > backup.sql

### Restore

cat backup.sql | docker exec -i postgres psql -U strapi strapi

---

## 🔄 Automatic Backup (Cron)

0 2 * * * /root/strapi-stack/backup.sh >> /root/strapi-stack/backup.log 2>&1

---

## 🔐 SSL

- Managed via Certbot
- HTTP → HTTPS redirect enabled

---

## ⚠️ Notes

- Do NOT commit .env
- Do NOT change DB credentials after setup

---

## 🧱 Architecture

Client → NGINX → Strapi → PostgreSQL + Redis

