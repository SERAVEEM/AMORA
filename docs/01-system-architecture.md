# 01 — High-Level System Architecture & Data Flows

> Dokumen ini menjelaskan topologi sistem **AMORA** secara end-to-end, pemisahan tanggung jawab antar-layer, strategi klien Flutter untuk HP Android kelas menengah di Indonesia, serta rekonsiliasi baseline biaya dari dokumen proposal IBPC 2026.

---

## 1. Rekonsiliasi Baseline (Proposal IBPC 2026 vs CSV Keuangan Lama)

Sebelum masuk ke topologi teknis, tim mengunci **Proposal PDF IBPC 2026** sebagai *Single Source of Truth* untuk target skala dan anggaran infrastruktur:

- **Baseline Terkunci (IBPC 2026)**: Modal awal bootstrap **Rp 97 juta**, anggaran infrastruktur Year 1 **\$600/tahun (~Rp 800 ribu/bulan)** untuk **2.000 free users + 100 paying subscribers (\$7/bulan atau \$60/tahun) + 1 kontrak B2B klinik (\$250/bulan)**, dengan proyeksi Year 5 mencapai **56.000 active users** (2.600 paying + 10 klinik B2B).
- **Item CSV Lama yang Tidak Dipakai**: File CSV keuangan terdahulu mencantumkan *Computer server* Rp 150 juta (on-premise) dan *Voice API License (SER)* Rp 27 juta/bulan (sisa konsep mental health 2024). Keduanya **digantikan** oleh:
  1. **Single VPS Jakarta + Cloudflare R2** (biaya Year 1 hanya ~\$20–30/bulan, masih menyisakan ruang untuk kuota Gemini API).
  2. **Audio koreksi workout lokal** berupa klip suara Bahasa Indonesia terkompresi di aset aplikasi + *on-device TTS* (**\$0/bulan**).

---

## 2. High-Level System Architecture

```mermaid
flowchart TD
    subgraph Client["Mobile Client (Flutter Android & iOS)"]
        UI["UI & Riverpod State\n(Entitlement-Aware Views)"]
        Pose["On-Device AI-2: PoseEngine\n(MediaPipe Pose Landmarker — 33 Landmarks, <50ms)"]
        NutriCapture["Nutrition Photo Capture\n(1 Foto -> Multimodal Vision)"]
        Drift["Drift SQLite\n(Rules Cache, Offline Lease, Session Queue)"]
        Sec["flutter_secure_storage\n(JWT, Refresh Token, Offline Lease Key)"]
    end

    subgraph Edge["Edge, CDN & Reverse Proxy"]
        R2["Cloudflare R2 (Private Bucket + Signed URLs)\n(Video Workout Privat & Opt-in Landmarks)"]
        Caddy["Caddy Reverse Proxy\n(TLS 1.3 Auto-HTTPS)"]
    end

    subgraph Backend["Single VPS Jakarta — Laravel Rust Unified Binary (Axum + Tokio)"]
        API["REST API & Middleware\n(Auth, Profile Gate, Rate Limit)"]
        Quota["Entitlement & Quota Engine\n(3-Tier Policy: Free, Trial, Premium)"]
        Guard["Deterministic Red-Flag Guardrail\n(Pre-Quota & Post-LLM -> Sp.OG)"]
        RAG["Maternal AI Chatbot\n(LLM + RAG — Trimester-Aware, NLP)"]
        MealPlan["Adaptive Meal Plan Engine\n(Rule-Based Gizi + Structured LLM)\n(Calorie Outtake <-> Intake Balance)"]
        NutriEngine["Nutrition Detection Engine\n(Multimodal Vision — TKPI Kemenkes RI)"]
        ONNX["Embedded ONNX Scorer\n(Weekly Progress ML — ort/tract)"]
        Worker["Async Queue Worker &\nDurable Workflows"]
    end

    subgraph Data["Data Layer (VPS Jakarta)"]
        PG["PostgreSQL 16 + pgvector + JSONB\n(Relational, Vector Chunks, Rules, TKPI Kemenkes RI)"]
        Valkey["Valkey (Redis-compatible)\n(Entitlement Cache, Atomic Quota, Queue)"]
    end

    subgraph External["External Managed Services"]
        Gemini["Google Gemini API\n(Chatbot NLP, Structured Meal Plan, & Nutrition Vision)"]
        RC["RevenueCat\n(Google Play Billing & Apple IAP)"]
        Midtrans["Midtrans (B2B Clinic & Web Checkout)"]
        FCM["Firebase Cloud Messaging\n(Push Notifications Only)"]
    end

    UI -->|"Local Inference Only (<50ms)"| Pose
    UI --> NutriCapture
    UI --> Drift
    UI --> Sec
    UI -->|"HTTPS Stream (via Signed URL)"| R2
    Pose -->|"Opt-in Wi-Fi PUT (via Presigned URL)"| R2
    NutriCapture -->|"HTTPS Multipart (Foto <=500KB)"| Caddy
    UI -->|"HTTPS JSON (/api/v1/*)"| Caddy
    Caddy --> API

    API -->|"Chat Request"| Guard
    API -->|"Workout / Meal / Nutri"| Quota
    Guard -->|"Safe -> Check Quota"| Quota
    Quota --> RAG
    Quota --> MealPlan
    Quota --> NutriEngine
    RAG --> Gemini
    MealPlan --> Gemini
    NutriEngine --> Gemini
    API --> ONNX
    API --> Worker

    API --> PG
    Quota --> PG
    Quota --> Valkey
    RAG --> PG
    MealPlan --> PG
    NutriEngine --> PG
    Worker --> PG
    Worker --> Valkey
    Worker --> ONNX
    Worker --> FCM

    RC -->|"Subscription Webhook"| Caddy
    Midtrans -->|"B2B Invoice Webhook"| Caddy
```

### Ringkasan 5 Layer Arsitektur

| Layer | Description |
| :--- | :--- |
| **Layer 1 – Mobile Client** | Flutter menjalankan *pose detection* MediaPipe (33 landmark, <50 ms) secara *inference-only* di perangkat tanpa video keluar server, mengirim foto makanan ke Backend, serta menyimpan data offline di Drift SQLite & token di `flutter_secure_storage`. |
| **Layer 2 – Edge, CDN & Proxy** | Caddy mengelola TLS 1.3 & *routing traffic*; Cloudflare R2 menyimpan video workout privat & data pose anonim *opt-in* khusus via *Signed URL* dari Backend. |
| **Layer 3 – Backend (VPS Jakarta)** | Satu binary **Laravel Rust** (Axum + Tokio) menjalankan REST API, *Entitlement/Quota Engine* (Free/Trial/Premium), *Red-Flag Guardrail*, *Chatbot RAG*, *Adaptive Meal Plan*, *Nutrition Detection*, *ONNX Scorer*, dan *Durable Workflows*. |
| **Layer 4 – Data Layer** | PostgreSQL 16 + `pgvector` (data relasional, TKPI Kemenkes RI, & *vector search* RAG) dan Valkey (*cache entitlement* & *atomic quota counter*). |
| **Layer 5 – External Services** | Google Gemini API (NLP, *Meal Plan*, & *Vision*), RevenueCat (IAP mobile), Midtrans (pembayaran B2B), dan Firebase FCM (*push notification*). |

### Mengapa Laravel Rust Single Binary?

1. **Zero Cross-Process IPC**: HTTP handler, autentikasi, RAG orchestrator, *embedded ONNX inference*, Queue Worker, dan *Durable Workflows* berjalan dalam satu proses *async* Tokio. Tidak perlu Nginx-to-Axum hop atau microservice Python terpisah.
2. **Hemat Memori & Biaya VPS**: Footprint RAM dasar binary Rust + Axum jauh lebih rendah dibanding runtime PHP-FPM + Python FastAPI, memungkinkan seluruh stack Phase 1 berjalan nyaman di **1 VPS Jakarta (4 vCPU / 8 GB RAM)** dengan sisa headroom besar untuk PostgreSQL `pgvector`.
3. **Durable Workflows Native**: Reminder harian, *nudge* inaktivitas 3 hari, *nudge* konversi Day-14, dan generasi laporan mingguan setiap Minggu malam berjalan fault-tolerant di dalam framework yang sama.
4. **Isolasi Risiko Beta**: Karena Laravel Rust dirilis beta (Desember 2026), seluruh logika domain inti (`ChatGateway`, `ProgressScorer`, `BillingProvider`, `NotificationDispatcher`) diisolasi di balik *Rust traits* murni di modul terpisah sehingga pembaruan framework hanya menyentuh lapisan *adapter*.

---

## 3. Arsitektur Internal Mobile Client (Flutter)

Target pengguna di Indonesia banyak menggunakan smartphone Android kelas menengah (RAM 4–6 GB). Pipeline kamera dirancang agar **tidak menyebabkan thermal throttling, lag UI, atau boros baterai**:

```mermaid
flowchart LR
    Cam["Camera Preview\n(480p YUV Stream)"] -->|"Throttle 10-15 FPS"| Iso["Dart Background Isolate"]
    Iso -->|"33 Landmarks (~528 B)"| Engine["PoseEngine Adapter\n(ML Kit / TFLite)"]
    Rules["Drift SQLite\n(Versioned JSON Rules)"] --> Engine
    Engine -->|"Safe / Unsafe + Angle Delta"| Debounce["Feedback Debouncer\n(Min interval 2.5s)"]
    Debounce --> Visual["UI Overlay Skeleton\n& Pose Banner"]
    Debounce --> Audio["Local Audio Clip /\nOn-Device TTS"]
    Engine -->|"Post-Session Summary"| Queue["Drift Offline Sync Queue\n(UUID Idempotent)"]
    Queue -->|"Online Sync"| Backend["Laravel Rust\nPOST /api/v1/sessions"]
```

- **Throttling 10–15 FPS**: Gerakan senam/yoga prenatal bersifat pelan dan terkontrol. Menurunkan sampling dari 30 FPS ke 10–15 FPS pada resolusi **480p** memangkas beban CPU/GPU hingga >50% sambil menjaga akurasi koreksi postur.
- **Eksekusi di Background Isolate**: Ekstraksi 33 landmark dan evaluasi sudut/classifier TFLite berjalan di *Isolate* terpisah dengan delegasi hardware (GPU/NNAPI Android, CoreML iOS, fallback XNNPACK) agar *frame rate* UI Flutter tetap 60 FPS.
- **Offline-First & Idempoten**: Setiap sesi workout menghasilkan `session_uuid` di sisi klien dan disimpan ke **Drift (SQLite)** lebih dulu. Jika sinyal terputus di rumah, user tetap bisa menyelesaikan sesi dan menyinkronkan ringkasan saat koneksi pulih tanpa duplikasi data.

---

## 4. Alur Data & Request Kunci

### A. Sesi Workout Real-Time (Inference-Only) & Opt-In Data Flywheel

```mermaid
sequenceDiagram
    autonumber
    actor User as Ibu Hamil
    participant App as Flutter App + PoseEngine
    participant API as Laravel Rust API + Quota
    participant R2 as Cloudflare R2 (Private)
    participant DB as PostgreSQL + Valkey

    Note over App,API: Pra-workout (Discovery & Entitlement Gating)
    App->>API: GET /api/v1/me/entitlements & GET /api/v1/programs
    API-->>App: Tier, kuota tersisa, access_state per program, & Offline Lease (khusus Premium)
    App->>API: GET /api/v1/pose-rules?trimester=2 (ETag)
    API-->>App: JSON aturan sendi tervalidasi OB/GYN (304 jika sama)

    Note over App,R2: Mulai Sesi Workout (Anti-Bypass Quota & Private Video)
    alt Tier Free atau Trial (Wajib Online Start Ticket)
        App->>API: POST /api/v1/sessions/start (exercise_id)
        API->>DB: Cek tier & reservasi kuota di Valkey/PG (atau reuse tiket <30m)
        API-->>App: Signed Private R2 Video URL (TTL 30-60m) + Session Ticket JWT
        App->>R2: Stream video via Signed URL
    else Tier Premium (7-Day Offline Lease + Pre-Cached Video)
        App->>App: Verifikasi Signed Offline Lease lokal di Flutter
    end

    Note over User,App: Selama Sesi Workout (100% On-Device Inference-Only, Tahan Putus Sinyal)
    loop Setiap ~80-100ms (10-15 FPS)
        User->>App: Frame kamera 480p (hanya di RAM)
        App->>App: Ekstraksi 33 landmarks + cek sudut/TFLite
        App-->>User: Feedback visual + klip audio lokal (<15ms)
    end
    Note right of App: Frame video langsung dibuang dari RAM

    Note over App,DB: Pasca-Workout (Async Sync atau Grace Cancel <60s)
    alt Batal <60 detik & 0 repetisi
        App->>API: POST /api/v1/sessions/{ticket_id}/cancel
        API->>DB: Refund 1 kuota di Valkey & PostgreSQL
    else Sesi Selesai
        App->>API: POST /api/v1/sessions (session_uuid, ticket_id/lease, reps, safe_ratio)
        API->>DB: Upsert idempoten workout_sessions & consume tiket
        API-->>App: 200 OK (updated streak & quota)
    end

    opt Jika user aktifkan Opt-In Anonymized Telemetry & di Wi-Fi
        App->>API: POST /api/v1/telemetry/pose-upload-url
        API-->>App: Presigned PUT URL R2 (berlaku 5 menit)
        App->>R2: PUT JSON landmark anonim (tanpa PII/video)
    end
```

### B. Maternal Chatbot (Gemini + RAG `pgvector` + Red-Flag Guardrail)

```mermaid
sequenceDiagram
    autonumber
    actor User as Ibu Hamil
    participant App as Flutter App
    participant API as Laravel Rust API
    participant Guard as Red-Flag Guardrail
    participant Quota as Quota Engine (Valkey/PG)
    participant DB as PostgreSQL + pgvector
    participant Gemini as Gemini API

    User->>App: Kirim pertanyaan (mis. "perut kram & keluar flek")
    App->>API: POST /api/v1/chat/sessions/{id}/messages
    API->>Guard: Evaluasi kata kunci & pola red-flag obstetri (SEBELUM cek kuota)

    alt Terdeteksi Red-Flag Darurat (Pre-LLM & Bypass Kuota)
        Guard-->>API: Trigger Emergency Protocol (0 token Gemini, gratis walau kuota habis)
        API->>DB: Simpan pesan + red_flag_triggered = true
        API-->>App: Kartu Eskalasi Darurat OB/GYN / IGD
    else Bukan Kasus Darurat
        API->>Quota: Cek & potong kuota chat harian (Free: 5, Trial: 25, Premium: 100)
        alt Kuota Harian Habis
            Quota-->>API: QUOTA_EXCEEDED (429/403)
            API-->>App: Pesan batas harian + CTA Trial/Upgrade
        else Kuota Tersedia
            API->>DB: Ambil profil kehamilan, laporan mingguan terbaru, & history chat
            API->>DB: Vector similarity search (pgvector) top-K chunk OB/GYN/KIA
            API->>Gemini: System Prompt + Konteks User + Chunks + Query
            Gemini-->>API: Respons terstruktur + sitasi sumber
            API->>Guard: Post-LLM check (pastikan disclaimer & non-diagnosis)
            API->>DB: Simpan chat_messages + cited_chunk_ids
            API-->>App: Respons jawaban + referensi + sisa kuota
        end
    end
```

### C. Freemium Entitlement (B2C RevenueCat & B2B Midtrans/Xendit)

```mermaid
sequenceDiagram
    autonumber
    actor User as Ibu Hamil / Klinik
    participant App as Flutter App
    participant Store as Play Store / App Store
    participant RC as RevenueCat
    participant Mid as Midtrans / Xendit
    participant API as Laravel Rust API
    participant Cache as Valkey + PostgreSQL

    alt Jalur B2C In-App Subscription
        User->>App: Pilih 7-Day Trial / Premium ($7/bln)
        App->>Store: Purchase via RevenueCat SDK
        Store-->>RC: Receipt tervalidasi
        RC->>API: POST /api/v1/webhooks/revenuecat (Signature Verified)
        API->>Cache: Idempotency check (webhook_events) -> Update subscriptions -> Invalidate Valkey
        App->>API: GET /api/v1/subscriptions/status
        API-->>App: tier = premium, trial_active = true
    else Jalur B2B Klinik / RSIA
        User->>Mid: Bayar invoice paket klinik ($250/bln)
        Mid->>API: POST /api/v1/webhooks/midtrans (SHA512 Verified)
        API->>Cache: Generate N voucher/QR aktivasi klinik
        User->>App: Scan QR / Input kode voucher klinik
        App->>API: POST /api/v1/subscriptions/redeem-voucher
        API->>Cache: Aktivasi tier = premium (provider = clinic_voucher)
    end
```

---

## 5. Pemetaan Fitur MVP (Phase 1) vs Ekspansi (Phase 2)

| Fitur | Phase 1 (Hackathon / Year 1 MVP) | Phase 2 (Post-Seed / Year 2–3) |
| :--- | :--- | :--- |
| **F1: Onboarding & Profile** | 3-step profile, auto-trimester, consent ledger UU PDP | Sinkronisasi data klinik B2B |
| **F2: AI Pose Correction** | 100% on-device + remote JSON rules + start ticket/lease + opt-in telemetry | Custom model MoveNet/BlazePose hasil re-training flywheel |
| **F3: Trimester Program** | T1, T2, T3 (Private R2 Signed URL: Basic Free vs Full Library Trial/Premium) | Postpartum Recovery (Minggu 1–Bulan 6) & Pregnancy Readiness |
| **F4: Progress & Weekly ML** | Dashboard sesi + Weekly Progress ML (`.onnx` di Rust, Basic Free vs Detail Paid) | Export PDF untuk dibawa kontrol ke OB/GYN |
| **F5: Daily Reminders** | Durable Workflows + FCM (jadwal, 3-day, Day-14 nudge) | Adaptif berdasarkan jam olahraga historis user |
| **F6: Freemium & Billing** | 3-Tier Server-Driven (`free` 3 sesi/mgg, `trial` 7 hari, `premium`), RevenueCat + B2B voucher | Portal web B2B RSIA mandiri & AMORA Challenge berbayar |
| **F7: Maternal Chatbot** | Semua tier dapat akses (Free 5/hari, Trial 25/hari, Premium 100/hari) + RAG + Red-Flag Bypass | Fine-tuned SFT tone empatik opsional di Vertex AI |
| **F8: Nutrition Detection (TKPI)** | Aktif via Gemini Vision + basis data **TKPI Kemenkes RI** (kuota `3/mgg` Free, `5/hr` Trial, `15/hr` Premium) | Barcode kemasan lokal & integrasi lab gizi |
| **F9: Adaptive Meal Plan** | Rule-Based Gizi + Structured LLM (menyeimbangkan *calorie outtake* workout & *intake* makanan terhadap kebutuhan trimester) | Sinkronisasi menu harian dengan mitra katering/RSIA |
| **Komunitas & Referral** | Hook schema `user_streaks` siap | Forum Premium termoderasi & +1 bulan gratis per referral |
