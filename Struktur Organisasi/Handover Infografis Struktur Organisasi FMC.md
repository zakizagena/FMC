# Handover Infografis Struktur Organisasi FMC

Dec 11, 2026 · @AFANZANA AF4

## 1. Struktur organisasi dan revisi final

Artifact final "Struktur Organisasi FMC" (Design canvas, satu artboard 1920 × 1080 px) memuat struktur di bawah. Sumbernya: bagan FMC awal, revisi Anda di chat, komentar di artifact, dan edit manual Anda yang sudah tersimpan (versi artifact terakhir yang saya baca, 11 Des 2026). Semua nama jabatan dan posisi adalah rancangan sampai dikonfirmasi dokumen resmi.

### Hirarki dan pelaporan

Garis struktural: biru tua #0b2f7e, solid, panah ke bawah. Posisi kotak dalam px pada artboard: kiri, atas, lebar × tinggi.

| Jabatan | Tag | Atasan langsung | Posisi kotak |
| --- | --- | --- | --- |
| GM Zona 8 | tidak ada | tidak tertera di bagan | 348, 252, 240 × 40 |
| SM Production | tidak ada | GM Zona 8 | 318, 316, 300 × 40 |
| Manager Operation Support | tidak ada | SM Production | 288, 380, 360 × 40 |
| Assistant Manager Fuel Management & Control (FMC), kartu merah | BBO | Manager Operation Support | 258, 444, 420 × 60 |
| FMC Analyst, Engineer, System Support & Reporting (Fuel Analyst, Fuel Engineer, System Analyst, SAP Admin) | BBO | Assistant Manager FMC | kartu 72, 570, 368 × 60; daftar 72, 630, 368 × 60 |
| Superintendent Fuel Operation | SITES | Assistant Manager FMC | 550, 570, 260 × 60 |
| Officer Fuel Control, Swamp Operation | SITES | Superintendent | 323, 716, 214 × 72 |
| Fuel Inspector | SITES | Superintendent | 600, 746, 160 × 72 |
| Officer Fuel Control, Offshore Operation | SITES | Superintendent | 823, 716, 214 × 72 |
| Swamp Planner (Supply & Distribution) | tidak ada | Officer Swamp | 274, 840, 150 × 76 |
| Flying Team (Fuel Controller), sisi Swamp | tidak ada | Officer Swamp | 436, 868, 150 × 76 |
| Offshore Planner (Supply & Distribution) | tidak ada | Officer Offshore | 774, 840, 150 × 76 |
| Flying Team (Fuel Controller), sisi Offshore | tidak ada | Officer Offshore | 936, 868, 150 × 76 |

- Garis dari Superintendent bercabang: satu panah vertikal ke Fuel Inspector, dan satu garis mendatar (y = 672) ke Officer Swamp dan Officer Offshore.
- Tiap Officer punya dua tim, Planner dan Flying Team, lewat garis mendatar bersama di y = 808.
- Fuel Inspector sengaja 30 px lebih rendah dari baris Officer (y 746 dibanding 716), sehingga rentang vertikalnya beririsan dengan Officer tetapi tidak sejajar.
- Flying Team 28 px lebih rendah dari Planner (y 868 dibanding 840), beririsan dan membentuk tangga. Planner sedikit lebih tinggi.

### Garis koordinasi dan dukungan

Semua putus-putus 6 / 6, tebal 3 px, kepala panah di kedua ujung. Warna menurut edit manual terakhir yang saya baca.

| Menghubungkan | Warna sekarang | Catatan |
| --- | --- | --- |
| FMC Analyst, Engineer, System Support & Reporting ↔ Superintendent | biru #1d6fe0 | tidak berubah |
| Officer Swamp ↔ Fuel Inspector, dan Fuel Inspector ↔ Officer Offshore | biru #1d6fe0 | semula merah #e0262b; Anda ubah manual |
| Planner ↔ Flying Team, Swamp dan Offshore (arahan operasional / pelaksanaan) | hijau #08c102 | ditambah atas komentar Anda; tersambung di bawah masing-masing kotak berbentuk U |

Dihapus: semua garis hijau koordinasi Fuel Inspector ↔ Planner dan Fuel Inspector ↔ Flying Team.

### Revisi final yang disepakati

1. Officer Fuel Control & Planner dipisah menjadi Officer Fuel Control \[SITES\] dan Planner \[SITES\], masing-masing dengan uraian tugas sendiri.
2. Fuel Inspector diturunkan sedikit dan beririsan dengan baris Officer.
3. Flying Team diturunkan sedikit di bawah Planner (tangga).
4. Garis koordinasi Fuel Inspector dengan Planner dan dengan Flying Team dihapus.
5. Garis struktural Officer ke Flying Team dipertahankan: Planner dan Flying Team adalah dua tim Officer.
6. Garis koordinasi Planner ↔ Flying Team ditambahkan, lengkap dengan baris legenda "Garis Arahan Operasional Planner – Flying Team (arahan operasional / pelaksanaan)".
7. "(Supply & Distribution)" ditambahkan di bawah Offshore Planner, sama seperti Swamp Planner.
8. Ikon Flying Team diganti dari pompa BBM menjadi ikon beberapa orang, di kedua kotak dan di panel tugas.
9. Poin ganda "Koordinasi setiap saat dengan Fuel Inspector…" pada teks Officer ditulis sekali saja.
10. Grafis utama tidak memuat tabel atau angka rekap personel.

### Uraian tugas (teks final panel kanan)

| Peran | Tag | Tugas dan tanggung jawab |
| --- | --- | --- |
| Assistant Manager FMC | BBO | Memimpin & mengendalikan seluruh fungsi FMC; perencanaan strategis (anggaran, kebutuhan, pasokan, distribusi & konsumsi); menjamin supply assurance, loss prevention & governance; koordinasi internal/eksternal, pengawasan kinerja & pelaporan |
| Superintendent Fuel Operation | SITES | Memimpin operasi FMC di Sites (Swamp & Offshore); memastikan rencana distribusi, pengelolaan stok & kecukupan BBM; monitoring konsumsi, analisis deviasi & mitigasi losses; koordinasi Officer Fuel Control, Inspector & Flying Team, HSSE & corrective action |
| FMC Analyst / Engineer, System Support & Reporting | BBO | Analisis konsumsi, kebutuhan, distribusi, stok & identifikasi anomali; kaji teknis, FCT, fuel-rate/baseline & rekomendasi efisiensi; pengembangan sistem FMC, integrasi EMS/data & dashboard; administrasi transaksi SAP, pengelolaan data, catatan & audit trail |
| Officer Fuel Control | SITES | Verifikasi kebutuhan; rencana jadwal dan rute distribusi BBM; mengarahkan dan mengawasi langsung operasional Planner dan Flying Team; monitoring bunker/transfer, SPOB, ROB, dan stock autonomy; koordinasi setiap saat dengan Fuel Inspector; kelola dokumen transfer, permit, kepatuhan HSSE, dan pelaporan |
| Planner | SITES | Merencanakan jadwal dan rute distribusi BBM; mengarahkan operasional Flying Team; update laporan realisasi bunker/transfer, SPOB, ROB, dan stock autonomy; menyiapkan kelengkapan paperwork pendukung distribusi BBM (work permit, dll) |
| Fuel Inspector | SITES | Inspeksi independen (onboard & desk) terhadap konsumsi BBM; witness FCT, verifikasi FCRV dan EMS; pemeriksaan integritas tangki, flowmeter & kualitas BBM; investigasi anomali, tindak lanjut & close findings, serta koordinasi aktif dengan Officer Fuel Control dan Flying Team |
| Flying Team (Fuel Controller) | SITES | Menjalankan fungsi pengendalian operasional BBM (HCA, SPS, SPOB & Intermediate Fuel Distributor) secara sharing di Swamp & Offshore; pengecekan distribusi, witness bunker & sounding, verifikasi kuantitas/kualitas, serta dokumentasi; berkoordinasi langsung dengan Planner (jadwal distribusi) dan Fuel Inspector (pemeriksaan lapangan & pengumpulan data anomali) |

Footer *Strategic Mandate*: Fuel Supply Assurance • Operational Control • Loss Prevention • Cost Optimization.

## 2. Gaya visual dan aturan tata letak

Gaya mengikuti PDF acuan "Struktur Organisasi FMC.pdf" di Project: header biru dengan stripe merah, dua panel bersudut membulat (struktur di kiri, tugas di kanan), kartu navy bergradien, tag kuning, footer *Strategic Mandate*. Hanya bentuk tata letak, warna, tipografi, dan gaya yang diambil dari PDF itu; isinya dari revisi di bagian 1. Tidak ada design system terdaftar di akun ini, jadi semua nilai di bawah dibuat langsung di artifact.

### Kanvas dan tata letak

- Satu artboard 1920 × 1080 px (16:9), halaman tetap, bukan fluid.
- Header setinggi 148 px dengan tepi kanan miring; judul di kiri, wordmark teks "PERTAMINA HULU MAHAKAM" di kanan atas.
- Panel kiri "STRUKTUR ORGANISASI FMC": mulai 48, 172; ukuran 1066 × 810 px. Panel kanan "TUGAS & TANGGUNG JAWAB UTAMA": mulai 1140, 172; lebar 732 px, tujuh baris peran dengan jarak 6 px.
- Tiap baris panel kanan: label peran berwarna selebar 184 px di kiri, kotak butir putih fleksibel di kanan. Label Assistant Manager merah, lainnya biru.
- Footer setinggi 62 px mulai y = 1018, dengan *Strategic Mandate*.
- Legenda "Keterangan Garis": kotak 72, 700; 180 × 260 px, di pojok kiri bawah panel struktur.
- Dekorasi di bawah: gelombang biru muda, siluet rig dan kapal, sudut merah di kanan bawah.
- Diagram dibangun dari elemen terpisah berposisi absolut (tiap kotak dan tiap segmen panah berdiri sendiri), supaya bisa digeser dan teksnya diedit satu per satu. Panah keluar dari tengah tepi kartu; jarak antar baris rantai atasan 64 px.
- Kartu rantai jabatan melebar bertahap ke bawah (240, 300, 360, 420 px), semuanya di tengah x = 468.

### Warna

| Peran | Nilai |
| --- | --- |
| Kartu biru (jabatan) | gradien #1857be ke #0a2f80, tepi #3f7fe0 |
| Kartu merah (Assistant Manager, label panel) | gradien #e5282f ke #b10f16, tepi #ff7b80 |
| Kartu terang (Fuel Inspector, Planner, Flying Team) | gradien #f4f9ff ke #d3e5f9, tepi #7fb0ea, teks #0b2f7e |
| Tag lokasi (BBO, SITES) | latar #ffd21f, teks #0b2f7e, pin merah #e11d2e |
| Teks gelap, garis struktural | #0b2f7e dan #16284a |
| Subjudul header dan *Strategic Mandate* | kuning #ffd21f; judul putih |
| Header dan footer | gradien #0a3a95 ke #0f56c4 (header hingga #1a73dc); stripe merah #e5282f ke #a80d14; stripe biru muda #4a9af5 |
| Latar halaman | gradien #e4effb, #f6faff, #e8f3fc |
| Panel | gradien #cfe4f9 hingga #f7fbff, tepi #b6d4f2; kotak butir putih 92% dengan tepi #cfe1f5 |
| Dekorasi | siluet #1a4a9a, gelombang #9dd0f0, sudut merah #d7141a dan #9c0d14 |
| Garis koordinasi | biru #1d6fe0, merah #e0262b (hanya contoh legenda), hijau #08c102 (garis Planner ↔ Flying Team) |

Garis struktural: solid 3 px, kepala panah terisi. Garis koordinasi: putus-putus 6 / 6, tebal 3 px, ujung membulat.

### Tipografi

- Montserrat 700 dan 800 (italic 800 untuk *Strategic Mandate*): judul, subjudul, tag, header panel, wordmark.
- Source Sans 3 400, 600, dan 700: isi kartu dan teks panel. Keduanya dari Google Fonts.
- Ukuran: judul 52 px (baris 60), subjudul 30 px, bagian "PERTAMINA HULU MAHAKAM" 26 px, header panel 22 px, nama jabatan di kartu 16 px (kartu rantai 18, Officer 15, kartu terang 14), teks pendukung kartu 11,5 px, tag 12 px (BBO di samping Assistant Manager 16 px), butir panel 13 px (baris 16), teks legenda 11,5 px, footer 24 px dan 21 px.

### Ikon dan kartu

- Ikon garis tipis (outline) atau siluet sederhana, putih di kartu biru dan navy di kartu terang; tanpa emoji.
- Ikon grup beberapa orang dipakai untuk FMC Analyst group, Assistant Manager di panel, dan Flying Team (kedua kotak dan panel).
- Kartu: sudut 10 px, bayangan tipis ke bawah, label di dalam kartu sebagai teks sehingga kartu dan teksnya bergerak bersama.

## 3. Belum selesai dan perlu penyesuaian

1. **Legenda tidak sinkron dengan warna garis.** Garis Planner ↔ Flying Team kini hijau #08c102, tetapi contoh di legenda masih biru. Garis Fuel Inspector ↔ Officer kini biru, tetapi contoh legenda untuk garis koordinasi masih menampilkan biru dan merah. Perlu diputuskan: legenda disamakan dengan garis, atau sebaliknya. Dua baris legenda koordinasi biru juga bisa digabung menjadi satu.
2. **Teks Flying Team dan Fuel Inspector masih saling menyebut.** Uraian Flying Team menulis "berkoordinasi langsung dengan ... Fuel Inspector" dan uraian Fuel Inspector menulis "koordinasi aktif dengan ... Flying Team", padahal garis koordinasi keduanya sudah dihapus. Belum diputuskan: teks dipertahankan (koordinasi kerja tetap ada, hanya tidak digambar) atau frasanya dihapus.
3. **Tugas Officer dan Planner beririsan.** Keduanya menyebut rencana jadwal dan rute distribusi BBM. Belum ditegaskan: Planner menyusun, Officer memverifikasi atau menyetujui.
4. **Tag lokasi.** Kartu Planner dan Flying Team pada diagram tidak punya tag SITES, sedangkan panel tugas menulis \[SITES\].
5. **Logo.** Logo Pertamina tidak digambar; header hanya memuat wordmark teks. Logo resmi perlu ditambahkan sendiri.
6. **Istilah.** Bagan memakai "Officer Fuel Control"; dokumen handover lama memakai "Fuel Officer". Belum ada keputusan istilah resmi.
7. **Rekap personel tidak ada di grafis.** Handover lama mencatat 33 orang (8 PWTT, 22 TKJP, 3 Service Contract; BBO 5, Sites 28), tetapi itu data historis yang belum direkonsiliasi pasca-rotasi dan pasca-revisi struktur. Belum jelas apakah kelompok "Officer" di data itu sudah mencakup fungsi Planner. Jangan dimasukkan ke grafis sebelum diverifikasi.
8. **Pemeriksaan tampilan.** Saya tidak merender artifact ke gambar. Ukuran dan kerapian kotak, terutama kotak 150 × 76 px (Planner dan Flying Team) dan kartu Fuel Inspector, dicek dari kode dan komentar Anda, bukan dari tangkapan layar. Periksa teks yang mungkin terpotong.
9. **Status dokumen.** Struktur dan nama jabatan di artifact adalah draf. Verifikasi ke dokumen resmi terbaru sebelum dipakai sebagai keputusan organisasi.
10. **Artifact tidak ikut berpindah akun.** Saat terakhir saya cek, artifact belum dibagikan. Untuk akun lain, buat ulang dari spesifikasi di dokumen ini, atau bagikan artifact dari menu Share.
