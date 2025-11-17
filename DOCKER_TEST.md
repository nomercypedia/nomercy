# Testing Docker Locally (Opsional)

Jika Anda ingin test Docker build secara lokal sebelum deploy ke Railway:

## Prasyarat
- Docker Desktop terinstall
- Docker daemon running

## Build Docker Image

```bash
# Build image
docker build -t nomercy-app .

# Check image berhasil dibuat
docker images | grep nomercy-app
```

## Run Container Locally

```bash
# Run dengan environment variables
docker run -p 5000:5000 \
  -e DATABASE_URL="your_database_url" \
  -e CLOUDINARY_CLOUD_NAME="your_cloud_name" \
  -e CLOUDINARY_API_KEY="your_api_key" \
  -e CLOUDINARY_API_SECRET="your_api_secret" \
  -e VITE_FIREBASE_PROJECT_ID="your_project_id" \
  -e VITE_FIREBASE_API_KEY="your_api_key" \
  -e VITE_FIREBASE_APP_ID="your_app_id" \
  nomercy-app
```

## Atau dengan .env file

```bash
# Buat file .env dari .env.example
cp .env.example .env

# Edit .env dengan credentials Anda
nano .env  # atau vim, code, dll

# Run dengan .env file
docker run -p 5000:5000 --env-file .env nomercy-app
```

## Test Aplikasi

1. Buka browser: http://localhost:5000
2. Test health check: http://localhost:5000/api/health
3. Harus return: `{"status":"ok"}`

## Docker Commands Berguna

```bash
# Stop container
docker ps                    # Lihat container yang running
docker stop <container_id>   # Stop container

# Remove container
docker rm <container_id>

# Remove image
docker rmi nomercy-app

# Check logs
docker logs <container_id>

# Access container shell
docker exec -it <container_id> sh

# Clean up everything (hati-hati!)
docker system prune -a
```

## Multi-Stage Build Info

Dockerfile ini menggunakan multi-stage build:
- **Stage 1 (builder)**: Install semua dependencies + build app
- **Stage 2 (production)**: Copy hasil build + install production deps only

Keuntungan:
- Image size lebih kecil
- Hanya production dependencies
- Build time lebih cepat untuk rebuild

## Tips

1. **Build cache**: Docker akan cache layers, rebuild akan lebih cepat
2. **Size optimization**: Production image ~500MB (vs ~1GB tanpa multi-stage)
3. **Security**: No dev dependencies di production image

---

**CATATAN**: Testing lokal opsional! Railway akan handle build otomatis dengan Dockerfile yang sama.
