# NenoApp — RunPod Deployment Guide

This guide walks you through deploying **NenoApp** (Muraho Rwanda full-stack) on a RunPod Pod.

---

## App Overview

| Component  | Technology            | Port  | GPU   |
|-----------|------------------------|------|-------|
| Frontend  | React + Vite + Nginx   | 80 (internal) | No  |
| Backend   | Payload CMS + Next.js  | 3000 (internal) | No  |
| AI Service| FastAPI + RAG + Ollama | 8000 | Yes (recommended) |
| PostgreSQL| PostGIS + pgvector     | 5432 (internal) | No  |
| Redis     | Redis 7                | 6379 (internal) | No  |
| MinIO     | S3-compatible storage  | 9000 (internal) | No  |
| **Entry** | **Nginx**              | **8080** | No |

**Single exposed port:** `8080` — RunPod HTTP proxy maps your public URL to this port.

---

## Prerequisites

1. **RunPod account** — [runpod.io](https://www.runpod.io/)
2. **Pod created** — GPU instance recommended (e.g. RTX 4090, A100) for AI/LLM
3. **Docker** installed on the Pod (RunPod templates include it)
4. **Git** to clone the repo

---

## Step 1: Create RunPod Pod

1. Log in to RunPod → **Pods** → **Deploy**
2. **Template:** Docker
3. **GPU:** 1x (e.g. RTX 4090 for Ollama/embedding; CPU-only possible but slow)
4. **Container Image:** Any (e.g. `runpod/pytorch:2.1.0-py3.10-cuda11.8.0-devel`) — we'll override with compose
5. **Expose HTTP Port:** `8080`
6. **Volume:** Attach persistent disk (recommended) for PostgreSQL, MinIO, Ollama models
7. **Start Pod** and note the **HTTP Service URL** (e.g. `https://abc123-8080.proxy.runpod.net`)

---

## Step 2: Clone and Configure

```bash
# SSH into your RunPod Pod, then:
cd /workspace  # or your chosen directory
git clone <your-repo-url> nenoapp
cd nenoapp/infra/docker
```

Create `.env` from the RunPod example:

```bash
cp env.runpod.example .env
```

Edit `.env` and set **at minimum**:

```bash
# REQUIRED — Replace with YOUR RunPod HTTP URL
APP_URL=https://YOUR-POD-ID-8080.proxy.runpod.net
FRONTEND_URL=https://YOUR-POD-ID-8080.proxy.runpod.net
ALLOWED_ORIGINS=https://YOUR-POD-ID-8080.proxy.runpod.net

# REQUIRED — Generate strong values
POSTGRES_USER=nenoapp
POSTGRES_PASSWORD=$(openssl rand -base64 32)
PAYLOAD_SECRET=$(openssl rand -hex 32)
MINIO_ROOT_USER=nenoapp
MINIO_ROOT_PASSWORD=$(openssl rand -base64 24)
```

---

## Step 3: Deploy

```bash
cd nenoapp/infra/docker
docker compose -f docker-compose.runpod.yml up -d
```

First run will:
- Build CMS, AI service, and frontend images (~5–15 min)
- Pull Postgres, Redis, MinIO, Ollama
- Pull Ollama model (mistral) — can take several minutes

Watch logs:

```bash
docker compose -f docker-compose.runpod.yml logs -f
```

---

## Step 4: Verify

```bash
# Health check
curl -s https://YOUR-POD-ID-8080.proxy.runpod.net/health | jq

# Or from inside the Pod
curl -s http://localhost:8080/health
```

You should see a JSON health object. Then open in a browser:

- **App:** `https://YOUR-POD-ID-8080.proxy.runpod.net`
- **Admin:** `https://YOUR-POD-ID-8080.proxy.runpod.net/admin`

---

## Step 5: Seed Initial Data (Optional)

```bash
docker compose -f docker-compose.runpod.yml exec payload npm run seed
```

Default admin: `admin@muraho.rw` / `MurahoAdmin2026!` — **change immediately** in Admin → Users.

---

## RunPod Configuration Summary

| Setting            | Value                                                                 |
|--------------------|-----------------------------------------------------------------------|
| **Container**      | Use `docker compose` (no single image; multi-service stack)           |
| **Exposed Port**   | 8080                                                                  |
| **Volume Mount**   | `/workspace` or custom — for compose project + optional data         |
| **GPU**            | 1x (recommended for AI)                                               |
| **Start Command**  | `cd /workspace/nenoapp/infra/docker && docker compose -f docker-compose.runpod.yml up -d` |
| **Health Check**   | `GET /health` → 200 OK                                                |

---

## CPU-Only Deployment

If you don't need GPU (no Ollama / slower AI):

1. Edit `docker-compose.runpod.yml`
2. Remove or comment out the `deploy:` block under `ai-service` and `ollama`
3. Optionally remove the `ollama` service and point AI service to an external LLM URL
4. Ensure `OLLAMA_BASE_URL` in ai-service points to a reachable LLM or mock

---

## Troubleshooting

| Issue                       | Fix                                                                   |
|----------------------------|-----------------------------------------------------------------------|
| CORS errors                | Ensure `APP_URL`, `FRONTEND_URL`, `ALLOWED_ORIGINS` match your RunPod URL exactly |
| 502 Bad Gateway            | Wait for Payload (~60s) and AI (~90s) health; check `docker compose logs` |
| Ollama model not loading   | `docker compose exec ollama ollama pull mistral`                     |
| Out of memory              | Use smaller Ollama model (`OLLAMA_MODEL=nomic-embed-text` for embeddings only) |
| Database connection refused | Ensure postgres is healthy; `docker compose ps`                     |

---

## Security Checklist

- [ ] All secrets in `.env` (never commit)
- [ ] `PAYLOAD_SECRET` 64+ chars
- [ ] Strong `POSTGRES_PASSWORD` and `MINIO_ROOT_PASSWORD`
- [ ] `APP_URL` / `FRONTEND_URL` match exact RunPod URL (no trailing slash)
- [ ] Change default admin password after first login
- [ ] RunPod provides HTTPS; ensure CORS/CSRF use `https://` URLs

---

## Next Steps

1. Configure Mapbox token in `.env` for map features
2. Add Stripe/Flutterwave keys for payments
3. Set up backups for Postgres and MinIO data
4. Optionally add a custom domain via RunPod or external proxy
