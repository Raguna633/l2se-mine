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
| **1. Model data, integritas & akses** | Model relasional, *constraint*, integritas, *least privilege*, *blast radius* | `CREATE ROLE`, `GRANT`/`REVOKE`, owner vs superuser, trigger, `search_path` | Dokumentasi PostgreSQL: *Database Roles* dan *Privileges* (sub-bagian *Data Definition*); Codd (1970) | [~] Berjalan sejak 2026-12-07 |
| **2. Transaksi** | ACID, *isolation level*, anomali (*dirty read*, *lost update*, *write skew*) | `BEGIN/COMMIT`, `READ COMMITTED` vs `REPEATABLE READ` vs `SERIALIZABLE`, `SELECT ... FOR UPDATE` | Dokumentasi PostgreSQL: *Concurrency Control*; Berenson dkk. (1995); DDIA bab *Transactions* | [ ] Belum |
| **3. Penyimpanan & MVCC** | Penyimpanan fisik data, kenapa `UPDATE` berarti menulis versi baru | *Heap page*, tuple, `xmin/xmax`, *dead tuples*, `VACUUM`, `pg_stat_*` | CMU 15-445 (storage, MVCC); Suzuki, *The Internals of PostgreSQL* | [ ] Belum |
| **4. Indeks & query** | B-tree, biaya akses, selektivitas, *query planner* | `EXPLAIN (ANALYZE, BUFFERS)`, indeks komposit, *covering index*, paginasi keyset vs `OFFSET` | *Use The Index, Luke* (Winand); dokumentasi PostgreSQL: *Indexes* dan *Performance Tips* (isi halaman EXPLAIN belum dibuka, cek sebelum dipakai) | [ ] Belum |
| **5. Siklus data & skala** | Partisi, retensi, arsip, backup, replikasi dasar | Partisi deklaratif, `DETACH PARTITION`, `pg_dump`/PITR, WAL archiving, *streaming replication* | Dokumentasi PostgreSQL: *Table Partitioning* (sub-bagian *Data Definition*), *Backup and Restore*, *High Availability, Load Balancing, and Replication*; DDIA bab replikasi dan sharding | [ ] Belum |
| **6. Internal PostgreSQL** | Arsitektur DBMS, *buffer pool*, *write-ahead logging*, pemulihan (*recovery*) | Proses dan memori PostgreSQL, WAL dan *checkpoint*, *planner/executor*, internal `VACUUM`, membaca kode sumber | Hellerstein dkk., *Architecture of a Database System*; Mohan dkk. (ARIES, sebagai pembanding: PostgreSQL memakai prinsip *write-ahead logging* tetapi bukan ARIES persis); Petrov, *Database Internals* (umum, bukan khusus PostgreSQL); Suzuki; kode sumber PostgreSQL | [ ] Belum |

Urutan ini usulan awal dan boleh disesuaikan dengan kebutuhan pekerjaan lewat `"sesuaikan topik database"`.

---

## 3. Sumber Rujukan Utama & Tokoh Kunci

Terakhir diverifikasi lewat internet pada **2026-12-09** (rincian dan batasnya di [learning-log](notes/learning-log.md)). Tanda *belum terkonfirmasi* berarti belum bisa dibuktikan dari sumber primer.

* **Dokumentasi resmi:** PostgreSQL (postgresql.org/docs). Versi terbaru saat ini 19 (rilis 19 November 2026). Versi 16 yang kita pakai sebagai acuan masih didukung sampai 9 November 2028; v17/v18 punya masa dukungan lebih panjang. Rujuk bab dengan **nama bab dan URL slug**, bukan nomor bab, karena nomor bergeser antarversi (mis. `ddl-partitioning.html`, `mvcc.html`). Periksa versi yang dipakai di lingkungan produksi.
* **Buku:**
  * Martin Kleppmann dan Chris Riccomini, *Designing Data-Intensive Applications*, edisi ke-2 (O'Reilly, 2026). Bulan terbit dan jumlah halaman belum konsisten antar sumber; nomor dan judul bab edisi 2 belum terkonfirmasi dari penerbit ("Partitioning" tampaknya berganti nama menjadi "Sharding"). Rujuk dengan nama bab.
  * Alex Petrov, *Database Internals* (O'Reilly, 2019, edisi pertama). Umum (storage engine dan sistem terdistribusi), bukan khusus PostgreSQL.
  * Markus Winand, *Use The Index, Luke* (edisi web gratis; diakses Des 2026), dari buku *SQL Performance Explained* (berbayar). Mencakup PostgreSQL, dites sampai versi 17.
* **Kuliah terbuka:** CMU 15-445/645 *Database Systems* (15445.courses.cs.cmu.edu). Kuliah semester berjalan hanya untuk mahasiswa CMU; penonton luar diarahkan ke video YouTube **Fall 2025** (Andy Pavlo). Halaman Fall 2026 hanya mencantumkan Jignesh Patel. Isinya umum (bukan khusus PostgreSQL), tugasnya berbasis C++. Daftar playlist YouTube lain dan status 15-721 *belum terkonfirmasi*. Dampingi dengan `"dampingi kuliah [judul/URL]"`.
* **Paper kunci (sitasi terkonfirmasi lewat Crossref; teks PDF belum dibaca oleh mentor):**
  * E. F. Codd, *A Relational Model of Data for Large Shared Data Banks*, CACM 13(6), 377–387, 1970, DOI 10.1145/362384.362685.
  * Berenson dkk., *A Critique of ANSI SQL Isolation Levels*, SIGMOD '95, hlm. 1–10, DOI 10.1145/223784.223785 (juga MSR-TR-95-51, PDF gratis di Microsoft Research).
  * Mohan dkk., *ARIES*, ACM TODS 17(1), 94–162, 1992, DOI 10.1145/128765.128770.
  * Hellerstein, Stonebraker, Hamilton, *Architecture of a Database System*, Foundations and Trends in Databases 1(2), 141–259, 2007, DOI 10.1561/1900000002.
* **Internal PostgreSQL:** Hironobu Suzuki, *The Internals of PostgreSQL* (interdb.jp/pg), 12 bab, gratis dibaca daring dan aktif diperbarui. Lisensi bukan terbuka: gratis untuk pendidikan dan nonkomersial. Tidak ada bab khusus *checkpoint*/*recovery* (periksa di bab WAL dan PITR). Kode sumber: repositori resmi `git.postgresql.org` (GitHub hanya *mirror*); mulai dari Developer FAQ di wiki.postgresql.org dan berkas README di `src/backend` (mis. `README.HOT`).
* **Tokoh & komunitas untuk dijelajahi (`"jelajah frontier database"`):** Andy Pavlo dan Jignesh Patel (CMU), Martin Kleppmann, komunitas pengembang PostgreSQL.
* **Tools / Lingkungan Praktik:** PostgreSQL (acuan v16, ulangi eksperimen penting di v17/v18 atau terbaru) via Docker, `psql`, `EXPLAIN`, `pg_stat_*`, `pgx` (Go).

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
