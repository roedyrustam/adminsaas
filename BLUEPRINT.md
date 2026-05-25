# Blueprint Arsitektur — Portal Admin SaaS Central Control

Dokumen ini mendefinisikan rancangan teknis, arsitektur, elemen desain, dan skema interaktivitas dari aplikasi **SaaS Central Control — Portal Admin Premium**. Portal admin ini bertindak sebagai pusat komando administratif terpadu untuk mengelola seluruh portofolio aplikasi SaaS (*Point of Sale*, *HR & Staff*, *EduSchool*, dan *Mail Automation*).

---

## 🗺️ Arsitektur Sistem & Aliran Data

Portal SaaS Central Control dibangun dengan pendekatan **Single Page Dashboard Application (SPDA)** menggunakan Vanilla HTML5, CSS3 kustom dengan variabel dinamis HSL, dan JavaScript modular tanpa ketergantungan framework eksternal untuk kinerja optimal dan latensi pemuatan mendekati nol.

```mermaid
graph TD
    %% Nodes
    A[Super Admin Browser] -->|Interaksi UI / Ctrl+K| B[Spotlight Command Center]
    A -->|Navigasi Menu| C[Router View Controller]
    
    C -->|Tab Dashboard| D[Telemetry Analytics Hub]
    C -->|Tab Directory| E[SaaS Apps Directory]
    C -->|Tab Tenants| F[Tenants & Billing Center]
    C -->|Tab Logs| G[Live Event console.logger]
    C -->|Tab DevTools| H[DevTools Hub]
    
    D -->|Simulasi Parameter| D1[MRR & Tenant growth SVG]
    D -->|Projection Slider| D2[Growth Simulator engine]
    D -->|Resource Health| D3[System Health grid]
    
    E -->|Toggle Status| E1[SaaS State Controller]
    E -->|Modal Tambah| E2[New App Engine]
    E -->|Private API Key| E3[Credential modal]
    
    F -->|Impersonate / Suspend| F1[Slide Drawer Detail Controller]
    F -->|Table Filter| F2[Search index filter]
    
    G -->|Tingkat Keparahan| G1[Log level state manager]
    G -->|Kejadian Kritikal| G2[Incident Resolution system]
    
    H -->|Kirim Simulasi| H1[Webhook Tester & JSON template generator]
    H -->|Pencadangan Instan| H2[S3 Backup & Restore simulator]
    
    %% Styles
    classDef primary fill:#6366f1,stroke:#4f46e5,color:#fff;
    classDef secondary fill:#0ea5e9,stroke:#0284c7,color:#fff;
    classDef accent fill:#10b981,stroke:#059669,color:#fff;
    
    class A,B,C primary;
    class D,E,F,G,H secondary;
    class D1,D2,E1,F1,G2,H1,H2 accent;
```

---

## 🎨 Sistem Desain & Visual Premium (CSS Custom Properties)

Portal ini menerapkan visual premium bergaya **Sleek Cyber-Dark / Glassmorphism** dengan memanfaatkan variabel CSS terpadu berbasis *Hue-Saturation-Lightness* (HSL) yang dinamis. 

### Skema Warna & Token Desain (`style.css`)
Sistem desain menggunakan sistem warna yang sangat harmonis dengan glow filter neon:

*   **Background Base** (`--bg-base`): HSL gelap (`240 10% 3.9%`) untuk kenyamanan mata administrator pada durasi penggunaan yang lama.
*   **Surface Cards** (`--bg-surface`): Glassmorphism modern (`240 10% 6%`) dengan borders tipis berpendar (`rgba(255, 255, 255, 0.05)`).
*   **Warna Aksen**:
    *   *Accent Primary*: Indigo/Violet (`250 95% 77%`) — merepresentasikan operasi portal inti.
    *   *Accent Secondary*: Sky Blue (`199 89% 48%`) — merepresentasikan telemetri & data.
    *   *Accent Emerald*: Mint Lime (`142 76% 36%`) — menandakan status optimal/online.
    *   *Color Success*: Green (`142 72% 29%`) — transaksi & pencadangan.
    *   *Color Warning*: Amber (`38 92% 50%`) — mode pemeliharaan (maintenance) & limitasi.
    *   *Color Danger*: Crimson Red (`346 84% 61%`) — insiden kegagalan sistem & penghentian paksa.

### Interaktivitas & Mikro-Animasi
1.  **Pulse Indicators (`.pulse-dot`)**: Animasi keyframe tanpa henti pada status badge aplikasi online guna mempertegas status aktif.
2.  **Telemetry SVG Glow Transitions**: Path SVG untuk grafik menggunakan transisi `cubic-bezier(0.16, 1, 0.3, 1)` untuk menghasilkan animasi landai yang elegan ketika memfilter data.
3.  **Neon Drop Shadow**: Penggunaan filter drop-shadow kustom pada kurva data utama (`#telemetry-line-path`) yang berubah warna secara dinamis tergantung aplikasi terpilih.

---

## ⚙️ Modul Fungsionalitas Aplikasi (Feature Modules)

### 1. Telemetry Analytics Hub (Dashboard)
*   **KPI Scorecard Grid**: Kartu metrik responsif yang menampilkan MRR keseluruhan, total tenant aktif, rata-rata uptime, dan log kesalahan sistem.
*   **SVG Glow Telemetry Engine**: Grafik garis SVG interaktif dengan filter bayangan neon yang dapat beralih untuk menampilkan tren pertumbuhan 6 bulan dari masing-masing aplikasi secara dinamis. Dilengkapi dengan tooltip khusus yang melayang tepat di atas titik koordinat data saat hover.
*   **MRR Share Donut Chart**: Diagram donat interaktif berbasis SVG. Mengklik setiap segmen donat atau label di samping akan mengisolasi fokus pada kontribusi keuangan aplikasi terpilih.
*   **Growth Simulator**: Pengontrol range slider interaktif berbasis matematika persentase bulanan untuk mensimulasikan nilai MRR masa depan dalam proyeksi 6 bulan ke depan.
*   **Resource Health Grid**: Sistem bar progres animasi yang memantau kinerja beban CPU secara berkala, penggunaan memori RAM server, dan latensi jaringan gerbang API per aplikasi.

### 2. SaaS App Directory
*   **Online/Offline Switcher**: Toggle status real-time dengan status warna dinamis (Glow Green untuk Online, Muted Red untuk Offline).
*   **Credential Manager**: Membuka modal konfigurasi API Key privat per aplikasi yang terenkripsi simulasi, lengkap dengan fitur salin satu klik (Clipboard API) dan fitur regenerasi token aman.
*   **Dynamic App Constructor**: Portal penambahan aplikasi SaaS baru secara langsung melalui form modal premium. Mendukung pemilihan kustomisasi ikon Lucide serta aksen warna terintegrasi secara dinamis.

### 3. Tenants & Subscription Center
*   **Dynamic Search Filter**: Penyaring baris tabel dengan pencocokan ekspresi instan berdasarkan nama perusahaan tenant atau subdomain.
*   **Side Control Drawer**: Bilah drawer premium yang meluncur mulus dari sisi kanan layar saat admin ingin melakukan administrasi mendalam pada tenant:
    *   Mengubah skema lisensi (Basic, Pro, Enterprise) dengan penghitungan tagihan bulanan instan.
    *   Melakukan tindakan administratif ekstrem seperti penangguhan akun (*Suspend*) atau impersonasi satu klik (*Impersonation*).

### 4. Live Event console.logger & Incident Manager
*   **Live Stream Terminal Output**: Panel terminal monospaced yang meniru aktivitas runtime backend server.
*   **Log Level Filter System**: Tombol penyaring instan berdasarkan tingkatan log kejadian (`Success`, `Info`, `Warning`, `Error`).
*   **Incident Resolution Workflow**: Log dengan level `Critical Error` atau `Alert` memicu alur kerja insiden yang memungkinkan administrator membuka rincian audit insiden, melihat kronologi kesalahan sistem, dan mencatat catatan mitigasi ke dalam arsip resolusi insiden secara terstruktur.

### 5. Webhook Tester & Database Backup Orchestrator
*   **Webhook Event Dispatcher**: Form pengujian webhooks API. Memungkinkan admin memilih target aplikasi SaaS, tipe event JSON, mengedit payload secara instan, dan melakukan trigger kirim test. Output respons HTTP ditampilkan secara terperinci lengkap dengan status kode HTTP dan header palsu.
*   **PostgreSQL Backup Manager**: Fitur manajemen basis data terintegrasi AWS S3. Memberikan pengalaman visual pencadangan instan dengan log baris perintah konsol pencadangan (*real-time database dump streams*) dan daftar riwayat pemulihan (*restore*) historis.

### 6. Spotlight Command Center (Ctrl+K)
*   **Quick Launcher Modal**: Jendela pencarian spotlight global yang dapat dipicu secara universal lewat pintasan keyboard `Ctrl + K`.
*   **Keyboard Navigation Controller**: Mendukung navigasi penuh menggunakan tombol panah atas/bawah, pemilihan data menggunakan tombol enter, serta penutupan cepat dengan tombol *Escape* (Esc).

---

## 🛠️ Rincian File Struktur Project
```
c:\adminsaas/
├── index.html                 # Halaman Portal Utama (Struktur HTML5 & Logika JavaScript Vanilla)
└── src/
    └── css/
        └── style.css          # Desain UI Sistem Global, Glassmorphism, CSS Variables & Keyframes
```

---

## 🛡️ Rencana Keamanan & Skalabilitas (Next Steps)
1.  **Penerapan Row-Level Security (RLS)**: Integrasi dengan Supabase RLS untuk memisahkan visibilitas data lintas admin tenant secara ketat.
2.  **Proses Otentikasi JWT**: Mengamankan Global Secret Gateway JWT menggunakan otentikasi bertingkat MFA (Multi-Factor Authentication).
3.  **WebSocket Integration**: Mengganti loop simulator real-time saat ini dengan *real WebSocket channels* agar sinkron dengan aktivitas server produksi yang sesungguhnya.
