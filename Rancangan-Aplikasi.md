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
        CRUD Prestasi
      Proposal dan LPJ
        Verifikasi RKT
        Verifikasi Proposal
        Verifikasi LPJ
    Ormawa
      Data Kepengurusan
      RKT
      Proposal
      LPJ
```