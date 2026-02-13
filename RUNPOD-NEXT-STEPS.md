# NenoApp — RunPod Next Steps Checklist

Use this checklist to deploy NenoApp on RunPod without guessing.

---

## 1. Create RunPod Pod

- [ ] Log in at [runpod.io](https://www.runpod.io)
- [ ] Pods → Deploy
- [ ] Template: **Docker**
- [ ] GPU: **1x** (e.g. RTX 4090; optional for CPU-only)
- [ ] Expose HTTP Port: **8080**
- [ ] Attach persistent volume (recommended)
- [ ] Start Pod, note HTTP URL: `https://XXXXXX-8080.proxy.runpod.net`

---

## 2. Connect and Clone

```bash
ssh root@<pod-ip>   # or use RunPod web terminal
cd /workspace
git clone <your-repo> nenoapp
cd nenoapp/infra/docker
```

---

## 3. Configure Environment

```bash
cp env.runpod.example .env
nano .env  # or vim
```

**Set these (required):**

| Variable | Example |
|----------|---------|
| `APP_URL` | `https://XXXXXX-8080.proxy.runpod.net` |
| `FRONTEND_URL` | same as APP_URL |
| `ALLOWED_ORIGINS` | same as APP_URL |
| `POSTGRES_PASSWORD` | `$(openssl rand -base64 32)` |
| `PAYLOAD_SECRET` | `$(openssl rand -hex 32)` |
| `MINIO_ROOT_PASSWORD` | `$(openssl rand -base64 24)` |

---

## 4. Deploy

```bash
docker compose -f docker-compose.runpod.yml up -d
```

- [ ] Build completes (~5–15 min first time)
- [ ] All containers running: `docker compose -f docker-compose.runpod.yml ps`

---

## 5. Verify

```bash
curl -s http://localhost:8080/health
```

- [ ] Returns JSON with `"status": "healthy"` (or `"degraded"` if AI still loading)

Open in browser: `https://XXXXXX-8080.proxy.runpod.net`

- [ ] App loads
- [ ] Admin at `/admin` loads

---

## 6. Seed and Secure

```bash
docker compose -f docker-compose.runpod.yml exec payload npm run seed
```

- [ ] Change admin password (Admin → Users → admin@muraho.rw)
- [ ] Default: `MurahoAdmin2026!` — **change immediately**

---

## 7. Optional

- [ ] Add `VITE_MAPBOX_TOKEN` for maps
- [ ] Add Stripe/Flutterwave keys for payments
- [ ] Set up backups for `/workspace` or volume data

---

## Troubleshooting

| Problem | Action |
|---------|--------|
| 502 | Wait 2–3 min; check `docker compose logs` |
| CORS | Ensure APP_URL/FRONTEND_URL/ALLOWED_ORIGINS match exactly |
| AI slow | Use GPU pod; check `docker compose logs ai-service` |
| No models | `docker compose exec ollama ollama pull mistral` |

---

## Reference

- Full guide: `RUNPOD-DEPLOYMENT.md`
- Compose file: `infra/docker/docker-compose.runpod.yml`
- Env template: `infra/docker/env.runpod.example`
