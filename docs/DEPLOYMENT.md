# Production Deployment Guide — MEGA STREAM X

## Vercel and Render

Vercel serves the frontend at `https://megaplayer-flax.vercel.app`. The browser calls the Express API at `https://megaplayer-test.onrender.com`.

| Service | Variable | Value |
| --- | --- | --- |
| Vercel frontend (Production and Preview) | `VITE_API_URL` | `https://megaplayer-test.onrender.com` |
| Render backend | `CORS_ORIGINS` | The production Vercel origin and any Vercel Preview origins that need API access, comma-separated |
| Render backend | `MONGODB_URI` | MongoDB connection string |
| Render backend | `MONGODB_DATABASE` | MongoDB database name |
| Render backend | `MEGA_ENCRYPTION_KEY` | Persistent key used to encrypt stored MEGA credentials |

Vite embeds the API origin at build time, so redeploy Vercel after changing `VITE_API_URL`. Redeploy Render after changing its environment variables. Keep backend secrets in Render's Environment settings. See [MongoDB setup](MONGODB.md).

The current backend uses Render's Free plan. Free web services sleep after 15 minutes without traffic and may take about a minute to wake. See [Render's Free plan limits](https://render.com/docs/free).

To check the connection from the production frontend origin, run the CORS preflight request:

```sh
curl -i -X OPTIONS \
  -H 'Origin: https://megaplayer-flax.vercel.app' \
  -H 'Access-Control-Request-Method: GET' \
  -H 'Access-Control-Request-Headers: content-type' \
  https://megaplayer-test.onrender.com/api/v1/auth/me
```

Expect HTTP 204 with `Access-Control-Allow-Origin: https://megaplayer-flax.vercel.app` and `Access-Control-Allow-Credentials: true`. A 403 with `Origin not allowed` means the Render `CORS_ORIGINS` value needs the exact frontend origin. The [backend health endpoint](https://megaplayer-test.onrender.com/api/health) checks MongoDB connectivity.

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
