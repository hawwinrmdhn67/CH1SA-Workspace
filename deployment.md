# Deployment CH1SA Workspace (Laptop ke LXC `192.168.50.23`)

Build Docker dilakukan di laptop, lalu hasilnya dikirim ke server LXC (`/root/CH1SA-Workspace`).

1. **Build di laptop** (pastikan `.env` sudah memakai `NEXT_PUBLIC_API_URL` production):
   ```bash
   docker compose build backend frontend
   ```

2. **Salin `docker-compose.yml` dan `.env` ke LXC** (jika ada perubahan):
   ```bash
   scp docker-compose.yml .env root@192.168.50.23:/root/CH1SA-Workspace/
   ```

3. **Kirim image hasil build ke LXC:**
   ```bash
   docker save chisa-backend:latest chisa-frontend:latest | gzip | ssh root@192.168.50.23 "gunzip | docker load"
   ```

4. **Jalankan ulang container di LXC tanpa build & cek status:**
   ```bash
   ssh root@192.168.50.23 "cd /root/CH1SA-Workspace && docker compose up -d --no-build --force-recreate backend frontend && docker image prune -f && docker compose ps"
   ```
