# AMORA — System Design & Architecture

> **AMORA (AI-Powered Prenatal & Postnatal Fitness App with Integrated Nutrition Tracking for SDG 3.1)**
> Arsitektur resmi untuk tim **ICIKIWIR** (IBPC 2026 & Hackathon) dengan fokus **Privacy-First On-Device AI**, **Lean Bootstrap (\$600/tahun)**, dan **Scalable ke 56.000+ Active Users**.

---

## Ringkasan Tech Stack Terkunci

| Layer | Teknologi Terkunci | Peran Utama |
| :--- | :--- | :--- |
| **Mobile Client** | **Flutter** (Android & iOS) + **Riverpod** + **Drift (SQLite)** + `flutter_secure_storage` | UI lintas platform, state management, cache aturan pose offline, antrean sync sesi idempoten |
| **AI-2 Pose (On-Device)** | Interface `PoseEngine` (Default MVP: `google_mlkit_pose_detection` 33 landmarks + `tflite_flutter` classifier; swappable ke MediaPipe/MoveNet) | Deteksi gerakan & koreksi postur real-time **100% di device** (10–15 FPS @ 480p, <15ms, offline-ready) + opt-in anonymized upload |
| **Backend Unified** | **Laravel Rust** (beta Des 2026, Axum + Tokio, single standalone binary) | REST API Gateway, Native Auth (JWT), Red-Flag Guardrail, Embedded ONNX ML, Queue Worker & Durable Workflows |
| **AI-1 Chatbot** | **Gemini API** + **RAG (`pgvector`)** + **Deterministic Red-Flag Guardrail (Rust)** | Asisten kesehatan maternal berbasis panduan OB/GYN/KIA/POGI dengan eskalasi darurat obstetri |
| **AI-3 Weekly ML** | Training Python (XGBoost/LightGBM/RF) → **ONNX (`.onnx`)** → Embedded di Laravel Rust (`ort`/`tract`) | Prediksi skor progres mingguan, tren konsistensi, & faktor pendorong tanpa microservice Python |
| **AI-4 Food Scan (Phase 2)** | **Gemini Vision** via `ChatGateway` + Referensi **TKPI Kemenkes** | Estimasi makronutrien & mikronutrien (Protein, Kalsium, Zat Besi, Folat) dari foto makanan |
| **Database & Cache** | **PostgreSQL 16 + `pgvector` + JSONB** & **Valkey (Redis-compatible)** | Data transaksional, embedding RAG, aturan medis JSONB, cache entitlement, & rate limit |
| **Storage & Push** | **Cloudflare R2 (Private Bucket + Signed URL)** & **Firebase FCM** | Video latihan HLS/MP4 privat (via Signed URL 30–60m), dataset pose anonim opt-in, backup DB terenkripsi, push notifications |
| **Billing (Dual-Path)** | **RevenueCat** (Google Play Billing & Apple IAP) + **Midtrans/Xendit** | B2C in-app subscription (wajib Play/App Store IAP, 7-day trial) + lisensi B2B Klinik/RSIA |
| **Hosting Phase 1** | **Single VPS Jakarta** (Docker Compose: Caddy + Laravel Rust + PG16 + Valkey) | Data residency Indonesia (UU PDP / Kemenkes), Durable Workflows 24/7, total biaya ~\$20–30/bulan |

---

## Prinsip Desain Utama

1. **Privacy-First by Architecture**: Kamera dan frame video tidak pernah meninggalkan perangkat pengguna. Hanya ringkasan statistik pasca-sesi (dan koordinat skeletal anonim bila user memberi *opt-in consent* eksplisit) yang dikirim ke server.
2. **Server-Driven Metered Freemium (3 Tier: `free | trial | premium`)**: Seluruh fitur AI (Pose Correction, Chatbot, Weekly Progress ML, dan Food Scan Phase 2) dapat diakses oleh semua tier, dibedakan berdasarkan kuota & frekuensi pada tabel `tier_quota_policies`. Bucket video Cloudflare R2 bersifat **privat** dan hanya dapat diputar melalui Signed Playback URL berbatas waktu dari Laravel Rust, sementara kuota AI Pose on-device dikunci lewat **Online Start Ticket** (`free`/`trial`) dan **7-day Signed Offline Lease** (`premium`).
3. **Unified Single Binary, Isolated Boundaries**: Laravel Rust menyatukan HTTP API, Queue Worker, Durable Workflows, dan inference ONNX dalam satu binary tanpa *cross-process IPC*. Modul AI, Billing, dan Notifikasi diisolasi di balik *Rust traits* dan *Flutter abstract interfaces* untuk meredam risiko beta dan mempercepat kerja paralel tim.
4. **Budget-Disciplined & Scale-Ready**: Baseline finansial mengikuti **Proposal IBPC 2026** (Bootstrap Rp 97 juta, infra Year 1 **\$600/tahun ≈ \$50/bulan** untuk 2.000 free + 100 paid + 1 B2B clinic → Year 5 **56.000 active users**).

---

## Indeks Dokumentasi Arsitektur (`docs/`)

| Dokumen | Fokus & Isi Utama | Target Pembaca |
| :--- | :--- | :--- |
| [01-system-architecture.md](docs/01-system-architecture.md) | Topologi keseluruhan, arsitektur Flutter offline-first, Laravel Rust unified binary, 3 diagram alur data utama, & rekonsiliasi Proposal vs CSV | Seluruh Tim / Juri Hackathon |
| [02-database-erd.md](docs/02-database-erd.md) | ERD lengkap Mermaid + skema detail PostgreSQL 16 (`pgvector`, JSONB), indeks, konsen UU PDP, & hook Phase 2 | CTO / Backend |
| [03-api-contracts.md](docs/03-api-contracts.md) | Konvensi REST `/api/v1`, `GET /me/entitlements`, `POST /sessions/start` (Signed Video URL & Ticket), middleware, & webhooks | CTO / Mobile / Frontend |
| [04-ai-architecture-contracts.md](docs/04-ai-architecture-contracts.md) | Kontrak handoff CTO ↔ AI Engineer: Data Flywheel, trait Rust AI-1/AI-3, interface Flutter `PoseEngine` AI-2, skema JSON aturan medis, & blueprint AI-4 | AI Engineer / CTO / Mobile |
| [05-mvp-feature-designs.md](docs/05-mvp-feature-designs.md) | System design mendalam 6 fitur MVP + Chatbot + Weekly Progress ML, state Flutter, Durable Workflows, & shortcut hackathon | CTO / Mobile / AI Engineer |
| [06-infra-scaling-compliance.md](docs/06-infra-scaling-compliance.md) | Blueprint Docker Compose VPS Jakarta, estimasi biaya 3 fase (Year 1–5), trigger scaling kuantitatif, mitigasi beta Laravel Rust, & kepatuhan UU PDP / Kemenkes | CTO / DevOps / CEO |
| [07-implementation-impact-sustainability.md](docs/07-implementation-impact-sustainability.md) | Rubrik Hackvidia: Dual-Horizon Roadmap (6 Bln & Year 1–5), Analisis Kelayakan 4 Pilar + Unit Economics Gemini, Skalabilitas, & Matriks *Human-Centered AI* | Seluruh Tim / Juri Hackvidia |

---

## Peta Kepemilikan Tim

| Peran | Anggota | Area Tanggung Jawab Teknis & Operasional |
| :--- | :--- | :--- |
| **CEO** | Mona Machiko Hartanto | Strategi, kemitraan klinik/RSIA B2B, validasi medis OB/GYN, kepatuhan Kemenkes Regulatory Sandbox |
| **CMO** | Mukhsin Alwi Al Hamid | UX/UI Figma, funnel akuisisi & konversi Day-14, materi edukasi & konten video trimester |
| **CTO** | Fidel Cristopher | Flutter client, `PoseEngine` adapter, backend Laravel Rust, PostgreSQL `pgvector`, VPS Jakarta & CI/CD |
| **AI Engineer** | Aaron Faustine | Training/tuning model pose TFLite, JSON aturan sudut sendi, kurasi korpus RAG OB/GYN, training & ekspor `.onnx` Weekly Progress ML |
