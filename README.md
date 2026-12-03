# Prediksi Hilal 🌙

Aplikasi web untuk menghitung prediksi penampakan hilal (bulan sabit muda) secara astronomis di seluruh dunia. Aplikasi ini menampilkan parameter visibilitas bulan saat matahari terbenam (*ghurub*) untuk membantu penentuan awal bulan kamariah.

## ✨ Fitur Utama

- **🚀 Perhitungan Astronomis Akurat**: Menghitung Ketinggian Bulan (*Altitude*), Jarak Sudut (*Elongation*), dan Umur Bulan sejak konjungsi menggunakan *Astronomy Engine*.
- **🌅 Deteksi Waktu Terbenam Otomatis**: Parameter visibilitas dihitung tepat pada waktu matahari terbenam (*maghrib/ghurub*) di lokasi dan tanggal yang dipilih.
- **📍 Peta Interaktif**: Pemilihan lokasi visual dengan Leaflet.js, pencarian lokasi (*geocoding*), dan dukungan klik/drag marker.
- **🌌 Diagram Ufuk**: Visualisasi posisi bulan terhadap ufuk (skala −5° sampai 15°), termasuk garis horizon 0° dan ambang elevasi 3° MABIMS.
- **📊 Analisis Kriteria Visibilitas**:
  - **MABIMS (Baru)**: Elevasi > 3° dan Elongasi > 6.4°.
  - **Wujudul Hilal**: Konjungsi terjadi sebelum ghurub dan bulan berada di atas horizon (Elevasi > 0°) saat ghurub.
- **📱 Responsif & Aksesibel**: Tata letak responsif, status kriteria jelas, validasi input, dan pesan error inline.

## 🛠️ Teknologi yang Digunakan

- **Struktur & Logika**: HTML5, CSS, dan JavaScript (ES6+).
- **Design System**: `tokens.css` (token warna/spacing/typography) dan `base.css` (gaya dasar), diimpor oleh `style.css`.
- **Astronomy Logic**: [Astronomy Engine](https://github.com/cosinekitty/astronomy) (`astronomy.browser.min.js`) untuk efemeris benda langit.
- **Maps API**: [Leaflet.js](https://leafletjs.com/) dengan tile [OpenStreetMap](https://www.openstreetmap.org/) (fallback darurat Esri World Topo Map bila tile OSM gagal dimuat; pada pembukaan `file://`, Esri dipakai langsung karena OSM menolak request tanpa Referer).
- **UI Components**: [Flatpickr](https://flatpickr.js.org/) untuk pemilihan tanggal dan [Leaflet Control Geocoder](https://github.com/perliedman/leaflet-control-geocoder) untuk pencarian lokasi.
- **Typography**: [Geologica](https://fonts.google.com/specimen/Geologica) via Google Fonts.

## 📁 Struktur File

```text
.
├── index.html                 # Markup utama aplikasi
├── style.css                  # Gaya utama (import tokens.css & base.css)
├── tokens.css                 # Design tokens
├── base.css                   # Base/reset styles
├── script.js                  # Logika perhitungan, peta, dan UI
├── astronomy.browser.min.js   # Astronomy Engine (local)
├── test-sunset.js             # Skrip uji terkait sunset/perhitungan
├── favicon.png
├── LICENSE
└── README.md
```

## 🚀 Cara Penggunaan

1. Kloning atau unduh repositori ini.
2. Buka `index.html` di browser. Untuk pengalaman peta terbaik, jalankan lewat server lokal/HTTP (mis. Live Server), karena tile OpenStreetMap bisa diblokir saat dibuka langsung lewat `file://`.
3. Pilih tanggal pengamatan.
4. Pilih lokasi di peta atau cari melalui kolom pencarian.
5. Klik **"Hitung Ketinggian Bulan"**.
6. Lihat hasil altitude, elongasi, umur bulan, waktu terbenam matahari, diagram ufuk, dan status kriteria MABIMS/Wujudul Hilal.

## 🧑‍💻 Pengembangan

- `index.html` memuat `style.css` dan `script.js` dengan query versi cache-busting (`style.css?v=16`, `script.js?v=10`). Naikkan versi yang relevan saat file CSS/JS diubah agar browser tidak memakai cache lama (penting untuk GitHub Pages).
- `style.css` mengimpor `./tokens.css` dan `./base.css`; perubahan token/base juga perlu dipertimbangkan saat bump versi CSS.
- Dependensi CDN (Leaflet, Flatpickr, Geocoder, font) dipin ke URL/versi tertentu.

## 📝 Lisensi & Kredit

Dibuat dengan ❤️ oleh **Aditya Hanif** &copy; 2026.

Aplikasi ini adalah alat bantu edukasi dan simulasi astronomis. Keputusan resmi awal bulan tetap mengikuti hasil isbat pemerintah/otoritas terkait.
