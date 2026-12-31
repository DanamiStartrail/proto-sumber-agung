# Jelajah Sumber Agung

Prototipe statis berbasis Astro untuk diskusi tim lintas divisi KKN Tematik ITERA di kawasan Sumber Agung, Kemiling, Bandar Lampung (Gunung Betung).

## Menjalankan proyek

```sh
npm install
npm run dev
```

Bangun situs statis ke `dist/` dengan:

```sh
npm run build
```

## Struktur sumber

- `src/components/` — komponen bersama, kartu UMKM/wisata, dan peta Leaflet.
- `src/data/` — katalog contoh serta konfigurasi identitas kawasan.
- `src/layouts/BaseLayout.astro` — metadata, font, stylesheet, dan pemulihan tema awal.
- `src/styles/global.css` — token CSS dan tiga preset tema untuk diskusi visual.
- `public/data/peta-potensi.geojson` — geometri ilustratif yang dikonsumsi peta.
- `public/images/` — placeholder SVG lokal untuk arah aset DKV.

Semua konten katalog, kontak, tarif, jarak, dan geometri yang ditandai `[DATA CONTOH]` adalah materi diskusi, bukan data terverifikasi atau batas resmi. Konfirmasi kepada warga/pengelola dan validasi lapangan diperlukan sebelum informasi dipublikasikan.