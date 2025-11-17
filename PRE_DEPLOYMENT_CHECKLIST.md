# ✅ Pre-Deployment Checklist

Gunakan checklist ini sebelum deploy ke Railway untuk memastikan semuanya siap!

## 📋 File Configuration

- [ ] **Dockerfile** ada dan sudah di-commit
- [ ] **.dockerignore** ada dan sudah di-commit
- [ ] **railway.json** ada dan sudah di-commit
- [ ] **.env.example** ada (sebagai template, jangan commit .env asli!)
- [ ] **.gitignore** sudah updated (pastikan .env masuk gitignore)

## 🔑 Environment Variables

Pastikan Anda punya semua credentials berikut:

### Cloudinary (Image Upload)
- [ ] CLOUDINARY_CLOUD_NAME
- [ ] CLOUDINARY_API_KEY
- [ ] CLOUDINARY_API_SECRET

Dapatkan dari: https://cloudinary.com/console

### Firebase (Authentication)
- [ ] VITE_FIREBASE_PROJECT_ID
- [ ] VITE_FIREBASE_API_KEY
- [ ] VITE_FIREBASE_APP_ID

Dapatkan dari: Firebase Console > Project Settings > General

### Database
- [ ] Siap menggunakan Railway PostgreSQL (otomatis)

## 🧪 Testing Lokal (Opsional)

- [ ] `npm install` berjalan tanpa error
- [ ] `npm run build` berhasil
- [ ] `npm run dev` berjalan di http://localhost:5000
- [ ] Health check endpoint `/api/health` return `{"status":"ok"}`
- [ ] Aplikasi bisa diakses dan tampil dengan benar

## 📦 GitHub Repository

- [ ] Semua file sudah di-commit
- [ ] Push ke GitHub repository
- [ ] Repository accessible (public atau private dengan permission)
- [ ] Branch yang akan di-deploy sudah di-push

## 🚂 Railway Setup

- [ ] Akun Railway sudah dibuat
- [ ] Repository sudah connected
- [ ] PostgreSQL database sudah ditambahkan ke project
- [ ] Environment variables sudah di-set di Railway dashboard
- [ ] Domain generation siap (opsional, bisa dilakukan setelah deploy)

## 🔍 Verification Commands

Jalankan commands ini untuk verify setup:

```bash
# Check file Docker ada
ls -la Dockerfile railway.json .dockerignore .env.example

# Check gitignore includes .env
cat .gitignore | grep "\.env"

# Test build locally (opsional)
npm run build

# Check health endpoint (saat app running)
curl http://localhost:5000/api/health
```

## ⚠️ Common Mistakes

### ❌ JANGAN:
- Commit file `.env` ke git
- Lupa set environment variables di Railway
- Deploy tanpa add PostgreSQL database
- Hardcode secrets di code

### ✅ LAKUKAN:
- Use `.env.example` sebagai template
- Set semua env vars di Railway dashboard
- Add PostgreSQL via Railway interface
- Use environment variables untuk secrets

## 🎯 Ready to Deploy?

Jika semua checklist sudah ✅, Anda siap deploy!

### Next Steps:

1. **Deploy di Railway**
   - Go to railway.app
   - New Project > Deploy from GitHub repo
   - Select your repository
   - Add PostgreSQL database
   - Set environment variables
   - Deploy!

2. **Monitor deployment**
   - Check build logs
   - Verify deployment status
   - Test deployed URL

## 📞 Need Help?

Jika ada yang gagal:
1. Check **RAILWAY_DEPLOYMENT.md** untuk troubleshooting
2. Review Railway build logs
3. Verify environment variables
4. Check database connection

---

**Pro Tip**: Bookmark Railway dashboard untuk monitoring real-time! 📊
