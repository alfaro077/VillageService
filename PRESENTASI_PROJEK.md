---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #ffffff;
    color: #0f172a;
  }
  h1, h2 {
    color: #0b2545;
  }
  code {
    background-color: #f1f5f9;
    padding: 2px 6px;
    border-radius: 4px;
  }
  blockquote {
    border-left: 4px solid #2563eb;
    background-color: #eff6ff;
    padding: 10px 16px;
    color: #1e3a8a;
  }
---

<!-- _class: lead -->
# Sistem Informasi Pelayanan & Pengaduan Desa Online
## Portal Digital Terpadu — Pemerintah Desa Mandiri Sejahtera

**Arsitektur:** Laravel 13 REST API + Vue 3 SPA + Tailwind CSS v4  
**Tema Visual:** Biru, Putih, dan Hitam (Modern & Profesional)

---

## Panduan Upload Gambar (Screenshot) Presentasi

Simpan semua hasil tangkapan layar (*screenshot*) aplikasi ke dalam folder:
`docs/screenshots/`

> **Catatan:** Pastikan nama file gambar sesuai dengan daftar di bawah ini agar langsung tampil otomatis di setiap slide:

| No | Nama File Gambar | Halaman / Fitur yang Di-screenshot |
| :-: | :--- | :--- |
| 1 | `01-dashboard-publik.png` | Beranda / Dashboard Publik Warga (`/`) |
| 2 | `02-halaman-pengajuan-surat.png` | Form Pengajuan Surat Online (`/layanan`) |
| 3 | `03-halaman-pengaduan.png` | Form Pengaduan & Aspirasi Warga (`/pengaduan`) |
| 4 | `04-halaman-lacak-tiket.png` | Portal Lacak Status Tiket Publik (`/lacak`) |
| 5 | `05-halaman-login.png` | Halaman Login Petugas & Kepala Desa (`/admin/login`) |
| 6 | `06-dashboard-admin.png` | Dashboard Role Admin / Petugas (`/admin/dashboard`) |
| 7 | `07-dashboard-superadmin.png` | Dashboard & Menu Role Super Admin (`/admin/dashboard`) |
| 8 | `08-fitur-detail-pengajuan.png` | Detail Pengajuan & Dekripsi Data Warga (`/admin/layanan/:id`) |
| 9 | `09-fitur-surat-pdf-whatsapp.png` | Preview Surat Resmi PDF, TTE QR & Kirim WhatsApp |
| 10 | `10-fitur-manajemen-pengaduan.png` | Manajemen & Detail Pengaduan Warga (`/admin/pengaduan`) |
| 11 | `11-fitur-master-layanan.png` | Kelola Master Layanan Surat (`/admin/master-layanan`) |
| 12 | `12-fitur-user-dan-log-aktivitas.png` | Kelola Petugas & Log Aktivitas (`/admin/kelola-petugas` / `/admin/log-aktivitas`) |

---

## Latar Belakang & Tujuan Projek

### Permasalahan Sebelumnya
- Pengajuan surat keterangan warga masih dilakukan secara manual di kantor balai desa.
- Risiko kehilangan berkas fisik dan antrean panjang pada jam pelayanan.
- Warga kesulitan memantau progres pengajuan surat atau tindak lanjut pengaduan.

### Solusi yang Dibangun
- **Portal Mandiri 24 Jam:** Warga dapat mengajukan surat dan pengaduan dari mana saja.
- **Pelacakan Real-Time:** Nomor tiket unik untuk memantau status tanpa membocorkan data pribadi (PII).
- **Otomatisasi Surat Resmi PDF:** Nomor surat terbit otomatis lengkap dengan QR Code Tanda Tangan Elektronik (TTE) dan langsung terkirim ke WhatsApp pemohon.

---

## Arsitektur & Teknologi Sistem

- **Backend (REST API):**
  - **PHP 8.3 & Laravel 13** dengan autentikasi **Laravel Sanctum** (*Token-based Auth*).
  - **Database MySQL** dengan enkripsi data sensitif warga (*AES-256-GCM / Laravel Crypt* + *Blind Index* untuk pencarian NIK).
  - **DomPDF (`barryvdh/laravel-dompdf`)** untuk pembuatan dokumen surat resmi berformat `.pdf` standar A4.
- **Frontend (Single Page Application):**
  - **Vue 3** (`vue-router`, `axios`, `lucide-vue-next`) + **Tailwind CSS v4**.
  - **Hybrid Client-Side Encryption** (RSA-OAEP + AES-256-GCM) sebelum data formulir dikirim ke server.
- **Keamanan & Audit:**
  - *Rate Limiting* pada endpoint publik & login, penyimpanan lampiran privat (`private` disk), serta *Activity Log* setiap aksi petugas.

---

## Pembagian Role & Hak Akses Pengguna

1. **Warga / Masyarakat (Publik - Tanpa Login)**
   - Mengakses beranda informasi desa, mengajukan permohonan surat online, mengirim pengaduan/aspirasi, melacak status tiket, dan mengunduh surat resmi PDF jika telah selesai.
2. **Admin Desa / Petugas Pelayanan (`role: admin`)**
   - Login ke panel admin, melihat statistik ringkasan, memverifikasi berkas pengajuan surat (dekripsi NIK/No KK), memperbarui status & catatan, menerbitkan surat PDF, mengirim ke WhatsApp warga, serta menindaklanjuti pengaduan.
3. **Super Admin / Kepala Desa (`role: superadmin`)**
   - Memiliki seluruh hak akses Admin ditambah fitur eksklusif: mengelola **Master Jenis Layanan Surat**, mengelola **Akun Petugas Desa**, dan memantau **Log Aktivitas Sistem**.

---

## 1. Dashboard Publik (Beranda Portal Warga)

**Rute:** `/` (`HomeView.vue`)

- Menampilkan profil singkat **Pemerintah Desa Mandiri Sejahtera**, alur pelayanan digital, daftar layanan surat tersedia, serta akses cepat ke pengajuan dan pelacakan tiket.

![Upload Screenshot Dashboard Publik di docs/screenshots/01-dashboard-publik.png](docs/screenshots/01-dashboard-publik.png)

---

## 2. Halaman Pengajuan Surat Online

**Rute:** `/layanan` (`FormLayananView.vue`)

- Warga memilih jenis surat (**SKD**, **SKTM**, **SKU**, **Pengantar KTP/KK**, **Pengantar SKCK**), mengisi data diri (NIK, No KK, Nama, No WhatsApp, Alamat, Keperluan), dan mengunggah lampiran syarat.
- Data dienkripsi di browser (*in-transit encryption*) sebelum dikirim, lalu menghasilkan **Nomor Tiket**.

![Upload Screenshot Halaman Pengajuan Surat di docs/screenshots/02-halaman-pengajuan-surat.png](docs/screenshots/02-halaman-pengajuan-surat.png)

---

## 3. Halaman Pengaduan & Aspirasi Warga

**Rute:** `/pengaduan` (`FormPengaduanView.vue`)

- Sarana penyampaian laporan, keluhan, atau aspirasi warga terkait fasilitas/pelayanan desa.
- Mendukung pelampiran bukti foto/dokumen serta menghasilkan **Nomor Tiket Pengaduan** untuk dipantau progres penanganannya.

![Upload Screenshot Halaman Pengaduan di docs/screenshots/03-halaman-pengaduan.png](docs/screenshots/03-halaman-pengaduan.png)

---

## 4. Fitur Pelacakan Status Tiket Publik

**Rute:** `/lacak` (`TrackingView.vue`)

- Warga memasukkan nomor tiket untuk melihat status terkini (`pending`, `diproses`, `selesai`, `ditolak`) dan catatan resmi petugas.
- **Privasi Terlindungi:** Data pribadi (NIK, Nama, Alamat) tidak ditampilkan di portal lacak publik.
- Jika status `selesai`, warga dapat langsung melihat preview & mengunduh **File PDF Surat Resmi**.

![Upload Screenshot Halaman Lacak Tiket di docs/screenshots/04-halaman-lacak-tiket.png](docs/screenshots/04-halaman-lacak-tiket.png)

---

## 5. Halaman Login Admin & Kepala Desa

**Rute:** `/admin/login` (`LoginView.vue`)

- Gerbang autentikasi aman berbasis **Laravel Sanctum** dengan proteksi *rate limiting* (maksimal 10 percobaan per menit).
- Mengarahkan pengguna yang berhasil masuk ke Dashboard Admin sesuai role (`admin` atau `superadmin`).

![Upload Screenshot Halaman Login di docs/screenshots/05-halaman-login.png](docs/screenshots/05-halaman-login.png)

---

## 6. Dashboard Role Admin (Petugas Layanan)

**Rute:** `/admin/dashboard` (`DashboardView.vue`)

- Menampilkan ringkasan statistik pengajuan surat & pengaduan warga berdasarkan status (*Menunggu*, *Diproses*, *Selesai*, *Ditolak*) serta pintasan antrean verifikasi.

![Upload Screenshot Dashboard Admin di docs/screenshots/06-dashboard-admin.png](docs/screenshots/06-dashboard-admin.png)

---

## 7. Dashboard Role Super Admin (Kepala Desa)

**Rute:** `/admin/dashboard` (`DashboardView.vue` + Menu Navigasi Super Admin)

- Menampilkan statistik menyeluruh disertai menu khusus **Super Admin** pada sidebar:
  - **Master Layanan Surat** (`/admin/master-layanan`)
  - **Monitoring Log Aktivitas** (`/admin/log-aktivitas`)
  - **Kelola Akun Petugas** (`/admin/kelola-petugas`)

![Upload Screenshot Dashboard Super Admin di docs/screenshots/07-dashboard-superadmin.png](docs/screenshots/07-dashboard-superadmin.png)

---

## 8. Fitur Detail Pengajuan & Dekripsi Data Warga

**Rute:** `/admin/layanan/:id` (`AdminServiceDetailView.vue`)

- Mendekripsi data sensitif warga (**NIK**, **No KK**, **No WhatsApp**, **Alamat**) khusus untuk sesi petugas yang terautentikasi.
- Petugas dapat memeriksa preview & mengunduh berkas lampiran privat (KTP/KK/Pengantar RT), mengubah status, dan menambahkan catatan.

![Upload Screenshot Detail Pengajuan Admin di docs/screenshots/08-fitur-detail-pengajuan.png](docs/screenshots/08-fitur-detail-pengajuan.png)

---

## 9. Fitur Surat Resmi PDF, TTE QR Code & Kirim WhatsApp

**Komponen:** `OfficialLetterModal.vue` + `OfficialLetterService.php`

- Surat resmi format **A4 1 halaman bersih** (kop surat berlogo, data pemohon rapi tanpa bingkai tabel, QR Code TTE Kepala Desa).
- Saat disetujui/selesai, sistem otomatis menerbitkan nomor surat, mengunduh **File PDF (`.pdf`)**, dan mengirimkannya ke **WhatsApp pemohon** (via Gateway API atau WhatsApp Web).

![Upload Screenshot Fitur Surat PDF dan WhatsApp di docs/screenshots/09-fitur-surat-pdf-whatsapp.png](docs/screenshots/09-fitur-surat-pdf-whatsapp.png)

---

## 10. Fitur Manajemen Pengaduan Warga

**Rute:** `/admin/pengaduan` & `/admin/pengaduan/:id` (`AdminComplaintsView.vue`, `AdminComplaintDetailView.vue`)

- Daftar seluruh laporan/aspirasi warga dengan filter status dan pencarian.
- Petugas dapat meninjau detail keluhan beserta lampiran, memperbarui status penanganan, dan memberikan tanggapan resmi.

![Upload Screenshot Manajemen Pengaduan di docs/screenshots/10-fitur-manajemen-pengaduan.png](docs/screenshots/10-fitur-manajemen-pengaduan.png)

---

## 11. Fitur Super Admin: Master Jenis Layanan Surat

**Rute:** `/admin/master-layanan` (`SuperAdminServiceTypesView.vue`)

- Kepala Desa / Super Admin dapat menambah, mengubah, mengaktifkan/menonaktifkan, atau menghapus jenis layanan surat beserta daftar dokumen persyaratan yang wajib diunggah warga.

![Upload Screenshot Master Layanan Surat di docs/screenshots/11-fitur-master-layanan.png](docs/screenshots/11-fitur-master-layanan.png)

---

## 12. Fitur Super Admin: Kelola Petugas & Log Aktivitas

**Rute:** `/admin/kelola-petugas` & `/admin/log-aktivitas`

- **Kelola Petugas (`SuperAdminUsersView.vue`):** Tambah, edit, dan hapus akun staf/admin desa.
- **Log Aktivitas (`SuperAdminActivityLogsView.vue`):** Audit trail seluruh aktivitas penting sistem (login, perubahan status layanan, penerbitan surat, dll).

![Upload Screenshot Kelola Petugas dan Log Aktivitas di docs/screenshots/12-fitur-user-dan-log-aktivitas.png](docs/screenshots/12-fitur-user-dan-log-aktivitas.png)

---

<!-- _class: lead -->
# Terima Kasih
## Sistem Informasi Pelayanan & Pengaduan Desa Online
### Pemerintah Desa Mandiri Sejahtera

> **Tips Export ke File `.pptx`:**  
> Buka `PRESENTASI_PROJEK.md` menggunakan ekstensi **Marp for VS Code** lalu pilih **Export Slide Deck → PowerPoint (`.pptx`)**, atau jalankan perintah:  
> `npx @marp-team/marp-cli PRESENTASI_PROJEK.md --pptx`
