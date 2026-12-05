# 05 — System Design per Fitur MVP & Shortcut Hackathon

> Dokumen ini menjabarkan alur detail, state klien Flutter, handler/workflow Laravel Rust, dan *edge cases* untuk **6 Fitur Inti MVP + AI Chatbot + Weekly Progress ML**, lengkap dengan opsi penyederhanaan (*hackathon shortcut*) jika waktu build mepet.

---

## F1 — Onboarding & Pregnancy Profile

### Alur Sistem

```mermaid
flowchart LR
    A["Buka App Pertama"] --> B["Register / Login\n(Email, Google, Apple)"]
    B --> C["Simpan JWT di\nflutter_secure_storage"]
    C --> D{"is_onboarded == true?"}
    D -->|"Ya"| Home["Home Dashboard"]
    D -->|"Tidak"| Step1["Step 1: Status Kehamilan\n(Hamil / Pasca Melahirkan / Pra-Hamil)"]
    Step1 --> Step2["Step 2: Usia Kehamilan (Minggu) &\nHari Perkiraan Lahir (EDD)"]
    Step2 --> Step3["Step 3: Kondisi Medis &\nKonsen UU PDP + Disclaimer"]
    Step3 --> Save["PUT /api/v1/user/profile\n+ POST /api/v1/user/consents"]
    Save --> Home
```

### Detail Implementasi
- **Auto-Detect Trimester (Server-Side)**: Laravel Rust menghitung trimester secara konsisten di backend agar klien tidak bisa memanipulasi akses program: `1–12 minggu = T1`, `13–26 minggu = T2`, `27+ minggu = T3`.
- **Middleware Gate**: `EnsureProfileComplete` memeriksa klaim atau cache Valkey `profile_complete:{user_id}` sebelum mengizinkan akses ke `/programs`, `/sessions`, `/chat`, dan `/progress`.
- **Edge Case**: Jika user menutup aplikasi di tengah Step 2, draft form disimpan sementara di `Drift` lokal sehingga user tidak perlu mengisi ulang dari awal saat membuka app lagi.

---

## F2 — Real-Time AI Motion Correction (On-Device)

### State Machine Sesi Workout di Flutter

```mermaid
stateDiagram-v2
    [*] --> CheckingEntitlement: Buka detail workout
    CheckingEntitlement --> RequestStartTicket: Free atau Trial (wajib online)
    CheckingEntitlement --> VerifyOfflineLease: Premium (cek 7-day lease lokal)
    RequestStartTicket --> CameraSetup: Dapat Signed R2 Video URL + Ticket
    RequestStartTicket --> PaywallQuota: Kuota 3/minggu habis -> CTA Trial/Upgrade
    VerifyOfflineLease --> CameraSetup: Lease valid (bisa pakai video pre-cache)
    CameraSetup --> Calibrating: Izin kamera OK & posisi tubuh penuh terlihat
    Calibrating --> ActiveWorkout: Countdown 3-2-1 selesai (100% On-Device Inference)
    ActiveWorkout --> Paused: User jeda / gangguan panggilan
    Paused --> ActiveWorkout: Lanjutkan
    ActiveWorkout --> GraceCancel: User batal < 60 detik & 0 repetisi
    GraceCancel --> [*]: POST /sessions/{id}/cancel (Refund kuota)
    ActiveWorkout --> SavingOffline: Sesi selesai / user stop
    SavingOffline --> Synced: POST /sessions sukses
    SavingOffline --> QueuedOffline: Internet mati -> antre di Drift (dengan ticket_id)
    QueuedOffline --> Synced: Konektivitas pulih (background retry)
    Synced --> [*]
```

### Detail Implementasi & Edge Cases
- **Kalibrasi Awal (Body-In-Frame Check)**: Sebelum timer workout dimulai, `PoseEngine` memastikan landmark bahu, pinggul, dan pergelangan kaki terdeteksi dengan `visibility > 0.6` minimal 1 detik agar user tidak memulai dengan kamera terpotong.
- **Kontraindikasi Medis**: Jika profil user memiliki flag medis (mis. `placenta_previa` atau `hypertension`), gerakan berisiko tinggi otomatis disembunyikan atau menampilkan banner wajib konsultasi dokter terlebih dahulu.
- **Hackathon Shortcut**: Jika model klasifikasi TFLite belum selesai di-tuning saat demo, `MlKitTflitePoseEngine` tetap berjalan penuh dengan evaluator aturan sudut sendi berbasis JSON (`joint_rules`) saja — antarmuka Flutter dan backend tidak berubah sama sekali.

---

## F3 — Trimester Exercise Program (T1 / T2 / T3)

- **Kurasi & Gating Medis**: Di PostgreSQL, baris `programs` dan `exercise_pose_rules` wajib memiliki kolom `validated_by_doctor` dan `approved_at` sebelum `published_at` bisa diaktifkan (sesuai Stage 3 non-negotiable pada Production Process proposal).
- **Private Video Playback & Tier Gating**: Bucket video Cloudflare R2 bersifat **privat**. Flutter FE menampilkan status tiap item dari `access_state` (`available | locked_tier | quota_exhausted`). Saat sesi workout dimulai, backend menerbitkan **Signed Private R2 URL** berbatas waktu (30–60 menit). Hanya tier **Premium** yang diizinkan melakukan *pre-cache* video terenkripsi ke storage lokal untuk workout offline.
- **Pembatasan Katalog**: Program dasar per trimester terbuka untuk `free` (dibatasi kuota 3 sesi/minggu); pustaka lengkap (*full library*) terbuka penuh untuk `trial` dan `premium`.

---

## F4 — Session Dashboard, Progress Tracker, & AI-3 Weekly Progress ML

### Alur Pembuatan Laporan Mingguan (Durable Workflow)

```mermaid
sequenceDiagram
    participant Cron as Durable Workflow\n(Minggu 21:00 WIB)
    participant DB as PostgreSQL
    participant ONNX as Embedded ONNX\n(ProgressScorer)
    participant FCM as Firebase FCM

    Cron->>DB: Ambil batch user aktif 14 hari terakhir
    loop Per User
        Cron->>DB: Query 12 fitur tabular 14 hari
        alt Riwayat < 2 minggu
            Cron->>Cron: Cold-start fallback score
        else Riwayat cukup
            Cron->>ONNX: Run inference weekly_progress_v1.onnx (<2ms)
            ONNX-->>Cron: progress_score, trend, top_factors
        end
        Cron->>DB: Upsert weekly_reports + narrative_text
        Cron->>FCM: Kirim push notif "Laporan Mingguanmu Siap!"
    end
```

- **Dashboard Harian**: Menampilkan ringkasan dari `workout_sessions` (sesi minggu ini vs target, total menit aktif, `current_streak_days`, dan sisa kuota sesi Free `X/3`).
- **On-Demand Fallback**: Jika user baru menyelesaikan sesi ke-3 pada hari kerja dan belum ada laporan minggu ini, endpoint `GET /progress/dashboard` menghitung agregat real-time langsung dari `workout_sessions` tanpa menunggu hari Minggu.

---

## F5 — Daily Reminder Notifications (Laravel Rust Durable Workflows)

Menggunakan kapabilitas **Durable Workflows** di Laravel Rust untuk menjadwalkan notifikasi lintas hari secara fault-tolerant:

1. **Daily Workout Reminder**: Terjadwal sesuai `user_devices.reminder_time` di zona waktu user (`Asia/Jakarta`, `Asia/Makassar`, `Asia/Jayapura`). Otomatis dilewati jika user sudah mencatat ≥ 1 `workout_sessions` pada hari tersebut.
2. **Inactivity 3-Day Nudge**: Setelah user menyelesaikan sesi terakhir, workflow menunggu 72 jam; jika belum ada sesi baru, kirim pengingat lembut berbasis trimester.
3. **Day-14 Conversion Nudge** *(sesuai funnel konversi proposal)*: Workflow onboarding menunggu hingga Hari ke-14 bagi user Free yang aktif ≥ 2 sesi untuk menawarkan *7-day Free Premium Trial*.
4. **FCM Cleanup**: Jika FCM mengembalikan `UNREGISTERED` / `INVALID_ARGUMENT`, worker otomatis menonaktifkan `fcm_token` terkait di `user_devices`.

---

## F6 — Freemium System (3-Tier Server-Driven Metered) & Dual-Path Billing

### Matriks Entitlement & Kuota 3 Tier (Single Source of Truth di `tier_quota_policies`)

Seluruh user tetap dapat mengakses semua fitur AI, dengan batasan jumlah/frekuensi yang dikendalikan server (*Fixed Calendar Reset*: harian 00:00 & mingguan Senin 00:00 zona waktu user):

| Kemampuan / Fitur AI | `free` Tier | `trial` (7-Day Free Trial) | `premium` (\$7/bln atau B2B Voucher) |
| :--- | :--- | :--- | :--- |
| **Katalog Video (Private R2 Signed URL)** | Basic per trimester | **Full Library** | **Full Library + Offline Pre-Cache** |
| **AI-2 Pose Correction + Video Workout** | **3 sesi / minggu** (Online Start Ticket) | **Unlimited** (Online Start Ticket) | **Unlimited + 7-Day Offline Lease** |
| **AI-1 Maternal Chatbot** | **5 pesan / hari** (+ Red-Flag bebas kuota) | **25 pesan / hari** (anti-abuse Gemini) | **100 pesan / hari** (fair-use tinggi) |
| **AI-3 Weekly Progress ML** | **1× / minggu (Ringkasan Skor)** | **Full Detail + Faktor Pendorong** | **Full Detail + Riwayat Lengkap** |
| **AI-4 Food Scan (Phase 2)** | **3 scan / minggu** | **5 scan / hari** | **15 scan / hari** |

- **FE Capability Discovery**: Saat login/buka app, Flutter memanggil `GET /api/v1/me/entitlements` sehingga UI langsung tahu sisa kuota dan apakah fitur berstatus `available`, `locked_tier`, atau `quota_exhausted` tanpa *hardcode* aturan bisnis di aplikasi.
- **Caching & Atomic Counter**: Valkey menyimpan cache entitlement (`entitlement:{user_id}`) dan counter atomik kuota aktif (`quota:{user_id}:{feature}:{window_key}`). Webhook **RevenueCat** atau redeem voucher **Midtrans B2B** langsung meng-invalidate cache Valkey seketika.
- **Anti-Bypass & Grace Refund**: Akun `free`/`trial` wajib melewati `POST /api/v1/sessions/start` untuk mendapat Signed R2 Video URL + Session Ticket (termasuk reuse tiket aktif 30 menit dan auto-refund jika batal `< 60 detik` dengan `0 repetisi`).
- **Hackathon Shortcut**: Jika akun sandbox Google Play / Apple Developer belum siap saat penjurian, endpoint `POST /api/v1/subscriptions/redeem-voucher` sudah 100% fungsional sehingga juri bisa langsung menguji alur upgrade Free → Premium menggunakan kode voucher demo di backend yang sama.

---

## F7 (MVP AI) — Maternal Health Chatbot

- **Alur (Guardrail-First)**: User kirim pertanyaan → Rust `RedFlagGuardrail` cek kondisi darurat **sebelum cek kuota** (jika darurat, langsung tampilkan kartu OB/GYN/IGD dengan 0 token Gemini) → jika aman, cek/potong kuota harian (`5/25/100`) → query `pgvector` (top-4 chunk OB/GYN sesuai trimester) → injeksi profil kehamilan + ringkasan laporan mingguan terakhir → panggil Gemini API (`gemini-2.5-flash` / seri Flash aktif) → simpan ke `chat_messages`.
- **Degradasi Aman**: Jika API Gemini timeout atau melebihi budget harian, endpoint mengembalikan pesan sopan beserta potongan rujukan langsung dari `knowledge_chunks` lokal yang paling relevan (tanpa mengarang jawaban).
