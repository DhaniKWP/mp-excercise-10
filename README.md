# Notification API + Web Admin (Python Flask + MySQL)

Backend untuk **Materi 8 (API Fundamental)**, **Materi 9 (Flutter + API)**, dan **Materi 10 (Pengembangan Fitur Web Admin & API)**.
Satu aplikasi Flask yang melayani dua client:

```
 Web Admin (browser) ──fetch + X-API-Key──────────┐
                                                  ▼
                                         Flask  /api/...  ──► MySQL (kampus_notif)
                                                  ▲       └─► FCM ──► HP
 Aplikasi Flutter ──http + Bearer Firebase ID token┘
```

## Struktur Proyek

```
notification_api/
├── app.py              ← titik masuk: daftar blueprint, error handler JSON
├── config.py           ← membaca .env
├── db.py               ← koneksi MySQL (PyMySQL) + query_all / query_one / execute
├── auth.py             ← @require_api_key (web admin) & @require_firebase_user (Flutter)
├── fcm.py              ← kirim ke FCM HTTP v1 (service account)
├── responses.py        ← format JSON seragam {success, message, data}
├── routes/
│   ├── admin_api.py    ← /api/users, /api/devices, /api/notifications, /api/stats
│   ├── mobile_api.py   ← /api/me/...  (profil, device, kotak masuk)
│   └── web.py          ← halaman HTML web admin
├── templates/          ← send, users, devices, history (data diambil via fetch)
├── static/api.js       ← fungsi api() untuk memanggil API dari browser
├── screenshot/         ← dokumentasi screenshot hasil pengujian
├── schema.sql          ← struktur database
├── seed.sql            ← data contoh (opsional)
├── Dockerfile, docker-compose.yml  ← alternatif menjalankan dengan Docker
└── API_Postman_Collection.json
```

## Cara Menjalankan

1. **MySQL**: buka Laragon / MySQL Server. Import `schema.sql`, lalu `seed.sql` (opsional), lewat HeidiSQL/phpMyAdmin atau terminal:

   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```

2. **Konfigurasi**: salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY`.

3. **Service account**: memakai `../notification_sender/service-account.json` secara otomatis, atau taruh `service-account.json` di folder ini.

4. **Install & jalankan**:

   ```bash
   cd notification_api
   python -m venv venv
   source venv/bin/activate          # macOS/Linux (Windows: venv\Scripts\activate)
   pip install -r requirements.txt
   python app.py
   ```

5. Buka `http://localhost:5001`, isi **API Key** di kanan atas, lalu klik **Simpan**.

## Daftar Endpoint

| Untuk | Header | Endpoint |
| --- | --- | --- |
| Umum | – | `GET /api/health` |
| Web admin | `X-API-Key` | `GET /api/stats`, `GET/PUT/DELETE /api/users[/<id>]`, `GET /api/users/<id>/notifications`, `GET /api/prodi`, `GET/DELETE /api/devices[/<id>]`, `GET/POST /api/notifications`, `GET /api/notifications/<id>` |
| Aplikasi | `Authorization: Bearer <Firebase ID token>` | `POST /api/me/login`, `GET/PUT /api/me`, `POST/DELETE /api/me/devices`, `GET /api/me/notifications`, `PATCH /api/me/notifications/<id>/read`, `PATCH /api/me/notifications/read-all` |

## Hasil Pengerjaan & Pengujian Latihan

### 1. Testing Filterisasi Angkatan (Web Data User)

Menambahkan dropdown `<select id="angkatan">` pada halaman **Data User** (`templates/users.html`) dan mengirimkan parameter query `?angkatan=...` melalui `loadUsers()` ke endpoint `GET /api/users` untuk menyaring data mahasiswa berdasarkan tahun angkatan.

![Testing Filterisasi Angkatan di Web Data User](screenshot/filter.png)

### 2. Bukti Pengiriman Notifikasi per Prodi & Notifikasi Masuk di Aplikasi

Pengujian pengiriman notifikasi dengan target **Per prodi** (`Teknik Informatika`) beserta *data payload* tambahan (`kategori=pengumuman`) melalui Web Admin, serta verifikasi notifikasi yang berhasil diterima pada aplikasi mobile Flutter.

* **Pengiriman Notifikasi per Prodi & Request `POST /api/notifications` (Web Admin):**

  ![Bukti Kirim Notifikasi per Prodi di Web Admin](screenshot/kirim-prodi.png)

* **Detail Notifikasi & Payload Masuk di Aplikasi Flutter:**

  ![Bukti Notifikasi Masuk di Aplikasi Flutter](screenshot/notif-app.png)

### 3. Riwayat Notifikasi & Status Push FCM

Halaman **Riwayat Notifikasi** (`templates/history.html`) menampilkan log notifikasi yang telah dikirim beserta label tujuan per prodi (`prodi: Teknik Informatika`), status pengiriman **Push FCM** (`1 ok`), dan jumlah penerima yang telah membaca.

![Riwayat Notifikasi dan Status Push FCM](screenshot/riwayat.png)

> ⚠️ `.env` dan `service-account.json` berisi kredensial rahasia dan sudah masuk dalam `.gitignore` agar tidak ter-upload ke repository.
