# Architecture & Design System

## 1. Tech Stack
- **Framework / Markup:** HTML5 + CSS3 (Semantic HTML, CSS Custom Properties, CSS Grid & Flexbox)
- **Interactivity:** Vanilla JS ES6+ (Modular DOM & State Management, Web Share API)
- **Typography:** `Lora` (SemiBold — Judul Narasi Sejarah / Fitur E) + `Plus Jakarta Sans` (Regular, Medium, Bold, ExtraBold dengan `tabular-nums` — UI, Jadwal, & Angka Antrean)

## 2. Repository Folder Structure
```text
bandros-website/
├── index.html                # Entry file utama: Online Flow (Hero, Priority Bus, Map & Memory Gallery)
├── halte.html                # Entry file cepat: On-Site QR Mode (Scan QR di Halte, Jadwal 1–3 Jam Terdekat)
├── assets/
│   ├── css/
│   │   ├── tokens.css        # Design tokens: color palette, font scale (>=16px), spacing, & radius
│   │   ├── main.css          # Grid system (12-col Desktop / 4-col Mobile), alert banner, & komponen umum
│   │   ├── home.css          # Styling Hero (E), Priority Bus Card (A), & Interactive Map/Memory (C+D)
│   │   └── halte.css         # Styling kontras tinggi untuk On-Site QR Mode & Large Queue Ticket
│   ├── js/
│   │   ├── data.js           # Data rute koridor, titik pemberhentian, foto memori, & jadwal bus prioritas
│   │   ├── pooling.js        # Logika Single-Bus Priority Pooling (kuota min. 10 orang & stepper jumlah)
│   │   ├── map-memory.js     # Interaksi peta rute (C), kartu pos galeri memori (D), & tombol Share
│   │   └── halte-mode.js     # Logika cepat QR halte (kunci halte otomatis & filter 1–3 jam terdekat)
│   └── images/
│       ├── hero/             # Ilustrasi siluet bus Bandros retro semi-terbuka & Gedung Sate
│       ├── stops/            # Foto kenangan tiap pemberhentian (Alun-Alun, Braga, Gedung Sate, Dago)
│       └── icons/            # Ikon transit, pin halte, & tanda jalur resmi
└── docs/
    ├── 01-BRIEF.md
    ├── 02-ARCHITECTURE.md
    ├── 03-SPRINT-BOARD.md
    └── 04-HANDOFF-LOG.md