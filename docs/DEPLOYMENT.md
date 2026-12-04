# Production Deployment Guide — MEGA STREAM X

## Vercel and Railway

Vercel serves the frontend at `https://megaplayer-flax.vercel.app`. The browser calls the Railway API directly. Set these production variables on their respective services.

| Service | Variable | Production value |
| --- | --- | --- |
| Vercel frontend | `VITE_API_URL` | `https://megaplayer-production.up.railway.app` |
| Railway backend | `CORS_ORIGINS` | `https://megaplayer-flax.vercel.app` |

Vite embeds the API origin at build time, so rebuild the frontend after changing `VITE_API_URL`. Redeploy the Railway service after changing its allowed origins. Keep `MONGODB_URI`, `MONGODB_DATABASE`, and `MEGA_ENCRYPTION_KEY` in the backend environment. [MongoDB setup](MONGODB.md)

To check the connection from the production frontend origin, run the browser's preflight request:

```sh
curl -i -X OPTIONS \
  -H 'Origin: https://megaplayer-flax.vercel.app' \
  -H 'Access-Control-Request-Method: GET' \
  -H 'Access-Control-Request-Headers: content-type' \
  https://megaplayer-production.up.railway.app/api/v1/auth/me
```

Expect HTTP 204 with `Access-Control-Allow-Origin: https://megaplayer-flax.vercel.app` and `Access-Control-Allow-Credentials: true`. A 403 with `Origin not allowed` means the Railway allowlist needs the exact frontend origin. The [backend health endpoint](https://megaplayer-production.up.railway.app/api/health) checks MongoDB connectivity.

## 1. Prerequisites

- A Linux VPS (Ubuntu 22.04 LTS or Debian 12 recommended) with at least 1GB RAM.
- Docker & Docker Compose installed.
- Domain name pointed to the VPS IP (e.g., `stream.yourdomain.com`).

## 2. Docker Compose Deployment

1. Clone or copy your MEGA STREAM X repository onto the VPS:
   ```bash
   git clone <repo-url> /opt/mega-stream-x
   cd /opt/mega-stream-x
   ```

2. Configure environment:
   ```bash
   cp .env.example .env
   # Generate a unique 32-byte encryption key:
   openssl rand -hex 32
   # Paste into MEGA_ENCRYPTION_KEY in .env
   ```

3. Launch via Docker Compose:
   ```bash
   docker compose up -d --build
   ```

4. Verify health status:
   ```bash
   curl http://localhost:3000/api/health
   ```

## 3. Reverse Proxy & SSL (Nginx / Caddy)

For video streaming, ensure your reverse proxy enables buffering bypass and range streaming:

```nginx
server {
    server_name stream.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Streaming optimizations
        proxy_buffering off;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```
