# Panduan Deploy ke Railway

## Persiapan Sebelum Deploy

### 1. Install Railway CLI (Opsional)
```bash
npm install -g @railway/cli
```

### 2. Siapkan Environment Variables
Pastikan Anda memiliki credentials berikut:
- **Database**: Railway PostgreSQL (akan dibuat otomatis)
- **Cloudinary**: Untuk upload gambar
- **Firebase**: Untuk authentication

## Cara Deploy ke Railway

### Metode 1: Deploy via Dashboard (Paling Mudah)

1. **Buat Akun Railway**
   - Kunjungi [railway.app](https://railway.app)
   - Sign up menggunakan GitHub

2. **Buat Project Baru**
   - Klik "New Project"
   - Pilih "Deploy from GitHub repo"
   - Pilih repository Anda

3. **Tambahkan PostgreSQL Database**
   - Di project Railway, klik "+ New"
   - Pilih "Database" > "Add PostgreSQL"
   - Railway akan otomatis generate `DATABASE_URL`

4. **Set Environment Variables**
   Masuk ke Settings > Variables, tambahkan:
   ```
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_APP_ID=your_app_id
   ```
   
   **PENTING**: `DATABASE_URL` dan `PORT` sudah diset otomatis oleh Railway!

5. **Deploy**
   - Railway akan otomatis detect Dockerfile
   - Build dan deploy akan berjalan otomatis
   - Tunggu hingga status berubah menjadi "Active"

6. **Akses Aplikasi**
   - Klik "Settings" > "Generate Domain"
   - Aplikasi Anda akan tersedia di: `https://your-app.railway.app`

### Metode 2: Deploy via Railway CLI

1. **Login ke Railway**
   ```bash
   railway login
   ```

2. **Inisialisasi Project**
   ```bash
   railway init
   ```

3. **Link ke Project Railway**
   ```bash
   railway link
   ```

4. **Tambahkan PostgreSQL**
   ```bash
   railway add --database postgresql
   ```

5. **Set Environment Variables**
   ```bash
   railway variables set CLOUDINARY_CLOUD_NAME=your_cloud_name
   railway variables set CLOUDINARY_API_KEY=your_api_key
   railway variables set CLOUDINARY_API_SECRET=your_api_secret
   railway variables set VITE_FIREBASE_PROJECT_ID=your_project_id
   railway variables set VITE_FIREBASE_API_KEY=your_api_key
   railway variables set VITE_FIREBASE_APP_ID=your_app_id
   ```

6. **Deploy**
   ```bash
   railway up
   ```

## File-file yang Sudah Disiapkan

✅ **Dockerfile** - Multi-stage build untuk image yang optimal
✅ **.dockerignore** - Mengecualikan file yang tidak perlu
✅ **railway.json** - Konfigurasi Railway
✅ **.env.example** - Template environment variables

## Troubleshooting

### Build Gagal
- Pastikan semua dependencies ada di `package.json`
- Check build logs di Railway dashboard
- Pastikan `npm run build` berjalan tanpa error di lokal

### Database Connection Error
- Pastikan PostgreSQL database sudah ditambahkan
- Check apakah `DATABASE_URL` sudah diset otomatis oleh Railway
- Verify format DATABASE_URL: `postgresql://user:pass@host:port/db`

### Port Already in Use
- Railway otomatis set `PORT` environment variable
- Aplikasi ini sudah configured untuk menggunakan `process.env.PORT`
- Default fallback ke port 5000

### Environment Variables Tidak Terdetect
- Untuk frontend (Vite), variable harus diawali dengan `VITE_`
- Restart deployment setelah menambah environment variables
- Check spelling dan case sensitivity

### Health Check Gagal
- Health check endpoint: `/api/health`
- Seharusnya return: `{"status":"ok"}`
- Check apakah server sudah running di port yang benar

## Commands Penting

```bash
# Check logs
railway logs

# Open shell ke container
railway shell

# Check environment variables
railway variables

# Restart deployment
railway redeploy

# Check status
railway status
```

## Monitoring

Setelah deploy sukses:
- **Logs**: Railway Dashboard > Deployments > View Logs
- **Metrics**: Railway Dashboard > Metrics (CPU, Memory, Network)
- **Domain**: Settings > Networking

## Tips Optimasi

1. **Environment**
   - Jangan commit file `.env` ke git
   - Gunakan Railway variables untuk secrets

2. **Performance**
   - Docker image sudah dioptimasi dengan multi-stage build
   - Production dependencies only di final stage

3. **Database**
   - Gunakan Railway PostgreSQL untuk best integration
   - Backup otomatis tersedia di Railway

4. **Custom Domain**
   - Settings > Networking > Custom Domain
   - Arahkan DNS CNAME ke Railway domain

## Bantuan Lebih Lanjut

- Railway Docs: https://docs.railway.app
- Discord Community: https://discord.gg/railway

---

**Selamat Deploy! 🚀**

Jika ada error, cek logs dengan:
```bash
railway logs --tail 100
```
