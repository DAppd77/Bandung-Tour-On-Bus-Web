# Project Brief — Website Bandros (Bandung Tour on Bus)

## 1. Project Goals & Positioning
- **Produk:** Website resmi layanan wisata **Bandros (Bandung Tour on Bus)**, Kota Bandung.
- **Karakter Produk:** Gabungan antara **web transportasi** (jadwal pasti, kejelasan rute, sistem antrean cepat) dan **web wisata kota** (pengalaman jalan-jalan terbuka dan edukasi sejarah).
- **Alasan Memilih Website (Bukan Native App):** Bandros adalah layanan *low-frequency*. Website menghilangkan hambatan unduh aplikasi (*zero download barrier*), mudah dibagikan lewat tautan WhatsApp/Instagram, dan ramah bagi pengunjung lansia melalui akses tautan langsung atau *scan* QR tanpa perlu *login*.

## 2. Research Insights (8 Sesi Wawancara Penumpang)
- **Nilai Jual Utama (Hook):** Suasana bus semi-terbuka yang seru dan pemandu yang menjelaskan sejarah Kota Bandung secara interaktif.
- **Kesenjangan Kanal Informasi:** 0 dari 8 narasumber mengetahui Bandros dari website; mayoritas mengandalkan rekomendasi teman, melihat langsung di lokasi, Dishub via sekolah, bertanya ke petugas, atau Instagram.
- **Kendala Utama (Pain Points):** Antrean/waktu tunggu lama dan syarat **minimal 10 penumpang** sebelum bus berangkat (penumpang sering tersebar di beberapa bus sehingga lama penuh).
- **Faktor Keamanan:** Layanan petugas resmi dinilai baik, tetapi perlu pencegahan terhadap calo/petugas tidak resmi di luar sistem serta informasi titik tunggu yang jelas.

## 3. Target Pengguna & Multi-Generational Accessibility
Website dirancang untuk warga biasa lintas generasi dengan prinsip aksesibilitas berikut:
1. **Dewasa Muda / Gen Z (~18–25 thn):** *Mobile-first*, aktif membagikan momen ke Instagram/WhatsApp, peka terhadap transparansi kuota minimal 10 orang.
2. **Dewasa Produktif & Orang Tua (~26–45 thn):** Wisatawan luar kota, keluarga, dan koordinator rombongan sekolah (via Dishub) yang butuh kepastian jadwal dan jalur resmi.
3. **Dewasa Matang / Pra-Lansia (45+ thn):** Pengunjung spontan di lokasi yang membutuhkan teks besar (`>=16px`), kontras tinggi, tombol lebar, dan langkah super ringkas.

## 4. Scoped Features (A – E + Operator)
- **A + Operator — Single-Bus Priority Pooling:** Menggabungkan pendaftar *online* dan penumpang *walk-in* yang diarahkan petugas ke **1 bus prioritas** hingga kuota minimal 10 orang terpenuhi. Tidak menggunakan pemilihan nomor kursi spesifik agar *boarding* cepat.
- **B + B1 — Jalur Resmi & Anti-Calo Broadcast:** Sentralisasi pembayaran resmi (pembayaran di luar sistem dianggap tidak sah) disertai *alert banner* (`B1`) peringatan jalur resmi.
- **C — Interactive Route & Stop Explorer:** Menampilkan jalur perjalanan dan titik halte pada dua momen: saat pengguna menjelajah arah bus dan saat membeli tiket.
- **D — Stop Memory Gallery & Share:** "Mini Instagram" berupa galeri foto kenangan pengunjung di setiap titik pemberhentian (Lokasi A, B, C) yang menyatu di dalam pin peta interaktif, dilengkapi tombol *Share*.
- **E — Bandung Historical Narrative Layer:** Sejarah Bandung dirajut langsung menjadi judul *section* dan *microcopy* deskripsi (bukan artikel panjang) agar tetap edukatif tanpa melelahkan mata.

## 5. Dual-Track User Flow
1. **Online Flow (`/` — Perencanaan dari Rumah):**
   - Langkah 1: Landing & Historical Hook (`E` + `B1`).
   - Langkah 2: Eksplorasi Interactive Map & Stop Memory Gallery (`C` + `D` + `E`).
   - Langkah 3: Pilih Tanggal, Multi-Jadwal, & Slot 1 Bus Prioritas (`A`).
   - Langkah 4: Konfirmasi Rute & Pembayaran Resmi (`C` + `B`).
   - Langkah 5: Digital QR Boarding Pass & Post-Trip Memory Upload (`A` + `D`).
2. **On-Site QR Flow (`/halte` — Datang Langsung ke Halte):**
   - Langkah 1: Scan QR fisik di halte -> Mode Cepat terkunci otomatis pada halte terkait + info resmi (`B1`).
   - Langkah 2: Pilih jadwal terdekat (1–3 jam ke depan) pada 1 Bus Prioritas & jumlah penumpang (`A` + `Operator`).
   - Langkah 3: Cek rute singkat & bayar resmi (`C` + `B`).
   - Langkah 4: Kartu Antrean QR Besar + akses opsional Peta Memori selama perjalanan (`A` + `D` + `E`).