# 🌙 Website PAUD TAAM Nurul Iman

Website resmi **PAUD TAAM Nurul Iman** — lembaga pendidikan anak usia dini berbasis Islam di Bojongsari, Kota Depok. Dibangun dengan HTML murni dan Firebase sebagai backend, dihosting gratis di GitHub Pages.

🌐 **Live Website:** `https://username-anda.github.io/paud-nurul-iman`

---

## ✨ Fitur Website

- **Beranda** — Hero section dengan informasi singkat dan statistik sekolah
- **Tentang Kami** — Profil lengkap lembaga, fasilitas, dan keunggulan
- **Visi & Misi** — Tujuan dan cita-cita lembaga
- **Program Kelas** — Info kelas A, B1, dan B2 beserta kurikulum
- **Sambutan Kepala Sekolah** — Kata sambutan dengan foto
- **Galeri Kegiatan** — Foto-foto kegiatan sekolah yang bisa dikelola admin
- **Video Kegiatan** — Video kegiatan dari YouTube
- **Lowongan Kerja** — Info rekrutmen tenaga pendidik
- **Pendaftaran Siswa Baru** — Formulir minat pendaftaran via WhatsApp
- **Kontak** — Info kontak dan peta lokasi Google Maps

---

## 🛡️ Fitur Admin Panel

Admin dapat mengelola konten website langsung dari browser tanpa coding. Klik tombol **"Admin"** di pojok kanan atas navbar, lalu login.

| Menu Admin | Fungsi |
|---|---|
| 📸 Galeri | Tambah, edit, hapus foto kegiatan |
| 🎬 Video | Tambah, edit, hapus video YouTube |
| 💬 Sambutan | Edit nama, jabatan, teks & foto kepala sekolah |
| 🖼️ Logo | Ganti logo sekolah di navbar dan hero |
| ℹ️ Info Sekolah | Edit WhatsApp, alamat, jam operasional, dan embed Maps |

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 / CSS3 / JavaScript | Tampilan dan logika website (1 file) |
| Firebase Firestore | Database konten (galeri, video, sambutan) |
| Firebase Authentication | Login admin dengan email & password |
| Firebase Storage | Penyimpanan foto & thumbnail video |
| Google Fonts | Tipografi (Nunito & Fredoka One) |
| GitHub Pages | Hosting gratis |

> Semua dependensi dimuat via CDN — tidak perlu npm, build tools, atau server.

---

## 🚀 Cara Deploy ke GitHub Pages

### Langkah 1 — Upload ke GitHub
1. Buka [github.com](https://github.com) → login → klik **New repository**
2. Nama repo: `paud-nurul-iman` → pilih **Public** → klik **Create repository**
3. Klik **"uploading an existing file"**
4. Drag & drop file `index.html` dan `README.md`
5. Klik **Commit changes**

### Langkah 2 — Aktifkan GitHub Pages
1. Masuk ke **Settings** repository
2. Klik menu **Pages** di sidebar kiri
3. Source: pilih branch **main** → klik **Save**
4. Tunggu 1–2 menit

Website akan live di:
```
https://username-github-anda.github.io/paud-nurul-iman
```

---

## 🔥 Setup Firebase

### 1. Buat Project
- Buka [console.firebase.google.com](https://console.firebase.google.com)
- Klik **Add project** → ikuti langkah → Done

### 2. Aktifkan Layanan

**Authentication**
```
Authentication → Sign-in method → Email/Password → Enable → Save
Tab "Users" → Add user → isi email & password admin
```

**Firestore Database**
```
Firestore Database → Create database → Start in production mode
→ Region: asia-southeast1 → Done
```

**Storage**
```
Storage → Get started → Next → Region: asia-southeast1 → Done
```

### 3. Atur Security Rules

**Firestore Rules:**
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

**Storage Rules:**
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### 4. Ambil Konfigurasi
```
Firebase Console → ⚙️ Project Settings → Your apps → </> Web
→ Register app → salin nilai firebaseConfig
```

Tempelkan di `index.html` pada bagian (sekitar baris 23):
```javascript
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

---

## 🗄️ Struktur Data Firestore

| Koleksi | Field |
|---|---|
| `galeri` | `judul`, `url`, `storagePath`, `lebar`, `urutan` |
| `video` | `judul`, `url`, `deskripsi`, `thumbUrl`, `urutan` |
| `konten/sambutan` | `nama`, `jabatan`, `teks`, `fotoUrl` |
| `konten/info` | `wa`, `jam`, `alamat`, `maps`, `logoUrl` |

---

## 📁 Struktur File

```
paud-nurul-iman/
├── index.html      ← Seluruh website (HTML + CSS + JS dalam 1 file)
└── README.md       ← Dokumentasi ini
```

---

## 🔐 Cara Pakai Admin Panel

1. Buka website → klik tombol **🔐 Admin** di navbar kanan atas
2. Masukkan email & password yang didaftarkan di Firebase Authentication
3. Panel admin terbuka — langsung bisa kelola konten
4. Untuk keluar, klik tombol **"Keluar"**

---

## 📞 Informasi Sekolah

| | |
|---|---|
| **Nama** | PAUD TAAM Nurul Iman — 080 |
| **Naungan** | LPPKS BKPRMI Kota Depok |
| **Alamat** | Jl. Mandor Dobo RT 01/RW 07, Kel. Curug, Kec. Bojongsari, Kota Depok 16517 |
| **WhatsApp** | +62 878-7282-5068 |
| **Jam Operasional** | Senin – Jumat, 07.30 – 11.30 WIB |
| **Kurikulum** | Kurikulum 2013 (K-13) terintegrasi nilai islami |

---

© 2025 PAUD TAAM Nurul Iman · LPPKS BKPRMI Kota Depok
