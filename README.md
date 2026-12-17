<p align="center">
  <img src="gambar/logo/logo-simpres.png" alt="SIMPRES" width="160">
</p>

<h1 align="center">SIMPRES</h1>

<p align="center">
  Aplikasi presensi pegawai berbasis lokasi untuk <b>UPTD Puskesmas Simbang</b>.<br>
  Bukan purwarupa — sudah dipakai pegawai untuk absensi harian.
</p>

<p align="center">
  <a href="https://simpres.tkj3a.my.id/app/">Coba versi web</a> ·
  <a href="https://github.com/VibeCoderFinalBoss99/SIMPRES/releases/latest">Unduh APK</a>
</p>

---

## Apa yang dikerjakan

Puskesmas Simbang masih mencatat kehadiran pegawai di buku. Rekap bulanan dikerjakan
manual, dan tidak ada cara memastikan seseorang benar-benar berada di Puskesmas saat
menulis jam masuknya.

SIMPRES memindahkan itu ke satu sistem: pegawai absen dari ponsel, server yang menentukan
sah atau tidaknya berdasarkan jarak ke titik Puskesmas, dan admin menarik rekap bulanan
dalam bentuk Excel kapan saja.

Repositori ini adalah **etalase**. Kode sumbernya tidak dibuka karena aplikasinya
sedang berjalan dengan data pegawai yang sebenarnya.

## Tiga keputusan teknis yang paling berpengaruh

**1. Keputusan sah atau tidaknya absensi dibuat di server, bukan di ponsel.**
Ponsel hanya mengirim koordinat dan foto. Server yang menghitung jaraknya ke titik kerja,
mencocokkan dengan jadwal shift hari itu, lalu memutuskan. Aplikasi yang dibongkar atau
dimodifikasi tidak bisa memalsukan absensi, karena tidak ada keputusan apa pun yang
dititipkan padanya. Lokasi palsu dan emulator ditolak terpisah.

**2. Aplikasi web-nya memakai tata letak yang sama persis dengan aplikasi Android.**
Pegawai yang memakai iPhone tidak kebagian aplikasi Android. Daripada mendesain ulang
antarmuka kedua, berkas tata letak XML milik Android diterjemahkan menjadi HTML lewat
skrip, sehingga satu perubahan desain langsung tampil di kedua sisi. Tidak ada dua
tampilan yang perlu dijaga tetap seragam.

**3. Tanpa alat bantu frontend sama sekali di sisi admin.**
Admin Web dibangun dengan Blade dan satu berkas CSS, tanpa Vite atau npm, supaya bisa
dijalankan di shared hosting yang tidak punya akses SSH. Rekap Excel pun ditulis
langsung sebagai berkas `.xlsx` tanpa pustaka tambahan.

## Yang bisa dilakukan

| Pegawai | Admin |
|---|---|
| Absen masuk dan pulang dengan foto wajah | Dashboard kehadiran harian |
| Absen tetap berjalan saat sinyal hilang, lalu dikirim saat tersambung | Kelola data pegawai, unit, dan jadwal |
| Ajukan izin, sakit, dan cuti beserta lampiran | Atur lokasi kerja dan radiusnya |
| Ajukan koreksi absensi untuk tanggal tertentu | Susun roster shift mingguan dan bulanan |
| Laporkan tugas lapangan di luar Puskesmas | Tinjau dan setujui izin, koreksi, tugas lapangan |
| Lihat riwayat dan rekap jam kerja sendiri | Rekap bulanan, ekspor Excel |
| Notifikasi saat pengajuan diputuskan | Audit log setiap keputusan admin |

## Tampilan

### Aplikasi pegawai

| | | |
|---|---|---|
| <img src="gambar/aplikasi/02_login.png" width="230"><br>Masuk | <img src="gambar/aplikasi/05_home.png" width="230"><br>Beranda | <img src="gambar/aplikasi/06_checkin_success.png" width="230"><br>Check-in berhasil |
| <img src="gambar/aplikasi/09_outside.png" width="230"><br>Ditolak di luar radius | <img src="gambar/aplikasi/10_field_duty.png" width="230"><br>Tugas lapangan | <img src="gambar/aplikasi/12_leave_form.png" width="230"><br>Ajukan izin |
| <img src="gambar/aplikasi/11_history.png" width="230"><br>Riwayat | <img src="gambar/aplikasi/11c_schedule.png" width="230"><br>Jadwal | <img src="gambar/aplikasi/15_profile.png" width="230"><br>Profil |

### Admin Web

| | |
|---|---|
| <img src="gambar/admin/02_dashboard.png" width="420"><br>Dashboard | <img src="gambar/admin/03_employees.png" width="420"><br>Data pegawai |
| <img src="gambar/admin/07_roster_week.png" width="420"><br>Roster shift | <img src="gambar/admin/11_submission_detail.png" width="420"><br>Review pengajuan |
| <img src="gambar/admin/12_recap_nonshift.png" width="420"><br>Rekap absensi | <img src="gambar/admin/15_audit.png" width="420"><br>Audit log |

> Semua tangkapan layar di atas memakai **data contoh**, bukan data pegawai yang sebenarnya.

### Video

Tujuh rekaman alur pemakaian ada di [`video/`](video/) — pegawai nonshift, pegawai shift,
petugas lapangan, admin web, integrasi aplikasi dan web, notifikasi, dan sinkronisasi.

## Rancangan

| | |
|---|---|
| <img src="gambar/diagram/erd_simpres.png" width="420"><br>ERD — 10 tabel | <img src="gambar/diagram/flowchart_absensi.png" width="420"><br>Alur absensi |

## Dibangun dengan

**Android** — Kotlin, tata letak XML, Navigation Component, minimum Android 8.0.
Pembaruan terpasang sendiri dari dalam aplikasi, tanpa Play Store.

**Server** — Laravel 13 di PHP 8.3, MariaDB. Token Sanctum untuk aplikasi, sesi biasa
untuk Admin Web. Berjalan di shared hosting.

**Web / iPhone** — PWA yang dihasilkan dari tata letak Android, bisa ditambahkan ke
layar utama lewat Safari.

**Lain-lain** — notifikasi Firebase Cloud Messaging, 34 berkas uji otomatis, dan dua
buku panduan PDF (pegawai dan admin) yang dicetak ulang otomatis setiap rilis dari
tangkapan layar aplikasi yang sedang berjalan.

## Pengembang

**Kelompok 4 — TKJ 3A, Politeknik Negeri Ujung Pandang**

- Januar Khristy Prio Utomo
- Putri Handayani
- Amirah Nahda Nayla Putri
