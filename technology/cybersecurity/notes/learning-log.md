# Log Progres Belajar & Daftar Parkir — Keamanan Siber

Berkas ini dipakai pelajar dan AI Mentor untuk riwayat sesi, jadwal `"kuis ulang"`, `"ulasan mingguan"`, dan `"tinjau parkir"`.

---

## 📌 Daftar Parkir (`[PARKIR]`)

- *(Belum ada topik yang diparkir)*

---

## 🔁 Antrean Kuis Ulang (*Spaced Repetition*: 1, 3, 7, 14, 30 Hari)

| Topik / Konsep | Tanggal Belajar Awal | Jadwal Ulang Berikutnya | Status / Catatan Celah Pemahaman |
|---|---|---|---|
| Principle 1.2 *Eliminate unnecessary security controls*: kenapa mengurangi kontrol mengurangi risiko | 2026-11-19 | 2026-12-16 | `[KONSEP]` tertukar dengan *least privilege* (1.1) **empat kali** (11-19 tiga kali, 11-30 sekali lewat contoh laptop). Lulus 11-30 setelah analogi kunci (1.1) vs gembok (1.2) dan kasus lima mekanisme + IP basis. **12-09 lulus tanpa hint:** skenario enam agen (hapus agen kembar = 1.2; non-root = 1.1) dan keputusan menolak fitur tumpang tindih dengan alasan biaya perawatan. Celah kecil: kriteria 1.2 sempat dinyatakan sebagai "konfigurasi persis sama" (yang benar: jumlah mekanisme dan manfaat nyata tiap mekanisme), serta salah hitung sisa agen. Ulang 12-16 dengan skenario baru; uji "apa yang kamu hitung?" |
| Posisi jaringan ≠ identitas (VPN/internal tidak berarti tepercaya) + Soal 3 (argumen skenario + *trade-off* ke non-teknis) | 2026-11-19 | 2026-12-23 | `[EKSEKUSI]` 11-30: 4/5 dengan kerangka. **12-09 tanpa kerangka: isi 4/5, bahasa non-teknis 3/5.** Struktur (tolak → alasan → alternatif → biaya) disusun sendiri; biaya kini muncul. Celah: mekanisme serangan belum disebut (satu laptop sah terkena *malware* / perangkat tamu di Wi-Fi); alternatif awal masih berbasis posisi ("mesin tertentu") sampai ditanya, lalu dijawab benar (login per orang, SSO + role); biaya baru satu sisi (belum: waktu, pemilik perawatan, orang keluar/pindah tim, gesekan pengguna); jargon ("mitigasi", "log audit", "*monitoring*"). Ulang 12-23 dengan skenario baru, fokus bahasa non-teknis |
| Hash vs enkripsi, manajemen kunci, batas pelindungan enkripsi | 2026-11-19 | 2026-12-07 | `[KONSEP]` lulus 11-30 tanpa hint (konsep 5/5; sadar bahwa pod backend yang dikuasai bisa mendekripsi lewat aplikasi). Ulang dengan skenario baru; pelengkap: hash password harus lambat + *salt* (BCrypt) |
| *Zero trust* (penjelasan sebab-akibat dengan kata sendiri) | 2026-11-19 | 2026-12-10 | 4/5 pada 11-30: definisi tepat dan sudah mengalir, tetapi dimulai dari definisi, bukan masalah; klaim "verifikasi memperkecil celah" kurang tepat, seharusnya **memperkecil dampak/jalur gerak setelah masuk** (*least privilege*, *isolation*, *assume breach*) |
| Tiga sifat *service identity* (unik per *workload*, terverifikasi, hak minimum) | 2026-11-30 | 2026-12-07 | `[KONSEP]` nama prinsip (*isolation*) tertukar dengan sifat identitas; "identify services" mengulang masalah. Sifat 3 benar; sifat 1 dan 2 diberikan mentor |

---

## 📝 Riwayat Sesi Belajar

### Log Belajar — 2026-11-19
* **Topik / Subjek:** Fase 0 — Peta & prinsip (DoD CSRA v5.0, bab 1): authN/authZ, zero trust, prinsip 1.1–3.4, asumsi 1.4
* **Fase / Minggu:** Fase 0
* **Mode Belajar:** Kurikulum Penuh
* **Durasi Belajar:** `[perlu dilengkapi]`

#### 1. Yang Sudah Dikuasai
* Beda *authentication* dan *authorization* (penajaman: authN = membuktikan identitas, juga berlaku untuk device dan service).
* *Isolation* dan efek domino (contoh ransomware) serta penerapannya lewat pemisahan network Docker (prediksi Soal 2 benar semua, termasuk pengecoh "port tidak dipublish").
* *Deny by default*, *assume breach* (data terenkripsi tak berguna tanpa kunci), dan alasan kunci tidak boleh di basis data yang sama.
* Hash vs enkripsi: hash untuk verifikasi, enkripsi bila data perlu dibaca balik.
* Tiga asumsi di bagian 1.4.

#### 2. Yang Masih Membingungkan / Salah Paham
* `[KONSEP]` Awalnya mendefinisikan *zero trust* sebagai validasi input ketat; belum mencakup inti (tidak ada kepercayaan berdasarkan lokasi/asal, verifikasi terus-menerus).
* `[KONSEP]` Principle 1.2 tertukar dengan *least privilege*; kontrol dianggap hak akses. Setelah contoh aplikasi A vs B baru paham: tiap kontrol adalah komponen yang bisa salah konfigurasi, sehingga menambah *attack surface*.
* `[KONSEP]` Hashing disebut sebagai bagian dari "kriptografi untuk assume breach"; hash tidak bisa dibaca balik oleh sistem sendiri.
* `[MODEL]` Soal 3 (VPN ≠ identitas) tidak tertangkap; jawaban berupa argumen otoritas ("patuhi prinsip").
* `[EKSEKUSI]` Recover ditulis "backup"; dokumen menekankan waktu pulih yang relevan bagi misi dan *workflow* otomatis.

#### 3. Tugas Penerapan / Lab Sesi Ini
* [ ] Tugas: eksperimen Docker (dua network `frontend`/`backend`; coba `ping`/`nc` dari `web` ke `db` sebelum dan sesudah dipisah) untuk membuktikan prediksi Soal 2.
* Status: Belum dikerjakan

#### 4. Hasil Kuis / Uji Tanpa Bantuan (Skor 0–5)
* Kuis 3 soal: Soal 1 (konsep hash/enkripsi/kunci) benar setelah 1 pertanyaan penuntun; Soal 2 (prediksi network) benar; Soal 3 (skenario atasan) dilewati atas permintaan pelajar dan **tidak dihitung lulus**.
* Skor: `[belum dinilai penuh]`
* Celah pemahaman yang terdeteksi: lihat butir 2.

#### 5. Keputusan & Topik Diparkir
* Keputusan: dokumen DoD dipakai sebagai peta; terjemahan penuh disimpan di `notes/dod-csra-v5-terjemahan-id.md` (tidak resmi; dokumen asli tetap rujukan).
* *(Tidak ada `[PARKIR]` baru)*

#### 6. Rencana & Jadwal Pengulangan (Spaced Repetition)
* Jadwal kuis ulang berikutnya: lihat Antrean Kuis Ulang di atas (mulai 2026-11-20).
* Agenda sesi berikutnya: Fase 1 — Identity (bab 2.1–2.2, 3.1): identitas untuk user, device, dan service.

---

### Log Belajar — 2026-11-30 (sesi dimulai 2026-11-20)
* **Topik / Subjek:** Fase 1 — Identity (bab 2.1–2.2, 3.1), skenario hipotetis: backend Spring memanggil API administratif sebuah layanan internal dengan satu kredensial administratif bersama yang disimpan sebagai Secret di k8s; ditambah kuis ulang yang tertunda
* **Fase / Minggu:** Fase 1
* **Mode Belajar:** Kurikulum Penuh
* **Durasi Belajar:** `[perlu dilengkapi]`

#### 1. Yang Sudah Dikuasai
* Menerapkan *least privilege* dan *eliminate unnecessary controls* ke skenario hipotetis: menyebut pelanggaran (kredensial administratif penuh, aturan akses dan izin API terlalu longgar), dampak, dan solusi (batasi izin API; `NetworkPolicy`).
* Dampak kredensial bersama: mencabut/rotasi mempengaruhi semua service; usul akun per service.
* Password statis tidak membuktikan identitas *workload*: server hanya memeriksa password, penyerang yang menyalin password dari pod bisa memakainya dari luar cluster.
* Kasus IP basis dalam aturan berlapis: dua akibat (request sah ditolak / pod atau penyerang lain lolos) dan kaitannya ke posisi ≠ identitas.
* 1.2 dirangkum dengan kata sendiri: mekanisme tumpang tindih tanpa manfaat nyata menambah biaya perawatan dan risiko terlupakan.
* Soal 3 (argumen ke atasan) skor 4/5 dengan kerangka (lihat Antrean Kuis Ulang).

#### 2. Yang Masih Membingungkan / Salah Paham
* `[KONSEP]` 1.2 vs 1.1 tertukar lagi: contoh laptop dengan hak administrator adalah 1.1 (ukuran kunci), bukan 1.2 (jumlah gembok). Jawaban 1 ("aturan akses bertambah") belum menjelaskan kenapa penambahan berisiko. Kebuntuan terjadi dua kali sebelum skenario lima mekanisme tumpang tindih membuatnya jelas.
* `[KONSEP]` Nama prinsip tertukar dengan sifat identitas ("isolation", "identify services").
* `[EKSEKUSI]` Meminta melewati soal skenario/argumen non-teknis dua kali; "enkripsi" dipakai sebagai nilai utama mTLS padahal nilai utamanya membuktikan identitas.
* Sumber: dokumentasi resmi produk server yang relevan perlu dicari sendiri (halaman spesifik izin API dan aturan akses `[perlu dilengkapi]`). Nama perintah administratif tertentu serta dukungan mTLS/token pada produk itu **belum diverifikasi**.

#### 3. Tugas Penerapan / Lab Sesi Ini
* [ ] Eksperimen Docker dua network (dari Fase 0): belum dikerjakan.
* [ ] Baru: cari dokumentasi produk server yang relevan tentang izin API dan aturan akses, dan cek apakah ada pilihan autentikasi API selain password administratif statis (OAuth/token atau mTLS).

#### 4. Hasil Kuis / Uji Tanpa Bantuan (Skor 0–5)
* Kuis ulang 1.2: lulus setelah beberapa percobaan dan hint bertingkat (bukan tanpa hint).
* Soal 3: 4/5 (dengan kerangka langkah demi langkah).
* Kuis hash vs enkripsi (skenario tiga data: password, nomor telepon, token API pihak ketiga; plus pod backend dikuasai): konsep 5/5 tanpa hint. Enkripsi saat disimpan melindungi dari *dump* DB/cadangan/disk, **tidak** dari aplikasi yang dikuasai; butuh *least privilege* pada akses kunci, pencatatan akses kunci, dan *isolation*.
* Kuis *zero trust* (penjelasan mengalir): 4/5 (lihat Antrean Kuis Ulang).

#### 5. Keputusan & Topik Diparkir
* *(Tidak ada `[PARKIR]` baru)*

#### 6. Rencana & Jadwal Pengulangan (Spaced Repetition)
* Lihat Antrean Kuis Ulang (1.2 → 2026-12-03; posisi ≠ identitas/Soal 3 → 2026-12-04; sifat *service identity* → 2026-12-07).
* Agenda sesi berikutnya: bab 3.1 (enumerasi dan manajemen identitas user, device, service); kuis ulang sesuai jadwal (1.2 pada 12-03, posisi ≠ identitas/Soal 3 pada 12-04).

---

### Log Belajar — 2026-12-03 (sesi sebagian; dihentikan atas permintaan pelajar untuk pindah topik)
* **Topik / Subjek:** Fase 1 — Identity, bab 3.1 (C.1 *Identify*): *user enumeration* (3.1.1), dikaitkan ke bab 2.1 (A.1)
* **Fase / Minggu:** Fase 1
* **Mode Belajar:** Kurikulum Penuh
* **Durasi Belajar:** `[perlu dilengkapi]`

#### 1. Yang Sudah Dikuasai
* *Enumeration* = mengidentifikasi karakteristik sistem (*username*, alamat perangkat/jaringan, layanan); bab 2.1.1 menegaskan akun non-manusia ikut dienumerasi.
* Tanpa inventaris identitas, pembela tidak bisa memastikan pencabutan akses tuntas (pelajar menjawab "tidak yakin" pada skenario kredensial administratif bersama).
* Pelajar sendiri mengaitkannya ke **investigasi** (ya: log menunjukkan identitas yang sama untuk semua pemanggil, sehingga "siapa yang melakukan" tidak terjawab). Mentor melengkapi: pencabutan, investigasi, deteksi anomali, penilaian dampak.
* Dokumen (3.1.1): pengguna dienumerasi agar autentikasi dan otorisasi efektif; (2.1.3) identifikasi *service* kritis untuk mitigasi *lateral movement* dan *privilege escalation*.

#### 2. Yang Masih Membingungkan / Salah Paham
* `[EKSEKUSI]` Jawaban cenderung singkat dan memantulkan pertanyaan ("untuk memastikan data up to date"); belum menguraikan **kenapa** inventaris cepat basi di Kubernetes (pod dibuat ulang, *scaling*, deploy). Pertanyaan itu **belum terjawab tuntas**.
* Pelajar meminta langsung "apa alasannya?" pada pertanyaan pertama bab ini; setelah petunjuk konkret (skenario kredensial bersama) jawabannya muncul.

#### 3. Tugas Penerapan / Lab Sesi Ini
* [ ] Eksperimen Docker dua network (dari Fase 0): belum dikerjakan.
* [ ] Cari dokumentasi produk server yang relevan tentang izin API dan aturan akses, dan opsi autentikasi API selain password administratif statis: belum dikerjakan.
* [ ] Baru (opsional): daftarkan semua identitas non-manusia yang punya akses ke satu sistem miliknya (akun service, token, kredensial di Secret) sebagai latihan *enumeration*.

#### 4. Hasil Kuis / Uji Tanpa Bantuan (Skor 0–5)
* Tidak ada kuis pada sesi ini. **Kuis ulang 1.2 yang jatuh tempo 2026-12-03 belum dijalankan** (digeser ke sesi berikutnya).

#### 5. Keputusan & Topik Diparkir
* Pelajar memindahkan fokus ke topik lain di percakapan lain; topik keamanan siber dijeda, bukan selesai.
* *(Tidak ada `[PARKIR]` baru)*

#### 6. Rencana & Jadwal Pengulangan (Spaced Repetition)
* **Untuk melanjutkan:** (1) kuis ulang 1.2 (skenario baru, tanpa hint; uji "apa yang dikurangi?") dan posisi ≠ identitas/Soal 3 tanpa kerangka; (2) jawab pertanyaan yang menggantung: kenapa *continuous discovery* dan inventaris otomatis (jawaban diharapkan: identitas di cluster berubah tanpa ada yang memperbarui daftar, sehingga inventaris sekali setahun basi dan tidak bisa dipakai untuk pencabutan, deteksi, atau investigasi); (3) bab 3.1.2 *device enumeration* (ID.AM-1/ID.AM-2, T1595/T1592/T1590) lalu bab 2.2 (A.2 *Manage*: *managed* vs *unmanaged* device, *configuration*).
* Jadwal kuis ulang: lihat Antrean Kuis Ulang (1.2 → 12-03 tertunda; posisi ≠ identitas/Soal 3 → 12-04; hash vs enkripsi → 12-07; sifat *service identity* → 12-07; *zero trust* → 12-10).
