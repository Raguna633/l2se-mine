# Keamanan Siber (*Cybersecurity*)

> Membangun *mental model* keamanan siber dari level arsitektur (kerangka kerja enterprise) turun ke mekanisme di bawahnya (identitas, kriptografi, jaringan, aplikasi). Dokumen jangkar awal: *DoD Cybersecurity Reference Architecture v5.0* (30 Januari 2023). Pelajar: Raguna (engineer, Java/Spring Boot), sehingga jembatan konsep utamanya adalah Spring Security.

---

## 1. Ikhtisar & Target
* **Target Kompetensi:** Mampu menjelaskan dengan kata sendiri (a) prinsip *zero trust* dan alasan di baliknya, (b) delapan aktivitas operasional dan lima kapabilitas pada dokumen DoD, (c) mekanisme di bawah tiap kapabilitas (mis. sesi/token, TLS, segmentasi jaringan, *logging*), dan (d) menerapkannya pada backend (Spring Boot, lalu Go) lewat *threat modeling* dan eksperimen.
* **Alokasi Waktu:** `[perlu dilengkapi]`
* **Prasyarat:** HTTP dan REST, dasar Spring Security (`Controller → Service → Repository`), jaringan dasar (IP, TCP, DNS). Bila jaringan belum kuat, kerjakan Fase Networking di [roadmap CS](../computer-science/roadmap.md) berdampingan.
* **Jenjang Sasaran:** *Engineer* junior (±1 tahun).
* **Kaitan Dunia Nyata:** Zero trust, segmentasi, dan *continuous monitoring* adalah dasar desain keamanan pada *cloud*, layanan *microservice*, dan lingkungan regulasi ketat. Dokumen DoD memperlihatkan bagaimana organisasi besar menyusunnya.

> **Catatan:** Dokumen DoD adalah kerangka tingkat atas, bukan teks pengantar. Dipakai sebagai peta; pemahaman dibangun lewat sumber dasar dan eksperimen di bawahnya.

---

## 2. Roadmap / Silabus Pembelajaran

Status awal: diagnosis dimulai dari *authentication* vs *authorization* dan *zero trust* (lihat log).

| Fase / Modul | Materi Pokok | Kaitan ke Dokumen DoD | Sumber Belajar | Status |
|---|---|---|---|---|
| **0. Peta & prinsip** | Tujuan, prinsip, asumsi, batasan; definisi *zero trust* yang tepat | Bab 1 (AV-1) | Dokumen DoD bab 1; NIST SP 800-207 | [x] Selesai 2026-11-19 (3 celah masuk kuis ulang) |
| **1. Identity (Identify & Manage)** | Enumerasi user/device/service; manajemen user, device, konfigurasi | Bab 2.1–2.2, 3.1 | Dokumen DoD; dokumentasi Spring Security | [~] Dijeda 2026-12-03 (studi kasus *service identity* selesai; bab 3.1.1 *user enumeration* dibahas; belum: 3.1.2 *device enumeration*, bab 2.2) |
| **2. AuthN, AuthZ & sesi** | Sesi vs token, JWT, OAuth2/OIDC, RBAC vs ABAC, *least privilege* | Bab 3.2.1 | Dokumen resmi OAuth 2.0 (RFC 6749) dan OIDC; lab Spring Security | [ ] Belum |
| **3. Proteksi data** | Tagging data, enkripsi saat disimpan dan dikirim, dasar TLS | Bab 2.4, 3.2.2 | RFC 8446 (TLS 1.3); eksperimen `openssl`, Wireshark | [ ] Belum |
| **4. Kontrol jaringan** | Segmentasi makro/mikro, *firewall*, *service-to-service* trust | Bab 2.3, 3.2.3 | Dokumen DoD; eksperimen Docker network | [ ] Belum |
| **5. Keamanan aplikasi** | Validasi input, injeksi, XSS, CSRF, kontrol akses rusak | Bab 3.2.4 | OWASP Top 10, OWASP ASVS (verifikasi versi terbaru) | [ ] Belum |
| **6. Detect & Analyze** | *Logging*, deteksi anomali, observability keamanan | Bab 2.5–2.6, 3.3 | Dokumen DoD; lab *logging* di backend | [ ] Belum |
| **7. Respond, Recover & Automate** | Respons insiden, otomasi, orkestrasi, *threat intelligence* | Bab 2.7–2.8, 3.4–3.5 | Dokumen DoD | [ ] Belum |
| **8. Ekstensi** | Cloud, cross domain, control systems, space systems | Bab 4 | Dokumen DoD bab 4 | [ ] Belum |

Urutan ini usulan awal. Bisa disesuaikan dengan `"sesuaikan topik keamanan siber"`.

---

## 3. Sumber Rujukan Utama & Tokoh Kunci
* **Dokumen jangkar:** *DoD Cybersecurity Reference Architecture, Version 5.0* (DoD CIO, 30 Januari 2023), berkas `CS-UNC-Architecture.pdf` milik pelajar. Salinan pribadi (akses baca publik): [Google Drive](https://drive.google.com/file/d/1BmqsvtKr4OrUW-52liPRK56JR1oV_2HF/view?usp=drive_link). Salinan lokal ada di `projects/` (tidak dilacak Git). Sumber resmi DoD CIO (URL dari pelajar): [CS-Ref-Architecture.pdf](https://dodcio.defense.gov/Portals/0/Documents/Library/CS-Ref-Architecture.pdf); diverifikasi pelajar lewat peramban pada 2026-12-07: Versi 5.0, 30 Januari 2023 (mentor tidak dapat mengaksesnya secara otomatis, HTTP 403). Sampul dokumen, baik di URL maupun di salinan lokal, bertanda *UNCLASSIFIED — CLEARED For Open Publication* (DoD Office of Prepublication and Security Review, 7 Feb 2023).
* **Terjemahan Indonesia (tidak resmi, untuk belajar):** [notes/dod-csra-v5-terjemahan-id.md](notes/dod-csra-v5-terjemahan-id.md). Rujukan yang berlaku tetap dokumen asli.
* **Standar & paper kunci (verifikasi versi terbaru sebelum dikutip):** NIST SP 800-207 *Zero Trust Architecture*; OWASP Top 10; OWASP ASVS; RFC 8446 (TLS 1.3); RFC 6749 (OAuth 2.0).
* **Buku:** Ross Anderson, *Security Engineering* (edisi dan akses daring: belum diverifikasi).
* **Kuliah terbuka:** mata kuliah keamanan sistem MIT (nomor dan tahun terbaru: belum diverifikasi, cek saat dibutuhkan).
* **Tools / Lingkungan Praktik:** Spring Boot + Spring Security, `curl`, `openssl`, Wireshark/`tcpdump`, Docker.

---

## 4. Project Showcase & Praktik (`projects/`)

| Nama Proyek / Karya | Jenis | Deskripsi Singkat | Alat / Media | Tautan | Status |
|---|---|---|---|---|---|
| *(Contoh: Threat model layanan Spring Boot sendiri)* | Eksperimen | Petakan aset, batas kepercayaan, ancaman | Diagram + catatan | — | [ ] Rencana |

---

## 5. Struktur Folder Topik Ini
```text
.
├── README.md        # Dokumen ini (roadmap & silabus)
├── notes/           # learning-log.md, glossary.md
└── projects/        # Eksperimen dan lab keamanan (hanya pada sistem milik sendiri)
```

**Etika & keselamatan:** Praktik keamanan ofensif atau pengujian penetrasi hanya boleh dilakukan pada sistem milik sendiri atau lingkungan lab yang sah. Jangan menyerang sistem pihak lain.
