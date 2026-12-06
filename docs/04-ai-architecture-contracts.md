# 04 — AI Architecture & Engineering Handoff Contracts

> Dokumen ini adalah **kontrak antarmuka resmi antara CTO (Backend/Mobile) dan AI Engineer**. Tujuannya agar AI Engineer dapat melatih ulang, melakukan *tuning*, atau mengganti model internal di setiap komponen AI secara independen tanpa mengubah kode UI Flutter maupun alur bisnis Laravel Rust.

---

## 1. Peta Komponen AI & Data Flywheel

```mermaid
flowchart LR
    Pose["AI-2 Pose Correction\n(On-Device Flutter)"] -->|"Post-session summary & MET outtake"| DB["PostgreSQL 16\n(Sessions, Metrics & TKPI)"]
    Pose -->|"Opt-in Wi-Fi JSON Landmarks"| R2["Cloudflare R2\n(Anonymized Dataset)"]
    R2 -->|"Offline Re-training"| Pose

    DB -->|"12 Tabular Features"| Weekly["AI-3 Weekly Progress ML\n(Embedded ONNX di Rust)"]
    Weekly -->|"Score, Trend & Factors"| Reports["weekly_reports\n(PostgreSQL)"]
    Reports -->|"User Context Injection"| Chat["AI-1 Maternal Chatbot\n(Gemini + RAG + Guardrail)"]

    Food["AI-4 Nutrition Detection\n(Gemini Vision + TKPI)"] -->|"Calorie & Nutrient Intake"| DB
    DB -->|"Outtake vs Intake + Rule Gizi"| Meal["AI-5 Adaptive Meal Plan\n(Rule-Based + Structured Gemini)"]
```

| Komponen | Lokasi Eksekusi | Akses Tier (Metered) | Status Batas Kontrak |
| :--- | :--- | :--- | :--- |
| **AI-1 Chatbot** | Laravel Rust → Gemini API + `pgvector` | Free `5/hari`, Trial `25/hari`, Premium `100/hari` (Red-Flag selalu bebas kuota) | Rust traits: `ChatGateway`, `KnowledgeRetriever`, `RedFlagGuardrail` |
| **AI-2 Pose Correction** | 100% On-Device (Flutter Isolate) | Free `3 sesi/mgg` (Start Ticket), Trial/Premium `Unlimited` (+7d Offline Lease utk Premium) | Dart abstract class: `PoseEngine` + versi JSON `exercise_pose_rules` |
| **AI-3 Weekly Progress ML** | Embedded ONNX di binary Laravel Rust | Free `Basic`, Trial & Premium `Full Detail + Factors` | Rust trait: `ProgressScorer` + fixed 12-feature schema `v1` |
| **AI-4 Nutrition Detection** | Laravel Rust → Gemini Vision + TKPI Kemenkes RI | Free `3/mgg`, Trial `5/hari`, Premium `15/hari` | Shared `GeminiGateway` + kontrak `NutritionAnalyzer` (`multipart/form-data ≤ 500 KB`) |
| **AI-5 Adaptive Meal Plan** | Laravel Rust (Rule-Based Gizi + Structured Gemini) | Free `3/mgg`, Trial `5/hari`, Premium `Unlimited` | Shared `GeminiGateway` (terpisah dari Chatbot RAG) + `MealPlanRecommender` |

---

## 2. AI-1: Maternal Health Chatbot (Gemini + RAG + Guardrail)

### Prinsip Desain
- **Bukan Fine-Tuning Fakta Medis**: Di domain kehamilan, fakta medis tidak ditanam ke bobot model lewat *fine-tuning* karena sulit diaudit dokter dan rawan halusinasi. Pengetahuan medis disimpan di **`knowledge_chunks` (`pgvector`)** yang bersumber dari panduan OB/GYN, Buku KIA Kemenkes, dan POGI yang telah ditandatangani dokter.
- **Fine-Tuning Opsional (Phase 2)**: Jika dibutuhkan di Phase 2, *Supervised Fine-Tuning (SFT)* di Vertex AI hanya digunakan untuk membentuk **gaya bahasa Indonesia yang empatik & tidak menggurui**, sementara fakta tetap berasal dari RAG.

### Kontrak Rust Traits (Backend)

```rust
pub trait RedFlagGuardrail: Send + Sync {
    fn inspect_input(&self, text: &str, profile: &PregnancyProfile) -> GuardrailVerdict;
    fn inspect_output(&self, response: &str) -> GuardrailVerdict;
}

pub trait KnowledgeRetriever: Send + Sync {
    async fn search(&self, query_vec: Vec<f32>, trimester: Option<i16>, top_k: usize) -> Result<Vec<KnowledgeChunk>>;
}

pub trait ChatGateway: Send + Sync {
    async fn generate_reply(&self, prompt: ChatPrompt) -> Result<ChatReply>;
}
```

### Deterministic Red-Flag Guardrail (Pre-Quota Invariant: Wajib Lulus Sebelum Cek Kuota & LLM)

Guardrail berbasis aturan deterministik berjalan di memori Rust (<1ms) **sebelum pengecekan kuota `tier_quota_policies`** dan sebelum memanggil Gemini:
- **Invarian Keselamatan Medis**: Walau user `free` sudah menghabiskan kuota 5/5 pesan hari itu, gejala darurat obstetri **tetap diproses gratis tanpa blokir `QUOTA_EXCEEDED`** dan mengkonsumsi **0 token Gemini**.
- **Pemicu Kategori A (Darurat Segera)**: perdarahan jalan lahir / flek banyak, pecah ketuban / cairan merembes, kejang, penurunan kesadaran, nyeri perut hebat mendadak, gerakan janin berhenti/berkurang drastis (T2/T3), nyeri dada / sesak napas berat, pandangan kabur + sakit kepala hebat + bengkak wajah/tangan (tanda preeklampsia).
- **Aksi**: Langsung mengembalikan kartu `system_emergency` (lihat format di `03-api-contracts.md`), menandai `red_flag_triggered = true` di DB, dan menyertakan panduan menghubungi OB/GYN atau IGD terdekat.

### Template Perakitan Prompt (Server-Side)

```text
[SYSTEM PERSONA]
Kamu adalah AMORA Companion, asisten edukasi kebugaran & kesehatan maternal yang empatik, berbasis bukti, dan selalu mengutamakan keselamatan ibu dan janin. Kamu BUKAN dokter dan tidak boleh memberikan diagnosis atau resep obat.

[USER CONTEXT — INJECTED SERVER-SIDE]
- Status: {status} | Usia Kehamilan: {gestational_age_weeks} minggu (Trimester {trimester})
- Kondisi Medis: {medical_conditions}
- Skor Progres Minggu Lalu: {latest_progress_score} ({latest_trend})

[VERIFIED OB/GYN KNOWLEDGE CHUNKS]
{top_k_chunks_with_doc_id_and_title}

[CONVERSATION HISTORY — LAST 6 TURNS]
{recent_messages}

[RULES]
1. Jawab hanya berdasarkan konteks medis terverifikasi di atas jika menyangkut keamanan gerakan atau gejala.
2. Jika informasi tidak ada di sumber terverifikasi, katakan jujur dan sarankan konsultasi ke dokter OB/GYN / bidan.
3. Gunakan bahasa Indonesia yang hangat, ringkas, dan mudah dipahami ibu hamil.
```

---

## 3. AI-2: Real-Time Pose Correction (`PoseEngine` On-Device)

### Kontrak Antarmuka di Flutter (Decoupled dari UI)

UI sesi workout Flutter dan Riverpod state **dilarang** memanggil `google_mlkit` atau `tflite_flutter` secara langsung. Semua interaksi melalui antarmuka abstrak:

```dart
abstract class PoseEngine {
  Future<void> initialize(PoseRuleSet ruleSet, SessionAuthorization auth);
  Stream<PoseEvaluationResult> get evaluationStream;
  Future<void> processFrame(CameraFrameInput frame); // dipanggil di background Isolate
  Future<SessionTelemetrySummary> finalizeSession();
  Future<void> dispose();
}
```
*(Keterangan: `SessionAuthorization` berisi `SessionTicket` dari `POST /sessions/start` untuk tier `free`/`trial`, atau `OfflineEntitlementLease` bertanda tangan kriptografis 7 hari untuk tier `premium`.)*

- **Default Adapter MVP**: `MlKitTflitePoseEngine` menggunakan `google_mlkit_pose_detection` (menghasilkan 33 landmark BlazePose on-device Android/iOS) + evaluator aturan sudut Dart + model klasifikasi TFLite ringan (`tflite_flutter`).
- **Opsi Swap AI Engineer (Phase 2)**: AI Engineer dapat mengganti implementasi internal ke MediaPipe Tasks native (via MethodChannel) atau MoveNet TFLite custom hasil *offline re-training* tanpa menyentuh halaman workout Flutter.

### Siklus Model AI-2: Production Inference-Only vs Offline Re-Training
- **Produksi (HP User — 100% Inference-Only)**: Selama sesi workout, aplikasi **hanya menjalankan *inference*** memakai model `.tflite` yang sudah dibekukan (*frozen*). Tidak ada proses *training* atau modifikasi bobot model di HP pengguna.
- **Offline Re-Training & Distribusi**: Data koordinat anonim hasil *opt-in* di Cloudflare R2 diambil dan dilatih ulang **100% secara *offline*** oleh AI Engineer (GPU lokal / Colab) → divalidasi dokter OB/GYN → didistribusikan sebagai **bundled asset pada App Release (Play Store / App Store)** di Phase 1 (sementara ambang sudut JSON `exercise_pose_rules` tetap di-sync otomatis tanpa rilis ulang app; opsi OTA `.tflite` dari R2 dicadangkan untuk Phase 2/3).

### Anggaran Resource & Guardrail HP Mid-Range (Android RAM 4 GB)

| Parameter | Nilai Target | Alasan Teknis |
| :--- | :--- | :--- |
| Resolusi Input Kamera | **480p (640×480)** | Cukup presisi untuk 33 landmark tubuh penuh tanpa membebani YUV conversion |
| Sampling Rate Inference | **10–15 FPS** (throttle frame) | Gerakan prenatal pelan; hemat CPU/baterai >50% dibanding 30 FPS |
| Threading | **Background Isolate + GPU/NNAPI/CoreML** | UI thread tetap 60 FPS; fallback XNNPACK CPU jika GPU delegate tidak kompatibel |
| Peak RAM Tambahan | **≤ 120 MB** | Aman berjalan di HP Android RAM 4 GB |
| Latency Per Frame | **< 50 ms** (target tipikal ≤ 15 ms di HP mid-range) | Koreksi visual terasa instan tanpa lag |
| Feedback Debounce (Audio) | **Minimal jeda 2.5–3 detik** per `rule_code` | Mencegah klip audio / TTS Bahasa Indonesia saling bertumpuk |
| Estimasi Calorie Outtake | **Rumus `MET × durasi × berat badan`** | Akurat tanpa butuh smartwatch; sensor detak jantung (Health Connect / HealthKit) bersifat opsional |

### Kontrak Skema JSON `exercise_pose_rules` (Remote-Synced)

```json
{
  "exercise_id": "0193a1...",
  "rule_version": 4,
  "validated_by_doctor": "dr. Indra Tarigan, Sp.OG",
  "trimester_configs": {
    "2": {
      "target_hold_ms": 2000,
      "angle_checks": [
        {
          "rule_code": "KNEE_OVER_TOE",
          "joints": ["LEFT_HIP", "LEFT_KNEE", "LEFT_ANKLE"],
          "safe_min_deg": 85.0,
          "safe_max_deg": 175.0,
          "severity": "warning",
          "audio_clip_key": "cue_knee_back_id",
          "feedback_text": "Geser pinggul sedikit ke belakang agar lutut tidak melewati ujung jari kaki."
        }
      ],
      "classifier_threshold": 0.78
    }
  }
}
```

### Kontrak Opt-In Anonymized Landmark Telemetry (Data Flywheel)

Hanya aktif jika user menyalakan toggle eksplisit (*Opt-In* di Pengaturan/Onboarding). Data yang diunggah ke Cloudflare R2 **tidak boleh mengandung `user_id`, nama, atau gambar kamera**:
- Hanya mengirim jendela 30 frame koordinat `(x, y, z, visibility)` sebelum & sesudah event koreksi terjadi, lengkap dengan `exercise_id`, `trimester`, `rule_version`, dan `device_model_class`.

---

## 4. AI-3: Weekly Progress Custom ML (Python → ONNX → Laravel Rust)

### Pipeline Training & Deployment

1. **Training Offline (AI Engineer)**: Menggunakan Python (`scikit-learn` / `xgboost` / `lightgbm`) dengan data tabular riwayat sesi + label validasi konsistensi/kebugaran prenatal.
2. **Ekspor & Parity Check**: Model diekspor ke **`weekly_progress_v1.onnx`** (< 5 MB) beserta skrip uji paritas (`assert abs(py_pred - onnx_pred) < 1e-5`) sebelum diserahkan ke repo backend.
3. **Serving di Laravel Rust**: Binary Laravel Rust memuat file `.onnx` saat startup melalui crate `ort` atau `tract` di balik trait `ProgressScorer`.

### Kontrak Input Vector (`v1` — 12 Fitur Tetap)

| Indeks | Nama Fitur | Tipe | Sumber |
| :--- | :--- | :--- | :--- |
| `0` | `trimester` | `f32` (1.0 / 2.0 / 3.0) | `pregnancy_profiles` |
| `1` | `gestational_age_weeks` | `f32` | `pregnancy_profiles` |
| `2` | `sessions_completed_7d` | `f32` | `workout_sessions` (7 hari terakhir) |
| `3` | `sessions_completed_prev_7d` | `f32` | `workout_sessions` (hari ke-8 s.d. 14) |
| `4` | `total_minutes_7d` | `f32` | `SUM(duration_seconds) / 60.0` |
| `5` | `avg_safe_rep_ratio_7d` | `f32` (0–100) | `AVG(safe_rep_ratio)` |
| `6` | `avg_safe_rep_ratio_prev_7d` | `f32` (0–100) | Baseline minggu sebelumnya |
| `7` | `warning_correction_rate` | `f32` | Total warning / total reps |
| `8` | `active_days_7d` | `f32` (0–7) | Hari unik dengan ≥ 1 sesi |
| `9` | `current_streak_days` | `f32` | `user_streaks` |
| `10` | `has_medical_flag` | `f32` (0.0 / 1.0) | `medical_conditions != ["none"]` |
| `11` | `ai_pose_usage_ratio` | `f32` (0.0–1.0) | Proporsi sesi yang memakai AI Pose |

### Kontrak Output & Cold-Start Fallback

- **Output ONNX**: `[progress_score (0–100), trend_probs (improving, stable, declining)]`.
- **Cold-Start Fallback (< 2 minggu data)**: Jika `sessions_completed_prev_7d == 0` dan total riwayat < 2 minggu, Laravel Rust tidak memaksakan prediksi ML melainkan memakai skor baseline deterministik (`trend = "cold_start"`) dan menyusun pesan dorongan awal.

---

## 5. AI-4 & AI-5: Nutrition Detection (TKPI) & Adaptive Meal Plan

- **AI-4 Nutrition Detection**: Flutter mengirim foto makanan lewat `multipart/form-data` terkompresi (≤ 500 KB) → Laravel Rust memanggil **Gemini Vision** (via `GeminiGateway`) dengan *structured JSON output* → mencocokkan hidangan lokal (mis. *rendang, tempe, bayam, susu ibu hamil*) ke tabel **`tkpi_foods` (TKPI Kemenkes RI)** untuk menghitung `calories_kcal`, `protein_g`, `calcium_mg`, `iron_mg`, dan `folate_mcg`.
- **AI-5 Adaptive Meal Plan Engine**: Membaca *calorie outtake* (`workout_sessions`) dan *calorie intake* (`nutrition_logs`) terhadap kebutuhan energi trimester, lalu menerapkan *Rule-Based Gizi* + panggilan langsung ke **Structured LLM (`GeminiGateway`)** — **tidak melewati Chatbot RAG** — untuk menyusun menu adaptif pencegah defisit kalori.
