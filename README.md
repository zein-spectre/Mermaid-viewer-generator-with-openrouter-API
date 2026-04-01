# 🧜‍♀️ Mermaid Visual

> **by Zein Spectre** — Ubah informasi apapun menjadi diagram Mermaid.js dalam hitungan detik.

Mermaid Visual adalah aplikasi web all-in-one yang menggabungkan **Code Generator** berbasis AI dan **Diagram Viewer** interaktif dalam satu antarmuka yang elegan. Sepenuhnya client-side, tanpa backend — cukup buka file HTML di browser.

![Code Generator](assets/screenshot-generator.png)
![Mermaid Viewer](assets/screenshot-viewer.png)

---

## ✨ Fitur Utama

### 🔮 Code Generator (AI-Powered)
- **Terintegrasi secara native dengan [OpenRouter API](https://openrouter.ai/)** — didukung oleh berbagai LLM terbaik tanpa perlu backend server
- **22+ jenis diagram** dengan sub-kategori spesifik (Flowchart, Sequence, Class, State, ER, Gantt, Pie Chart, Mindmap, Kanban, Radar Chart, dll.)
- **Rate limiter visual** — kuota 15 request per sesi dengan countdown timer
- **One-click copy** hasil kode Mermaid yang sudah di-generate

### 🖼️ Diagram Viewer
- **Live preview** — diagram ter-render real-time saat mengetik kode
- **Code editor** bawaan dengan syntax highlighting
- **Zoom & Pan** — scroll untuk zoom, drag untuk geser canvas
- **Touch gestures** — pinch-to-zoom dan two-finger pan di perangkat mobile
- **Template library** — 22+ diagram type dengan contoh siap pakai
- **Export** — simpan diagram dalam format SVG atau PNG
- **Resizable panels** — drag divider untuk mengatur lebar editor vs preview

### 🎨 Desain & UI
- **Dark / Light mode** — toggle tema global yang tersinkronisasi di seluruh tab
- **Grid background** — aesthetic cyberpunk-inspired dengan opacity yang smooth
- **Responsive layout** — sidebar collapsible untuk layar kecil
- **Modern typography** — JetBrains Mono, Syne, Space Mono, DM Sans

---

## 📁 Struktur File

```
Mermaid-claude-generator-x-viewer/
├── mermaid-visual-unified.html    # 🌟 Aplikasi utama (unified)
├── Mermaid-generator-claude.html  # Standalone code generator
├── mermaid-viewer.html            # Standalone diagram viewer
├── assets/
│   ├── screenshot-generator.png
│   └── screenshot-viewer.png
└── README.md
```

| File | Deskripsi | Ukuran |
|------|-----------|--------|
| `mermaid-visual-unified.html` | Aplikasi gabungan Generator + Viewer dalam satu file dengan tab navigation | ~142 KB |
| `Mermaid-generator-claude.html` | Generator standalone (legacy) | ~32 KB |
| `mermaid-viewer.html` | Viewer standalone (legacy) | ~109 KB |

---

## 🚀 Cara Penggunaan

### Quick Start
1. Buka `mermaid-visual-unified.html` di browser modern (Chrome, Firefox, Edge, Safari)
2. Selesai! Tidak perlu install apapun.

### Menggunakan Code Generator
1. **Masukkan informasi** — tulis deskripsi proses, data, atau alur kerja di textarea
2. **Pilih jenis diagram** — klik salah satu dari 22+ tipe diagram, lalu pilih sub-kategori
3. **Generate** — klik tombol "Generate Mermaid Code"
4. **Copy** — salin hasil kode dan gunakan di Mermaid Viewer atau tools lainnya

### Menggunakan Diagram Viewer
1. Pindah ke tab **"Mermaid View"**
2. **Pilih tipe diagram** dari sidebar kiri atau tulis kode langsung di editor
3. **Lihat preview** yang ter-render real-time di panel kanan
4. **Navigasi canvas** — scroll untuk zoom, Space + drag untuk pan
5. **Export** — klik tombol export untuk menyimpan sebagai SVG/PNG

---

## 🌐 Deployment

### 🔑 Setup & Konfigurasi API

Aplikasi ini sekarang sepenuhnya **backend-agnostic** dan menggunakan [OpenRouter API](https://openrouter.ai/) untuk menjalankan AI Generator. Anda bisa membukanya langsung di browser atau men-deploy-nya di platform statis mana saja (seperti GitHub Pages, Vercel, Netlify, dll).

Untuk mengaktifkan fungsi **Code Generator**, Anda perlu memasukkan API Key OpenRouter ke dalam kode (sudah disiapkan template-nya).

**Langkah konfigurasi:**
1. Daftar atau masuk ke [OpenRouter](https://openrouter.ai/)
2. Buat dan salin API Key Anda
3. Buka file `mermaid-visual-unified.html` melalui text editor
4. Cari bagian **KONFIGURASI OPENROUTER** (sekitar baris 2000-an), lalu ganti bagian ini:

```javascript
    // ╔══════════════════════════════════════════════════════════════╗
    // ║  KONFIGURASI OPENROUTER — Ubah di sini untuk ganti API/Model  ║
    // ╚══════════════════════════════════════════════════════════════╝

    const OPENROUTER_API_KEY = 'ISI_API_KEY_OPENROUTER_KAMU_DI_SINI';  // <== Masukkan API Key di sini
    const OPENROUTER_MODEL   = 'stepfun/step-3.5-flash:free';            // <== Anda bisa ganti model jika mau
```

5. Simpan file, lalu buka kembali (atau refresh) file HTML di browser. Fitur Generator sekarang sudah bisa digunakan!

> [!NOTE]
> Fitur **Mermaid Viewer** murni berjalan sebagai fungsi klien secara lokal dan bisa digunakan bebas tanpa API Key atau koneksi internet (asalkan aset library sudah ter-load/di-cache).

---

## 🛠️ Tech Stack

| Teknologi | Kegunaan |
|-----------|----------|
| HTML5 / CSS3 / JavaScript | Core application (zero dependencies bundled) |
| [Mermaid.js](https://mermaid.js.org) v11 | Rendering diagram (loaded via CDN) |
| [OpenRouter API](https://openrouter.ai/) | AI integration — akses berbagai LLM (Claude, GPT, Gemini, dll) tanpa backend via Native Fetch API |
| Google Fonts | Typography (JetBrains Mono, Syne, Space Mono, DM Sans) |

---

## 📊 Diagram yang Didukung

<details>
<summary><b>Lihat semua 22+ jenis diagram</b></summary>

| Kategori | Sub-kategori |
|----------|-------------|
| ⬡ Flowchart | Basic Flow, Left-Right, Decision Tree, Sub Group |
| ↔ Sequence | Basic Messages, Activation, Loop & Alt, Parallel, Notes & Rect, Actor Types, dll. |
| ◻ Class Diagram | Basic Class, Members & Visibility, All Relation, Inheritance Tree, dll. |
| ◈ State Diagram | Basic State, Composite State, Choice, Fork & Join, Notes, dll. |
| ⊞ ER Diagram | Basic ER, With Attributes, Keys & Comment, Identifying vs Not, dll. |
| ⟳ User Journey | Working Day, Online Shopping, User Onboarding |
| ▬ Gantt | Basic Gantt, Full Syntax, Milestone, Excludes Weekend, Bar Chart Style |
| ◔ Pie Chart | Basic Pie, Show Data, Text Position |
| ⊕ Quadrant Chart | Campaign Chart, Priority Matrix, No Points, Point Styling |
| ⑂ Git Graph | Basic Commits, Branch & Merge, Commit Types, Git Flow, Tags & IDs |
| ⬜ C4 Diagram | System Context, Container, Component, Dynamic, Deployment |
| ✦ Mindmap | Basic, Shapes, Project Plan, Study Notes |
| ⟶ Timeline | Timeline Basic, Multi-Event, Sections, Project Roadmap |
| ⌁ ZenUML | Basic Messages, Nesting, Conditions, Loop, Try / Catch |
| ⇝ Sankey | Basic Flow, Energy System, Budget Flow |
| ⊻ XY Chart | Bar Chart, Line Chart, Bar + Line, Horizontal |
| ⊟ Block Diagram | Basic Blocks, Shapes, Nested Blocks, System Architecture |
| ⬡ Packet Diagram | Basic Fields, TCP Packet, UDP Packet, IPv4 Header |
| ▦ Kanban | Basic Board, With Metadata, Full Workflow, Priority Board |
| ⬡ Architecture | Basic Services, With Arrows, Junction, Nested Groups |
| ◎ Radar Chart | Basic Radar, Grades Compare, Polygon Graticule, Skills Matrix |
| ⊞ Treemap | Basic Treemap, Hierarchical, Budget Data, Org Structure |
| ◯ Venn Diagram | Basic 2-Set, Triple Set, With Text Nodes, Sized Sets |

</details>

---

## 📜 Lisensi

Project by **Zein Spectre** — Penggunaan untuk keperluan pribadi dan edukasi.

---

<p align="center">
  <i>Built with 💜 using vanilla HTML, CSS, and JavaScript</i>
</p>
