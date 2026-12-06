# 02 — Database Design & Entity-Relationship Diagram (PostgreSQL 16)

> Database utama AMORA menggunakan **PostgreSQL 16** dengan ekstensi **`pgvector`** (untuk RAG Chatbot) dan tipe **`JSONB`** (untuk aturan pose tervalidasi dokter, kondisi medis, dan snapshot fitur ML). Penggunaan PostgreSQL menggantikan MySQL pada draf awal agar selaras dengan default ekosistem **Laravel Rust** sekaligus menghilangkan kebutuhan vector database terpisah.

---

## 1. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    users ||--o| pregnancy_profiles : "has"
    users ||--o{ refresh_tokens : "issues"
    users ||--o{ user_devices : "registers"
    users ||--o{ user_consents : "grants"
    users ||--o{ subscriptions : "holds"
    users ||--o{ quota_usage_windows : "consumes"
    users ||--o{ session_tickets : "reserves"
    users ||--o{ workout_sessions : "completes"
    users ||--o{ anonymized_pose_uploads : "opts_in"
    users ||--o{ chat_sessions : "starts"
    users ||--o{ weekly_reports : "receives"
    users ||--o| user_streaks : "tracks"
    users ||--o{ nutrition_logs : "logs"
    users ||--o{ meal_plans : "receives"
    tkpi_foods ||--o{ nutrition_logs : "references"

    programs ||--o{ exercises : "contains"
    exercises ||--o{ exercise_pose_rules : "validated_by"
    exercises ||--o{ session_tickets : "authorizes"
    exercises ||--o{ workout_sessions : "practiced_in"
    session_tickets ||--o| workout_sessions : "settled_by"
    workout_sessions ||--o{ session_correction_events : "records"

    chat_sessions ||--o{ chat_messages : "contains"
    knowledge_documents ||--o{ knowledge_chunks : "split_into"

    b2b_clinics ||--o{ clinic_vouchers : "issues"
    clinic_vouchers ||--o| subscriptions : "activates"

    users {
        uuid id PK
        string email UK
        string password_hash
        string full_name
        string auth_provider
        string provider_subject
        string role
        boolean is_active
        timestamptz created_at
    }

    pregnancy_profiles {
        uuid id PK
        uuid user_id FK
        string status
        int gestational_age_weeks
        smallint trimester
        date edd
        jsonb medical_conditions
        boolean is_onboarded
        timestamptz updated_at
    }

    user_consents {
        uuid id PK
        uuid user_id FK
        string consent_type
        string policy_version
        boolean granted
        timestamptz granted_at
        timestamptz revoked_at
    }

    programs {
        uuid id PK
        string slug UK
        string title
        string target_stage
        smallint trimester
        boolean is_premium
        string validated_by_doctor
        timestamptz published_at
    }

    exercises {
        uuid id PK
        uuid program_id FK
        string title
        int duration_seconds
        string video_r2_key
        string thumbnail_r2_key
        smallint sort_order
        boolean is_active
    }

    exercise_pose_rules {
        uuid id PK
        uuid exercise_id FK
        int rule_version
        jsonb joint_rules
        jsonb contraindications
        string validated_by_doctor
        timestamptz approved_at
        boolean is_active
    }

    workout_sessions {
        uuid id PK
        uuid user_id FK
        uuid exercise_id FK
        uuid client_session_uuid UK
        int duration_seconds
        int total_reps
        numeric safe_rep_ratio
        jsonb correction_summary
        boolean is_offline_synced
        timestamptz started_at
        timestamptz completed_at
    }

    session_correction_events {
        uuid id PK
        uuid session_id FK
        string rule_code
        string severity
        int occurrence_count
    }

    anonymized_pose_uploads {
        uuid id PK
        uuid user_id FK
        uuid exercise_id FK
        string r2_object_key
        string model_version
        int frame_count
        timestamptz uploaded_at
    }

    knowledge_documents {
        uuid id PK
        string title
        string source_org
        string doc_version
        string validated_by_doctor
        boolean is_active
    }

    knowledge_chunks {
        uuid id PK
        uuid document_id FK
        text content
        vector embedding
        jsonb metadata
    }

    chat_sessions {
        uuid id PK
        uuid user_id FK
        string title
        timestamptz created_at
    }

    chat_messages {
        uuid id PK
        uuid chat_session_id FK
        string role
        text content
        boolean red_flag_triggered
        jsonb cited_chunk_ids
        timestamptz created_at
    }

    weekly_reports {
        uuid id PK
        uuid user_id FK
        date week_start
        jsonb feature_snapshot
        string ml_model_version
        numeric progress_score
        string trend
        jsonb top_factors
        text narrative_text
        timestamptz generated_at
    }

    user_streaks {
        uuid user_id PK
        int current_streak_days
        int longest_streak_days
        date last_workout_date
        jsonb badges
    }

    b2b_clinics {
        uuid id PK
        string name
        string city
        string contract_status
        int seat_quota
    }

    clinic_vouchers {
        uuid id PK
        uuid clinic_id FK
        string code UK
        int duration_days
        uuid redeemed_by_user_id FK
        timestamptz redeemed_at
    }

    subscriptions {
        uuid id PK
        uuid user_id FK
        string provider
        string external_id
        string tier
        string status
        timestamptz starts_at
        timestamptz expires_at
    }

    tier_quota_policies {
        uuid id PK
        string tier
        string feature_code
        int quota_limit
        string window_type
        string catalog_scope
        boolean allow_offline_lease
        timestamptz updated_at
    }

    quota_usage_windows {
        uuid id PK
        uuid user_id FK
        string feature_code
        string window_key
        int used_count
        timestamptz resets_at
    }

    session_tickets {
        uuid id PK
        uuid user_id FK
        uuid exercise_id FK
        string status
        string quota_window_key
        timestamptz expires_at
        timestamptz created_at
    }

    nutrition_logs {
        uuid id PK
        uuid user_id FK
        uuid tkpi_food_id FK
        string photo_r2_key
        jsonb detected_items
        numeric calories_kcal
        numeric protein_g
        numeric calcium_mg
        numeric iron_mg
        timestamptz logged_at
    }

    tkpi_foods {
        uuid id PK
        string tkpi_code UK
        string name_id
        numeric energy_kcal
        numeric protein_g
        numeric calcium_mg
        numeric iron_mg
        numeric folate_mcg
    }

    meal_plans {
        uuid id PK
        uuid user_id FK
        date plan_date
        smallint trimester
        numeric workout_outtake_kcal
        numeric target_intake_kcal
        jsonb recommended_meals
        timestamptz generated_at
    }
```

---

## 2. Spesifikasi Skema Tabel & Indeks Kunci

### A. Identitas, Sesi, & Kepatuhan UU PDP

1. **`users`**
   - Kolom: `id UUID PK`, `email CITEXT UNIQUE NOT NULL`, `password_hash TEXT NULL` (nullable untuk OAuth), `full_name VARCHAR(120)`, `auth_provider VARCHAR(20)` (`email | google | apple`), `provider_subject VARCHAR(255)`, `role VARCHAR(20)` (`member | admin | doctor`), `timezone VARCHAR(50) DEFAULT 'Asia/Jakarta'`, `is_active BOOLEAN DEFAULT true`, `deleted_at TIMESTAMPTZ NULL`, `created_at`, `updated_at`.
   - Indeks unik parsial: `UNIQUE (auth_provider, provider_subject) WHERE provider_subject IS NOT NULL`.
2. **`refresh_tokens`**
   - Menyimpan hash SHA-256 refresh token (`token_hash CHAR(64) UNIQUE`), `family_id UUID` untuk deteksi *token reuse*, `expires_at`, `revoked_at`.
3. **`user_devices`**
   - Menyimpan token FCM (`fcm_token TEXT UNIQUE`), `platform VARCHAR(10)` (`android | ios`), `app_version`, `reminder_time TIME`, `reminder_enabled BOOLEAN DEFAULT true`, `last_seen_at`.
4. **`user_consents`** *(Audit Ledger UU PDP)*
   - Kolom: `id UUID PK`, `user_id FK`, `consent_type VARCHAR(40)` (`privacy_policy | medical_disclaimer | opt_in_pose_telemetry`), `policy_version VARCHAR(20)`, `granted BOOLEAN`, `ip_hash CHAR(64)`, `granted_at`, `revoked_at`.
   - Aturan: Tidak pernah di-overwrite; setiap perubahan konsen menambah baris baru atau mengisi `revoked_at` untuk jejak audit.

### B. Profil Kehamilan & Program Medis

5. **`pregnancy_profiles`**
   - Kolom: `id UUID PK`, `user_id UUID UNIQUE FK`, `status VARCHAR(20)` (`pre_pregnancy | pregnant | postpartum`), `gestational_age_weeks SMALLINT`, `trimester SMALLINT` (`1 | 2 | 3`, otomatis dihitung di backend: `1–12 = 1`, `13–26 = 2`, `27+ = 3`), `edd DATE`, `postpartum_delivery_date DATE NULL`, `medical_conditions JSONB DEFAULT '[]'` (mis. `["gestational_diabetes", "placenta_previa", "hypertension"]`), `is_onboarded BOOLEAN DEFAULT false`, `updated_at`.
6. **`programs`** & **`exercises`**
   - `programs`: `target_stage` (`pregnant | postpartum | pre_pregnancy`), `trimester`, `is_premium BOOLEAN`, `validated_by_doctor VARCHAR(120)` (wajib terisi sebelum `published_at IS NOT NULL`).
   - `exercises`: `video_r2_key`, `audio_cue_bundle_key`, `duration_seconds`, `difficulty`, `contraindicated_conditions JSONB`.
7. **`exercise_pose_rules`**
   - Menyimpan aturan sudut sendi versi remote untuk Flutter `PoseEngine`.
   - Kolom: `id UUID PK`, `exercise_id FK`, `rule_version INT NOT NULL`, `joint_rules JSONB NOT NULL`, `contraindications JSONB`, `validated_by_doctor VARCHAR(120) NOT NULL`, `approved_at TIMESTAMPTZ NOT NULL`, `is_active BOOLEAN`.
   - Indeks: `(exercise_id, is_active, rule_version DESC)`.

### C. Workout Sessions & Opt-In Flywheel

8. **`workout_sessions`**
   - `client_session_uuid UUID UNIQUE NOT NULL`: kunci idempoten dari perangkat Flutter agar retry sinkronisasi offline tidak pernah menciptakan baris ganda.
   - `safe_rep_ratio NUMERIC(5,2)`: rasio repetisi aman (0.00–100.00).
   - `correction_summary JSONB`: agregat jumlah koreksi per jenis kesalahan (tanpa frame video/koordinat mentah).
   - Indeks penting: `(user_id, completed_at DESC)` untuk hitung kuota 3 sesi/minggu free tier & fitur ML mingguan.
9. **`session_correction_events`**
   - Agregasi terstruktur per `rule_code` (mis. `KNEE_VALGUS`, `LUMBAR_HYPEREXTENSION`) untuk analitik dokter & fitur ML.
10. **`anonymized_pose_uploads`**
    - Hanya boleh diisi jika `user_consents` memiliki `opt_in_pose_telemetry` aktif.
    - Tidak menyimpan nama, email, ataupun video; `r2_object_key` menunjuk JSON koordinat teranonimisasi dengan `retention_expires_at` otomatis.

### D. AI-1 Chatbot RAG & AI-3 Weekly Progress ML

11. **`knowledge_documents`** & **`knowledge_chunks`**
    - Ekstensi `CREATE EXTENSION IF NOT EXISTS vector;`
    - `knowledge_chunks.embedding VECTOR(768)` (sesuai dimensi model embedding Gemini `text-embedding-004`).
    - Indeks vektor: `CREATE INDEX idx_chunks_embedding_hnsw ON knowledge_chunks USING hnsw (embedding vector_cosine_ops);`
    - `metadata JSONB`: menyimpan tag `trimester`, `topic`, `source_page`, `doc_version` untuk pre-filtering sebelum vector search.
12. **`chat_sessions`** & **`chat_messages`**
    - `chat_messages` menyimpan `role` (`user | assistant | system_emergency`), `red_flag_triggered BOOLEAN DEFAULT false`, `guardrail_reason VARCHAR(80) NULL`, `cited_chunk_ids UUID[]`, `token_usage INT`.
13. **`weekly_reports`**
    - `UNIQUE (user_id, week_start)` menjamin maksimal 1 laporan per minggu per user.
    - `feature_snapshot JSONB`: menyimpan tepat 12 fitur input yang dipakai model ONNX (reproducibility audit).
    - `ml_model_version VARCHAR(30)` (mis. `weekly_progress_v1.0.2`), `progress_score NUMERIC(5,2)`, `trend VARCHAR(20)` (`improving | stable | declining | cold_start`), `top_factors JSONB`, `narrative_text TEXT`.
14. **`user_streaks`** *(Hook Phase 1 → Aktif penuh Gamifikasi Phase 2)*
    - Menyimpan `current_streak_days`, `longest_streak_days`, `last_workout_date`, `badges JSONB`.

### E. Freemium, Dual-Path Billing, & Hook Phase 2

15. **`subscriptions`** & **`webhook_events`**
    - `subscriptions`: `provider` (`revenuecat | midtrans | clinic_voucher`), `external_id` (RevenueCat app_user_id / transaction_id), `tier` (`free | trial | premium`), `status` (`active | grace_period | expired | cancelled`), `expires_at TIMESTAMPTZ`.
    - `webhook_events`: `provider VARCHAR(20)`, `event_id VARCHAR(120) UNIQUE`, `payload JSONB`, `processed_at` — menjamin pemrosesan webhook idempoten saat RevenueCat atau Midtrans melakukan retry.
16. **`tier_quota_policies`**, **`quota_usage_windows`**, & **`session_tickets`** *(Metered Freemium Engine)*
    - `tier_quota_policies`: `UNIQUE (tier, feature_code)`, mendefinisikan batas server-driven (`free | trial | premium`) untuk `video_pose_session`, `chatbot_message`, `food_scan`, dan `weekly_report` (`quota_limit NULL` = unlimited, `window_type`: `daily | weekly`, `catalog_scope`: `basic | full`, `allow_offline_lease BOOLEAN`).
    - `quota_usage_windows`: `UNIQUE (user_id, feature_code, window_key)` (mis. `2026-W49` atau `2026-12-05`), menyimpan `used_count` dan `resets_at`. Valkey mem-mirror counter aktif (`quota:{user_id}:{feature}:{window_key}`) untuk operasi atomik `INCR`/`DECR` yang cepat sementara PostgreSQL menjadi ledger tahan lama.
    - `session_tickets`: mencatat tiket mulai sesi workout `POST /sessions/start` (`status`: `reserved | consumed | refunded | expired`), termasuk pelacakan reuse 30 menit dan auto-refund jika batal `< 60 detik`.
17. **`b2b_clinics`** & **`clinic_vouchers`**
    - Mengelola paket langganan RSIA/klinik (\$250/bulan) dan kode QR/voucher aktivasi untuk pasien.
18. **`nutrition_logs`**, **`tkpi_foods`**, & **`meal_plans`** *(Nutrition Detection & Adaptive Meal Plan)*
    - `tkpi_foods`: basis data pangan lokal resmi **TKPI Kemenkes RI** (`tkpi_code`, `energy_kcal`, `protein_g`, `calcium_mg`, `iron_mg`, `folate_mcg`).
    - `nutrition_logs`: menyimpan hasil deteksi foto makanan (`detected_items`, `calories_kcal`, makronutrien/mikronutrien) yang dipetakan ke `tkpi_foods`.
    - `meal_plans`: menyimpan rekomendasi menu adaptif harian (`recommended_meals` JSONB) berdasarkan keseimbangan *calorie outtake* (`workout_sessions`) vs *calorie intake* (`nutrition_logs`) terhadap kebutuhan energi trimester.

---

## 3. Kebijakan Retensi, Enkripsi, & Penghapusan Data (UU PDP)

- **Enkripsi at Rest**: Disk VPS terenkripsi + backup harian `pg_dump` dienkripsi (`age`/`gpg`) sebelum diunggah ke bucket R2 privat.
- **Pengecualian Video Biometrik**: Tidak ada kolom ataupun bucket untuk menyimpan video kamera pengguna.
- **Right to Erasure (`DELETE /api/v1/user/account`)**: Menghapus/menganonimkan `users`, `pregnancy_profiles`, `chat_messages`, `user_devices`, dan menandai penghapusan objek di R2 (`anonymized_pose_uploads`) secara asinkron melalui Queue Worker dalam <24 jam.
