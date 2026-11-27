# Website Resmi rizkyridho90

Website profil/store sederhana untuk **rizkyridho90** dengan latar belakang putih kotak-kotak bergerak smooth, font **Dokdo-Reguler**, serta gambar karakter memegang buku berlatar belakang transparan yang mengambang dan bergerak kiri-kanan secara halus.

## Struktur Folder
```text
rizkyridho90-store/
├── index.html
├── README.md
└── assets/
    ├── profil.gif           (Foto profil karakter berambut orange)
    ├── thumbnail.jpg        (Thumbnail dev@kydh.my.id)
    └── karakter-buku.png    (Karakter memegang buku berlatar belakang transparan)
```

## Langkah Deploy dari Repository GitHub ke Vercel

1. **Siapkan File Website:**
   - Ekstrak file ZIP, lalu pastikan folder `rizkyridho90-store` memiliki `index.html` dan folder `assets/` yang berisi `profil.gif`, `thumbnail.jpg`, serta `karakter-buku.png`.

2. **Upload ke Repository GitHub:**
   - Login ke akun **GitHub** (`github.com`) dan buat repository baru (misalnya bernama `rizkyridho90-store`).
   - Upload seluruh file di dalam folder `rizkyridho90-store` ke repository tersebut (pastikan `index.html` berada di root repository dan folder `assets/` ikut ter-upload).
   - Klik **Commit changes**.

3. **Deploy ke Vercel:**
   - Buka **Vercel** (`vercel.com`) dan login menggunakan akun **GitHub** kamu.
   - Pada dashboard Vercel, klik **Add New...** lalu pilih **Project**.
   - Cari dan pilih repository GitHub (`rizkyridho90-store`), lalu klik **Import**.
   - Karena ini website statis (`index.html` + `assets/`), biarkan pengaturan build default apa adanya (tidak perlu build command khusus), lalu klik **Deploy**.

4. **Verifikasi Hasil Deploy:**
   - Tunggu proses deployment selesai (biasanya kurang dari 1 menit).
   - Klik link domain `*.vercel.app` yang muncul.
   - Pastikan foto profil, thumbnail `dev@kydh.my.id`, dan karakter memegang buku transparan yang bergerak smooth tampil dengan baik.
