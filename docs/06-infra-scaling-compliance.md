# 06 — Infrastructure, 3-Phase Scaling, & Compliance

> Rancangan infrastruktur AMORA mengikuti disiplin anggaran **Proposal IBPC 2026** (Year 1 **\$600/tahun ≈ \$50/bulan**) dengan jalur migrasi mulus ke **Google Cloud Jakarta (`asia-southeast2`)** seiring pertumbuhan menuju **56.000 active users** di Year 5.

---

## 1. Blueprint Hosting Phase 1 (Single VPS Jakarta — ~\$20–30/bulan)

Semua komponen backend dijalankan dalam satu VPS di region Jakarta menggunakan **Docker Compose** agar:
1. Data pengguna Indonesia 100% berdomisili di dalam negeri sejak hari pertama (**UU PDP** & kesiapan **Kemenkes Regulatory Sandbox**).
2. Queue Worker dan **Durable Workflows** Laravel Rust berjalan 24/7 tanpa terputus oleh *scale-to-zero* maupun *cold start*.
3. Biaya server tetap terprediksi sehingga sisa anggaran \$50/bulan aman untuk kuota token Gemini API.

```mermaid
flowchart TB
    Internet["HTTPS Traffic\n(Flutter App & Webhooks)"] --> Caddy["Caddy Container\n(Auto TLS 1.3)"]
    Caddy --> App["Laravel Rust Binary Container\n(API + Embedded ONNX + Queue + Workflows)"]
    App --> PG["PostgreSQL 16 + pgvector\n(Volume Terenkripsi)"]
    App --> Valkey["Valkey Container\n(Cache & Rate Limit)"]
    Backup["Cron Backup Harian\n(pg_dump + enkripsi)"] --> PG
    Backup -->|"Upload Terenkripsi"| R2["Cloudflare R2\n(Private Backup Bucket)"]
```

### Spesifikasi Minimal & Blueprint `docker-compose.yml`

- **VPS Spec Phase 1**: 4 vCPU, 8 GB RAM, 80–100 GB NVMe SSD, lokasi Jakarta (~\$18–25/bulan).
- **Cloudflare R2**: Free tier mencakup 10 GB storage & **\$0 egress fee** (video workout + dataset opt-in).
- **Firebase FCM**: Gratis hingga 50.000+ MAU untuk push notifications.

```yaml
services:
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data

  amora-backend:
    image: ghcr.io/amora/backend:latest
    restart: unless-stopped
    env_file: .env
    depends_on:
      postgres: { condition: service_healthy }
      valkey: { condition: service_healthy }
    volumes:
      - ./models:/app/models:ro # berisi weekly_progress_v1.onnx

  postgres:
    image: pgvector/pgvector:pg16
    restart: unless-stopped
    environment:
      POSTGRES_DB: amora
      POSTGRES_USER: amora_app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U amora_app -d amora"]
      interval: 10s
      retries: 5

  valkey:
    image: valkey/valkey:8-alpine
    restart: unless-stopped
    command: ["valkey-server", "--appendonly", "yes", "--maxmemory", "512mb", "--maxmemory-policy", "allkeys-lru"]
    healthcheck:
      test: ["CMD", "valkey-cli", "ping"]
      interval: 10s
      retries: 5

volumes:
  caddy_data:
  pg_data:
```

---

## 2. Roadmap Scaling 3 Fase (Year 1 → Year 5)

| Dimensi | Phase 1: MVP & Bootstrap (Year 1) | Phase 2: Growth & Seed (Year 2–3) | Phase 3: SEA Scale (Year 4–5) |
| :--- | :--- | :--- | :--- |
| **Target Skala (IBPC)** | 2.000 free / 100 paid / 1 klinik B2B | 7.000–18.000 free / 350–900 paid / 2–6 klinik | **56.000 active** / 2.600 paid / 10+ klinik (ID, PH, VN) |
| **Compute** | 1× VPS Jakarta (Single Binary) | 2× Stateless API + 1× Dedicated Worker di **GCP Cloud Run / Compute (`asia-southeast2`)** | Autoscaling GKE / Cloud Run multi-instance |
| **Database & Cache** | PostgreSQL 16 + Valkey di VPS yang sama | **Managed Cloud SQL PostgreSQL (HA)** + **Memorystore Valkey** | Cloud SQL Primary + **Read Replica** (dashboard & RAG) |
| **Storage & CDN** | Cloudflare R2 (Free/Pay-as-you-go) | Cloudflare R2 + Cloudflare CDN Cache Rules | Multi-region CDN caching (Jakarta, Manila, Hanoi) |
| **Observability** | Structured JSON logs + UptimeRobot | Cloud Logging + Sentry + Alerting latency/error | OpenTelemetry + Prometheus + Grafana + Audit SIEM |
| **Estimasi Biaya/Bln** | **~\$25–45/bln** (VPS + Gemini API, masih < \$600/thn) | **~\$130–180/bln** | **~\$400–550/bln** (masih < 3% proyeksi revenue Year 5) |

---

## 3. Trigger Kuantitatif untuk Naik Fase (Scaling Triggers)

Tim tidak melakukan *premature optimization* — upgrade dari Phase 1 ke Phase 2 baru dilakukan jika **salah satu** metrik nyata berikut tercapai selama 7 hari berturut-turut:

1. **CPU VPS** rata-rata > 65% atau **RAM** terpakai > 75% pada jam puncak sesi workout (06:00–09:00 & 16:00–20:00 WIB).
2. **p95 API Latency** > 250ms untuk endpoint non-LLM (`/sessions`, `/programs`, `/progress`).
3. **PostgreSQL Connection Pool** saturasi > 75% atau ukuran index `pgvector` melebihi alokasi shared buffers.
4. **Pendanaan Seed Round / Kontrak B2B RSIA aktif**: Kewajiban SLA 99.9% dari rumah sakit mitra memicu pemisahan Managed Cloud SQL HA sejak awal kontrak.

---

## 4. Mitigasi Risiko Beta Laravel Rust

Karena **Laravel Rust** baru masuk tahap beta (Desember 2026), arsitektur ini menerapkan 3 pengaman:

1. **Boundary Traits**: Seluruh logika bisnis dan AI (`ChatGateway`, `RedFlagGuardrail`, `ProgressScorer`, `BillingProvider`, `NotificationDispatcher`) berada di crate/modul Rust murni tanpa ketergantungan tipe internal framework HTTP.
2. **Contract Integration Tests**: Setiap endpoint di `03-api-contracts.md` diuji dengan black-box HTTP test suite yang memverifikasi status code, envelope JSON, dan idempotency — bukan hanya unit test internal framework.
3. **Lockfile & Graceful Fallback**: Versi dependency dikunci ketat di `Cargo.lock`; jika fitur minor beta bermasalah saat demo hackathon, komponen tersebut dapat di-swap ke adapter Axum/SQLx standar tanpa mengubah skema DB maupun kode Flutter.

---

## 5. Checklist Keamanan, UU PDP, & Kemenkes Regulatory Sandbox

- [x] **Zero Raw Biometric Transmission**: Video kamera diproses 100% di RAM HP; hanya statistik ringkasan (dan landmark teranonimisasi jika user memberi *opt-in consent*) yang meninggalkan perangkat.
- [x] **Data Residency Indonesia**: Server aplikasi dan database PostgreSQL ditempatkan di Jakarta (`VPS Jakarta` → `GCP asia-southeast2`).
- [x] **Consent Ledger & Right to Erasure**: Tabel `user_consents` mencatat versi kebijakan & timestamp persetujuan; endpoint `DELETE /api/v1/user/account` memicu penghapusan data pribadi & objek R2 terkait.
- [x] **Medical Governance Trail**: Setiap `programs`, `exercise_pose_rules`, dan `knowledge_documents` wajib mencatat identitas dokter peninjau (`validated_by_doctor`) dan waktu persetujuan (`approved_at`) sebelum dipublikasikan.
- [x] **Non-Diagnostic Medical Guardrail**: Disclaimer medis eksplisit di onboarding & chatbot, ditambah *deterministic Red-Flag Guardrail* di Rust untuk eskalasi darurat obstetri ke IGD/OB/GYN.
- [x] **Webhook & Token Security**: JWT pendek (15 menit) + rotating hashed refresh token (30 hari) di `flutter_secure_storage`; verifikasi signature wajib pada webhook RevenueCat dan Midtrans (SHA-512) dengan tabel idempotency `webhook_events`.
