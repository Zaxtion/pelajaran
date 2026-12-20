# Panduan Praktis: Deploy & Kembangkan Aplikasi di GitHub lewat Termux

## 1. Install alat yang dibutuhkan di Termux
```bash
pkg update && pkg upgrade -y
pkg install -y git unzip nano nodejs
```

## 2. Atur identitas Git (sekali saja)
```bash
git config --global user.name "NamaKamu"
git config --global user.email "emailkamu@gmail.com"
```

## 3. Hubungkan Termux ke GitHub (SSH Key)
```bash
ssh-keygen -t ed25519 -C "emailkamu@gmail.com"
cat ~/.ssh/id_ed25519.pub
```
Salin seluruh teks yang muncul, lalu buka **GitHub.com -> Settings -> SSH and GPG keys -> New SSH key**, tempel dan simpan.

## 4. Buat folder proyek & ekstrak file ZIP
```bash
mkdir -p ~/kamus-pemrograman && cd ~/kamus-pemrograman
unzip ~/storage/downloads/kamus-pemrograman-github.zip -d .
```
*(Jika belum punya akses penyimpanan, jalankan `termux-setup-storage` terlebih dahulu.)*

## 5. Upload ke GitHub
1. Buat repositori baru kosong di GitHub.com (misalnya `kamus-pemrograman`, **jangan** centang Add README).
2. Jalankan perintah berikut di Termux (ganti `USERNAME` dengan username GitHub kamu):
```bash
git init -b main
git add .
git commit -m "Rilis pertama Kamus Besar Pemrograman (100 entri)"
git remote add origin git@github.com:USERNAME/kamus-pemrograman.git
git push -u origin main
```

## 6. Aktifkan Website Gratis (GitHub Pages)
1. Buka repositori kamu di GitHub.com.
2. Masuk ke **Settings -> Pages**.
3. Pada bagian **Source / Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu ~1–2 menit, aplikasimu aktif di: `https://USERNAME.github.io/kamus-pemrograman/`

## 7. Cara Menambah Perintah Baru di Termux
1. Buka `index.html` dengan `nano index.html`.
2. Cari array `const ENTRIES = [` lalu tambahkan objek baru mengikuti format yang ada.
3. Simpan (`Ctrl+O`, `Enter`, keluar `Ctrl+X`), lalu update ke GitHub:
```bash
git add index.html
git commit -m "Tambah entri kamus baru"
git push
```
