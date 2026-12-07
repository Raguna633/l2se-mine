# Database Engineering (konsep umum & PostgreSQL)

> Memahami database sebagai sistem yang punya alasan di balik setiap rancangannya (model data, transaksi, penyimpanan, indeks, skala), bukan sekadar tempat menyimpan data untuk fitur aplikasi. Konsep umum dipelajari berdampingan dengan PostgreSQL sebagai implementasi acuan, sampai ke internalnya. Pelajar: programmer backend ±1 tahun, kuat di Java/Spring Boot, baru di Go, selama ini memakai database hanya sebagai penunjang fungsionalitas aplikasi.

---

## 1. Ikhtisar & Target
* **Target Kompetensi:** Mampu menjelaskan dengan kata sendiri (a) kenapa database relasional dirancang begitu dan apa yang dijamin transaksi, (b) apa yang terjadi di bawah `INSERT/UPDATE/DELETE` di PostgreSQL (tuple, MVCC, WAL, `VACUUM`), (c) bagaimana memilih indeks dan membaca `EXPLAIN (ANALYZE)`, (d) bagaimana merancang akses (*role*, `GRANT`), integritas, retensi, dan partisi untuk data yang sensitif, serta (e) menguji semuanya lewat eksperimen di database lokal.
* **Alokasi Waktu:** `[perlu dilengkapi]`
* **Prasyarat:** SQL dasar (`SELECT/JOIN/GROUP BY`), pengalaman memakai database lewat Spring Data/JPA atau `pgx`, dasar Docker untuk menjalankan PostgreSQL lokal.
* **Jenjang Sasaran:** *Engineer* junior (±1 tahun).
* **Kaitan Dunia Nyata:** Hampir semua sistem backend bergantung pada database. Keputusan seperti isolation level, indeks, partisi, dan pemisahan role menentukan apakah sistem benar, cepat, dan aman saat datanya membesar atau diserang.

**Prinsip belajar topik ini: satu konsep abstrak, satu praktik di PostgreSQL.** Setiap modul punya sisi abstrak (kenapa dirancang begitu) dan sisi PostgreSQL (bagaimana terlihat nyata). Sebelum menjalankan perintah, pelajar memprediksi hasilnya dulu (Prediksi → Amati → Jelaskan).

**Jembatan dari Spring Boot:**
* `@Transactional` ↔ transaksi dan *isolation level* (Fase 2).
* JPA/Hibernate ↔ SQL tulisan tangan (di Go, memakai `pgx` tanpa ORM).
* HikariCP ↔ `pgxpool` (*connection pool*).

---

## 2. Roadmap / Silabus Pembelajaran

| Fase / Modul | Sisi abstrak | Sisi PostgreSQL | Sumber Belajar | Status |
|---|---|---|---|---|
| **1. Model data, integritas & akses** | Model relasional, *constraint*, integritas, *least privilege*, *blast radius* | `CREATE ROLE`, `GRANT`/`REVOKE`, owner vs superuser, trigger, `search_path` | Dokumentasi PostgreSQL bab *Database Roles* dan *Privileges*; Codd (1970) | [~] Berjalan sejak 2026-12-07 |
| **2. Transaksi** | ACID, *isolation level*, anomali (*dirty read*, *lost update*, *write skew*) | `BEGIN/COMMIT`, `READ COMMITTED` vs `REPEATABLE READ` vs `SERIALIZABLE`, `SELECT ... FOR UPDATE` | Dokumentasi PostgreSQL bab *Concurrency Control*; Berenson dkk. (1995); DDIA bab transaksi | [ ] Belum |
| **3. Penyimpanan & MVCC** | Penyimpanan fisik data, kenapa `UPDATE` berarti menulis versi baru | *Heap page*, tuple, `xmin/xmax`, *dead tuples*, `VACUUM`, `pg_stat_*` | CMU 15-445 (storage, MVCC); Suzuki, *The Internals of PostgreSQL* | [ ] Belum |
| **4. Indeks & query** | B-tree, biaya akses, selektivitas, *query planner* | `EXPLAIN (ANALYZE, BUFFERS)`, indeks komposit, *covering index*, paginasi keyset vs `OFFSET` | *Use The Index, Luke* (Winand); dokumentasi PostgreSQL bab *Indexes* dan *Performance Tips* | [ ] Belum |
| **5. Siklus data & skala** | Partisi, retensi, arsip, backup, replikasi dasar | Partisi deklaratif, `DETACH PARTITION`, `pg_dump`/PITR, WAL archiving, *streaming replication* | Dokumentasi PostgreSQL bab *Table Partitioning*, *Backup and Restore*, *High Availability*; DDIA bab replikasi dan partisi | [ ] Belum |
| **6. Internal PostgreSQL** | Arsitektur DBMS, *buffer pool*, *write-ahead logging*, pemulihan (*recovery*) | Proses dan memori PostgreSQL, WAL dan *checkpoint*, *planner/executor*, internal `VACUUM`, membaca kode sumber | Hellerstein dkk., *Architecture of a Database System*; Mohan dkk. (ARIES); Petrov, *Database Internals*; Suzuki; kode sumber PostgreSQL | [ ] Belum |

Urutan ini usulan awal dan boleh disesuaikan dengan kebutuhan pekerjaan lewat `"sesuaikan topik database"`.

---

## 3. Sumber Rujukan Utama & Tokoh Kunci

Verifikasi edisi, versi, dan tautan sebelum dikutip. Hanya sumber yang diketahui nyata yang dicantumkan.

* **Dokumentasi resmi:** PostgreSQL (postgresql.org/docs). Acuan versi 16 (sesuai lingkungan praktik); periksa versi yang dipakai di lingkungan produksi.
* **Buku:**
  * Martin Kleppmann, *Designing Data-Intensive Applications* (edisi: verifikasi).
  * Alex Petrov, *Database Internals* (O'Reilly).
  * Markus Winand, *SQL Performance Explained* / situs *Use The Index, Luke*.
* **Kuliah terbuka:** CMU 15-445/645 *Database Systems* (Andy Pavlo), tersedia daring. Dampingi dengan `"dampingi kuliah [judul/URL]"`; sesi dan tahun terbaru belum diverifikasi.
* **Paper kunci:** E. F. Codd, *A Relational Model of Data for Large Shared Data Banks* (1970); Berenson dkk., *A Critique of ANSI SQL Isolation Levels* (1995); Mohan dkk., *ARIES* (1992); Hellerstein, Stonebraker, Hamilton, *Architecture of a Database System* (2007).
* **Internal PostgreSQL:** Hironobu Suzuki, *The Internals of PostgreSQL* (daring); kode sumber PostgreSQL.
* **Tokoh & komunitas untuk dijelajahi (`"jelajah frontier database"`):** Andy Pavlo (CMU), Martin Kleppmann, komunitas pengembang PostgreSQL.
* **Tools / Lingkungan Praktik:** PostgreSQL 16 via Docker, `psql`, `EXPLAIN`, `pg_stat_*`, `pgx` (Go).

---

## 4. Project Showcase & Praktik (`projects/`)

Satu proyek penyerta yang tumbuh di setiap fase. Studi kasus **dianonimkan**: aplikasi pencatatan kegiatan internal hipotetis, tanpa nama organisasi, nama tabel asli, atau detail sistem nyata.

| Nama Proyek / Karya | Jenis | Deskripsi Singkat | Alat / Media | Tautan | Status |
|---|---|---|---|---|---|
| Rancangan *audit trail* yang tidak bisa diubah (hipotetis) | Eksperimen / desain | Skema `audit_log`, tiga role (`postgres`, pemilik tabel, role aplikasi), trigger, partisi bulanan, *runbook* retensi. Dirancang dan diuji di database lokal | PostgreSQL 16 (Docker), `psql`, catatan keputusan | — | [~] Rencana |

---

## 5. Struktur Folder Topik Ini
```text
.
├── README.md        # Dokumen ini (roadmap & silabus)
├── notes/           # learning-log.md, glossary.md
└── projects/        # Eksperimen dan lab database (hanya pada database lokal/milik sendiri)
```

**Etika & keselamatan:** Praktik dilakukan di database lokal atau lingkungan uji milik sendiri. Jangan menjalankan eksperimen yang merusak (`TRUNCATE`, `DROP`, mematikan trigger) pada database produksi atau milik pihak lain. Jangan memasukkan data pribadi nyata ke data uji, dan jangan menaruh kredensial nyata di catatan. Studi kasus dari pekerjaan nyata ditulis sebagai skenario hipotetis.
