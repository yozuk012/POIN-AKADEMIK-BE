# Poin Akademik Backend — STIKOM Banyuwangi

Layanan REST API (*backend*) untuk **Sistem Manajemen Poin Kegiatan Mahasiswa STIKOM Banyuwangi**, yang dibangun menggunakan **Node.js** dan **MySQL** untuk menangani pengelolaan data mahasiswa, pengajuan kegiatan, alur validasi poin, serta otorisasi berbasis peran (*role-based access*).

---

## Status Pengelolaan & Kepemilikan Sistem

> **Pemberitahuan Penting:** Repositori ini berfungsi sebagai **arsip kode sumber (*source code archive*)** selama masa pengembangan awal.
> 
> Saat ini, **layanan *backend*, server produksi, serta seluruh operasional database telah resmi diserahkan dan dikelola sepenuhnya oleh pihak institusi kampus STIKOM Banyuwangi** (tim pengelola internal kampus). Saya sudah tidak lagi memegang kendali akses maupun melakukan pemeliharaan (*maintenance*) pada sisi *backend* sistem ini.

---

## Tautan Terkait & Pratinjau Antarmuka

Karena layanan *backend* aktif berada di bawah pengelolaan pihak kampus, pratinjau portofolio untuk sistem ini dijalankan secara mandiri pada sisi *frontend* menggunakan data simulasi (*dummy data*):

- **Repositori Frontend:** [POIN-AKADEMIK-FE](https://github.com/yozuk012/POIN-AKADEMIK-FE)
- **Live Demo (Frontend Only):** [poin-akademik.demo.achmadaldino.my.id/auth](https://poin-akademik.demo.achmadaldino.my.id/auth)

---

## Cakupan Fungsionalitas (Arsip Pengembangan)

- **Autentikasi & Otorisasi:** Manajemen sesi login dan pembatasan hak akses antara peran Mahasiswa dan Admin/Pengelola.
- **Manajemen Pengajuan Poin:** Endpoint REST API untuk pencatatan, pembaruan, dan pengunggahan bukti kegiatan mahasiswa.
- **Alur Validasi & Rekapitulasi:** Pemrosesan persetujuan/penolakan poin oleh pengelola serta agregasi data statistik keaktifan mahasiswa.

---

## Tech Stack

- **Runtime & Framework:** Node.js, Express.js
- **Database:** MySQL
- **CI/CD:** GitHub Actions
