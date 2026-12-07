# Log Progres Belajar & Daftar Parkir — Database Engineering

Berkas ini dipakai pelajar dan AI Mentor untuk riwayat sesi, jadwal `"kuis ulang"`, `"ulasan mingguan"`, dan `"tinjau parkir"`.

---

## 📌 Daftar Parkir (`[PARKIR]`)

- `[PARKIR]` Angka retensi log (berapa lama disimpan) — keputusan pemilik data/sistem dan aturan pelindungan data pribadi, bukan keputusan teknis semata. Jadikan parameter pada rancangan; konfirmasi ke pemilik sistem. (2026-12-07)
- `[PARKIR]` Hash chain pada audit log: penghapusan partisi lama memutus rantai kecuali ada *checkpoint* hash penutup per bulan. Bahas di Fase 5 setelah dasar partisi dikuasai. (2026-12-07)
- `[PARKIR]` Perilaku trigger statement-level `BEFORE TRUNCATE` pada tabel berpartisi (apakah menangkap `TRUNCATE` langsung pada partisi): belum diuji. Uji di database lokal pada Fase 5. (2026-12-07)

---

## 🔁 Antrean Kuis Ulang (*Spaced Repetition*: 1, 3, 7, 14, 30 Hari)

| Topik / Konsep | Tanggal Belajar Awal | Jadwal Ulang Berikutnya | Status / Catatan Celah Pemahaman |
|---|---|---|---|
| Tiga tingkat hak di PostgreSQL: superuser > owner > role dengan `GRANT` | 2026-12-07 | 2026-12-08 | `[KONSEP]` awalnya mengira owner adalah role yang dibatasi administrator; owner sebenarnya berkuasa penuh atas objek miliknya saja. Ulang dengan skenario baru, tanpa hint |
| Kenapa gembok trigger tidak melindungi dari superuser, dan apa yang tetap dilindunginya | 2026-12-07 | 2026-12-08 | Sudah benar bahwa superuser melewati trigger; belum menyebut bahwa trigger tetap berguna untuk kecelakaan/bug aplikasi |
| *Blast radius* dan *least privilege* pada role aplikasi | 2026-12-07 | 2026-12-10 | Sudah benar ("mengurangi jangkauan eksploitasi"); belum menyebut sisa risiko (penyerang masih bisa membaca dan menyisipkan baris palsu) |
| Operasi apa yang tidak memicu trigger row-level (`TRUNCATE`, `DROP`, `DETACH`) | 2026-12-07 | 2026-12-10 | Diberikan mentor, belum diuji pelajar. Uji lewat eksperimen lokal |

---

## 📝 Riwayat Sesi Belajar

### Log Belajar — 2026-12-07
* **Topik / Subjek:** Fase 1 — Akses & integritas: studi kasus hipotetis mekanisme pembersihan (*cleansing*) audit log berumur 6 bulan pada aplikasi pencatatan kegiatan internal. Membandingkan tiga opsi: `DELETE` harian, penghapusan massal tiap 6 bulan, partisi bulanan dengan *drop/detach*.
* **Fase / Minggu:** Fase 1
* **Mode Belajar:** Kurikulum Penuh (topik dibuat dari percakapan verifikasi)
* **Durasi Belajar:** `[perlu dilengkapi]`

#### 1. Yang Sudah Dikuasai
* Trigger *immutable* tidak berguna melawan superuser, karena superuser bisa melewatinya (jawaban pelajar sendiri).
* Memberi backend hak lebih kecil mengurangi jangkauan yang bisa dieksploitasi penyerang.
* Backend yang berjalan 24 jam dan terhubung ke internet adalah permukaan serangan.

#### 2. Yang Masih Membingungkan / Salah Paham
* `[KONSEP]` Awalnya menganggap owner tabel adalah user yang dibatasi administrator. Koreksi: di PostgreSQL "user" adalah role yang boleh login; owner berkuasa penuh atas objeknya (ubah struktur, matikan trigger, `TRUNCATE`, `DROP`) tetapi tidak atas objek lain; superuser di atas semuanya.
* `[MODEL]` Pertanyaan "siapa yang *sebaiknya* jadi owner" dijawab dengan kondisi sekarang (backend), bukan rancangan yang diinginkan. Perlu dilatih memisahkan "apa adanya" dari "seharusnya".
* Diperkenalkan mentor, belum dikuasai: tabel berpartisi mewajibkan kolom partisi masuk primary key; partisi bulan depan harus sudah ada atau `INSERT` gagal; arsip hasil pembersihan masih berisi data pribadi.

#### 3. Tugas Penerapan / Lab Sesi Ini
* [ ] Tugas: jawab pertanyaan lanjutan — bolehkah role aplikasi diberi `UPDATE/DELETE` di tabel bisnis tetapi tidak di tabel audit, dan apa yang diperlukan untuk mengaturnya (`GRANT` per tabel)?
* Status: Belum dikerjakan

#### 4. Hasil Kuis / Uji Tanpa Bantuan (Skor 0–5)
* Belum ada kuis formal. Skor: `[belum dinilai]`
* Celah pemahaman yang terdeteksi: lihat butir 2.

#### 5. Keputusan & Topik Diparkir
* Keputusan: topik dibuat di `engineering/software/database/` (opsi A: konsep umum dengan PostgreSQL sebagai implementasi acuan); cakupan sampai Fase 5 ditambah Fase 6 internal PostgreSQL; studi kasus dianonimkan (aplikasi hipotetis, tanpa nama organisasi atau nama tabel asli). Alasan: kebutuhan pelajar mendalami database secara abstrak sekaligus PostgreSQL.
* Rekomendasi hasil verifikasi untuk studi kasus: partisi bulanan paling kompatibel dengan syarat *immutability*, dengan tiga syarat: role pemilik dipisah dari role aplikasi, primary key menyertakan kolom waktu, dan pembuatan partisi bulan depan diotomasi dengan alarm. Lebih murah dikerjakan sebelum ada data produksi.
* Lihat `[PARKIR]` di atas.

#### 6. Rencana & Jadwal Pengulangan (Spaced Repetition)
* Jadwal kuis ulang berikutnya: 2026-12-08 (+1 hari); lihat Antrean Kuis Ulang.
* Agenda sesi berikutnya: lanjutkan Fase 1 — pemisahan `GRANT` per tabel, lalu eksperimen lokal tiga role di PostgreSQL 16 (Docker).
