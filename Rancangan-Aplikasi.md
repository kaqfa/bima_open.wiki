## Rancangan Awal Aplikasi BIMA Online

Berikut adalah Rancangan Struktur Aplikasi:

```mermaid
mindmap
  root((BIMA Online))
    Super Admin
      CRUD Users
      CRUD Groups
      CRUD Roles
    Kemahasiswaan
      Informasi
        CRUD Berita
        CRUD Sambutan
        CRUD Pengumuman
      Master Data
        Level Organisasi
        Data Ormawa
        Periode Proposal
      Mahasiswa
        Detail Mahasiswa
        ::icon(fa fa-book)
        CRUD Prestasi Mahasiswa
      Proposal dan LPJ
        Verifikasi Rencana Kegiatan Tahunan
        Verifikasi Proposal
        Verifikasi LPJ
    Ormawa
      Data Kepengurusan
      Rencana Kegiatan Tahunan
      Proposal
      Laporan Pertanggung Jawaban
```