# Sprint Board — Website Bandros

## Current Sprint (Active Session)
> **Instruksi untuk Agent:** Hanya kerjakan item `[ ]` di bawah bagian **Current Sprint** ini. Jika bagian ini masih berisi `[TO BE DEFINED]`, berhenti dan minta user menentukan sesi mana yang akan dikerjakan.

- [ ] [TO BE DEFINED — Menunggu penentuan task sesi oleh user sebelum mulai coding]

---

## Session Backlog (Pindahkan ke Current Sprint saat Sesi Dipilih)

### Session 1: Project Setup, Design Tokens & Official Banner (`B1`)
- [ ] Buat struktur dasar `index.html`, `halte.html`, dan file *design tokens* di `assets/css/tokens.css` serta `assets/css/main.css` sesuai `docs/02-ARCHITECTURE.md`.
- [ ] Bangun komponen `OfficialAlertBanner` (`Fitur B1`) dan navigasi utama responsif dengan tombol akses cepat ke `halte.html`.

### Session 2: Hero Section (`E`) & Single-Bus Priority Pooling Card (`A + Operator`)
- [ ] Bangun `HeroSection` di `index.html` dengan narasi sejarah Bandung (`Fitur E`) dan *placeholder* visual bus retro semi-terbuka + siluet Gedung Sate.
- [ ] Bangun `PriorityBusCard` (`Fitur A`) beserta logika `assets/js/pooling.js` untuk *progress bar* keterisian 1 Bus Prioritas (`8/10 kursi`), pilihan tanggal/jam, dan stepper penumpang (`min 48x48px`).

### Session 3: Interactive Route Map (`C`) & Stop Memory Gallery (`D + E`)
- [ ] Susun data koridor rute, titik halte ikonik Bandung, narasi sejarah (`Fitur E`), dan foto galeri di `assets/js/data.js`.
- [ ] Bangun `InteractiveRouteMap` (`Fitur C`) dan `StopMemoryPostcard` (`Fitur D`) di `assets/js/map-memory.js` lengkap dengan *mini gallery* kartu pos serta tombol `"Bagikan Titik Ini"`.

### Session 4: On-Site QR Mode (`halte.html` — Multi-Generational Fast Queue)
- [ ] Bangun antarmuka kontras tinggi di `halte.html` dan `assets/css/halte.css` dengan *header* halte terkunci otomatis.
- [ ] Implementasikan `assets/js/halte-mode.js` untuk memfilter hanya 1–2 jadwal terdekat (1–3 jam ke depan) pada 1 Bus Prioritas dengan stepper ukuran besar (`36px`).

### Session 5: Checkout Confirmation (`C + B`) & Digital QR Boarding Pass (`A + D`)
- [ ] Bangun modal/halaman konfirmasi pembayaran resmi yang menampilkan ulang ringkasan jalur rute (`Fitur C`) dan validasi jalur resmi (`Fitur B`).
- [ ] Bangun tampilan kartu nomor antrean / QR besar (`LargeQueueTicket`) untuk dipindai operator beserta tautan ke Peta Memori selama perjalanan.