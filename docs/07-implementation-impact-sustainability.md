# 07 — Rancangan Implementasi, Analisis Kelayakan, Skalabilitas, & Dampak (Hackvidia)

> Dokumen ini disusun khusus untuk memenuhi rubrik penilaian **Rancangan Implementasi, Dampak, dan Keberlanjutan** pada kompetisi **Hackvidia** bertema ***"Human-Centered Engineering in the AI Era"*** (Subtema Utama: **AI for Health & Wellbeing**; Subtema Pendukung: **AI for Inclusive Access** & **AI for Community Impact**).

---

## Bagian 1 — Tech Stack, Ringkasan Arsitektur, & Dual-Horizon Roadmap Development

### 1.1 Ringkasan Tech Stack & Rasional Arsitektur

Seluruh komponen arsitektur AMORA dirancang untuk keseimbangan antara **keamanan medis ibu hamil**, **privasi biometrik absolut**, dan **efisiensi biaya operasional** (target Year 1 **\$600/tahun ≈ \$50/bulan**):

| Layer | Pilihan Teknologi | Rasional Human-Centered & Biaya |
| :--- | :--- | :--- |
| **Mobile Client** | **Flutter** (Android & iOS) + **Riverpod** + **Drift (SQLite)** + `flutter_secure_storage` | Satu codebase cepat untuk dua OS; offline-first saat sinyal di rumah tidak stabil |
| **AI-2 Pose (On-Device)** | Kontrak `PoseEngine` (MediaPipe Pose Landmarker — 33 landmarks, 10–15 FPS @ 480p, <50 ms) | Nol video mentah dikirim ke server (privasi absolut), berjalan di HP Android RAM 4 GB |
| **Unified Backend** | **Laravel Rust** (Axum + Tokio, single standalone binary) | Menggabungkan API, Quota Engine, Red-Flag Guardrail, Adaptive Meal Plan, Nutrition Detection, ONNX Scorer, & Durable Workflows dalam 1 proses hemat RAM |
| **AI-1 Chatbot** | **Gemini API + RAG (`pgvector`) + Rust Red-Flag Guardrail** | Jawaban tergrounding panduan OB/GYN/KIA/POGI; kasus gawat darurat ditangani aturan deterministik (<1ms) tanpa halusinasi LLM |
| **AI-3 Weekly ML** | Python offline training → **ONNX Runtime** (`.onnx` embedded di Rust via `ort`/`tract`) | Scoring progres mingguan <2ms tanpa menyewa microservice Python terpisah |
| **AI-4 & AI-5 Gizi** | **Gemini Vision + TKPI Kemenkes RI** & **Adaptive Meal Plan (Rule-Based + Structured LLM)** | Analisis nutrisi 1 foto makanan lokal & rekomendasi menu penyeimbang *calorie outtake ↔ intake* trimester |
| **Data, Storage, & Push** | **PostgreSQL 16 + `pgvector`** + **Valkey** + **Cloudflare R2 (Private Bucket)** + **Firebase FCM** | Data residency Indonesia sejak hari pertama; video R2 diamankan lewat Signed URL (\$0 egress) |
| **Billing (Dual-Path)** | **RevenueCat** (Play Billing & Apple IAP) + **Midtrans/Xendit** (B2B Klinik) | Patuh kebijakan toko aplikasi untuk B2C in-app sekaligus siap terima pembayaran RSIA B2B |

### 1.2 Pipeline Produksi & Dual-Horizon Roadmap

```mermaid
flowchart LR
    S1["Bulan 1 (Sprint 1-2)\nHackathon MVP &\nCore Architecture"] --> S2["Bulan 2 (Sprint 3-4)\nAI Tuning, ONNX,\n& Dual Billing"]
    S2 --> S3["Bulan 3 (Non-Negotiable)\nValidasi Medis OB/GYN\n& Audit Red-Flag"]
    S3 --> S4["Bulan 4\nClosed Beta 50-100\nIbu Hamil & Re-Training"]
    S4 --> S5["Bulan 5-6\nHardening, Store Review,\n& Public V1.0 Launch"]
    S5 --> S6["Year 2-5\nSeed, Food Scan AI-4,\nB2B RSIA & Ekspansi SEA"]
```

#### A. Micro-Roadmap 6 Bulan (Sprint-by-Sprint & Pembagian Peran Tim)

| Periode | Fokus Milestone | Tugas CTO (Mobile, Backend, Infra) | Tugas AI Engineer | Tugas Bisnis & Medis (CEO & CMO) |
| :--- | :--- | :--- | :--- | :--- |
| **Bulan 1 (Sprint 1–2)** | **Hackathon MVP & Kontrak Inti** | Setup VPS Jakarta Docker Compose, Laravel Rust Auth + `tier_quota_policies`, `GET /me/entitlements`, `POST /sessions/start` (Signed R2), Flutter UI + `PoseEngine` rule-based MVP | Siapkan skema JSON `exercise_pose_rules` (T1/T2/T3 dasar), korpus awal RAG Buku KIA/POGI, dan aturan kata kunci Red-Flag Guardrail | Finalisasi prototipe Figma, rekam klip video workout awal & klip audio koreksi Bahasa Indonesia |
| **Bulan 2 (Sprint 3–4)** | **Integrasi AI Lanjut & Dual Billing** | Integrasi `ort`/`tract` `.onnx` ke Rust, endpoint *Nutrition Detection* (`multipart` + TKPI) & *Adaptive Meal Plan*, Durable Workflows (reminder & laporan Minggu malam), webhook RevenueCat & Midtrans/voucher B2B | Latih & ekspor `weekly_progress_v1.onnx` (uji paritas <1e-5), integrasi Gemini Vision + tabel TKPI Kemenkes RI & *Rule-Based* Meal Plan, uji retrieval `pgvector` | Uji UX awal bersama calon pengguna, siapkan materi funnel Day-14 & skema kemitraan B2B klinik |
| **Bulan 3** | **Validasi Medis OB/GYN *(Wajib)*** | Kunci gate `validated_by_doctor` & `approved_at` di DB; terapkan audit red-flag test suite | Kalibrasi ulang ambang sudut sendi (`safe_min_deg` / `safe_max_deg`) & jawaban RAG berdasarkan masukan dokter | Pendampingan review dokter Sp.OG / fisioterapis prenatal terhadap seluruh gerakan & materi edukasi |
| **Bulan 4** | **Closed Beta (50–100 Ibu Hamil)** | Pantau metrik thermal/RAM di Android mid-range (4 GB), aktifkan pipeline *opt-in* upload landmark Wi-Fi ke R2 | Evaluasi *false positive/negative* koreksi pose lapangan; re-training model TFLite & kalibrasi skor ML mingguan | Rekrut peserta beta via komunitas ibu hamil/bidan; kumpulkan testimoni & metrik retensi 14 hari |
| **Bulan 5–6** | **Hardening & Public V1.0 Launch** | Load test VPS Jakarta, peninjauan kepatuhan Play Store/App Store IAP, otomatisasi backup terenkripsi ke R2 | Finalisasi model v1.0 & evaluasi metrik biaya token Gemini harian per tier | Inkorporasi PT, pendaftaran **Kemenkes Regulatory Sandbox**, peluncuran V1.0 & penandatanganan klinik B2B pertama |

#### B. Macro-Roadmap Year 1 → Year 5 (Selaras Proyeksi IBPC 2026)

| Fase & Periode | Target Skala (IBPC 2026) | Evolusi Produk & AI | Evolusi Infrastruktur |
| :--- | :--- | :--- | :--- |
| **Phase 1: Bootstrap (Year 1)** | 2.000 free, 100 paid, 1 klinik B2B (Break-even 114 sub di Bulan 8–10) | MVP V1.0: Pose On-Device (T1–T3), Chatbot RAG + Red-Flag, Weekly Progress ONNX, Metered Freemium | Single VPS Jakarta (\$20–25/bln) + Private R2 + FCM |
| **Phase 2: Seed & Growth (Year 2–3)** | 7.000–18.000 free, 350–900 paid, 2–6 klinik B2B | Aktifkan **AI-4 Food Scan (Gemini Vision + TKPI)**, modul **Postpartum Recovery** & **Pregnancy Readiness**, portal B2B RSIA, komunitas premium | Migrasi ke **Managed GCP Jakarta (`asia-southeast2`)**: Cloud SQL HA + Memorystore + 2× API + Worker |
| **Phase 3: SEA Scale (Year 4–5)** | **56.000 active users**, 2.600 paid, 10+ klinik B2B (Total rev \$248.400, margin 79%) | Peluncuran iOS penuh & ekspansi **Filipina & Vietnam**, lokalisasi korpus medis & model pose hasil flywheel | Autoscaling Cloud Run / GKE + PostgreSQL Read Replica + Multi-Region CDN + OpenTelemetry |

---

## Bagian 2 — Analisis Kelayakan & Skalabilitas

### 2.1 Kelayakan Teknis (Technical Feasibility)

1. **Kinerja Real-Time (Inference-Only) di Smartphone Menengah Indonesia**:
   Target pengguna AMORA mayoritas memakai HP Android kelas menengah (RAM 4–6 GB). Pipeline `PoseEngine` di produksi hanya menjalankan ***inference*** menggunakan model `.tflite` yang sudah dibekukan (*frozen* — **nol *training* di perangkat/produksi**), memangkas resolusi kamera menjadi **480p** dan membatasi inferensi ke **10–15 FPS** di *Dart Background Isolate* dengan delegasi GPU/NNAPI/CoreML. Konsumsi RAM tambahan terjaga di **60–120 MB**, latency evaluasi **<15ms**, dan konsumsi baterai **~5–9% per sesi 15–30 menit** — layak tanpa menyebabkan *thermal throttling*. Pembaruan bobot model dilakukan lewat *offline re-training* tervalidasi OB/GYN lalu dirilis *bundled* pada update app Phase 1.
2. **Efisiensi Backend Single Binary**:
   Menyatukan API HTTP, `Entitlement & Quota Engine`, `RedFlagGuardrail`, `Embedded ONNX Scorer`, dan `Durable Workflows` dalam satu binary **Laravel Rust** menghilangkan biaya RAM *cross-process IPC* dan menghapus kebutuhan server Python terpisah. Risiko beta Laravel Rust dimitigasi dengan isolasi *Rust traits* (`ChatGateway`, `ProgressScorer`, `BillingProvider`) serta *black-box contract integration tests*.
3. **Kontrol Anti-Bypass Metered Freemium**:
   Bucket video R2 diset **privat** (playback hanya via Signed URL 30–60 menit dari `POST /sessions/start`). Kuota AI-2 on-device dikunci lewat **Online Start Ticket** (~1 KB) untuk `free`/`trial` (dengan *Grace Refund* jika batal `< 60 detik` & `0 repetisi`), sedangkan `premium` memakai **7-day Signed Offline Lease** agar tetap bisa berolahraga tanpa koneksi internet.

### 2.2 Kelayakan Operasional (Operational Feasibility)

- **Kapasitas Tim 4 Founder (Zero Payroll Year 1)**: Pembagian peran didesain tanpa tumpang tindih — **CTO** memegang Flutter, Laravel Rust, PostgreSQL, dan Docker VPS; **AI Engineer** memegang model pose TFLite, korpus RAG, dan training ONNX di balik antarmuka kontrak (`PoseEngine`, `ProgressScorer`, `ChatGateway`) sehingga pengembangan fitur dan *re-training* AI berjalan paralel tanpa saling memblokir.
- **Tata Kelola Medis Pasca-Seed**: Setelah pendanaan awal di Year 2, tim merekrut **part-time OB/GYN/Fisioterapis** untuk validasi konten berkelanjutan dan **Customer Support Specialist** untuk retensi pengguna serta onboarding klinik B2B.

### 2.3 Kelayakan Finansial & Simulasi *Unit Economics*

Rancangan arsitektur AMORA mempertahankan disiplin anggaran infrastruktur **\$600/tahun (\$50/bulan)** di Year 1 — termasuk saat seluruh tier (`free`, `trial`, `premium`) mendapat akses terukur ke semua fitur AI:

| Komponen Biaya Bulanan (Phase 1 — Year 1) | Estimasi Biaya / Bulan | Keterangan & Pengaman Kuota |
| :--- | :--- | :--- |
| **VPS Jakarta (4 vCPU / 8 GB RAM / 80 GB NVMe)** | **\$20 – \$25** | Menjalankan Caddy, Laravel Rust + ONNX, PostgreSQL 16 `pgvector`, & Valkey |
| **Cloudflare R2 + CDN** | **\$0** | Free tier 10 GB storage & **\$0 egress fee** untuk video privat & dataset opt-in |
| **Firebase Cloud Messaging (FCM)** | **\$0** | Gratis hingga >50.000 MAU |
| **RevenueCat (Play & App Store IAP)** | **\$0** | Gratis hingga \$2.500 Monthly Tracked Revenue (MTR) |
| **Audio Koreksi Workout** | **\$0** | Klip suara lokal Bahasa Indonesia di aset aplikasi (menggantikan Voice API \$27 jt/bln) |
| **Google Gemini API (`gemini-2.5-flash` / Flash tier)** | **\$8 – \$18** | Simulasi konservatif: 2.000 Free (15% DAU = 300 user × 2,5 chat/hr dalam cap 5/hr) + 100 Paid/Trial (6 chat/hr) ≈ **~40.500 pesan/bln** (~1.500 input + 300 output token/pesan). Kasus Red-Flag menghabiskan **0 token** |
| **Total Biaya Infra + AI Year 1** | **\$28 – \$43 / bulan** | **\$336 – \$516 / tahun** — aman di bawah plafon **\$600/tahun** |

- **Unit Economics Subscriber**: Dengan harga langganan **\$7/bulan** (atau \$60/tahun), potongan Google/Apple Small Business IAP 15% (~\$1,05), dan estimasi biaya AI + infra variabel **< \$0,20/paid user/bulan**, *contribution margin* per pelanggan berbayar mencapai **> 80%**. Titik impas (*break-even*) tercapai pada **114 pelanggan berbayar** (proyeksi Bulan 8–10 di proposal), dan margin laba naik dari **64% (Year 1)** menuju **79% (Year 5)**.

### 2.4 Kelayakan Hukum & Regulasi (Regulatory Feasibility)

- **Kepatuhan UU PDP (Pelindungan Data Pribadi)**: Data identitas, profil kehamilan, dan riwayat chat berdomisili **100% di server Jakarta**, dilengkapi tabel audit `user_consents`, mekanisme penghapusan akun (`DELETE /api/v1/user/account`), dan prinsip *data minimization* (nol transmisi video kamera mentah).
- **Kesiapan Kemenkes Regulatory Sandbox**: Setiap materi workout dan dokumen RAG menyimpan rekam jejak dokter peninjau (`validated_by_doctor`, `approved_at`), serta disclaimer non-diagnostik eksplisit dan protokol eskalasi IGD/OB/GYN.
- **Kepatuhan Toko Aplikasi**: Pembayaran langganan digital B2C menggunakan Google Play Billing & Apple IAP via RevenueCat, sementara Midtrans/Xendit khusus untuk kontrak B2B klinik/web.

### 2.5 Analisis Skalabilitas (3-Phase Scaling Path)

| Dimensi | Phase 1 (Year 1: 2k User) | Phase 2 (Year 2–3: 7k–18k User) | Phase 3 (Year 4–5: 56k Active User) |
| :--- | :--- | :--- | :--- |
| **Arsitektur Compute** | 1× VPS Jakarta (Single Binary) | 2× Stateless API + 1× Worker di **GCP `asia-southeast2`** | Autoscaling Cloud Run / GKE multi-instance |
| **Database & Vektor** | PostgreSQL 16 + `pgvector` lokal | **Managed Cloud SQL (HA)** + Memorystore Valkey | Cloud SQL Primary + **Read Replica** (dashboard & RAG) |
| **Estimasi Biaya/Bln** | ~\$28–43/bln | ~\$130–180/bln | ~\$400–550/bln (<3% proyeksi revenue Year 5) |
| **Trigger Naik Fase** | — | CPU >65%, RAM >75%, p95 >250ms, DB pool >75% (7 hari), atau kontrak SLA RSIA | Ekspansi Filipina/Vietnam atau beban baca dashboard/RAG > kapasitas 1 primary DB |

---

## Bagian 3 — Dampak bagi Target Pengguna & Kesesuaian dengan Tema Hackvidia

### 3.1 Kesesuaian Tema: *"Human-Centered Engineering in the AI Era"*

AMORA menjawab langsung tema **Hackvidia** — khususnya subtema **`AI for Health & Wellbeing`**, **`AI for Inclusive Access`**, dan **`AI for Community Impact`** — dengan menunjukkan **disiplin kapan AI digunakan, bagaimana AI dibatasi, dan kapan kendali harus tetap di tangan manusia atau logika deterministik**:

| Skenario / Fitur | Keputusan Desain (*AI vs Non-AI*) | Alasan *Human-Centered* & Batas Peran AI |
| :--- | :--- | :--- |
| **Deteksi Gawat Darurat Obstetri** *(perdarahan, pecah ketuban, tanda preeklampsia)* | **TIDAK Pakai AI** — 100% Rule-Based Deterministik di Rust (`<1ms`, Bypass Kuota) | Risiko nyawa ibu & janin tidak boleh bergantung pada probabilitas/halusinasi LLM atau terhambat kuota akun Free |
| **Penetapan Aturan Gerakan Aman T1/T2/T3** | **Manusia (Dokter OB/GYN)** penentu aturan; AI hanya eksekutor | AI tidak pernah *mengarang* batas aman gerakan; `exercise_pose_rules` wajib ditandatangani dokter sebelum terbit |
| **Koreksi Postur Selama Sesi Workout** | **On-Device AI Ringan — *Inference-Only*** (10–15 FPS, model *frozen*) | Menjaga privasi tubuh ibu hamil di rumah sekaligus tetap berfungsi saat sinyal internet melemah (nol *training* di HP) |
| **Asisten Konsultasi Kesehatan Maternal** | **Hybrid Gemini + RAG (`pgvector`)**, bukan *raw LLM* | Membatasi jawaban hanya pada sumber Buku KIA/POGI terverifikasi dengan sitasi jelas dan disclaimer non-diagnostik |
| **Adaptive Meal Plan & Evaluasi Progres** | **Rule-Based Gizi (TKPI) + Structured LLM / Tabular ONNX + Cold-Start (<2 mgg)** | Menggabungkan akurasi perhitungan gizi deterministik (*outtake ↔ intake*) dengan personalisasi AI tanpa memaksa prediksi saat data kurang |
| **Panduan Suara Selama Sesi Workout** | **Klip Audio Manusia Lokal** (bukan Voice AI / TTS cloud) | Intonasi manusia lebih hangat, menenangkan ibu hamil, bebas latensi jaringan, dan \$0/bulan |

### 3.2 Dampak Terukur bagi Target Pengguna & Ekosistem

1. **Ibu Hamil Pekerja Urban (Primary Target, 28–35 tahun)**:
   - Mengatasi hambatan waktu dan mahalnya pelatih prenatal khusus (**Rp 300.000–500.000/sesi**) dengan biaya **~10× lebih terjangkau (\$7/bulan)** dan fleksibilitas berolahraga aman 15–30 menit dari rumah.
   - Menghilangkan kecemasan berolahraga sendirian berkat koreksi postur instan dan jaminan nol rekaman video yang keluar dari ponsel.
2. **Ibu Rumah Tangga & Segmen Budget Terbatas (Secondary Target — *AI for Inclusive Access*)**:
   - Berkat model **3-Tier Metered Freemium**, ibu hamil di tier `free` tetap memperoleh manfaat nyata dari **keempat fitur AI** (3 sesi video + AI Pose/minggu, 5 chat/hari, ringkasan laporan mingguan, serta eskalasi darurat gratis tanpa batas) pada perangkat Android kelas menengah (RAM 4 GB).
3. **Dampak Klinis & Penurunan AKI Indonesia (SDG 3.1, SDG 5, SDG 10)**:
   - Mendorong partisipasi aktivitas fisik prenatal (yang secara global baru dilakukan oleh ~15% ibu hamil) guna memperoleh manfaat klinis berbasis meta-analisis RCT: penurunan risiko **diabetes gestasional ~34%** dan **hipertensi gestasional ~39–47%** — berkontribusi pada target **SDG 3.1** menurunkan Angka Kematian Ibu Indonesia dari 144 menjadi **<70 per 100.000 kelahiran hidup**.
4. **Klinik OB/GYN, RSIA, & Sistem JKN/BPJS (*AI for Community Impact*)**:
   - Klinik/RSIA dapat melisensikan AMORA (\$250/bulan) melalui voucher QR pasien tanpa membangun sistem dari nol, sementara pencegahan komplikasi kehamilan berbiaya tinggi membantu meringankan tekanan defisit klaim **BPJS Kesehatan**.
5. **Keberlanjutan Lingkungan (*Green Edge AI*)**:
   - Memindahkan beban *computer vision* ke chip ponsel pengguna dan menjalankan backend Rust berdaya rendah menekan konsumsi energi GPU server secara signifikan.

---

## Bagian 4 — Konsistensi dengan *Lean Canvas* *(Ditunda)*

> Bagian ini disiapkan untuk audit keselarasan antara arsitektur sistem dan 9 blok *Lean Canvas* AMORA, dan akan dilengkapi pada iterasi berikutnya setelah dokumen *Lean Canvas* final dari tim tersedia.
