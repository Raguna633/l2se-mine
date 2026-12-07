# Terjemahan Bahasa Indonesia: DoD Cybersecurity Reference Architecture (CSRA) Version 5.0

> **Catatan penerjemahan (diisi oleh mentor, bukan bagian dokumen asli):**
> - Sumber: *Department of Defense (DoD) Cybersecurity Reference Architecture, Version 5.0*, 30 Januari 2023, disusun oleh DoD CIO Cybersecurity Architecture Division. Berkas asli: `CS-UNC-Architecture.pdf` (cap sampul: *Unclassified, Cleared for Open Publication*, 7 Februari 2023).
> - Ini terjemahan tidak resmi untuk keperluan belajar. **Rujukan yang berlaku tetap dokumen asli berbahasa Inggris.**
> - Istilah teknis, nama kerangka kerja, singkatan, dan nama organisasi dipertahankan dalam bahasa Inggris (mis. *zero trust*, *least privilege*, *micro-segmentation*, *threat intelligence*). Bila perlu, makna dijelaskan dalam kurung saat pertama muncul.
> - Penomoran bab dan halaman mengikuti dokumen asli. Gambar dan diagram tidak ikut diterjemahkan; hanya keterangannya yang dicatat.
> - Ditemukan satu ketidaksesuaian pada dokumen asli: pada Document History, versi 1.0 mencatat penyerahan ke AWG "29 November 2013" setelah persetujuan konsensus "15 Desember 2012". Urutan tanggal ini tampak janggal di teks asli. Ditulis apa adanya, belum diverifikasi.

---

## Forward to Version 5.0 (Kata Pengantar Versi 5.0) — hal. 4

Pada tahun 2020, DoD Chief Information Officer (CIO) menyerap *Joint Information Environment* (JIE) ke dalam *DoD Digital Modernization Strategy* (DMS) yang lebih luas. DoD CIO menyetujui *Digital Modernization Infrastructure* (DMI) *Executive Committee* (EXCOM) *Charter* yang meresmikan tata kelola, peran, dan tanggung jawab untuk mengimplementasikan elemen-elemen terpilih dari strategi DMS. Arsitektur JIE selaras dengan *DoD Information Enterprise Architecture*; namun peralihan ke DMS juga menyerap tren historis tersebut.

Pada tahun 2021, E.O. 14028 (*Executive Order* 14028) memerintahkan Pemerintah Federal untuk "membuat perubahan berani dan investasi signifikan" serta menggunakan *zero trust* (ZT) untuk memodernisasi keamanan siber. *Cybersecurity Reference Architecture* (CSRA) versi 5 akan memenuhi keharusan ini bagi DoD dengan menyelaraskan diri pada DMS dan mengintegrasikan prinsip ZT untuk mendefinisikan perlindungan data pada sistem informasi *cloud*, tradisional, dan hibrida. CSRA versi 5 memajukan *defense business systems*, *national security systems*, dan *critical infrastructure / key resources* milik DoD melalui evolusi untuk mengintegrasikan prinsip ZT.

Evolusi ini adalah pendekatan DoD untuk memenuhi maksud yang dijelaskan dalam Section 3 E.O. 14028, *Improving the Nation's Cybersecurity*, dan Section 1 *National Security Memorandum* 8, *Improving the Cybersecurity of National Security, Department of Defense, and Intelligence Community Systems*, untuk memodernisasi keamanan siber melalui adopsi arsitektur ZT (*zero trust architecture*, ZTA).

---

## Document History (Riwayat Dokumen) — hal. 5

- **CSRA versi 4.2**, persetujuan *Enterprise Architecture Engineering Panel* (EAEP), Januari 2022.
- **Space Cyber Defense Reference Architecture (SCDRA) Addendum**, disetujui oleh *DoD Chief Cybersecurity Architect*, November 2021.
- **CSRA versi 4.11**, adjudikasi EAEP atas koordinasi staf v4.1, Desember 2021.
- **CSRA versi 4.1**, memuat arsitektur keamanan siber *cloud*, Lampiran IPv6, dan Lampiran ZT, Maret 2020.
- **CSRA versi 4.0**, Juni 2016, memberi detail lebih lanjut tentang inspeksi lalu lintas SSL, *Supervisory Control and Data Acquisition* (SCADA) / *Industrial Control Systems* (ICS), dan keamanan perangkat.
- **CSRA versi 3.1**, Agustus 2015, menambah fidelitas pada *architecture viewpoints* yang sebelumnya hanya tersimpan di alat arsitektur yang dipakai menyusun CSRA, dan memperbarui konten untuk konsep seperti *Joint Regional Security Stacks* (JRSS). Versi 3.1 tidak diajukan ke *Enterprise Architecture and Services Board* (EASB) untuk persetujuan karena sifat perubahannya.
- **CSRA versi 3.0**, September 2014, memuat banyak perubahan dari baseline sebelumnya. Judul diubah menjadi *Cybersecurity* menggantikan *Single Security Architecture* (SSA) untuk menyederhanakan nama dan menyelaraskan arsitektur dengan DoDI 8500.01 *Cybersecurity* yang direvisi, DoDI 8530.01 *Cybersecurity Support to DoD Information Network Operations*, dan *Joint Publication* 3-12 *Joint Cyberspace Operations*. Versi 3.0 secara khusus membahas *Cyber Resilience*, JRSS, *Cyberspace Defense Support Services*, dan menyempurnakan *classified fabric*.
- **SSA RA versi 2.0**, November 2013, memuat *view* untuk *classified security domains*, *Unified Capabilities*, *Computer Network Defense*, dan *Enterprise Cross Domain Services*. Paket diajukan ke *DoD Architecture Working Group* (AWG) pada 30 Agustus 2013 dan disetujui oleh *Architecture & Standards Review Group* (ASRG) pada 19 November 2013.
- **SSA RA versi 1.1**, Mei 2013, memuat tambahan konten dari data awal *Integrated Design Team* dan berujung pada persetujuan formal oleh JIE EXCOM pada 2 Mei 2013. Untuk memperlancar proses persetujuan, DoD ASRG diberi wewenang menyetujui semua RA mendatang.
- **SSA RA versi 1.0** mendahului proses pengembangan arsitektur saat ini dan diajukan ke DoD AWG dan DoD ASRG/JIE EXCOM secara bersamaan. Paket *initial capabilities document* diserahkan kepada *DoD Deputy CIO for Cybersecurity* pada 13 Juli 2012, disusul penyerahan ke AWG dan ASRG/EXCOM pada 29 November 2013. Selanjutnya disetujui secara informal melalui konsensus komunitas pada 15 Desember 2012.

---

## Executive Summary (Ringkasan Eksekutif) — hal. 6

*Cybersecurity Reference Architecture* (CSRA) adalah kerangka rujukan (*reference framework*) yang dimaksudkan dipakai DoD untuk memandu modernisasi keamanan siber sebagaimana diwajibkan oleh Section 3 E.O. 14028, *Improving the Nation's Cybersecurity*¹, dan Section 1 *National Security Memorandum on Improving the Cybersecurity of National Security, Department of Defense, and Intelligence Community Systems* (NSM-8)². CSRA akan memajukan *Defense business systems*, *DoD national security systems* (NSS), dan *DoD critical infrastructure / key resources* (CIKR), termasuk *information technology* (IT) dan *operational technology* (OT) DoD, melalui evolusi untuk mengintegrasikan prinsip ZT. Evolusi ini diperlukan untuk memodernisasi keamanan siber melalui adopsi ZTA. CSRA adalah produk yang *threat-informed* (berbasis informasi ancaman) melalui integrasi produk intelijen dan penilaian keamanan siber berbasis ancaman (mis. *DoD Cybersecurity Analysis Review*, DODCAR).

Tujuan CSRA adalah menetapkan karakteristik arsitektur keamanan siber dalam bentuk prinsip, komponen fundamental, kapabilitas, dan *design pattern* untuk menghadapi ancaman yang ada baik di dalam maupun di luar batas jaringan tradisional. Penyelarasan CSRA dengan RA dan *solution architecture* lain harus mencakup perintah dan direktif *command and control* (C2) yang ada. Penyelarasan C2 dan CSRA akan meningkatkan *cyberspace survivability* dan memperkuat ketahanan operasi serta dukungan bagi prajurit (*warfighter*) demi mencapai *integrated deterrence*.

*CSRA Steering Group* (CSRA SG) memiliki upaya pembaruan arsitektur ini dan bermitra dengan para pemangku kepentingan melalui proses kolaboratif yang melibatkan DoD EAEP, berbagai kelompok kerja NSS dan CIKR melalui *Committee on NSS* (CNSS), *DoD Deputy CIO for Cybersecurity*, dan personel DoD lain dari *Combatant Commands, Services, and Agencies* (CC/S/A).

CSRA ditujukan bagi CC/S/A dan mitra misi yang membutuhkan akses ke sumber daya DoD, baik *on premise* maupun di lingkungan *cloud*. CSRA berfungsi sebagai panduan tingkat *enterprise* DoD untuk menetapkan keamanan siber ambang batas (*threshold*) guna mendukung dua hasil strategis: *integrated deterrence* yang diwujudkan oleh aksi respons otomatis, dan *enduring advantages* yang diwujudkan oleh keselarasan perencanaan pengadaan (*procurement planning alignment*).

¹ https://www.federalregister.gov/documents/2021/05/17/2021-10460/improving-the-nations-cybersecurity
² https://www.whitehouse.gov/briefing-room/presidential-actions/2022/01/19/memorandum-on-improving-the-cybersecurity-of-national-security-department-of-defense-and-intelligence-community-systems/

---

## 1. Overview / Summary (AV-1) (Gambaran Umum / Ringkasan) — hal. 7

DoD CIO bertanggung jawab memandu modernisasi keamanan siber untuk NSS dan CIKR yang digunakan DoD. Sebagaimana ditetapkan dalam *National Security Directive* 42, Direktur *National Security Agency* (DIRNSA) ditunjuk sebagai *National Manager* untuk NSS. Kemitraan antara kantor DoD CIO dan NSA memungkinkan evolusi pendekatan DoD dalam memodernisasi keamanan siber untuk mendukung prajurit.

*Cybersecurity Reference Architecture* (CSRA) secara historis memberi panduan keamanan siber bagi keluarga arsitektur yang selaras dengan JIE Enterprise Architecture. Awalnya dikembangkan untuk menyampaikan arahan teknis tingkat *Enterprise* demi memenuhi tujuan keamanan siber JIE dan DoD Information Enterprise. Kini CSRA adalah instrumen untuk memodernisasi keamanan siber DoD sebagaimana diarahkan kepada Pemerintah Federal dalam Section 3 E.O. 14028 dan NSM-8.

Tujuan utama E.O. 14028 dan NSM-8 yang ditangani CSRA adalah: adopsi ZTA, percepatan perpindahan ke layanan *cloud* yang aman, serta pemusatan dan penyederhanaan akses ke data keamanan siber untuk menggerakkan analitik dalam mengidentifikasi dan mengelola risiko keamanan siber.

Inisiatif JIE mengurangi jumlah arsitektur *stove-piped* (terkotak-kotak); namun Komponen DoD tetap menyediakan *cybersecurity suite* sendiri, menerapkan kebijakan keamanan yang dikustomisasi dan sering bertentangan, menyediakan akses pengguna jarak jauh dengan tingkat kontrol keamanan yang berbeda-beda, dan memelihara antarmuka terhubung-Internet yang terpisah. Hasilnya adalah arsitektur yang kompleks dan terpisah-pisah, inspeksi lalu lintas jaringan yang duplikatif, ketidakmampuan menilai postur keamanan dan risiko secara akurat, serta paparan terhadap vektor ancaman dan kerentanan tambahan. Dengan mengembangkan arsitektur berpusat jaringan (*network-centric*) yang dipakai saat ini menjadi arsitektur yang menyertakan elemen berpusat data (*data-centric*) berbasis prinsip ZT, CSRA akan meningkatkan kemampuan komandan memahami risiko keamanan siber untuk mendukung keputusan risiko misi yang terukur, serta kemampuan perencana misi menyelaraskan modernisasi dengan proses pengadaan DoD.

*Viewpoint* DoDAF v2.02 dan model-modelnya dapat dipakai untuk merumuskan pola aktivitas operasional dan sumber dayanya, fungsionalitas tingkat layanan dan sumber dayanya, serta atribut kapabilitas untuk mendukung proses *Joint Capabilities Integration and Development System* (JCIDS). *Design pattern* lain akan digambarkan berdasarkan kebutuhan informasi menggunakan pendekatan *meta-model*. *Meta-model* menjelaskan kemungkinan struktur model, sering kali mencakup prinsip dan elemen, yang juga merupakan model, untuk membangun model spesifik dalam domain yang diminati. Setidaknya, CSRA akan memuat data arsitektur untuk mendukung *Net-Ready* dan *Cyber Survivability Key Performance Parameters* (KPP) sesuai *JCIDS Manual*.

### 1.1. Purpose (Tujuan) — hal. 7–8

Tujuan CSRA adalah menetapkan karakteristik arsitektur keamanan siber dalam bentuk prinsip, komponen fundamental, kapabilitas, dan *design pattern* untuk menghadapi ancaman yang ada baik di dalam maupun di luar batas jaringan tradisional. CSRA memandu modernisasi implementasi keamanan siber melalui integrasi prinsip ZT untuk mendukung mitigasi berbasis *threat intelligence* dan keselarasan perencanaan pengadaan. ZT memuat karakteristik objektif yang memandu karakteristik ambang batas dalam CSRA, agar kapabilitas yang dibutuhkan prajurit memenuhi kriteria *cyber survivability* untuk mendukung *cyber survivability endorsement* (CSE). Pertimbangan *cyber resilience* disertakan untuk mendukung rekayasa *cyber survivability* yang dibutuhkan bagi *mission assurance*. Saat organisasi mengadopsi ZTA, dokumen kebutuhan dan pengadaan perlu mendefinisikan baik persyaratan kinerja ambang batas keamanan siber maupun *cyber resilience* agar mengikat secara kontrak, terukur, dan dapat diuji.

Penyelarasan karakteristik siber suatu sistem dengan CSRA akan mendukung persetujuan *initial capabilities document* (ICD) dan *capability development document* (CDD). Memanfaatkan CSRA sebagai standar untuk menggambarkan atribut keamanan siber dimaksudkan untuk mempersingkat lini masa akuisisi solusi material dalam proses JCIDS.

Dalam ICD, pernyataan *Cyber Survivability Risk Category* (CSRC) dapat memuat proyeksi ancaman siber dan mitigasinya berdasarkan penyelarasan dengan CSRA. Hal ini akan menjadi masukan bagi proses analisis untuk menentukan apakah kapabilitas dapat memenuhi maksud *Cyber Survivability Attributes* (CSA).

CSRA dapat dipakai untuk memberi panduan dalam draf CDD kepada penulis kebutuhan, untuk menyesuaikan subset CSA agar mendukung pengembangan yang konsisten dengan CSRC yang diperbarui dan penilaian ancaman siber intelijen pada *Milestone A*. Analisis biaya yang kokoh atau analisis parameter kinerja spesifik tidak layak dilakukan pada *Milestone A* karena data yang tidak memadai. Analisis perbandingan dapat memberi data bermakna, tetapi diperlukan satu set karakteristik standar. CSRA dapat dipakai untuk mengidentifikasi pendekatan mana yang menjanjikan atau dapat mencapai *Technology Readiness Level* yang diinginkan saat program mencapai produksi awal, alih-alih mencoba penilaian teknis penuh atas semua solusi yang mungkin sejak awal.

CSRA akan diselaraskan dengan CSA untuk mendukung pengukuran dan pengujian adopsi ZTA. Penyelarasan CSRA dengan CSA dimaksudkan untuk menyederhanakan analisis kriteria pemilihan sumber dan mencegah pengadaan kapabilitas yang tidak mendukung hasil ZT.

Tiga hasil teknis (*technical outcomes*) CSRA versi 5 untuk mendorong adopsi ZTA dimaksudkan untuk menghilangkan atau mengurangi *Persistence*, *Privilege Escalation*, dan *Lateral Movement* sebagaimana dijelaskan dalam MITRE ATT&CK®. Hasil tambahan akan ditambahkan berdasarkan adopsi ZT.

- *Authenticated and authorized access to all resources* (akses terautentikasi dan terotorisasi ke semua sumber daya)
- *Access control enforcement based on multiple sources of authoritative data* (penegakan kontrol akses berdasarkan banyak sumber data otoritatif)
- *Automated security responses enable dynamic changes to security controls* (respons keamanan otomatis memungkinkan perubahan dinamis pada kontrol keamanan)

### 1.2. Scope (Lingkup) — hal. 8

CSRA menyediakan kerangka arsitektur untuk memodernisasi keamanan siber DoD dan mendukung penyelesaian tingkat *Target* untuk ZTA. Panduan ini berlaku untuk *defense business systems*, DoD NSS, DoD CIKR, dan IT serta OT DoD lainnya.

### 1.3. Principles (Prinsip) — hal. 8–10

Perang siber bersifat asimetris secara alami, sehingga kontrol yang disesuaikan atau kustom diperlukan untuk mencapai keamanan siber yang memadai; namun, menghilangkan semua risiko dalam sebuah sistem tidak hemat biaya. Agar mitigasi risiko efektif, tiap mitigasi sebaiknya dipilih berdasarkan analisis biaya-manfaat yang *threat-informed*. Menyeimbangkan efek keseluruhan sebuah mitigasi dengan biaya langsungnya memungkinkan arsitek membuat keputusan yang terinformasi berdasarkan profil risiko. Pendekatan yang bertumpu pada pengakuan bahwa ancaman tidak dapat dibatasi pada *authorization boundary*, dan pada analisis biaya-manfaat mitigasi yang diinformasikan oleh penilaian keamanan siber berbasis ancaman, memungkinkan desain keamanan yang memakai kontrol paling efektif untuk ancaman tertentu. Pendekatan ini selaras dengan *National Institute of Standards and Technology* (NIST) *Special Publication* (SP) 800-160 Rev A, *Joint Staff JCIDS CSRC Cyber Survivability Attributes*, *DoD Instruction* (DoDI) 8530.01, dan prinsip ZT yang dijelaskan dalam NIST SP 800-207 serta inisiatif Pemerintah Federal lainnya.

Prinsip arsitektur keamanan siber berikut direkomendasikan untuk mencapai keamanan siber yang memadai dengan memitigasi risiko ke tingkat yang dapat diterima, guna melindungi data, aset, aplikasi, dan layanan DoD (*DoD data, assets, applications, and services*, DAAS). Daftar prinsip yang diperbarui mencerminkan maksud DoD untuk mengadopsi ZTA sesuai E.O. 14028 dan NSM-8.

Melindungi informasi (saat diproses, saat dikirim, dan saat disimpan) adalah fungsi inti arsitektur keamanan mana pun, baik dilakukan dari sudut pandang jaringan maupun data.

**Principle 1: Reduce risk from the inside out** (Kurangi risiko dari dalam ke luar). Pengurangan risiko harus berfokus pada perlindungan DAAS dan jalur aman untuk mengaksesnya.
- **Principle 1.1: Least privilege** (CNSSI 4009). Prinsip ini kritis dan harus dipertimbangkan di setiap titik keputusan di semua pilar ZT, serta diperlukan untuk mencapai kondisi target ZT.
- **Principle 1.2: Eliminate unnecessary security controls** (Hilangkan kontrol keamanan yang tidak perlu). Dibangun di atas *least privilege*; menghapus kontrol berlebihan dalam arsitektur akan mengurangi *attack surface* dan meningkatkan *mission assurance*.
- **Principle 1.3: Isolation.** Isolasi (secara logis maupun fisik) memungkinkan kontrol melalui pembatasan akses dan kebijakan untuk mengurangi risiko bagi jaringan dan aplikasi. Ini mencakup penggunaan segmen jaringan, virtualisasi aplikasi, dan teknologi serta metode lain agar isolasi lebih granular.

**Principle 2: Increase mission assurance through resilience** (Tingkatkan *mission assurance* melalui ketahanan). *Resilience* adalah konsep kunci yang membantu mengukur kemampuan sistem mempertahankan efektivitas dan pulih, terutama saat peristiwa siber sedang berlangsung. Sangat penting menjaga jumlah komponen, elemen, dan kontrol pada tingkat serendah mungkin demi kemudahan penggunaan dan ketahanan.
- **Principle 2.1: Deny by default.** Mengembangkan konsep *deny all / permit by exception* melampaui perangkat jaringan dan mengintegrasikannya ke semua aspek arsitektur akan mendewasakan dan memodernisasi desain. *Resilience* dapat ditingkatkan dengan kontrol yang lebih besar atas aliran data yang diotorisasi dan pengurangan koneksi liar (*rogue connections*) akibat manajemen konfigurasi yang buruk.
- **Principle 2.2: Assume breach.** Asumsi bahwa *malicious cyber actors* (MCA) memiliki akses ke lingkungan adalah konsep kunci bagi evolusi CSRA menuju kondisi target ZT. Prinsip ini dibangun di atas *deny by default* untuk meningkatkan *mission assurance* melalui implementasi mekanisme kriptografi pada setiap kejadian pemrosesan, penyimpanan, dan pengiriman data.
- **Principle 2.3: Recover.** Asumsi pembobolan harus diikuti kemampuan memulihkan fungsionalitas penuh dalam kerangka waktu yang relevan bagi misi. Prinsip ini mewujudkan *Cyberspace Survivability* melalui *workflow* terintegrasi dan otomatis serta langkah keamanan teknis untuk memulihkan akses ke DAAS.

**Principle 3: Enable modernization** (Mendukung modernisasi). Untuk mencapai dan mempertahankan keunggulan keamanan siber, langkah yang tegas dan terencana harus diambil.
- **Principle 3.1: Integrate identity, credential, and access management (ICAM).** Untuk berbagi informasi secara bertanggung jawab dan aman di dalam dan lintas domain keamanan terklasifikasi maupun tidak terklasifikasi, kebijakan dan standar ICAM harus ditetapkan. Mengintegrasikan ICAM antarorganisasi akan memungkinkan interoperabilitas dan membatasi akses hanya bagi pengguna yang berwenang.
- **Principle 3.2: Establish and enforce data tagging.** Kemampuan mengorganisasi informasi secara efisien berdasarkan *tag* sangat penting untuk memodernisasi keamanan siber. *Data tagging* diperlukan untuk mencapai kematangan lanjutan ketiga hasil yang tercantum di Section 1.1.
- **Principle 3.3: Accelerate movement to secure cloud services.** Kemampuan untuk mempercepat memerlukan pendekatan inovatif dalam menyediakan akses aman ke lingkungan *cloud* bagi *continuous integration and continuous delivery* (CI/CD) pada pilar *application/workload*. Layanan *cloud* aman melalui integrasi prinsip ZT memungkinkan akses pengguna yang berwenang ke sumber daya *cloud* sambil membatasi akses pengguna tidak berwenang ke antarmuka aplikasi.
- **Principle 3.4: Standardize and streamline cybersecurity data analytics.** Untuk beradaptasi dengan ancaman baru dan teknologi yang muncul, orkestrasi keamanan sebaiknya diotomasi dan memakai bahasa bersama untuk pengembangan, analisis, dan pelaporan. Visibilitas penuh di semua lapisan diperlukan untuk analitik yang efektif.

### 1.4. Assumptions (Asumsi) — hal. 10

Asumsi di bawah ini mencerminkan maksud DoD untuk mengadopsi ZTA sesuai E.O. 14028 dan NSM-8.

- Setiap pengguna, perangkat, dan aplikasi diautentikasi dan diotorisasi (*every user, device, and application are authenticated and authorized*)
- Kebijakan bersifat dinamis dan keputusan kontrol akses didasarkan pada banyak sumber otoritatif
- Ancaman eksternal dan internal ada dalam arsitektur setiap saat (*external and internal threats exist in the architecture at all times*)

### 1.5. Constraints (Batasan) — hal. 10

- Hukum publik dan panduan Federal
- Kebijakan, instruksi, dan panduan NSS
- Kebijakan DoD CIO, perintah dan direktif USCYBERCOM

### 1.6. Outcomes for the warfighter supported by Cybersecurity Architecture (Hasil bagi prajurit yang didukung Arsitektur Keamanan Siber) — hal. 10

CSRA dimaksudkan mendukung hasil yang lebih efektif bagi prajurit melalui dua cara utama yang dijelaskan dalam *2022 National Defense Strategy*.

**Integrated deterrence.** Untuk meningkatkan *cyberspace survivability* dan menangkal MCA, Departemen harus berinvestasi dalam modernisasi kapabilitas kunci. Adopsi ZTA yang mengintegrasikan visibilitas, analitik, perlindungan data, dan teknik keamanan canggih lainnya akan mengurangi kompleksitas dan memungkinkan otomasi serta orkestrasi aksi respons siber.

**Building enduring advantages.** Proses pengadaan saat ini dibangun untuk memperoleh sistem tertentu, bukan untuk menyelesaikan masalah operasional. Seiring Departemen bergerak menuju eksperimen cepat dan penerjunan teknologi dan kapabilitas baru, maksudnya adalah keselarasan yang lebih baik antara kebutuhan, sumber daya, dan akuisisi. Adopsi ZTA yang dirancang dengan interoperabilitas antara sistem lama (*legacy*) dan sistem modern akan menghadirkan kapabilitas canggih kepada prajurit secara lebih efisien dan efektif.

### 1.7. Architectural Products (Produk Arsitektural) — hal. 10–11

Tabel 1 mencantumkan *view* DoDAF yang dipakai untuk mendokumentasikan tujuan dan maksud CSRA.

| Product | Short Name | Deskripsi |
|---|---|---|
| Overview and Summary | AV-1 | Mendefinisikan lingkup, tujuan, pengguna yang dituju, temuan analitis, asumsi, produk, konteks, alat, dan sumber daya |
| Integrated Dictionary | AV-2 | Definisi untuk kapabilitas, *node*, aktivitas, sistem, dan layanan |
| Operational Concept Graphic | OV-1 | Ringkasan operasional tingkat eksekutif tentang apa yang dimaksudkan arsitektur untuk dilakukan dan bagaimana melakukannya |
| Operational Activity Decomposition | OV-5a | *Operational activity decomposition tree* dari aktivitas yang dibutuhkan dalam arsitektur |
| Capabilities Decomposition | CV-2 | *Capabilities decomposition tree* dari kapabilitas yang dibutuhkan dalam arsitektur |
| Capability Phasing | CV-3 | *Capability phasing* dalam hal dependensi untuk meningkatkan kematangan hasil |
| Capability Dependencies | CV-4 | Menjelaskan dependensi antar kapabilitas yang direncanakan dan mendefinisikan pengelompokan logis kapabilitas |
| Capability to Operational Activities Mapping | CV-6 | Pemetaan antara kapabilitas yang dibutuhkan dan aktivitas yang mewujudkan kapabilitas tersebut |

*Catatan: pada PDF asli, teks tabel ini terpecah antar halaman sehingga urutan kolom kacau saat diekstrak. Pemetaan baris di atas disusun ulang oleh mentor dari urutan deskripsi dan nama produk; sebaiknya dicocokkan dengan tabel asli di hal. 10–11.*

### 1.8. Transition Mapping (Pemetaan Transisi) — hal. 11–12

*Key Components* dari versi CSRA sebelumnya akan diintegrasikan ke dalam pilar ZT, dengan beberapa elemen diselaraskan lewat pemetaan hubungan *many-to-many*.

- **Enterprise Perimeter Protection (EPP):** elemen EPP akan diintegrasikan sebagai aktivitas (A.1–A.6).
- **Core Data Center (CDC):** elemen CDC akan diintegrasikan melalui aktivitas (A.4–A.8), serta melalui kapabilitas *Protect* (C.2) dan *Detect* (C.3).
- **Base/Post/Camp/Station (B/P/C/S):** elemen B/P/C/S akan diintegrasikan melalui aktivitas (A.1–A.6) dan melalui semua kapabilitas tingkat atas (C.1–C.5).
- **JIE Core:** elemen JIE Core akan diintegrasikan melalui aktivitas (A.2, A.3, dan A.5) serta kapabilitas *Protect* (C.2).
- **Enterprise Cybersecurity Suite:** elemen-elemennya akan diintegrasikan di semua aktivitas (A.1–A.8) dan kapabilitas tingkat atas (C.1–C.5).
- **Joint Regional Security Stack (JRSS):** fungsi keamanan yang disediakan JRSS akan diintegrasikan di semua aktivitas (A.1–A.8) dan kapabilitas (C.1–C.5) tingkat atas. *Catatan: JRSS disetujui untuk dihapus dari arsitektur saat ini dengan tanggal akhir yang direncanakan tahun fiskal 2027.*
- **Joint Management Network (JMN):** elemen JMN akan diintegrasikan melalui aktivitas (A.2, A.3, A.6, A.7, dan A.8) dan kapabilitas *Protect* (C.2).
- **Enterprise Operations Centers (EOC):** elemen EOC akan diintegrasikan melalui aktivitas (A.5–A.8).
- **Controlled Network Interfaces:** antarmuka jaringan terkendali akan tetap ada, tetapi dijelaskan dalam bentuk *policy decision point* (PDP) dan *policy enforcement point* (PEP).

---

## 2. Operational Activities Overview (Gambaran Aktivitas Operasional) — hal. 12

CSRA memanfaatkan pilar ZT NSS, kerangka MITRE ATT&CK®³, dan MITRE D3FEND™⁴ untuk menjelaskan aktivitas operasional yang seharusnya ada dalam arsitektur. Pilar ZT NSS terdiri dari *User*, *Device*, *Networks/Environments*, *Applications/Workloads*, *Data*, *Orchestration/Automation*, dan *Analytics/Visibility*. Pilar *Orchestration/Automation* dan *Analytics/Visibility* pada dasarnya bukan kapabilitas keamanan siber dan dapat disediakan oleh bagian lain dari arsitektur *enterprise*. Kedua pilar ini diintegrasikan ke dalam CSRA sebagai aktivitas.

*Gambar 1: OV-1 Operational Concept (diagram; tidak diterjemahkan).*

³ https://attack.mitre.org/
⁴ https://d3fend.mitre.org/

*Gambar 2: OV-5a Operational Activities Decomposition (diagram; tidak diterjemahkan).*

### 2.1. A.1: Identify — hal. 13

Langkah pertama dalam membangun arsitektur yang tangguh dan mengelola risiko keamanan siber adalah pengetahuan rinci tentang DAAS. Pengetahuan ini menjadi *baseline* yang dibutuhkan untuk mendukung aktivitas lain dalam arsitektur. Principle 1 diterapkan dengan mengidentifikasi titik akses di lingkungan dan menetapkan *baseline* kesadaran untuk mengelola risiko. Principle 3.1 kritis untuk mengidentifikasi aktivitas melalui asosiasi atribut dan hak akses dengan setiap pengguna, perangkat, dan layanan yang dikelola. Kebijakan dan standar ICAM ditetapkan berkoordinasi dengan CSRA dan terdapat dalam *reference architecture* terpisah. Aktivitas yang dijelaskan di A.1 dan bagian-bagian berikutnya bergantung pada penggunaan arsitektur ICAM dan integrasi dengan identitas DoD.

#### 2.1.1. Identify users
Akun dengan akses terotorisasi dan *privileged* harus dienumerasi, termasuk akun yang tidak dipakai manusia. Aktivitas ini sebaiknya mendukung *continuous discovery* dan pembaruan inventaris otomatis.

#### 2.1.2. Identify devices
Perangkat dapat bersifat fisik atau virtual dan harus diinventarisasi, bahkan bila perangkat dalam keadaan mati atau *offline*. CSRA mendukung penggunaan perangkat *managed* dan *unmanaged*, yang bergantung pada kemampuan mengidentifikasi semua perangkat. Aktivitas ini sebaiknya mendukung *continuous discovery* dan pembaruan inventaris otomatis.

#### 2.1.3. Identify services
*Services* adalah transaksi dan proses yang menjalankan fungsi, dan harus diidentifikasi dengan tingkat kepentingan yang sama seperti pengguna dan perangkat. Modernisasi keamanan siber mengintegrasikan *cloud computing* yang dapat mencakup layanan internal dan eksternal, tergantung implementasinya. Infrastruktur tanpa desain *cloud computing* pun dapat mencakup layanan eksternal. Identifikasi layanan kritis untuk pencegahan dan mitigasi *lateral movement* dan *privilege escalation*. Aktivitas ini sebaiknya mendukung *continuous discovery* dan pembaruan inventaris otomatis.

### 2.2. A.2: Manage — hal. 13–14

Aktivitas manajemen keamanan siber melindungi DAAS dari MCA melalui kontrol teknis dan administratif, termasuk *change control management* dan *patch management*. Aktivitas di A.2 didukung oleh aktivitas di A.1. Setelah pengguna diidentifikasi, mereka sebaiknya dikelola sesuai strategi ICAM untuk sistem tersebut, didukung Principle 3.1. Perangkat *managed* dan *unmanaged* harus dapat berfungsi bersama di lingkungan yang sama untuk mengadopsi ZTA, tetapi ini memerlukan penerapan Principle 1.1 secara hati-hati untuk melindungi DAAS dengan benar. Selain mengelola perangkat secara langsung, konfigurasi perangkat dan layanan harus dikelola dengan menerapkan Principle 1.2 dan Principle 2.1.

#### 2.2.1. Manage users
Peran dan tanggung jawab keamanan siber harus selaras dengan kebijakan DoD, baik untuk pengguna internal maupun mitra eksternal. "Eksternal" dapat berarti organisasi Federal lain, seperti pada kasus *Cybersecurity Service Provider* (CSSP) yang dibahas di DoDI 8530.01, atau dapat berarti organisasi komersial. Apa pun afiliasinya, semua pengguna harus dikelola sesuai persyaratan keamanan infrastruktur. Aktivitas ini sebaiknya mencakup *change control management* dan pembaruan otomatis.

#### 2.2.2. Manage devices
Perangkat dapat *managed* (milik DoD) dan *unmanaged* (*bring-your-own device*), dan harus mampu mengirim serta menerima informasi status keamanan. Semua perangkat yang dipakai untuk mengakses DAAS harus dikontrol dan dipantau sesuai persyaratan keamanan infrastruktur. Aktivitas ini sebaiknya mencakup *change control management* dan pembaruan otomatis.

#### 2.2.3. Manage configuration
Perangkat dan layanan harus dikonfigurasi untuk menerima kredensial yang valid dan menghubungkan aliran data yang terotorisasi. Semua layanan harus dikelola sesuai persyaratan keamanan infrastruktur. Aktivitas ini sebaiknya mencakup *change control management* dan pembaruan otomatis.

### 2.3. A.3: Control — hal. 14

Segmentasi jaringan dan lingkungan adalah teknik efektif untuk mengurangi *Reconnaissance*, *Execution*, *Defense Evasion*, *Discovery*, *Lateral Movement*, *Collection*, *Command and Control*, *Exfiltration*, dan *Impact* sebagaimana tercantum di MITRE ATT&CK®. Segmentasi jaringan juga akan meningkatkan *Network Isolation* sebagaimana dijelaskan di MITRE D3FEND™. Segmentasi jaringan dan lingkungan pada tingkat *macro* dan *micro* mengimplementasikan Principle 1.3 dengan mengurangi *attack surface* untuk setiap jaringan dan lingkungan. *Macro segmentation* adalah metode membuat segmen berdasarkan kelompok sistem, fungsionalitas, unit organisasi, dan alasan strategis lainnya. *Micro segmentation* adalah metode membuat segmen berdasarkan sistem, layanan, aplikasi, atau transaksi diskrit lainnya.

#### 2.3.1. Macro segment network
*Macro segmentation* jaringan dapat terdiri dari perangkat jaringan fisik dan virtual seperti *firewall* dan *port security*. Meningkatkan segmentasi jaringan melalui *macro segmentation* akan sangat memperbaiki *Network Isolation* (D3FEND™) dan mengurangi *Reconnaissance*, *Execution*, *Defense Evasion*, *Discovery*, *Lateral Movement*, *Collection*, *Command and Control*, *Exfiltration*, dan *Impact* (ATT&CK®).

#### 2.3.2. Micro segment network
*Micro segmentation* jaringan biasanya virtual, tetapi dapat mencakup penerapan perangkat keras pada kasus *cross domain service*. Meningkatkan segmentasi jaringan melalui *micro segmentation* akan sangat memperbaiki *Network Isolation* (D3FEND™) dan mengurangi taktik ATT&CK® yang sama seperti di atas.

#### 2.3.3. Macro segment environment
Metode umum *macro segmentation* lingkungan di DoD adalah isolasi lingkungan *test* dan *development* dari lingkungan *production*. Pada contoh operasional, DoD365 menerapkan *macro segmentation* lewat penggunaan *tenant organization*. Meningkatkan segmentasi melalui *macro segmentation* akan sangat memperbaiki *Network Isolation* (D3FEND™) dan mengurangi taktik ATT&CK® yang sama seperti di atas.

#### 2.3.4. Micro segment environment
Pada contoh sebelumnya, *micro segmentation* dapat berupa perancangan segmen jaringan untuk setiap aplikasi di setiap lingkungan *test* dan *development* guna lebih membatasi jalur komunikasi. Pada contoh operasional yang sama, DoD365 menerapkan *micro segment* di dalam setiap *tenant organization*. Meningkatkan segmentasi melalui *micro segmentation* akan sangat memperbaiki *Network Isolation* (D3FEND™) dan mengurangi taktik ATT&CK® yang sama seperti di atas.

### 2.4. A.4: Protect — hal. 15

Akses ke DAAS harus dikontrol saat informasi DoD diproses, disimpan, ditampilkan, atau dikirim. Ini mencakup dukungan untuk penelitian, pengembangan, serta uji dan evaluasi (*research, development, test and evaluation*, T&E), dan DAAS yang dikontrol DoD yang diakses kontraktor atau entitas lain atas nama DoD. Principle 1.1 diterapkan dengan menetapkan *least privilege* melalui atribut, dan Principle 2.1 diterapkan dengan membatasi akses hanya pada akses terotorisasi melalui teknik kriptografi dan penegakan kebijakan berdasarkan banyak sumber otoritatif.

#### 2.4.1. Tag Data
Menetapkan dan menegakkan *data tagging* dan pelabelan diperlukan untuk mencapai kematangan lanjutan, didukung Principle 3.2. Pada awalnya, aktivitas mencakup *tagging* manual dengan pelacakan otomatis. *Data tagging* dan pelabelan dinamis akan memakai kombinasi metode analisis manual dan otomatis serta beradaptasi cepat terhadap reformasi kebijakan DoD. Pembaruan inventaris berkelanjutan dengan *tagging* dan pelacakan yang kokoh akan dimungkinkan oleh model *machine learning* dan *artificial intelligence*.

#### 2.4.2. Encrypt Data
Teknik enkripsi untuk perlindungan kerahasiaan (*confidentiality*) harus dipakai saat data diproses, disimpan, dan dikirim. Perlindungan yang memadai dapat mencakup enkripsi seluruh perangkat (*full-device*), berbasis *container*, tingkat sesi (*session-level*), dan struktur data terpilih seperti berkas, *record*, atau *field*. Teknik enkripsi diwajibkan untuk lingkungan *cloud* atau jarak jauh sebagaimana dijelaskan di NIST SP 800-171, dan untuk lingkungan internal oleh kebijakan DoD. Aktivitas ini sebaiknya mencakup *change control management* dan *dynamic enforcement*.

#### 2.4.3. Enforce security policies
Akses ke DAAS dengan *least privilege* mempertimbangkan identitas, risiko perangkat, dan atribut lain. Tindakan penegakan kebijakan bersifat dinamis dan mendukung teknik seperti *just-in-time*, *just-enough*, dan penentuan berbasis risiko yang berkelanjutan (*continual risk-based determinations*). Perlindungan data yang diwajibkan kebijakan ditegakkan secara *default*. Aktivitas ini harus mencakup *change control management* dan *dynamic enforcement*.

### 2.5. A.5: Detect — hal. 15–16

Aktivitas anomali harus dideteksi dan diinspeksi untuk analisis risiko terhadap DAAS di kemudian hari. Ini mencakup aktivitas jinak maupun berbahaya yang diamati oleh pengguna, perangkat, atau aplikasi di seluruh jaringan/lingkungan, baik internal maupun eksternal. Inspeksi isi dan pengukuran lalu lintas (*traffic content and measurement inspection*) tidak lagi dapat dibatasi berdasarkan lapisan OSI dan alur pendanaan saat ini. Konsep seperti *authorization boundary* dan *network perimeter* harus berevolusi untuk mencapai kondisi Target ZT. Mempertahankan gagasan administratif dan berpusat jaringan tanpa fokus pada evolusi data dan teknologi memungkinkan taktik MCA termasuk *Persistence*, *Privilege Escalation*, dan *Lateral Movement* sebagaimana dijelaskan di MITRE ATT&CK®. Principle 2.2 diterapkan dengan beroperasi di bawah asumsi bahwa MCA memiliki akses ke lingkungan, dan deteksi berkelanjutan diperlukan untuk mencapai hasil yang diinginkan.

#### 2.5.1. Detect anomalous behavior
Deteksi perilaku anomali bergantung langsung pada identifikasi perilaku *baseline*. Aktivitas ini memperoleh fungsionalitas dari *Identify* dan *Manage* (A.1) untuk menentukan karakteristik *baseline* pengguna, perangkat, dan aplikasi. Di lingkungan DoD, sebagian deteksi fisik dan perilaku dilakukan oleh kontra-intelijen dan keamanan dan bukan bagian dari CSRA; namun hal itu merupakan bagian integral yang diperlukan untuk mencapai hasil yang diinginkan. Penyedia layanan eksternal, seperti CSSP, juga akan melakukan aktivitas ini dan berbagi *cybersecurity threat intelligence* dengan pemilik infrastruktur. Aktivitas ini akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

#### 2.5.2. Inspect traffic content
Inspeksi isi lalu lintas harus terjadi di semua lapisan model OSI sesuai kebutuhan. *Deep packet inspection* sebaiknya tersedia bila berlaku, termasuk inspeksi lalu lintas terenkripsi. Aktivitas ini pada dasarnya bukan aktivitas keamanan siber; CSRA menggunakannya untuk mendukung *Protect and Defend* (A.3).

#### 2.5.3. Inspect traffic measurements
Inspeksi pengukuran lalu lintas seperti *timing*, ukuran paket, metadata, dan pengukuran lalu lintas lainnya harus terjadi di semua lapisan OSI yang memungkinkan. Ini berlaku untuk lalu lintas tidak terenkripsi maupun lalu lintas yang tidak dapat didekripsi. Aktivitas ini bukan semata-mata aktivitas keamanan siber; CSRA menggunakannya untuk mendukung *Protect and Defend* (A.3).

### 2.6. A.6: Analyze — hal. 16

Ketika aktivitas anomali terdeteksi, aktivitas itu harus dianalisis untuk menentukan risiko terhadap DAAS dan dampaknya pada *cyber survivability*. Hasil inspeksi isi dan pengukuran lalu lintas harus dicatat (*logged*) untuk memudahkan pengurangan kebutuhan penyimpanan data dan mempercepat otomasi dan orkestrasi respons. Principle 2.2 diterapkan dengan beroperasi di bawah asumsi bahwa MCA memiliki akses ke lingkungan, dan analisis berkelanjutan diperlukan untuk mencapai hasil yang diinginkan.

#### 2.6.1. Log inspection results
*Logging* adalah aktivitas terpisah karena secara teknis lalu lintas dapat diinspeksi tanpa dicatat. Semua isi dan pengukuran lalu lintas yang diinspeksi (A.4.2) juga harus dicatat (A.4.3). Aktivitas ini bukan semata-mata aktivitas keamanan siber; CSRA menggunakannya untuk mendukung *Protect and Defend* (A.3). *(Catatan penerjemah: rujukan "A.4.2", "A.4.3", dan "Protect and Defend (A.3)" tidak cocok dengan penomoran aktivitas di dokumen ini; inspeksi berada di 2.5.2–2.5.3, logging di 2.6.1, dan A.3 adalah Control. Tampaknya sisa dari versi dokumen sebelumnya. Ditulis apa adanya.)*

#### 2.6.2. Analyze event data
Peristiwa yang terdeteksi dianalisis untuk mengevaluasi risiko terhadap DAAS. Seiring kematangan arsitektur, analisis dan evaluasi berkelanjutan harus diimplementasikan secara dinamis dan granular untuk menyederhanakan analitik data keamanan siber, didukung Principle 3.4. Analisis diperlukan untuk mengidentifikasi dan bereaksi terhadap peristiwa yang terdeteksi serta memproyeksikan dampak peristiwa terhadap akses ke DAAS. Aktivitas ini kemungkinan akan selalu mencakup unsur manusia dan akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

### 2.7. A.7: Automate — hal. 16–17

Respons peristiwa dan insiden serta fungsi terkaitnya harus diotomasi untuk mencapai kondisi Target ZT. Principle 3 diterapkan untuk mencapai dan mempertahankan keunggulan keamanan siber melalui modernisasi. Implementasi PEP yang efektif bergantung pada respons otomatis untuk mengoordinasikan fungsi-fungsinya. Hal ini juga mendukung CI/CD untuk keputusan otorisasi.

#### 2.7.1. Automate policy-based responses
Aktivitas ini akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

#### 2.7.2. Automate event-based responses
Aktivitas ini akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

### 2.8. A.8: Orchestrate — hal. 17

Implementasi PEP yang efektif bergantung pada orkestrasi untuk mengoordinasikan fungsi-fungsinya. Hal ini juga mendukung CI/CD untuk keputusan otorisasi. Meskipun mengimplementasikan CI/CD berada di luar lingkup CSRA, otomasi dan orkestrasi kritis bagi modernisasi keamanan siber secara keseluruhan melalui adopsi ZTA.

#### 2.8.1. Integrate threat intelligence
Aktivitas ini akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

#### 2.8.2. Integrate automated workflows
*Workflow* otomatis yang dimulai secara manual hanyalah fungsionalitas dasar; *workflow* otomatis terintegrasi untuk status pengguna, perangkat, aplikasi, dan jaringan harus diimplementasikan untuk mencapai kondisi Target ZT. Aktivitas ini akan membaik dari waktu ke waktu seiring kemajuan model *machine learning* dan *artificial intelligence*.

---

## 3. Capabilities Overview (Gambaran Kapabilitas) — hal. 17–18

CSRA memanfaatkan NIST *Cybersecurity Framework* (CSF)⁵, taksonomi *Joint Capability Area* (JCA), kerangka MITRE ATT&CK®, dan kerangka MITRE D3FEND™ untuk menjelaskan dan memberi dasar pemikiran bagi kapabilitas yang seharusnya ada dalam arsitektur. NIST CSF menyumbang *Identify*, *Protect*, *Detect*, *Respond*, dan *Recover*; taksonomi JCA memperkuat *Protect*, *Detect*, dan *Recover* melalui JCA 6.3 *Cybersecurity*; kerangka MITRE ATT&CK® dan D3FEND™ menjadi fondasi untuk menjelaskan risiko dalam bentuk ancaman, kerentanan, dan dampak.

⁵ https://www.nist.gov/cyberframework/framework

*Gambar 3: CV-2 Capabilities Decomposition (diagram; tidak diterjemahkan).*

### 3.1. C.1: Identify — hal. 18

Fungsi *Identify* NIST CSF diintegrasikan ke CSRA sebagai kemampuan mengelola risiko keamanan siber menggunakan teknologi dan proses untuk mengidentifikasi DAAS. Principle 1 diterapkan pada kapabilitas *Identify* untuk mengurangi risiko, dengan fokus pada perlindungan DAAS. Penyelarasan kategori *Asset Management* (ID.AM) menyelaraskan proses bisnis DoD untuk manajemen pengguna dan perangkat sesuai kepentingan relatifnya terhadap tujuan strategis dan strategi risiko DoD. Modernisasi CSRA memerlukan identifikasi pengguna dan perangkat melalui enumerasi. *Enumeration* adalah proses mengidentifikasi karakteristik sebuah sistem seperti *username*, alamat perangkat, alamat jaringan, dan layanan.

#### 3.1.1. User enumeration
NIST CSF tidak memuat dukungan khusus untuk identifikasi pengguna, dan taksonomi JCA 2018 juga tidak memuat konsep ini. Hal ini disebabkan metodologi desain berpusat jaringan, dan memerlukan perubahan perspektif untuk memodernisasi keamanan siber demi adopsi ZTA. *Gather Victim Identity Information* (ID: T1589) adalah teknik *reconnaissance* yang tercantum di kerangka MITRE ATT&CK® dan merupakan salah satu tindakan pertama yang mungkin dilakukan MCA. Melakukan teknik yang sama ini secara internal sangat penting untuk memodernisasi keamanan siber. Pengguna harus diidentifikasi melalui enumerasi secara berkelanjutan agar tindakan autentikasi dan otorisasi dapat diselesaikan secara efektif.

#### 3.1.2. Device enumeration
NIST CSF mencakup dukungan pada tingkat *subcategory* baik untuk perangkat dan sistem fisik (ID.AM-1) maupun platform dan aplikasi virtual (ID.AM-2). Taksonomi JCA 2018 tidak memuat konsep ini. Beberapa teknik dijelaskan di kerangka MITRE ATT&CK® termasuk *Active Scanning* (ID: T1595), *Gather Victim Host Information* (ID: T1592), dan *Gather Victim Network Information* (ID: T1590). Perangkat harus diidentifikasi melalui enumerasi secara berkelanjutan agar tindakan autentikasi dan otorisasi dapat diselesaikan secara efektif.

### 3.2. C.2: Protect — hal. 19

Fungsi *Protect* NIST CSF diintegrasikan ke CSRA sebagai kemampuan membatasi atau menahan dampak peristiwa keamanan siber potensial menggunakan kontrol dan teknik keamanan. Principle 1 dan 2 diterapkan untuk mengontrol akses ke data melalui DAAS. Pada tingkat atas, penyelarasan kategori *Protect Information Protection Processes and Procedures* (PR.IP) memastikan kebijakan, proses, dan prosedur dipelihara dan dipakai untuk mendukung perlindungan teknis DAAS. Kapabilitas *Protect* memetakan dan mengonsolidasikan beberapa tingkat NIST CSF, JCA Taxonomy, dan MITRE ATT&CK® untuk menyederhanakan perspektif bagi proses pengadaan.

#### 3.2.1. Authentication and authorization
*Authentication* dan *authorization* bukan istilah baru; perbedaan pada ZTA adalah pendekatan yang lebih komprehensif dan granular yang melindungi data dan sarana untuk mengaksesnya, dibandingkan fokus pada akses tingkat perimeter ke sistem. DoD ICAM selaras dengan istilah NIST CSF *Identity Management, Authentication and Access Control* (CSF PR.AC) dan istilah JCA 6.3.4 *Identity & Access Management*. Konsep sentralnya adalah mengontrol akses fisik dan logis ke sistem informasi bagi pengguna, proses, dan perangkat yang berwenang melalui keputusan yang didasarkan pada risiko akses tidak sah terhadap aktivitas dan transaksi yang berwenang.

##### 3.2.1.1. User authentication and authorization
Identitas dan kredensial harus diterbitkan, dikelola, diverifikasi, dicabut, dan diaudit untuk pengguna dan proses yang berwenang (CSF PR.AC-1). Praktik ini menangani ancaman berupa kebiasaan umum MCA menyalahgunakan kredensial akun yang ada sebagai sarana memperoleh *Initial Access*, *Persistence*, *Privilege Escalation*, atau *Defense Evasion* (MITRE ATT&CK®, ID: T1078).

Pengguna dan aset lain harus diautentikasi (mis. *two-factor*, *multi-factor*) sepadan dengan risiko transaksi (mis. risiko keamanan pengguna dan risiko organisasi lainnya) (CSF PR.AC-7). MCA dapat membobol atau memanfaatkan organisasi yang memiliki akses ke calon korban. Akses melalui hubungan pihak ketiga tepercaya (*trusted third party relationship*) mengeksploitasi koneksi yang ada yang mungkin tidak terlindungi atau mendapat pengawasan lebih sedikit dibanding mekanisme standar memperoleh akses ke sistem (MITRE ATT&CK®, ID: T1199).

##### 3.2.1.2. Device authentication and authorization
Identitas dan kredensial harus diterbitkan, dikelola, diverifikasi, dicabut, dan diaudit untuk perangkat dan proses yang berwenang (CSF PR.AC-1). Praktik ini juga diperlukan untuk perangkat guna menangani ancaman kebiasaan umum MCA menyalahgunakan kredensial akun yang ada sebagai sarana memperoleh *Initial Access*, *Persistence*, *Privilege Escalation*, atau *Defense Evasion* (MITRE ATT&CK®, ID: T1078).

Perangkat harus diautentikasi (mis. *two-factor*, *multi-factor*) sepadan dengan risiko transaksi (CSF PR.AC-7). MCA dapat membobol atau memanfaatkan organisasi yang memiliki akses ke calon korban. Akses melalui hubungan pihak ketiga tepercaya mengeksploitasi koneksi yang ada yang mungkin tidak terlindungi atau mendapat pengawasan lebih sedikit dibanding mekanisme standar (MITRE ATT&CK®, ID: T1199).

#### 3.2.2. Data protection
*Data Protection* adalah kemampuan mencegah pencurian, kehilangan tidak sengaja, atau korupsi data di seluruh aplikasi, jaringan, dan basis data (JCA 6.3.3). Ini selaras dengan definisi NIST CSF tentang *data security*: informasi dan catatan (data) dikelola konsisten dengan strategi risiko organisasi untuk melindungi *confidentiality*, *integrity*, dan *availability* informasi (CSF PR.DS).

MCA berusaha menghancurkan data pada sistem tertentu untuk mengganggu ketersediaan sistem, layanan, dan sumber daya jaringan (MITRE ATT&CK®, ID: T1485), atau memanipulasi hasil eksternal untuk memengaruhi proses bisnis, pemahaman organisasi, atau pengambilan keputusan (MITRE ATT&CK®, ID: T1565).

#### 3.2.3. Network protection
*Network Protection* adalah kemampuan mengantisipasi dan mencegah insiden ancaman siber yang berhasil pada jaringan (JCA 6.3.2).

Integritas jaringan dilindungi melalui kontrol teknis termasuk *network isolation* dan *network segmentation* (CSF PR.AC-5) untuk mengurangi atau menghilangkan banyak teknik yang dipakai MCA. Sebagian besar teknik ini termasuk dalam taktik *Lateral Movement*, yang terdiri dari teknik yang dipakai MCA untuk memasuki dan mengendalikan sistem jarak jauh di sebuah jaringan (MITRE ATT&CK®, ID: TA0008).

Jaringan komunikasi dan kontrol juga harus dilindungi (CSF PR.PT-4) untuk mencegah MCA mengompromikan lingkungan *cloud computing*, infrastruktur *dark fiber*, dan jaringan yang terisolasi secara kriptografis (MITRE ATT&CK®, ID: T1584).

MCA dapat mencoba mendapatkan daftar layanan yang berjalan di *host* jarak jauh, termasuk yang mungkin rentan terhadap eksploitasi perangkat lunak jarak jauh. Metode memperoleh informasi ini mencakup *port scan* dan *vulnerability scan* memakai alat yang dibawa ke dalam sistem (MITRE ATT&CK®, ID: T1046).

#### 3.2.4. Application security
*Application Security* adalah kemampuan mengamankan aplikasi dengan mencegah pengecualian terhadap kebijakan keamanan aplikasi atau sistem informasi yang mendasarinya (JCA 6.3.5). Principle 1.1 diterapkan dengan mengonfigurasi sistem agar hanya menyediakan kapabilitas esensial (CSF PR.PT-3).

### 3.3. C.3: Detect — hal. 20

Fungsi *Detect* NIST CSF diintegrasikan ke CSRA sebagai kemampuan menemukan MCA memakai *continuous monitoring*. Aktivitas anomali harus dideteksi untuk menganalisis dan memahami dampak potensial peristiwa (CSF DE.AE).

#### 3.3.1. Continuous monitoring
*Security continuous monitoring* terhadap DAAS harus dilakukan untuk mengidentifikasi peristiwa keamanan siber dan memverifikasi efektivitas langkah perlindungan (CSF DE.CM). Kapabilitas ini adalah metode efektif untuk mencegah dan memberantas *initial access*. *Initial Access* terdiri dari teknik yang memakai berbagai vektor masuk untuk memperoleh pijakan awal di dalam jaringan (MITRE ATT&CK®, ID: TA0001).

### 3.4. C.4: Respond — hal. 20–21

Fungsi *Respond* NIST CSF diintegrasikan ke CSRA sebagai kemampuan menahan dampak peristiwa keamanan siber menggunakan respons otomatis berbasis kebijakan dan berbasis peristiwa.

#### 3.4.1. Cyberspace defense
*Cyberspace Defense* adalah kemampuan menyediakan pertahanan jaringan, termasuk di perbatasan (*boundary*) (JCA 6.4.1).

Proses yang sedang berjalan dapat dihentikan untuk memitigasi dampak langsungnya jika menunjukkan perilaku anomali, tidak sah, atau berbahaya; misalnya setelah mendeteksi perilaku anomali lewat *Administrative Network Activity Analysis*, setelah pemeriksaan gagal pada *Stack Frame Canary Verification*, atau setelah *System Call Analysis* menemukan upaya mengeksekusi *system call* yang tidak sah (MITRE D3FEND™, ID: D3-PT, *Process Termination*).

*Management server* dengan kebijakan *enterprise* untuk manajemen akun menyediakan kemampuan mengaktifkan dan menonaktifkan akun menurut aturan tertentu. Aturan dapat mencakup periode waktu tertentu (mis. akhir pekan, penghentian pabrik, masa cuti), tipe atau kelompok pengguna tertentu, atau pengguna individual (MITRE D3FEND™, ID: D3-AL, *Account Locking*).

### 3.5. C.5: Recover — hal. 21

Fungsi *Recover* NIST CSF diintegrasikan ke CSRA sebagai kemampuan memulihkan kapabilitas atau layanan apa pun yang terganggu akibat insiden keamanan siber, menggunakan *workflow* terintegrasi dan otomatis serta mekanisme penegakan kebijakan.

Fungsi *Recover* tingkat lanjut harus mengintegrasikan solusi keamanan teknis untuk memastikan keamanan siber dan *cyber resilience* sistem dan aset, konsisten dengan kebijakan, prosedur, dan perjanjian terkait. Integrasi *protective technology* (CSF PR.PT) mencakup implementasi mekanisme (mis. *failsafe*, *load balancing*, *hot swap*) untuk memenuhi persyaratan *resilience* dalam situasi normal maupun buruk (CSF PR.PT-5).

#### 3.5.1. Cyberspace survivability
*Cyberspace Survivability* adalah kemampuan memitigasi efek MCA dan degradasi sistem yang diakibatkannya dengan mempertahankan kinerja fungsi kritis pada tingkat ambang batas selama insiden ancaman siber, lalu setelah insiden memulihkan fungsionalitas penuh dalam kerangka waktu yang relevan bagi misi. Sistem mencakup, tetapi tidak terbatas pada, jaringan *enterprise* dan organisasi, sistem persenjataan, dan infrastruktur kritis (JCA 6.3.6).

Persyaratan keamanan siber bersifat universal di seluruh sistem DoD; namun persyaratan *cyber survivability* tidak universal. Persyaratan desain untuk sistem OT (mis. sistem senjata, sistem antariksa) sering kali sangat berbeda dari sistem IT, sehingga menghasilkan karakteristik *cyber survivability* yang berbeda. Modernisasi keamanan siber harus mencakup pertimbangan desain untuk *cyber resilience* berdasarkan kebutuhan misi, guna mencapai *cyber survivability endorsement* dan memenuhi sasaran *mission assurance*.

Principle 1 sebaiknya dipakai sebagai fondasi untuk meningkatkan *cyberspace survivability*. Arsitektur yang berfokus pada perlindungan data dan pemberian akses secara terbatas dan granular dapat mencegah taktik seperti penghancuran data pada sistem tertentu atau dalam jumlah besar di jaringan untuk mengganggu ketersediaan sistem, layanan, dan sumber daya jaringan (MITRE ATT&CK®, ID: T1485).

Principle 2.2 kritis untuk meningkatkan *cyber survivability* melalui adopsi ZTA. Desain yang berasumsi bahwa MCA memiliki akses ke sistem memberikan *baseline* yang lebih realistis untuk mencapai hasil keamanan siber dan *cyber resilience*. Taktik tradisional MCA, seperti menghentikan layanan atau proses kritis untuk menghambat atau menghentikan respons terhadap insiden atau membantu sasaran keseluruhan MCA (MITRE ATT&CK®, ID: T1489), menjadi kurang efektif lewat desain yang melakukan *micro segmentation* lingkungan untuk mencegah saluran komunikasi yang sebelumnya tersedia.

---

## 4.0. Cybersecurity Enhancements (Peningkatan Keamanan Siber) — hal. 21

CSRA memuat area topik khusus yang menjadi kepentingan nasional atau tidak mudah selaras dengan prinsip ZT, tetapi diperlukan untuk memenuhi kebutuhan prajurit. Beberapa topik ini ditambahkan sebagai *addendum* pada versi CSRA sebelumnya dan akan tetap sebagai *addendum*, sementara yang lain akan diintegrasikan ke bagian ini.

### 4.1. Cloud Computing — hal. 21–22

Sesuai E.O. 14028, DoD harus "mempercepat perpindahan ke layanan *cloud* yang aman, termasuk *Software as a Service* (SaaS), *Infrastructure as a Service* (IaaS), dan *Platform as a Service* (PaaS)" untuk memenuhi sasaran modernisasi keamanan siber. CSRA akan mendukung percepatan adopsi teknologi *cloud* "secara terkoordinasi dan terencana" (*in a coordinated, deliberate way*), dengan mengadopsi prinsip ZT dan memanfaatkan panduan melalui CNSS Policy 32 *Cloud Security for National Security Systems*, *Federal Risk and Authorization Management Program* (FedRAMP), dan *DoD Cloud Computing Security Requirements Guide* (CC SRG). Panduan DoD yang sebelumnya diterbitkan "untuk berkoordinasi dan berkolaborasi dalam aktivitas keamanan siber dan respons insiden terkait teknologi *cloud* komersial NSS yang memastikan pertukaran informasi efektif antarlembaga" akan ditinjau untuk memastikan prinsip ZT terintegrasi.

CNSS Policy 32 menetapkan persyaratan keamanan minimum bagi NSS yang bermigrasi ke atau beroperasi di lingkungan *cloud*, dan akan menjadi instrumen kebijakan utama yang menggerakkan keamanan *cloud* bagi DoD.

Panduan FedRAMP akan dipertimbangkan terkait standar dan kontrol keamanan minimum untuk migrasi dan operasi *cloud* tidak terklasifikasi bagi NSS dan untuk "memperbarui rencana lembaga yang ada guna memprioritaskan sumber daya untuk adopsi dan penggunaan teknologi *cloud*".

DoD CC SRG akan ditinjau untuk menentukan pendekatan paling efektif dan efisien dalam mengintegrasikan prinsip ZT dan memodernisasi panduan berdasarkan kebutuhan misi dan praktik terbaik industri.

Kemitraan dengan Komponen DoD yang memimpin dalam *cloud computing* sangat penting untuk memodernisasi adopsi layanan *cloud* aman yang terintegrasi dengan prinsip ZT. Kolaborasi dengan organisasi-organisasi ini dan mitra industri penyedia layanan bagi DoD adalah bagian kritis lain untuk memperbaiki dan memodernisasi cara DoD mengonsumsi layanan *cloud computing*.

Teknologi dan arsitektur yang sedang berkembang dan kritis seperti *Cloud Native Access Point* (CNAP) menyediakan kapabilitas keamanan siber modern berbasis DoD ZTRA dan berfungsi sebagai jembatan transisi dari arsitektur berpusat jaringan ke berpusat data. Dengan memanfaatkan layanan dan alat keamanan *cloud native*, CNAP efisien dalam hal pemeliharaan, manajemen, pemantauan, dan kepatuhan (*compliance*). CNAP juga meningkatkan efektivitas adopsi ZTA dengan mengintegrasikan *conditional access policies*, *micro-segmentation*, dan *continuous monitoring*.

### 4.2. Cross Domain — hal. 22

Teknologi *cross domain* adalah komponen kunci NSM-8 dan mencakup persyaratan inventaris dan pelaporan. Hasil *Binding Operational Directive* (BOD-2022-001) yang terkait akan memberi informasi kepada CSRA tentang ancaman dan kerentanan yang perlu ditangani di tingkat *enterprise*.

Sebagian layanan *cross domain* mungkin tidak selaras erat dengan prinsip ZT karena perbedaan desain yang melekat, dan integrasi mungkin memerlukan pengembangan arsitektur dan standar data. Standar interoperabilitas akan kritis untuk memastikan integrasi layanan *cross domain* yang efektif ke dalam ZTA guna memenuhi persyaratan keamanan pertukaran informasi.

Dari perspektif ZT, layanan *cross domain* pada dasarnya adalah kapabilitas untuk *information exchange security*. *Information exchange security* didefinisikan di JCA 6.3.1 sebagai kemampuan mengamankan aliran informasi dinamis di dalam dan lintas domain. *Information exchange security* diwujudkan melalui isolasi fisik dan virtual berdasarkan tipe data dan penggunaan operasional. Sebagai pertimbangan desain, pertukaran informasi *user compute* sebaiknya tidak melewati jalur yang sama dengan pertukaran informasi *device compute*. Pertukaran informasi lainnya sebaiknya disegmentasi sesuai kebutuhan berdasarkan pembatasan kontrol akses.

### 4.3. Control Systems — hal. 22–23

DoD adalah salah satu pemilik properti, bangunan, dan *industrial control systems* (ICS) terbesar di Pemerintah Federal, dengan lebih dari 500 instalasi, 300.000 bangunan, dan perkiraan 2,5 juta ICS unik. Meskipun teknologi sistem kontrol buatan Pemerintah ada di beberapa sistem kritis DoD, sebagian besar teknologi ini dikembangkan oleh komunitas OT komersial.

ICS adalah istilah umum yang mencakup beberapa jenis sistem kontrol, termasuk sistem SCADA, *distributed control systems* (DCS), dan konfigurasi sistem kontrol lain seperti *Programmable Logic Controllers* (PLC) yang sering ditemukan di sektor industri dan infrastruktur kritis. ICS terdiri dari kombinasi komponen kontrol (mis. listrik, mekanik, hidrolik, pneumatik) yang bekerja bersama untuk mencapai tujuan industri (mis. manufaktur, transportasi materi atau energi).

*Supervisory control and data acquisition* (SCADA) adalah nama generik untuk sistem terkomputerisasi yang mampu mengumpulkan dan memproses data serta menerapkan kontrol operasional pada jarak jauh. Penggunaan tipikalnya mencakup transmisi dan distribusi tenaga listrik serta sistem pipa. SCADA dirancang untuk tantangan komunikasi unik (mis. *delay*, integritas data) yang ditimbulkan oleh berbagai media yang harus dipakai, seperti saluran telepon, gelombang mikro, dan satelit.

Berbeda dengan merancang keamanan siber untuk sistem IT, prinsip utama dalam merancang keamanan ICS adalah pemisahan OT dari IT dalam hal akses data maupun koneksi jaringan. Pemisahan lalu lintas aplikasi bisnis ICS dari lalu lintas aplikasi operasi dan kontrol adalah prinsip penting. Sementara sistem IT standar biasanya menekankan *confidentiality* atau *integrity*, sistem OT harus memprioritaskan *availability* di atas keduanya. Bahkan di dalam jaringan operasi dan kontrol ICS, persyaratan keamanan dapat berbeda antar aplikasi, sistem, atau lokasi. Mungkin perlu mengisolasi lalu lintas dengan satu set persyaratan keamanan dari lalu lintas dengan set persyaratan berbeda. *Baseline configuration* IT/ICS dibuat dan dipelihara, dengan memasukkan prinsip keamanan (mis. konsep *least functionality*) (CSF PR.IP-1).

Segmentasi lebih lanjut dicapai pada ICS melalui lapisan, segmen, atau *Zone* jaringan. Tujuh lapisan keamanan ICS adalah:

- *External Connections* (ICS Layer 7)
- *Enterprise DMZ* (ICS Layer 6)
- *Enterprise* (ICS Layer 5)
- *Operations DMZs* (ICS Layer 4)
- *Operations* (ICS Layer 3)
- *Monitoring / Automation / Control* (ICS Layer 2)
- *Process / Instrument* (ICS Layer 1)

Setiap lapisan merepresentasikan satu *security zone* tertentu. ICS Layer 1, 2, dan 3 dapat disegmentasi lebih lanjut oleh *security zone* berikut:

- *SCADA Security Zone for Transmission*
- *SCADA Security Zone for Distribution*
- *Synchrophasor Security Zone*
- *Load Control Security Zone*
- *Advanced Metering Infrastructure (AMI) Security Zone*
- *Generation Security Zone*

*Mission Critical Control Systems* (MCCS) adalah sistem informasi milik Pemerintah AS (USG) yang memantau dan/atau mengendalikan infrastruktur fisik yang kritis bagi pemenuhan langsung misi militer atau intelijen. Tipe kritis MCCS adalah *Mission Critical Facility Related Control Systems* (MC-FRCS), sekumpulan sistem OT tertentu yang diperlukan untuk kesinambungan fungsi esensial misi. *(Catatan penerjemah: teks asli menulis "MCSS" di satu tempat; kemungkinan salah ketik untuk MCCS.)*

Keamanan siber untuk MCCS, MC-FRCS, dan sistem kontrol lain yang dibahas di *Addendum* sistem kontrol pada CSRA v4.2 akan diintegrasikan ke CSRA v5 dan mencakup prinsip ZT.

### 4.4. Space Systems — hal. 24

Meskipun ada banyak upaya, inisiatif, dan uji coba CC/S/A yang sedang berjalan, belum ada pandangan tunggal yang menyeluruh tentang bagaimana aktivitas perlindungan siber di DoD Space Enterprise dapat atau seharusnya saling terkait atau diprioritaskan. Dalam konteks ini, *DoD Space Cyber Defense Reference Architecture* (SCDRA) ini akan memberi U.S. Space Force dan Komunitas Antariksa tingkat arahan dan struktur bersama yang diperlukan, dari perspektif "*Cyber for Defensive Space Control*", untuk membahas implementasi, menekankan area kesamaan dan menghubungkan berbagai inisiatif siber yang terpisah di seluruh DoD Space Enterprise.

---

## Appendix A: Acronyms and Initials (Akronim dan Inisial) — hal. 25–26

*(Catatan penerjemah: tabel pada PDF asli terekstrak dengan kolom tidak sejajar. Pasangan di bawah disusun ulang berdasarkan urutan alfabet kedua kolom; sebaiknya dicocokkan dengan tabel asli. Kepanjangan sengaja dibiarkan dalam bahasa Inggris karena merupakan nama resmi.)*

| Akronim | Kepanjangan |
|---|---|
| ASRG | Architecture & Standards Review Group |
| AWG | Architecture Working Group |
| B/P/C/S | Base/Post/Camp/Station |
| CC/S/A | Combatant Commands, Services, and Agencies |
| CDC | Core Data Center |
| CIO | Chief Information Officer |
| CI/CD | Continuous Integration and Continuous Delivery |
| CIKR | Critical Infrastructure / Key Resources |
| C2C | Comply to Connect |
| CNAP | Cloud Native Access Point |
| CNSS | Committee on NSS |
| CSA | Cyber Survivability Attributes |
| CSF | Cybersecurity Framework |
| CSRA | Cybersecurity Reference Architecture |
| CSRA SG | Cybersecurity Reference Architecture Steering Group |
| DAAS | Data, Assets, Applications, and Services |
| DoD | Department of Defense |
| DMI | Digital Modernization Infrastructure |
| DMS | Digital Modernization Strategy |
| EAEP | Enterprise Architecture Engineering Panel |
| EOC | Enterprise Operations Centers |
| EPP | Enterprise Perimeter Protection |
| EXCOM | Executive Committee |
| ICAM | Identity, Credential, and Access Management |
| ICS | Industrial Control Systems |
| JCA | Joint Capability Area |
| JCIDS | Joint Capabilities Integration and Development System |
| JIE | Joint Information Environment |
| JRSS | Joint Regional Security Stack |
| KPP | Key Performance Parameters |
| KSA | Key System Attributes |
| MCA | Malicious Cyber Actor |
| MCCS | Mission Critical Control Systems |
| MC-FRCS | Mission Critical Facility Related Control Systems |
| NIST | National Institute of Standards and Technology |
| NSS | National Security Systems |
| SCADA | Supervisory Control and Data Acquisition |
| SCDRA | Space Cyber Defense Reference Architecture |
| SSA | Single Security Architecture |
| USG | United States Government |
| ZT | Zero Trust |
| ZTA | Zero Trust Architecture |
| ZTRA | Zero Trust Reference Architecture |

*(Catatan: dokumen memakai juga singkatan yang tidak tercantum di tabel ini, mis. PEP/PDP, CSSP, T&E, ICD/CDD, CSE, CSRC. Kepanjangannya diberikan saat pertama muncul di teks.)*

---

## Appendix B: References (Referensi) — hal. 27

Daftar rujukan dibiarkan dalam bahasa aslinya karena merupakan judul resmi dokumen.

- (a) The White House, Executive Order 14028, "Executive Order on Improving the Nation's Cybersecurity," May 12, 2021
- (b) The White House, NSM-8, "Memorandum on Improving the Cybersecurity of National Security, Department of Defense, and Intelligence Community Systems," January 19, 2022
- (c) Department of Defense, "2022 National Defense Strategy," March 28, 2022
- (d) DoD Instruction 8530.01, "Cybersecurity Activities Support to DoD Information Network Operations," July 25, 2017
- (e) Committee on National Security Systems, CNSSP 32, "Cloud Security for National Security Systems," May 5, 2022
- (f) Committee on National Security Systems, CNSSI 4009, "Committee on National Security Systems Glossary," March 7, 2021
- (g) National Institute of Standards and Technology, Special Publication 800-190, "Compliance in container environments," June 30, 2021 *(catatan: judul ini ditulis apa adanya di dokumen asli; belum diverifikasi terhadap judul resmi NIST SP 800-190)*
- (h) National Institute of Standards and Technology, Special Publication 800-171, "Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations," January 28, 2021
- (i) National Institute of Standards and Technology, Special Publication 800-207, "Zero Trust Architecture," August 10, 2020
- (j) Department of Homeland Security, "National Strategy for Information Sharing and Safeguarding," December 2012
