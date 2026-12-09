# Glosarium — Database Engineering

Istilah teknis yang ditemui selama belajar topik ini. Format dan tips: [template-glossary.md](../../../../templates/template-glossary.md). Entri awal ditulis mentor dari sesi pertama; pelajar diminta menulis ulang dengan kata sendiri saat `"kuis ulang"`.

| Istilah (asli) | Padanan Indonesia | Penjelasan dengan Kata Sendiri | Contoh / Konteks | Pertama Ditemui |
|---|---|---|---|---|
| *role* | peran | Di PostgreSQL, "user" dan "group" sama-sama role; role yang boleh login bisa disebut user. | `CREATE ROLE app_user LOGIN;` | 2026-12-07 |
| *superuser* | superuser | Role yang melewati hampir semua pembatasan, termasuk trigger dan hak per tabel. | `postgres` bawaan | 2026-12-07 |
| *owner* | pemilik objek | Role yang membuat (atau diberi kepemilikan atas) sebuah objek; berkuasa penuh atas objek itu saja. | Pemilik tabel boleh `TRUNCATE`, `DROP`, mematikan trigger pada tabelnya | 2026-12-07 |
| `GRANT` / `REVOKE` | beri / cabut hak | Memberi atau mencabut hak tertentu (`SELECT`, `INSERT`, ...) pada objek untuk sebuah role. | `GRANT INSERT, SELECT ON audit_log TO app_role;` | 2026-12-07 |
| *least privilege* | hak akses minimum | Memberi hanya hak yang benar-benar dibutuhkan. | Role aplikasi tanpa `DELETE` pada tabel audit | 2026-12-07 |
| *blast radius* | jangkauan dampak | Seberapa jauh kerusakan menyebar bila satu komponen dibobol. | Backend dengan `INSERT, SELECT` saja membatasi apa yang bisa dirusak penyerang | 2026-12-07 |
| *trigger* | pemicu | Fungsi yang dijalankan database otomatis saat peristiwa tertentu. *Row-level* untuk `INSERT/UPDATE/DELETE`; *statement-level* untuk perintah seperti `TRUNCATE`. | `BEFORE DELETE ... FOR EACH ROW` | 2026-12-07 |
| *immutable* (log) | tidak dapat diubah | Catatan yang hanya boleh ditambah, tidak diubah atau dihapus. Di database hanya bisa ditegakkan sebagian: trigger melindungi dari kecelakaan, hak akses dari penyerang di level aplikasi, tidak dari pemilik atau superuser. | Tabel audit | 2026-12-07 |
| *declarative partitioning* | partisi deklaratif | Satu tabel logis dipecah menjadi beberapa tabel fisik menurut kolom kunci (mis. rentang waktu). | `PARTITION BY RANGE (created_at)` | 2026-12-07 |
| *retention* | retensi | Kebijakan berapa lama data disimpan sebelum dihapus atau diarsipkan. | Log operasional disimpan beberapa bulan atau tahun menurut kebijakan | 2026-12-07 |
| `DETACH PARTITION` | lepas partisi | Melepas sebuah partisi dari tabel induk menjadi tabel mandiri, sebelum diarsipkan atau di-`DROP`. Diduga tidak memicu trigger row-level (tersirat di dokumentasi, belum dikutip eksplisit; uji sendiri). | Pembersihan log bulanan | 2026-12-07 |
| `TRUNCATE` | kosongkan tabel | Menghapus seluruh isi tabel sekaligus tanpa memicu trigger row-level; butuh trigger statement-level atau pembatasan hak untuk dicegah. | Celah umum pada tabel yang "dilindungi" trigger `DELETE` | 2026-12-07 |
