Rancangan basis data aplikasi BIMA Online:

```mermaid
---
title: Basis Data BIMA Online
---
erDiagram
    Users ||--|{ Groups : menjadi
    Groups ||--|{ Privilleges : memiliki
    Users ||--|{ Berita : posting
    Users ||--|{ Penggumuman : posting
    Users ||--|{ Sambutan : posting
    Users ||--|{ Periode : setting
    Users ||--|{ Organisasi : setting
    Level ||--|{ Organisasi : meliputi
    Organisasi ||--|{ Kepengurusan : memiliki
    Periode ||--|{ Kepengurusan : masa
    Organisasi ||--|{ Struktur : memiliki
    Kepengurusan ||--|{ Struktur_Pengurus : digunakan
    Struktur ||--|{ Struktur_Pengurus : digunakan
    Mahasiswa ||--|{ Struktur_Pengurus : menjabat
    Mahasiswa ||--|{ Prestasi : memiliki
    Kepengurusan ||--|{ Kegiatan : memiliki
    Jenis_Kegiatan ||--|{ Kegiatan : termasuk
    Kegiatan ||--|{ Anggaran : memiliki
    Kegiatan ||--|{ Acara : mengandung
    Dokumentasi ||--|{ Kegiatan : memiliki
    Kegiatan ||--|{ Panitia : memiliki
    Mahasiswa ||--|{ Panitia : menjadi
    Panitia ||--|{ Acara : menjalankan
    Users {
        varchar username
        varchar password
        varchar fullname
        varchar email
        int group_id FK
    }
    Groups {
        varchar name
        varchar description
    }
```