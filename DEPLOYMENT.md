# Panduan Deployment ke GitHub Pages

Ikuti langkah-langkah berikut untuk mendeploy RPP Digital Hub ke GitHub Pages.

## 📋 Prasyarat

- Akun GitHub
- Git terinstall di komputer Anda
- Browser modern (Chrome, Firefox, Safari, atau Edge)

## 🚀 Langkah Deployment

### 1. Persiapan Repository

1. Login ke GitHub: https://github.com
2. Klik tombol **"New"** atau **"+"** untuk membuat repository baru
3. Isi detail repository:
   - **Repository name:** `rpp-digital-hub` (atau nama lain yang Anda inginkan)
   - **Description:** Platform Digital RPP SMK Negeri 1 Maluku Tengah
   - **Visibility:** Public (untuk GitHub Pages gratis)
   - Centang **"Add a README file"** (opsional, karena sudah ada README.md)
4. Klik **"Create repository"**

### 2. Upload File ke GitHub

**Opsi A: Via Web Interface (Mudah)**

1. Di repository yang baru dibuat, klik **"Add file"** → **"Upload files"**
2. Drag and drop semua file berikut:
   - `rpp-digital-hub.html`
   - `index.html`
   - `README.md`
   - `LICENSE`
   - `CONTRIBUTING.md`
   - `CHANGELOG.md`
   - `.gitignore`
3. Isi commit message: "Initial commit - RPP Digital Hub v1.0.0"
4. Klik **"Commit changes"**

**Opsi B: Via Git Command Line (Advanced)**

```bash
# Clone repository
git clone https://github.com/username/rpp-digital-hub.git
cd rpp-digital-hub

# Copy semua file ke folder repository
# (copy file-file dari /mnt/user-data/outputs/)

# Add semua file
git add .

# Commit
git commit -m "Initial commit - RPP Digital Hub v1.0.0"

# Push ke GitHub
git push origin main
```

### 3. Aktifkan GitHub Pages

1. Di repository GitHub, klik tab **"Settings"**
2. Scroll ke bawah dan klik **"Pages"** di menu sebelah kiri
3. Di bagian **"Source"**, pilih:
   - Branch: `main`
   - Folder: `/ (root)`
4. Klik **"Save"**
5. Tunggu beberapa menit (biasanya 1-5 menit)
6. Website Anda akan tersedia di: `https://username.github.io/rpp-digital-hub/`

### 4. Verifikasi Deployment

1. Buka URL GitHub Pages Anda
2. Test semua fitur:
   - ✅ Navigasi (Home, About, Help)
   - ✅ Tab Guru Upload (login dengan password)
   - ✅ Tab Publik Viewer
   - ✅ Search dan Filter
   - ✅ Upload RPP (test upload)
   - ✅ View dan Download RPP
   - ✅ Responsive di mobile

## 🔧 Troubleshooting

### Website tidak muncul setelah deploy

- Tunggu 5-10 menit (GitHub Pages butuh waktu untuk build)
- Clear browser cache (Ctrl+F5)
- Cek apakah `index.html` ada di root folder
- Cek Settings → Pages → pastikan Source sudah benar

### CSS/JS tidak load

- Pastikan semua file ada dalam 1 file HTML (sudah self-contained)
- Hard refresh browser (Ctrl+Shift+R)
- Cek console browser untuk error

### Logo tidak muncul

- Logo menggunakan external URL dari ImgBB
- Pastikan koneksi internet stabil
- URL logo: https://i.ibb.co.com/bjnswNQS/Logo-with-Innovative-Educational-Theme-1.png

## 📱 Custom Domain (Opsional)

Jika ingin menggunakan domain sendiri:

1. Beli domain (misalnya: rpp.smkn1malukutengah.sch.id)
2. Di Settings → Pages → Custom domain, masukkan domain Anda
3. Di DNS provider, tambahkan CNAME record:
   ```
   CNAME record: www → username.github.io
   A record: @ → 185.199.108.153
   A record: @ → 185.199.109.153
   A record: @ → 185.199.110.153
   A record: @ → 185.199.111.153
   ```
4. Tunggu DNS propagasi (24-48 jam)

## 🔄 Update Website

Setiap kali ada perubahan:

**Via Web:**
1. Klik file yang ingin diubah
2. Klik icon pensil (Edit)
3. Lakukan perubahan
4. Commit changes

**Via Git:**
```bash
git add .
git commit -m "Update: deskripsi perubahan"
git push origin main
```

Website akan otomatis ter-update dalam beberapa menit.

## 📊 Monitoring

- **GitHub Insights:** Lihat traffic dan visitors
- **Google Analytics:** Tambahkan tracking code (opsional)
- **Statistics:** Gunakan fitur built-in di website

## 🆘 Bantuan

Jika mengalami kesulitan:

1. Cek dokumentasi GitHub Pages: https://pages.github.com
2. Hubungi Tim Kurikulum via WhatsApp
3. Buat issue di repository GitHub

---

**Selamat! Website RPP Digital Hub Anda sudah online! 🎉**
