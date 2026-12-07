# Glosarium — Keamanan Siber

| Istilah (asli) | Padanan Indonesia | Penjelasan dengan Kata Sendiri | Contoh / Konteks | Pertama Ditemui |
|---|---|---|---|---|
| *authentication* | autentikasi | Membuktikan identitas pengguna, perangkat, atau layanan. | Login dengan password; *device* dan *service* juga harus diautentikasi. | 2026-11-19 |
| *authorization* | otorisasi | Menentukan hak akses identitas yang sudah terautentikasi. | `@PreAuthorize` di Spring. | 2026-11-19 |
| *zero trust* (ZT) | *(tidak diterjemahkan)* | Tidak ada kepercayaan otomatis berdasarkan lokasi/asal; setiap akses diverifikasi, dengan asumsi ancaman ada di dalam maupun di luar. | DoD CSRA v5, bab 1 | 2026-11-19 |
| *least privilege* | hak akses minimum | Identitas hanya diberi hak yang benar-benar dibutuhkan (Principle 1.1). | User DB aplikasi tanpa hak superuser. | 2026-11-19 |
| *eliminate unnecessary security controls* | hapus kontrol yang tidak perlu | Kontrol itu sendiri adalah komponen yang bisa salah konfigurasi; mengurangi yang berlebihan memperkecil *attack surface* (Principle 1.2). | Filter tumpang tindih, *actuator* yang lupa dikunci. | 2026-11-19 |
| *attack surface* | permukaan serangan | Jumlah titik tempat penyerang bisa memasukkan atau mengambil sesuatu dari sistem. | Endpoint, port, filter, akun. | 2026-11-19 |
| *isolation* | isolasi | Memisahkan secara logis/fisik agar jalur gerak penyerang terbatas (Principle 1.3). | Network Docker terpisah; segmentasi. | 2026-11-19 |
| *deny by default* | tolak secara *default* | Semua ditolak kecuali ada izin eksplisit (Principle 2.1). | Aturan *firewall* "deny all, permit by exception". | 2026-11-19 |
| *assume breach* | berasumsi sudah dibobol | Mendesain dengan anggapan penyerang sudah punya akses; data dilindungi kriptografi di semua keadaan (Principle 2.2). | Enkripsi data di basis data. | 2026-11-19 |
| *recover* | pemulihan | Kemampuan memulihkan fungsi penuh dalam waktu yang relevan bagi misi, dibantu otomasi (Principle 2.3). | Bukan sekadar backup; ada target waktu pulih. | 2026-11-19 |
| *lateral movement* | pergerakan lateral | Teknik penyerang berpindah dari satu sistem ke sistem lain di jaringan (MITRE ATT&CK TA0008). | Dari `web` ke `db`. | 2026-11-19 |
| *hashing* | *hashing* | Fungsi satu arah untuk verifikasi; nilai asli tidak bisa dipulihkan. | `BCryptPasswordEncoder`. | 2026-11-19 |
| *encryption* | enkripsi | Mengubah data agar hanya bisa dibaca dengan kunci; bisa didekripsi balik. | Nomor kartu yang harus dipakai ulang. | 2026-11-19 |
| *MCA* (*malicious cyber actor*) | aktor siber berbahaya | Istilah dokumen DoD untuk penyerang. | CSRA v5 | 2026-11-19 |
| *DAAS* | data, aset, aplikasi, dan layanan | Hal yang dilindungi arsitektur (*Data, Assets, Applications, and Services*). | CSRA v5 | 2026-11-19 |
| *service identity* | identitas layanan | Identitas yang dipakai sebuah *service* (bukan manusia) saat memanggil service lain. Sifat yang dibutuhkan: unik per *workload*, terverifikasi (bukan klaim/IP), dan berhak akses minimum. | Akun terpisah per service pada skenario hipotetis (layanan internal), bukan satu akun admin bersama. | 2026-11-30 |
| *workload identity* | identitas *workload* | Identitas yang terikat pada *workload* (pod/deployment) itu sendiri, bukan pada rahasia yang bisa disalin. Detail implementasi `[belum diverifikasi]`. | Token ServiceAccount k8s yang terikat dan berumur pendek. | 2026-11-30 |
| *mTLS* (*mutual TLS*) | TLS dua arah | Kedua pihak (klien dan server) saling menunjukkan sertifikat sehingga pemanggil dapat dibuktikan identitasnya, bukan hanya dienkripsi. Biaya: penerbitan, distribusi, dan rotasi sertifikat (perlu otomasi). Dukungan pada tiap produk server perlu diperiksa di dokumentasinya `[belum diverifikasi]`. | Antar-service dalam *microservice*. | 2026-11-30 |
| `NetworkPolicy` (Kubernetes) | kebijakan jaringan | Aturan yang menentukan pod mana boleh menjangkau pod/port mana. Hanya berlaku bila CNI cluster mendukung penegakannya. Berbasis **posisi**, bukan identitas. | Hanya pod backend yang boleh menjangkau port API layanan internal (skenario hipotetis). | 2026-11-30 |
| *enumeration* | enumerasi | Proses mengidentifikasi karakteristik sistem: *username*, alamat perangkat, alamat jaringan, layanan (DoD CSRA 3.1). Pembela melakukannya terus-menerus agar autentikasi dan otorisasi efektif. | Daftar semua akun, termasuk akun non-manusia. | 2026-12-01 |
| *reconnaissance* | pengintaian | Tahap awal penyerang mengumpulkan informasi sasaran (mis. MITRE ATT&CK T1589 *Gather Victim Identity Information*). Dokumen menyuruh pembela melakukan teknik serupa secara internal. | Menebak akun dan layanan yang ada. | 2026-12-01 |
| *continuous discovery* | penemuan berkelanjutan | Inventaris identitas/perangkat/layanan yang diperbarui otomatis, bukan disusun sekali waktu (DoD CSRA 2.1). Alasan konkretnya `[perlu dilengkapi pelajar]`. | Pod k8s yang berubah saat deploy/scaling. | 2026-12-01 |
| *privilege escalation* | peningkatan hak akses | Penyerang memperoleh hak lebih tinggi dari yang semula dimiliki. Identifikasi *service* membantu mitigasinya (DoD CSRA 2.1.3). | Dari pod biasa ke kredensial admin. | 2026-12-03 |
