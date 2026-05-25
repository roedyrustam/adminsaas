# Changelog — Portal Admin SaaS Central Control

Semua perubahan penting pada proyek **SaaS Central Control** akan didokumentasikan di berkas ini. Format dokumen ini didasarkan pada [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) dan mematuhi penomoran versi [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-05-25

### Added
- **Core SPA Layout & Glassmorphism System**:
  - Kerangka aplikasi Single Page Dashboard Application (SPDA) menggunakan HTML5 semantik dan CSS3 modern.
  - Implementasi tema Cyber-Dark kustom dengan transparansi glassmorphism dan border berpendar berbasis variabel dinamis HSL.
  - Responsivitas penuh untuk perangkat seluler menggunakan sidebar drawer yang dapat diciutkan.
- **Telemetry Analytics Engine**:
  - Grafik pertumbuhan garis SVG interaktif dengan filter neon drop-shadow dan transisi kurva bezier yang halus.
  - Tooltip telemetri melayang dinamis berbasis koordinat titik data (*dynamic coordinate calculating engine*) saat di-hover.
  - Grafik donat MRR Share SVG interaktif dengan fitur fokus segmen otomatis saat diklik.
  - Simulator proyeksi pertumbuhan MRR berbasis rentang masukan persentase (growth slider) dengan perhitungan otomatis 6 bulan ke depan.
  - Grid pemantauan sumber daya server: Load CPU, penggunaan RAM, dan latensi endpoint gateway API per aplikasi secara real-time.
- **SaaS App Directory Module**:
  - Kartu manajemen untuk empat aplikasi SaaS bawaan (POS, HR, School, Mail) dengan switch penonaktifan status online/offline secara instan.
  - Manajer API Key dengan modal terenkripsi simulasi, fitur salin sekali klik (Clipboard API), dan kemampuan regenerasi token aman.
  - Pembuat aplikasi SaaS baru dinamis lewat formulir modal (mendukung pemilihan ikon Lucide dan aksen warna visual kustom).
- **Tenants & Billing Center**:
  - Tabel data responsif untuk melihat detail tenant lintas aplikasi lengkap dengan pencarian filter instan berbasis teks.
  - Drawer kontrol samping premium (*Slide Drawer*) dari sisi kanan layar untuk tindakan administratif mendalam: penyesuaian lisensi (Basic, Pro, Enterprise), penghitungan kalkulasi billing instan, impersonasi akun, dan penangguhan akses tenant (*Suspend*).
- **System Event logs Terminal & Incident Manager**:
  - Panel terminal monospaced yang mensimulasikan aliran live streaming log server backend.
  - Filter pencarian cepat log berdasarkan input kata kunci pencarian.
  - Filter log level instan untuk membagi log berdasarkan tingkat keparahan (`Success`, `Info`, `Warning`, `Error`).
  - Alur mitigasi insiden operasional terintegrasi: Log kritis memicu tombol mitigasi yang membuka modal audit kronologi insiden dan form input catatan resolusi untuk pengarsipan audit keamanan.
- **DevTools Suite**:
  - Konsol penguji webhook event (`Webhook Event Tester`) dengan pemuat template otomatis berdasarkan event (`user.created`, `subscription.updated`, `payment.failed`, `system.alert`) dan target aplikasi. Dilengkapi editor payload JSON dan layar respons visual HTTP.
  - Hub backup database terintegrasi AWS S3 dengan baris kemajuan log dump visual basis data PostgreSQL serta riwayat file historis SQL untuk pemulihan (*restore*).
- **Spotlight Command Center (Ctrl+K)**:
  - Hub pencarian Spotlight global bergaya macOS/Vercel yang dipicu via shortcut universal `Ctrl + K`.
  - Dukungan navigasi keyboard penuh (Up, Down, Enter, Escape) untuk pencarian instan tab menu, tenant, kode kesalahan, atau fungsi admin global.
