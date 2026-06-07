# Dokumentasi Teknis & Arsitektur GIS: Earthquake Radar Dashboard

Dokumen ini menjelaskan alur data, komponen GIS (Geographic Information System), visualisasi spasial, serta tumpukan teknologi (*tech stack*) yang digunakan pada proyek **Earthquake Radar**.

---

## 1. Alur Data & Fetching API
Aplikasi ini memanfaatkan data seismik langsung (*live feed*) dari **USGS (United States Geological Survey)**.

* **Sumber API**: `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson`
* **Format Data**: GeoJSON (kumpulan objek `FeatureCollection` yang memuat koordinat spasial dan data atribut).
* **Atribut Geospasial**:
  * `geometry.coordinates`: Array `[longitude, latitude, depth]`. Koordinat [0] dan [1] digunakan untuk penempatan titik di peta, sedangkan koordinat [2] menyatakan kedalaman hiposenter gempa dalam kilometer.
* **Atribut Statistik & Dampak**:
  * `mag` (Magnitudo): Mengukur energi gempa bumi.
  * `place` (Lokasi): Nama geografis wilayah kejadian.
  * `time` (Waktu): Waktu absolut terjadinya gempa dalam milidetik (UTC).
  * `felt` (DYFI/Did You Feel It): Jumlah laporan langsung masyarakat yang merasakan guncangan.
  * `mmi` (Modified Mercalli Intensity): Intensitas kekuatan getaran terukur (skala I–XII).
  * `alert` (PAGER): Estimasi tingkat keparahan dampak (kategori: *green*, *yellow*, *orange*, *red*).
  * `tsunami`: Flag penanda potensi gelombang tsunami (1 jika berpotensi, 0 jika tidak).

---

## 2. Visualisasi Peta dengan MapLibre GL JS
Visualisasi peta utama diimplementasikan menggunakan **MapLibre GL JS** (`maplibre-gl`), sebuah pustaka pemetaan berbasis WebGL berkinerja tinggi.

### A. Inisialisasi Peta
Peta diatur menggunakan basis proyeksi Mercator dengan fokus default pada kepulauan Indonesia:
```javascript
map = new maplibregl.Map({
  container: 'map',
  style: styleUrl,
  center: [118.0149, -2.5489],
  zoom: 3
});
```

### B. Sumber Data & Layer Spasial
Peta membagi data spasial ke dalam beberapa layer utama untuk kemudahan rendering:

1. **Batas Lempeng Tektonik (`plates-layer`)**:
   - **Tipe**: `line`
   - **Sumber**: File lokal GeoJSON (`/PB2002_boundaries.json`).
   - **Deskripsi**: Menunjukkan garis batas lempeng bumi untuk memvisualisasikan korelasi antara batas lempeng dan episenter gempa bumi.

2. **Kepadatan Gempa / Heatmap (`earthquake-heat`)**:
   - **Tipe**: `heatmap`
   - **Sumber**: GeoJSON dari USGS.
   - **Deskripsi**: Merender konsentrasi kepadatan getaran seismik pada tingkat zoom rendah (0–8). Menggunakan skema interpolasi warna dari warna ungu, merah, oranye, hingga kuning terang.

3. **Titik Kejadian Individual (`earthquake-circles`)**:
   - **Tipe**: `circle`
   - **Sumber**: GeoJSON dari USGS.
   - **Deskripsi**: Aktif pada zoom menengah-tinggi (4+). Menggunakan interpolasi ekspresi untuk mengatur ukuran dan warna secara dinamis berdasarkan magnitudo (`mag`). Gempa berenergi besar (magnitudo tinggi) digambarkan sebagai lingkaran merah pekat berdiameter besar, sedangkan gempa kecil digambarkan dengan lingkaran kuning berdiameter kecil.

4. **Radius Estimasi Dampak (`buffer-layer` & `buffer-outline`)**:
   - **Tipe**: `fill` dan `line`
   - **Deskripsi**: Menampilkan area terdampak di sekitar episenter gempa yang sedang dipilih pengguna.

---

## 3. Analisis Geospasial dengan Turf.js
Penerapan GIS lanjutan dicapai menggunakan **Turf.js** (`@turf/turf`) untuk kalkulasi geometri spasial sisi klien (*client-side spatial analysis*).

* **Fungsi Radius**: Jangkauan dampak gempa didefinisikan secara matematis melalui fungsi `getBufferRadius = (mag) => Math.max(mag * 30, 10)` (km).
* **Pembuatan Polygon**: Saat gempa diklik, Turf.js akan membuat polygon lingkaran sempurna (*buffer*) mengelilingi koordinat episenter:
  ```javascript
  const pt = turf.point([longitude, latitude]);
  const bufferArea = turf.buffer(pt, radiusInKm, { units: 'kilometers' });
  ```
* **Pembaruan Sumber Spasial**: Polygon hasil Turf.js dimasukkan ke dalam source `buffer-source` peta MapLibre untuk dirender secara instan di layar.

---

## 4. Sistem Tema & Sinkronisasi Gaya Peta
Aplikasi ini mendukung *Dark Mode* dan *Light Mode* secara dinamis melalui modifikasi gaya peta MapLibre.

* **Mode Terang**: Menggunakan basemap **Carto Positron** (`positron-gl-style`).
* **Mode Gelap**: Menggunakan basemap **Carto Dark Matter** (`dark-matter-gl-style`).
* **Sinkronisasi Layer**:
  Saat basemap diubah melalui `map.setStyle(...)`, seluruh gaya dasar peta diganti dan layer-layer data internal (lempeng tektonik, titik gempa, buffer) akan terhapus. Untuk mengatasinya, aplikasi mendengarkan event `'style.load'` dari peta untuk menggambar ulang layer-layer data spasial tersebut secara otomatis:
  ```javascript
  map.on('style.load', () => {
    setupMapLayers(); // Menginisiasi ulang source, layer, dan mengembalikan buffer aktif
  });
  ```

---

## 5. Tumpukan Pustaka (Tech Stack) yang Digunakan
1. **Vue 3**: Framework reaktif utama.
2. **MapLibre GL JS**: Rendering peta WebGL.
3. **Turf.js**: Komputasi geometri spasial (lingkaran buffer).
4. **@lucide/vue**: Set ikon SVG responsif.
5. **Tailwind CSS v4 + Vanilla CSS Custom Variables**: Penataan layout dan transisi tema warna (Light/Dark Mode).
