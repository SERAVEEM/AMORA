# 03 — API Contracts & Middleware Pipeline (`/api/v1`)

> Semua endpoint dilayani oleh **Laravel Rust** di balik Caddy TLS 1.3 dengan prefix `/api/v1`. Kontrak ini menjadi batas tegas antara tim Mobile (Flutter) dan Backend (Laravel Rust).

---

## 1. Konvensi Global & Middleware Pipeline

### Urutan Eksekusi Middleware (Axum Layer)

```text
Request
  -> [1] RequestId & Structured Tracing
  -> [2] CORS & Security Headers
  -> [3] Valkey Rate Limiter (per IP / per User ID)
  -> [4] JwtAuth (kecuali /auth/* dan /webhooks/*)
  -> [5] EnsureProfileComplete (wajib is_onboarded = true untuk /programs, /sessions, /chat, /progress)
  -> [6] Handler-Specific Safety & Entitlement Gate:
         - /chat/*/messages: jalankan RedFlagGuardrail DULU -> jika aman, cek/potong kuota di Valkey/PG
         - /programs & /sessions/start: cek tier_quota_policies + terbitkan Signed R2 URL / Session Ticket
         - /sessions (sync): validasi Session Ticket (Free/Trial) atau Signed Offline Lease (Premium)
```

### Envelope Response Standar

Semua response sukses dan error mengikuti format seragam:

```json
// Sukses
{
  "ok": true,
  "data": {},
  "meta": {
    "request_id": "req_01J...",
    "timestamp": "2026-12-05T08:41:00Z"
  }
}

// Error
{
  "ok": false,
  "error": {
    "code": "QUOTA_EXCEEDED",
    "message": "Kuota 3 sesi mingguan akun Free telah habis. Upgrade ke Premium untuk sesi workout tanpa batas.",
    "details": {
      "weekly_used": 3,
      "weekly_limit": 3,
      "resets_at": "2026-12-07T17:00:00Z"
    }
  }
}
```

### Kode Error Bisnis Standar

| HTTP | Error Code | Keterangan |
| :--- | :--- | :--- |
| `401` | `UNAUTHORIZED` / `TOKEN_EXPIRED` | JWT tidak valid atau kedaluwarsa (klien memicu `/auth/refresh`) |
| `403` | `PROFILE_INCOMPLETE` | User belum menyelesaikan 3 langkah onboarding (`EnsureProfileComplete`) |
| `403` | `CONSENT_REQUIRED` | Belum menyetujui disclaimer medis / opt-in telemetri |
| `402` / `403` | `ENTITLEMENT_REQUIRED` / `QUOTA_EXCEEDED` | Fitur khusus Premium atau limit 3 sesi/minggu Free terlampaui |
| `429` | `RATE_LIMITED` | Melebihi batas request (termasuk kuota chat harian Free vs Premium) |
| `409` | `DUPLICATE_IDEMPOTENCY_KEY` | Konflik payload pada `Idempotency-Key` yang sama |

---

## 2. Katalog Endpoint MVP & Kontrak Payload

### A. Autentikasi (`/auth`)

| Method & Path | Auth | Ringkasan |
| :--- | :--- | :--- |
| `POST /api/v1/auth/register` | Publik | Registrasi email + password (Argon2id hash), return `access_token` (15m) + `refresh_token` (30d) |
| `POST /api/v1/auth/login` | Publik | Login email + password, return token pair + flag `is_onboarded` |
| `POST /api/v1/auth/oauth/google` | Publik | Verifikasi Google ID Token di server, buat/login user di PostgreSQL |
| `POST /api/v1/auth/oauth/apple` | Publik | Verifikasi Apple Identity Token di server |
| `POST /api/v1/auth/refresh` | Publik | Rotasi refresh token (deteksi *reuse* otomatis mencabut seluruh keluarga token) |
| `POST /api/v1/auth/logout` | Bearer | Revoke refresh token aktif & copot device FCM token opsional |

### B. Profil Kehamilan, Entitlement Discovery, Konsen UU PDP, & Device (`/user`, `/me`)

| Method & Path | Auth | Ringkasan |
| :--- | :--- | :--- |
| `GET /api/v1/me/entitlements` | Bearer | Snapshot kemampuan user yang *server-driven*: `tier` (`free\|trial\|premium`), `quotas` (`used`, `limit`, `remaining`, `window`, `resets_at` untuk semua fitur AI), `allow_offline_lease`, dan `offline_lease_token` (khusus Premium) |
| `GET /api/v1/user/profile` | Bearer | Ambil profil user, `pregnancy_profile`, `trimester` terhitung, dan status `is_onboarded` |
| `PUT /api/v1/user/profile` | Bearer | Simpan data onboarding 3 step; server otomatis hitung `trimester` dari `gestational_age_weeks` dan set `is_onboarded = true` |
| `POST /api/v1/user/consents` | Bearer | Catat konsen (`privacy_policy`, `medical_disclaimer`, `opt_in_pose_telemetry`) ke `user_consents` |
| `PUT /api/v1/user/devices` | Bearer | Registrasi/update `fcm_token`, `platform`, `reminder_time`, `reminder_enabled` |
| `DELETE /api/v1/user/account` | Bearer | Ajukan penghapusan akun & data pribadi (UU PDP) |

**Contoh Response `GET /api/v1/me/entitlements`:**

```json
{
  "ok": true,
  "data": {
    "tier": "free",
    "catalog_scope": "basic",
    "allow_offline_lease": false,
    "allow_video_precache": false,
    "offline_lease_token": null,
    "quotas": {
      "video_pose_session": { "used": 2, "limit": 3, "remaining": 1, "window": "weekly", "resets_at": "2026-12-07T17:00:00Z" },
      "chatbot_message": { "used": 3, "limit": 5, "remaining": 2, "window": "daily", "resets_at": "2026-12-05T17:00:00Z" },
      "weekly_report": { "used": 1, "limit": 1, "remaining": 0, "window": "weekly", "resets_at": "2026-12-07T17:00:00Z" },
      "food_scan": { "used": 0, "limit": 3, "remaining": 3, "window": "weekly", "resets_at": "2026-12-07T17:00:00Z" }
    }
  }
}
```

**Contoh `PUT /api/v1/user/profile`:**

```json
// Request
{
  "full_name": "Febriana Gultom",
  "status": "pregnant",
  "gestational_age_weeks": 24,
  "edd": "2027-03-27",
  "medical_conditions": ["none"],
  "timezone": "Asia/Jakarta"
}

// Response 200 OK
{
  "ok": true,
  "data": {
    "user_id": "0193...",
    "status": "pregnant",
    "gestational_age_weeks": 24,
    "trimester": 2,
    "is_onboarded": true
  }
}
```

### C. Program Olahraga & Remote Pose Rules (`/programs`, `/pose-rules`)

| Method & Path | Middleware | Ringkasan |
| :--- | :--- | :--- |
| `GET /api/v1/programs` | Auth + Profile | List program tervalidasi OB/GYN sesuai `status` & `trimester` user. Menyertakan `access_state` (`available \| locked_tier \| quota_exhausted`) agar Flutter FE tahu item mana yang boleh diputar vs paywall |
| `GET /api/v1/programs/{id}` | Auth + Profile | Detail program, daftar `exercises` beserta `access_state` & `thumbnail_url` (tanpa URL video mentah; URL video hanya diterbitkan lewat `/sessions/start`) |
| `GET /api/v1/pose-rules` | Auth + Profile | Query `?trimester=2&since_version=1`. Mendukung header `If-None-Match` (ETag) → `304 Not Modified` jika aturan di SQLite Flutter sudah terbaru |

### D. Workout Session Tickets, Private Video Playback, & Opt-In Telemetry (`/sessions`, `/telemetry`)

| Method & Path | Middleware | Ringkasan |
| :--- | :--- | :--- |
| `POST /api/v1/sessions/start` | Auth + Profile + Quota | Wajib untuk `free`/`trial` (opsional bagi `premium` jika online). Memvalidasi `access_state`, mereservasi 1 kuota (atau reuse tiket aktif untuk `exercise_id` yang sama `< 30 menit`), lalu mengembalikan **Signed Private R2 Video URL** (TTL 30–60m) + **Session Ticket JWT** |
| `POST /api/v1/sessions/{ticket_id}/cancel` | Auth + Profile | Dipanggil jika user batal `< 60 detik` dengan `0 repetisi` — server otomatis me-refund 1 kuota yang terpakai |
| `POST /api/v1/sessions` | Auth + Profile + Ticket/Lease | Sinkronisasi hasil sesi workout dari Flutter (wajib menyertakan `ticket_id` untuk Free/Trial, atau `offline_lease_token` untuk Premium offline; idempoten via `client_session_uuid`) |
| `GET /api/v1/sessions/history` | Auth + Profile | Riwayat sesi terpaginasi + ringkasan penggunaan kuota minggu berjalan |
| `POST /api/v1/telemetry/pose-upload-url` | Auth + Profile | Cek konsen aktif `opt_in_pose_telemetry` → kembalikan Presigned PUT URL Cloudflare R2 (berlaku 5 menit, maksimal 2 MB) |

**Contoh `POST /api/v1/sessions/start`:**

```json
// Request
{
  "exercise_id": "0193a1...",
  "idempotency_key": "start_8a21..."
}

// Response 200 OK
{
  "ok": true,
  "data": {
    "ticket_id": "tkt_0193d0...",
    "session_ticket_jwt": "eyJhbGciOi...",
    "reused_active_ticket": false,
    "signed_video_url": "https://r2-private.amora.id/videos/t2-squat.mp4?X-Amz-Signature=...",
    "video_url_expires_at": "2026-12-05T09:30:00Z",
    "quota_remaining": 0
  }
}
```

**Contoh `POST /api/v1/sessions`:**

```json
// Request
{
  "client_session_uuid": "7f3c9b12-4d2e-4f88-9a10-1c2d3e4f5a6b",
  "ticket_id": "tkt_0193d0...",
  "offline_lease_token": null,
  "exercise_id": "0193a1...",
  "started_at": "2026-12-05T07:00:00+07:00",
  "completed_at": "2026-12-05T07:15:30+07:00",
  "duration_seconds": 930,
  "total_reps": 24,
  "safe_rep_ratio": 91.67,
  "used_ai_pose": true,
  "correction_summary": [
    { "rule_code": "LUMBAR_HYPEREXTENSION", "severity": "warning", "count": 2 }
  ]
}
```

### E. AI-1 Maternal Chatbot (`/chat`)

| Method & Path | Middleware | Ringkasan |
| :--- | :--- | :--- |
| `POST /api/v1/chat/sessions` | Auth + Profile | Buat sesi chat baru (opsional: `initial_topic`) |
| `GET /api/v1/chat/sessions/{id}/messages` | Auth + Profile | Ambil riwayat pesan sesi |
| `POST /api/v1/chat/sessions/{id}/messages` | Auth + Profile + Guardrail-First Quota | Jalankan **Red-Flag Guardrail DULU** (darurat = bypass kuota, 0 token LLM) → jika aman, cek kuota harian (`5/25/100`) → RAG `pgvector` → Gemini API |

**Contoh Response `POST /api/v1/chat/sessions/{id}/messages` (Kasus Red-Flag):**

```json
{
  "ok": true,
  "data": {
    "message_id": "0193c9...",
    "role": "system_emergency",
    "red_flag_triggered": true,
    "emergency_action": {
      "severity": "URGENT",
      "headline": "Segera Hubungi Dokter Kandungan atau IGD Terdekat",
      "guidance": "Gejala perdarahan atau nyeri perut hebat saat hamil memerlukan pemeriksaan medis langsung dan tidak boleh ditunggu.",
      "hotline_label": "Hubungi RS / Bidan Rujukan"
    },
    "content": "Demi keselamatan Ibu dan janin, hentikan aktivitas fisik sekarang dan segera periksakan diri ke IGD atau dokter OB/GYN terdekat...",
    "citations": []
  }
}
```

### F. Dashboard & AI-3 Weekly Progress ML (`/progress`)

| Method & Path | Middleware | Ringkasan |
| :--- | :--- | :--- |
| `GET /api/v1/progress/dashboard` | Auth + Profile | Ringkasan mingguan (sesi selesai, total menit, streak, sisa kuota Free, rekomendasi workout hari ini) |
| `GET /api/v1/progress/weekly-reports` | Auth + Profile | Daftar laporan mingguan hasil scoring ONNX (Free: ringkasan dasar; Premium: faktor detail + tren) |
| `GET /api/v1/progress/weekly-reports/latest` | Auth + Profile | Laporan minggu terakhir + `progress_score`, `trend`, `top_factors`, `narrative_text` |

### G. Billing & Webhooks (`/subscriptions`, `/webhooks`)

| Method & Path | Auth / Verifikasi | Ringkasan |
| :--- | :--- | :--- |
| `GET /api/v1/subscriptions/status` | Bearer | Status tier (`free | trial | premium`), provider, `expires_at`, dan sisa kuota sesi mingguan |
| `POST /api/v1/subscriptions/redeem-voucher` | Bearer | Aktivasi kode/QR B2B klinik ke akun user |
| `POST /api/v1/webhooks/revenuecat` | Authorization Header Shared Secret | Terima event `INITIAL_PURCHASE`, `RENEWAL`, `CANCELLATION`, `EXPIRATION`, `BILLING_ISSUE` |
| `POST /api/v1/webhooks/midtrans` | SHA-512 Signature Verification | Terima status pelunasan invoice B2B klinik/RSIA → generate batch `clinic_vouchers` |

### H. Nutrition Detection (TKPI Kemenkes RI) & Adaptive Meal Plan (`/nutrition`, `/meal-plans`)

| Method & Path | Middleware | Ringkasan |
| :--- | :--- | :--- |
| `POST /api/v1/nutrition/scan` | Auth + Profile + Quota | Upload foto makanan via `multipart/form-data` (terkompresi ≤ 500 KB) → Gemini Vision + lookup **TKPI Kemenkes RI** → kembalikan estimasi `detected_items[]`, `calories_kcal`, `protein_g`, `calcium_mg`, `iron_mg`, `folate_mcg`, & persentase kecukupan trimester |
| `GET /api/v1/nutrition/daily-summary` | Auth + Profile | Query `?date=YYYY-MM-DD`. Agregasi asupan harian dibanding target gizi trimester (mis. Protein 90g, Kalsium 1200mg, Zat Besi 27mg) |
| `GET /api/v1/meal-plans/adaptive` | Auth + Profile | Ambil rekomendasi menu adaptif hari ini (`meal_plans`) |
| `POST /api/v1/meal-plans/generate` | Auth + Profile + Quota | Hitung keseimbangan *calorie outtake* (`workout_sessions`) vs *calorie intake* (`nutrition_logs`) + rule gizi trimester → panggil **Structured LLM** (langsung lewat `GeminiGateway`, terpisah dari Chatbot RAG) untuk menyusun menu pencegah defisit kalori |
