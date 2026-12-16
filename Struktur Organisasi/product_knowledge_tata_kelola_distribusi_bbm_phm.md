# PRODUCT & OPERATIONAL KNOWLEDGE: TATA KELOLA, PENGENDALIAN, DAN DISTRIBUSI BBM (PT PERTAMINA HULU MAHAKAM)

Dokumen ini merupakan sintesis komprehensif dari **TKO Tata Kelola dan Pengendalian Penggunaan BBM (`MHK-COMP-TKO-PO-SUP-FMC-001` Rev. 1)** dan **TKI Distribusi BBM (`MHK-ENTY-SUP-FMC-TKI-XXX` Rev. 0)** di lingkungan fungsi **Production Operation Support – Fuel Management Control (PO/SUP/FMC), PT Pertamina Hulu Mahakam (PHM)**.

---

## 1. TUJUAN, RUANG LINGKUP & BATASAN
* **Tujuan:** Menetapkan strategi umum, mekanisme operasional, petunjuk teknis distribusi, dan pengendalian penggunaan Bahan Bakar Minyak (BBM) di lingkungan PHM agar berjalan efektif, efisien, transparan, dan akuntabel.
* **Ruang Lingkup:** Mengatur seluruh aktivitas dan entitas yang menggunakan BBM yang disuplai oleh PHM (meliputi *Lifting* dan *Refueling*) di wilayah kerja PHM.
* **Jenis Produk BBM:** HSD, Biosolar (B0/B40/B50), Pertamina Dex (Pertadex), Pertamax, Avtur, dan produk cair terkait lainnya.
* **Batasan (Pengecualian):**
  * Tidak berlaku untuk penyediaan BBM transportasi darat yang menggunakan Stasiun Pengisian Bahan Bakar Umum (SPBU).
  * Tidak berlaku untuk penyediaan BBM penerbangan (diatur terpisah).
* **Dokumen Referensi:**
  * *Pedoman Korporat:* `A7-002/PHE52000/2021-S9` (Penyediaan dan Pengelolaan BBM).
  * *TKO Korporat:* `B7-029/PHE52000/2021-S9-F001 Rev.1` (Penyediaan BBM dengan Metode Distribusi Vendor Held Stock / VHS).
  * *Regulasi Eksternal:* PP No. 21 Tahun 2010 tentang Perlindungan Lingkungan Maritim.

---

## 2. KAMUS ISTILAH & SINGKATAN OPERASIONAL

| Istilah / Singkatan | Definisi & Keterangan |
| :--- | :--- |
| **BAST BBM** | Berita Acara Serah Terima BBM yang dibuat pada setiap kegiatan distribusi dari Pemasok ke masing-masing unit *Fuel Object*. |
| **BAST Rekapitulasi Pekanan** | Laporan gabungan kegiatan distribusi BBM di setiap armada Pemasok yang dibuat setiap pekan sebagai dasar penagihan. |
| **BAST Keuangan** | Berita Acara Serah Terima Keuangan yang diterbitkan sesuai dengan nilai *invoice*/tagihan. |
| **Bill of Lading (B/L)** | Dokumen resmi dari pengangkut/agen sebagai bukti penerimaan muatan yang dikirimkan. |
| **Consumable Request (CR)** | Formulir Permintaan Barang Habis Pakai (BBM) berisi jenis produk, kuantitas, titik kirim, dan validasi entitas PHM. |
| **Dead Stock** | Volume cairan di dasar tangki suatu objek yang tidak dapat diekstraksi untuk konsumsi maupun transfer (dianggap tidak dapat digunakan). |
| **Delivery Voucher (DV)** | Dokumen bukti penyelesaian transfer BBM sesuai kuantitas yang disepakati, divalidasi oleh pengirim, penerima, dan PHM. |
| **Dry Contract** | Sistem kontrak *Fuel Object* di mana kebutuhan BBM disediakan langsung oleh PHM (standar utama PHM). |
| **Wet Contract** | Sistem kontrak *Fuel Object* di mana biaya BBM sudah termasuk di dalam tarif harga kontrak kontraktor. |
| **FCT (Fuel Consumption Test)** | Rangkaian uji konsumsi BBM aktual pada suatu *Fuel Object* berdasarkan mode operasional tertentu. |
| **FCRV** | *Fuel Consumption Rate Verification* — dokumen verifikasi resmi tingkat konsumsi BBM per jam yang ditandatangani PHM dan Kontraktor. |
| **FIR (Fuel Inspection Report)** | Laporan hasil inspeksi stok/penggunaan BBM di *Fuel Object* (rutin, mendadak, atau *On/Off hire*) yang diterbitkan tim SUP/FMC. |
| **FTR (Fuel Transfer Report)** | Laporan resmi hasil pengawasan dan perhitungan transfer BBM (*Lifting*/*Refueling*) sebagai dasar perubahan kustodian dan pembayaran. |
| **FOT (Fuel Oil Tank)** | Tangki penyimpanan BBM pada suatu *Fuel Object*. |
| **Fuel Dye (Pewarna BBM)** | Penanda zat kimia khusus yang dicampurkan ke dalam BBM (rasio **1 : 40.000 liter**) untuk mengidentifikasi kepemilikan PHM tanpa memengaruhi performa mesin. |
| **Fuel Object** | Kapal, rig, peralatan, tangki darat (*onshore tank*), mesin, atau unit kerja yang menyimpan dan/atau mengonsumsi BBM suplai PHM. |
| **Kustodian BBM** | Titik dan status peralihan hak kepemilikan fisik serta tanggung jawab komersial BBM dari Penjual/Pemasok ke Pembeli/PHM menggunakan alat ukur bersertifikasi metrologi legal. |
| **Loading** | Proses transfer/pemuatan BBM dari depot pemasok atau antar-armada milik Pemasok di bawah pengawasan kustodian Pemasok. |
| **Lifting** | Proses penyerahan/pemindahan fisik BBM dari armada Pemasok ke pihak PHM (*Fuel Object* PHM) disertai FTR dan BAST sebagai titik serah kustodian. |
| **Refueling** | Proses pemindahan/pengisian fisik BBM secara internal antar-*Fuel Object* milik/operasional PHM. |
| **MEC** | *Managing Entity of Contract* — fungsi pemilik/pengelola kontrak langsung atas layanan *Fuel Object* atau kebutuhan BBM. |
| **MEV / User** | *Managing Entity of Vessel* — fungsi pengguna yang memiliki garis komando/instruksi kerja langsung kepada kapal/objek. |
| **OP-41** | Format standar laporan bulanan internal Pertamina yang memuat posisi, pergerakan, stok, dan pemakaian BBM kapal/objek. |
| **Otonomi** | Ketahanan operasional suatu *Fuel Object* berdasarkan status stok ROB dibandingkan konsumsi hariannya (dalam satuan hari). |
| **ROB (Remaining on Board)** | Jumlah volume BBM yang tersisa di seluruh tangki suatu *Fuel Object* pada waktu tertentu (diukur pukul 24:00 LT). |
| **Sounding** | Pengukuran ketinggian cairan (BBM dan air bebas) di dalam tangki menggunakan pita ukur (*sounding tape*), lalu dikonversi menjadi volume memakai tabel kalibrasi. |
| **SPOB** | *Self-Propelled Oil Barge* — kapal khusus pengangkut dan pendistribusi BBM milik/operasional Pemasok. |
| **Work Order (WO)** | Dokumen reservasi kebutuhan distribusi BBM mingguan dari PHM kepada Pemasok (tanpa komitmen komersial mengikat). |

---

## 3. ORGANISASI, PERAN & MATRIKS RASCI

### 3.1. Tugas Utama Fungsi & Personel
1. **Manager Operation Support (PO/SUP):** Pemilik proses bisnis; bertanggung jawab atas anggaran, strategi pengadaan, distribusi, dan pengendalian penggunaan BBM.
2. **Asisten Manager SUP/FMC:** Memastikan kepatuhan prosedur FMC, korespondensi nominasi & kontrak, serta penghubung ke eksternal (SKK Migas, KKKS lain).
3. **Tim Operasional FMC:**
   * *Supervisor / Officer FMC (Swamp & Offshore):* Pengawas lini kerja distribusi, verifikator data, dan penandatangan BAST Rekapitulasi Pekanan.
   * *Planner (Swamp & Offshore):* Menganalisis kebutuhan BBM mingguan berdasarkan jumlah unit beroperasi, otonomi (ROB vs konsumsi), sebaran lokasi, dan ketersediaan SPOB.
   * *Fuel Controller (FC):* Perwakilan lapangan PHM yang mengawasi proses *Lifting* (dan *Critical Refueling*), melakukan *sounding*, menerbitkan FTR, dan menandatangani BAST BBM.
   * *Fuel Inspector (FI) / Fuel Officer:* Melakukan inspeksi rutin/mendadak, perhitungan *On/Off hire*, menerbitkan FIR, dan menganalisis kepatuhan laporan.
4. **Analis FMC & SAP/System Analyst:**
   * *Fuel Analyst:* Menyusun proyeksi anggaran tahunan (WP&B/RKAP), akrual/alokasi biaya bulanan, membuat Work Order (WO), dan *crosscheck* harian dengan FC & Pemasok.
   * *System Analyst:* Memproses *Create Release Order* (CRO) / *Purchase Order* (PO) dan *Service Entry Sheet* (SES) di sistem IPRO/SAP.
   * *SAP Admin:* Menyiapkan WO, membuat dokumen SP3 dan BAST Keuangan, serta memproses *Goods Receipt* (GR) di SAP.
5. **MEC (Fungsi Pemilik Kontrak):** Memastikan klausul TKO BBM tercantum dalam kontrak dan menjadi penghubung kontraktual dengan Kontraktor.
6. **MEV / Fungsi Pengguna (User):** Memantau konsumsi harian/bulanan, mengajukan kebutuhan non-rutin, menyiapkan izin kerja (*permit*) pengisian, dan melaksanakan *Refueling* reguler.
7. **Kontraktor (CTR):** Menjamin BBM PHM hanya dipakai untuk operasi PHM, menyusun laporan harian & bulanan (OP-41) berbasis *sounding*, dan mematuhi klausul kontrak.
8. **Keuangan:** Memverifikasi tagihan Pemasok, membukukan biaya sesuai *cost center*, dan menindaklanjuti *back charge* / nota debit.
9. **Keamanan (Security):** Menangani investigasi penyalahgunaan BBM, temuan BBM berpewarna di luar PHM, dan koordinasi dengan otoritas.
10. **Pemasok (PT Pertamina Patra Niaga / Handling Agent PT Elnusa Petrofin):** Menyediakan stok BBM skema VHS, memastikan kelaikan armada (IRC, perizinan, APD) dan kalibrasi alat ukur, serta menerbitkan B/L, DO, CoQ, dan BAST Pekanan.

### 3.2. Matriks RASCI Pengelolaan BBM
*(R = Responsible, A = Accountable, S = Supports, C = Consulted, I = Informed)*

| No | Proses / Aktivitas | PO/SUP Mgr | Asmen FMC | Ops FMC | Analis FMC | MEC | MEV / User | CTR | Keuangan | Keamanan | Pemasok |
| :- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Referensi data karakteristik *Fuel Object* | - | I | I | I | A | I | R | - | - | - |
| 2 | Manajemen data master | - | A | R | R | C | C | I | - | - | - |
| 3 | Nominasi & Anggaran BBM | A | R | I | R | S,C | C | - | I | - | I |
| 4 | Pemuatan Cargo BBM (*Loading*) | - | I | I | I | - | - | - | - | - | A,R |
| 5 | Surat Perintah Kerja (*Work Order*) | - | A | R | R | - | C | - | I | - | I |
| 6 | Manajemen *Lifting* BBM | A | C | R | C,I | I | R | R | I | - | R |
| 7 | Manajemen *Refueling* BBM | - | I | C,I,R* | I | C,I | A,R | I | - | - | - |
| 8 | Manajemen otonomi & konsumsi BBM | - | I | C,I | I | S | A,R | I | - | - | - |
| 9 | Pelaporan stok dan konsumsi BBM | - | A | C,I | C,I | S | R | R | I | - | - |
| 10 | Kompilasi dan verifikasi data | - | A | R | R | S | S | S | I | - | - |
| 11 | Pelaporan eksternal | A | C | R | R | S | - | - | I | - | - |
| 12 | Audit dan inspeksi | I | A | R | R | S | S | S | - | - | - |
| 13 | Tindak lanjut inspeksi | I | S | C | C | A | R | R | - | - | - |
| 14 | Akuntansi BBM | A | C | C | R | - | I | I | I | - | I |
| 15 | Investigasi & komunikasi otoritas | A | C | S | S | S | R | R | - | R | - |

*\*Catatan: Ops FMC bertindak sebagai **R** pada aktivitas Critical Refueling atau High-Risk Fuel Object.*

---

## 4. KEBIJAKAN UTAMA, STRATEGI KONTRAKTUAL & PERENCANAAN

### 4.1. Kode Etik (Zero Tolerance)
PHM menerapkan kebijakan **tanpa toleransi** terhadap:
1. Manipulasi laporan stok, jam operasi, maupun konsumsi BBM.
2. Penggunaan BBM di luar kepentingan operasional PHM (termasuk ditemukan *Fuel Dye* PHM pada objek non-PHM).
3. Transfer atau transaksi BBM ilegal.
4. Modifikasi fisik peralatan (mesin, pipa *sounding*, *flowmeter*, alat distribusi) yang merugikan PHM.

### 4.2. Strategi Kontraktual & Data Master
* **Skema Kontrak:** Standar PHM adalah **Dry Contract**.
* **Kewajiban Data Master Sebelum Operasi:** Setiap *Fuel Object* wajib memiliki dan menyerahkan ke SUP/FMC:
  * Tabel kalibrasi tangki (*Tank Calibration Table*) dan *Trim Correction Table* yang diterbitkan oleh **Independent Surveyor** (bukan galangan/pembuat kapal).
  * Alat ukur lengkap (*sounding tape* mulai 0 mm, *sight glass* berkalibrasi, *flowmeter* terkalibrasi, pita ukur, pasta minyak & air).
  * Data spesifikasi mesin & referensi konsumsi (hasil FCT atau data pabrikan resmi).
* **Fuel Consumption Test (FCT) & Sanksi Non-Measurable:**
  * Kontraktor pemenang pengadaan wajib melaksanakan FCT bersama PHM untuk menerbitkan dokumen **FCRV**.
  * Jika objek tidak dapat diukur secara akurat (*Non-Measurable*) atau hasil FCT tidak valid, PHM berhak menolak unit tersebut atau mengenakan **sanksi kontraktual** (*back charge* / skema pengurangan tarif).
* **Kriteria Engine Monitoring System (EMS):** Harus mampu merekam konsumsi sesaat & kumulatif, terintegrasi secara nirkabel agar dapat diakses tim FMC, dan telah lulus proses *commissioning*.

### 4.3. Skema Pasokan Vendor Holding Stock (VHS) & Proyeksi
* **Skema VHS:** Pengadaan dilakukan melalui Pemasok utama (PT Pertamina Patra Niaga / PT Elnusa Petrofin) menggunakan *Floating Storage* (area Pulau Miang/CPU), armada SPOB (SPOB 1–4), dan Truk Tangki untuk area darat (*Onshore Tank* Balikpapan, Senipah, Handil, TRF-Badak).
* **Siklus Proyeksi Kebutuhan:**
  * **Tahunan (WP&B / RKAP):** Dihitung oleh Analis FMC untuk periode 1 Jan – 31 Des berdasarkan rencana kerja (pengeboran, kontrak kapal, *well intervention*, konstruksi, produksi), rerata konsumsi minimal 6 bulan terakhir, dan proyeksi harga dua mingguan Pemasok.
  * **Bulanan:** Data stok & perkiraan konsumsi diserahkan ke Keuangan sebelum penutupan sistem SAP (sekitar **tanggal 25 setiap bulan**) untuk pencatatan akrual dan realokasi biaya.
  * **Mingguan:** Planner menghitung kebutuhan kumulatif 7 hari dari laporan harian/ROB menjadi **Work Order (WO)** ke Pemasok.

---

## 5. MANAJEMEN OTONOMI & STOK HARIAN

### 5.1. Rumus Keseimbangan Stok Harian
Setiap *Fuel Object* wajib memenuhi persamaan neraca harian (pukul 00:00 s.d. 24:00 LT):
$$\text{Opening Stock} + \text{Transfer In} - \text{Transfer Out} - \text{Consumption} = \text{Closing Stock}$$

### 5.2. Parameter Siklus Otonomi (*Just In Time* & *Just Enough*)
* **Dead Stock:** Volume dasar tangki yang tidak bisa dipompa/dipakai.
* **Safety Stock:** $\text{Dead Stock} + (n \text{ hari} \times \text{proyeksi konsumsi harian})$.
* **Level Refueling (Titik Pesan Ulang):** $\text{Safety Stock} + (2 \text{ hari} \times \text{proyeksi konsumsi harian})$.
* **Jumlah Refueling:** $\text{Jumlah hari otonomi} \times \text{proyeksi konsumsi harian}$.
* **Otonomi (Hari):** $\frac{\text{Jumlah Pengisian Ulang}}{\text{Konsumsi rata-rata per hari}}$.
* **Level Target Maksimum:** $\le \mathbf{80\%}$ dari kapasitas total tangki untuk mencegah tumpahan (*overflow*). Pengisian $>80\%$ hanya boleh dilakukan dengan *Risk Assessment* dan persetujuan **Otoritas Lapangan (Field Manager / RSES / Co-Man)**.
* *Pengecualian:* Jika unit mendekati jadwal *off-hire*, volume pengisian disesuaikan sedekat mungkin dengan tanggal *off-hire*.

### 5.3. Tabel Standar Level Pengisian Ulang & Otonomi Maksimum PHM

| Kelompok / Objek Bahan Bakar | Level Pengisian Ulang (+2 Hari) | Otonomi Maksimum (Hari) |
| :--- | :---: | :---: |
| **Offshore Drilling Rigs** | 10 hari | 14 hari |
| **Delta Drilling Rigs** | 7 hari | 14 hari |
| **AHTS & PSV** | 3 hari | 14 hari |
| **Big Marine Offshore (AHT, DSV, UB)** | 3 hari | 14 hari |
| **Well Intervention Barges** | 3 hari | 14 hari |
| **Crane Barges** | 3 hari | 14 hari |
| **SPS (T 1260)** | 20 hari | 20 hari |
| **HDL (Handil)** | 2 hari | 5 hari |
| **CPA (T 6020)** | 10 hari | 14 hari |
| **CPU** | 4 hari | 10 hari |
| **NPU** | 2 hari | 4 hari |
| **SPU** | 2 hari | 4 hari |
| **BPN (Balikpapan)** | 7 hari | 7 hari |
| **SNPS** | 7 hari | 14 hari |
| **Offshore Platform (PCK – BKP – SNB – SMK)** | 5 hari | 14 hari |
| **Crew Boats** | 1 hari | 1 hari |
| **Tug Boats** | 5 hari | 14 hari |
| **LCT** | 5 hari | 14 hari |

---

## 6. PROSEDUR DISTRIBUSI BBM (*LIFTING*, *REFUELING* & PENGECUALIAN)

### 6.1. Kategori Distribusi & Kondisi Pengecualian
1. **Lifting (Pemasok $\rightarrow$ PHM):** Wajib dihadiri perwakilan Pemasok dan *Fuel Controller* (FMC) di lokasi sebagai titik serah terima kustodian.
   * *Permintaan Non-Rutin (PRO):* Seperti *Fire Ground*, *Air Compressor*, *Pigging (ILI)*, Tangki Badak TRF, Avtur — MEV/User wajib mengajukan PRO ke FMC minimal **H-3** dilengkapi kutipan kontrak, volume, jadwal *On/Off hire*, aspek HSSE, dan *cost center*.
   * *Kondisi Pengecualian Lifting:* Pengisian untuk unit yang belum *On-Hire* / sudah *Off-Hire*, unit *Wet Contract*, atau permintaan pihak eksternal (KKKS lain) **wajib** memiliki korespondensi tertulis minimal **Manager-to-Manager** setidaknya **H-3** sebelum transfer, disertai info *cost center*/penagihan dan disaksikan langsung oleh tim FMC serta MEV/User.
2. **Refueling (Internal PHM $\rightarrow$ PHM):** Direncanakan dan dilaksanakan langsung oleh MEV/User (misal: dari *Onshore Tank* ke *Small Marine*, dari Rig/Barge ke *Tug Boat*/*Sea Truck*/*Crane*).
   * *Kondisi Pengecualian (Critical Refueling / High Risk):* Wajib diawasi langsung oleh Tim Operasional FMC, meliputi:
     * *Refueling* dari AHTS ke *Jack-Up Rig* Offshore.
     * *Refueling* dari *Intermediate Fuel Supply Vessel* ke *Big Marine Offshore* (AWB, AHTS, AHT, UB, dll.).
     * Pengisian *Crew Boat* di Jetty Senipah.
     * Aktivitas lain berdasarkan penilaian risiko bisnis & HSSE oleh FMC.

### 6.2. Tahapan Pelaksanaan Lapangan (Truk Tangki vs SPOB / Kapal)

#### A. Tahap Persiapan (Sebelum Transfer)
* Laksanakan *Pre-Job Meeting* dan lengkapi *Fuel Transfer Operation Check List*.
* Pastikan *Oil Spill Kit*, APAR (min. 2 unit siap pakai), radio komunikasi (VHF Ch. 09 untuk kapal), kabel *bonding/grounding*, dan larangan merokok/HP telah diterapkan.
* Verifikasi segel mobil tangki (nomor segel harus cocok dengan DO/surat pengantar) dan validitas kalibrasi *flowmeter* serta alat *sounding*.
* Lakukan *sounding* awal & cek kontaminasi air menggunakan **pasta air** (berubah warna dari **kuning menjadi merah/pink** jika terkena air) dan **pasta minyak** (berubah dari **light pink menjadi light red**):
  * *Truk Tangki:* Toleransi selisih kurang ketinggian maksimum adalah **0,5%** dari tera T2 mobil tangki. Jika ada kandungan air, BBM **ditolak** dan Pemasok wajib mengganti.
  * *SPOB / Kapal:* Jika ada air di tangki SPOB, tangki tersebut tidak boleh disalurkan. Jika ada air di tangki penerima, tangki penerima disegel dan dibuatkan Berita Acara.
* Lakukan sirkulasi jalur BBM pada SPOB agar selang penuh terisi, pastikan kapasitas tangki penerima tidak melebihi **80%**, dan tambahkan **Fuel Dye (rasio 1 : 40.000 liter)** ke tangki penerima.

#### B. Tahap Pelaksanaan (Selama Transfer)
* *Fuel Controller* / operator dan *watchman* wajib mengawasi terus-menerus di lokasi, memantau *flowmeter*, tekanan, arus/pasang surut (untuk kapal), serta memeriksa level tangki penerima secara berkala guna mencegah *overflow*.
* Saat mencapai **80% dari target volume**, siapkan kru untuk memperlambat/menghentikan pompa. Tutup seluruh *valve* begitu target tercapai.

#### C. Tahap Penyelesaian (Setelah Transfer)
* Pastikan seluruh jalur tertutup rapat, tangki mobil pengirim dalam kondisi kering (gunakan *tilting/tipper* bila perlu), dan ambil sampel BBM menggunakan botol standar laboratorium jika diperlukan.
* Baca angka akhir *flowmeter*, bandingkan *Sender* vs *Receiver*, lakukan *sounding* akhir, lalu lengkapi dan tandatangani dokumen (FTR, BAST BBM, DO, B/L, Print Out Tiket, CoQ).

---

## 7. METODE PENGUKURAN VOLUME & FORMULA PERHITUNGAN

### 7.1. Tata Cara Sounding & Keadaan Khusus
* **Prosedur Standar:** Catat *draft* kapal (Depan/Fwd, Belakang/Aft, Kiri/Portside, Kanan/Starboardside), periksa pipa *sounding* dengan senter (antisipasi manipulasi), oleskan pasta air di bandul dan pasta minyak di perkiraan batas cairan, lalu lakukan pengukuran minimal **3 kali** hingga didapat angka konsisten. Konversi tinggi (mm) ke volume (liter) menggunakan *Tank Calibration Table* dan *Trim Correction Table* dengan metode **interpolasi**.
* **Perhitungan Trim:**
  $$\text{Trim (m)} = \text{Draft Belakang (Aft)} - \text{Draft Depan (Fwd)}$$
  *(Hasil negatif = **By Head**; hasil positif = **By Stern**; hasil nol = **Even Keel**).*
* **Keadaan Khusus:**
  * *Cuaca Ekstrem:* Jika transfer personel ke kapal penerima tidak aman, *sounding* dilakukan oleh kru kapal penerima (mengacu TKO *Marine Operation in Adverse Weather Condition*).
  * *Gelombang Tinggi:* Amati *draft* pada puncak dan lembah gelombang, lalu ambil nilai rata-ratanya.
  * *Draft Belakang Sulit Dilihat (Offshore):* Amati *draft* depan dan tengah, lalu hitung:
    $$\text{Trim} = (\text{Selisih draft depan \& draft tengah}) \times 2$$
    $$\text{Draft Belakang} = \text{Hasil Trim} + \text{Draft Depan}$$
  * *Kapal Kandas (Stranded):* *Sounding* tidak dapat dilakukan; volume transfer merujuk pada pembacaan *flowmeter*.
  * *Trim Correction Table Tidak Tersedia:* Usahakan kondisi *even keel*; jika tidak memungkinkan, gunakan tabel *even keel* dan catat kesepakatan di kolom *Remarks* FTR.

### 7.2. Formula Perhitungan pada FTR & FIR

1. **Volume BBM Jika Terdapat Kandungan Air di Tangki:**
   $$V_f = V_{w+f} - V_w$$
   *(Volume total campuran dikurangi volume air bebas; temuan air wajib dicatat sebagai anomali).*

2. **Volume Transfer Flowmeter & Sanggahan (Dispute Tolerance 0,3%):**
   $$\text{Volume Delivered (a)} = (\text{FM After Delivered} - \text{FM Before Delivered}) \times \text{Meter Factor}$$
   $$\text{Volume Received (b)} = (\text{FM After Received} - \text{FM Before Received}) \times \text{Meter Factor}$$
   $$\text{Selisih Volume (c)} = (b) - (a)$$
   $$\text{Persentase Selisih (d)} = \frac{(c)}{(b)} \times 100\%$$
   * **Aturan Sanggahan:** Batas toleransi kekurangan volume pada *flowmeter* **RECEIVER (PHM)** dibandingkan **SENDER (Pemasok)** adalah maksimum **-0,3%** (tidak berlaku jika *Receiver* kelebihan). Jika kekurangan melebihi **0,3%**, SUP/FMC menerbitkan **Nota Sanggahan (Letter of Protest)** sebagai dasar **Nota Debit** kepada Pemasok.

3. **Perhitungan Rekonsiliasi Inspeksi ROB (FIR / FTR):**
   Untuk memverifikasi kebenaran laporan stok pukul 24:00 LT hari sebelumnya ($f$) berdasarkan hasil *sounding* inspeksi di hari berjalan ($a$):
   $$\text{ROB Inspection [e]} = [a] + [b] + [c] - [d]$$
   * $[a]$ = *Volume Observed* (hasil *sounding* saat inspeksi)
   * $[b]$ = *Total Fuel Consumption* (dari pukul 24:00 LT hingga jam inspeksi, berdasarkan EMS atau *Running Hours* $\times$ *Rate* FCRV)
   * $[c]$ = *Volume Delivered* (BBM yang ditransfer keluar sejak pukul 24:00 LT hingga jam inspeksi)
   * $[d]$ = *Volume Received* (BBM yang diterima masuk sejak pukul 24:00 LT hingga jam inspeksi)
   $$\text{ROB Discrepancy [g]} = [e] - [f]$$
   $$\text{Persentase Discrepancy (\%)} = \frac{[g]}{[e]} \times 100\%$$

---

## 8. PELAPORAN, INSPEKSI & ALUR PEMBAYARAN

### 8.1. Standar Pelaporan Operasional
* **Laporan Harian:** MEV/User/awak *Fuel Object* wajib menginput parameter harian (ROB, *Transfer In/Out*, konsumsi) melalui aplikasi berbasis web **VERA** (atau jalur alternatif jika aplikasi terkendala).
* **Laporan Bulanan (OP-41):** Kompilasi laporan harian menggunakan formulir standar **OP-41**, ditandatangani oleh Nakhoda/Captain dan MEV/User, lalu diserahkan ke Analis FMC paling lambat **tanggal 5 bulan berikutnya**.

### 8.2. Audit & Inspeksi
* Tim Operasional FMC berwenang melakukan inspeksi rutin maupun mendadak (tanpa pemberitahuan) kapan saja, dan dapat menggandeng tim Security jika diperlukan.
* Hasil inspeksi dituangkan dalam **FIR** yang ditandatangani bersama perwakilan objek. Jika ditemukan selisih/pelanggaran yang berdampak finansial, FMC melakukan klarifikasi kepada MEV/User/Kontraktor sebelum menerbitkan Nota Debit / *back charge*.

### 8.3. Alur Dokumentasi & Proses Pembayaran ke Pemasok
1. **Pencatatan Harian:** *Fuel Controller* mendokumentasikan dan memindai (*scan*) seluruh dokumen *Lifting* (WO, FTR, BAST BBM, B/L, DO, *Print Out Ticket*, CoQ) lalu melakukan *crosscheck* harian dengan *Fuel Analyst* dan Pemasok.
2. **Rekapitulasi Pekanan:** Pemasok menyusun **BAST BBM Rekapitulasi Pekanan**, diverifikasi dan ditandatangani oleh *Fuel Officer* / Supervisor FMC.
3. **Verifikasi Tagihan & Dokumen Keuangan:** Pemasok mengirimkan *invoice*; **SAP Admin** menyusun **BAST Keuangan** dan **SP3 (Surat Permintaan Proses Pembayaran)**.
4. **Persetujuan:** BAST Keuangan diverifikasi oleh **Asst. Manager FMC** dan disetujui oleh **Manager PO/SUP / Sr. Manager PO**.
5. **Input Sistem & Pembayaran:** **System Analyst** melakukan input PO/CRO di sistem, **SAP Admin** memproses *Goods Receipt* (GR) di SAP, dan fungsi **Keuangan** melakukan verifikasi akhir sebelum mentransfer pembayaran.

---

## 9. MATRIKS RISIKO BISNIS UTAMA & PENGENDALIANNYA

1. **Risiko HSE (Tumpahan, Kebakaran, Jatuh ke Laut):** Dikendalikan melalui wajib *Risk Assessment*, *Pre-Job Meeting*, *Check List* transfer, pengecekan sertifikasi selang/alat, APAR, *Oil Spill Kit*, serta pengawasan ketat *watchman* hingga batas 80% tangki.
2. **Pengisian ke Objek Tidak Sah / Bukan Kewajiban PHM:** Dikendalikan melalui registrasi wajib seluruh *Fuel Object*, pemetaan peran MEC/MEV, dan syarat memo *Manager-to-Manager* H-3 untuk kondisi pengecualian.
3. **Kualitas BBM Tidak Standar / Kontaminasi Air:** Dikendalikan melalui verifikasi *Certificate of Quality* (CoQ), pengetesan pasta air sebelum transfer, dan pengambilan sampel laboratorium.
4. **Manipulasi Alat Ukur / Kesalahan Pembacaan Sounding:** Dikendalikan melalui inspeksi fisik pipa *sounding* (memakai senter), kewajiban tabel kalibrasi & *trim correction* dari *Independent Surveyor*, pengukuran ulang minimal 3x, dan inspeksi mendadak.
5. **Flowmeter Tidak Sah / Selisih Kuantitas:** Dikendalikan dengan melarang transfer jika *flowmeter* tidak memiliki sertifikat metrologi yang sah, serta penerapan batas toleransi selisih **-0,3%** (*Nota Sanggahan*).
6. **Manipulasi Penawaran Konsumsi & Ketidakakuratan EMS:** Dikendalikan melalui kewajiban dokumen referensi sah saat tender, pelaksanaan FCT bersama, *commissioning* EMS sebelum unit beroperasi, dan pemantauan via aplikasi (VERA / AVTS).