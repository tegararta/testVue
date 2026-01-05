# Dokumentasi Proyek TestVue

## Pendahuluan

Proyek ini adalah aplikasi web halaman tunggal (Single Page Application) yang dibangun menggunakan Vue.js. Aplikasi ini menampilkan beberapa bagian (sections) dengan animasi yang kaya dan interaktif, yang dipicu oleh scroll pengguna. Proyek ini menggunakan GSAP (GreenSock Animation Platform) untuk membuat animasi yang halus dan kompleks.

## Struktur Proyek

```
/
├── public/
│   ├── favicon.ico
│   └── index.html
├── src/
│   ├── assets/
│   │   ├── fonts/
│   │   ├── images/
│   │   └── styles/
│   ├── components/
│   │   ├── Header.vue
│   │   ├── Section-1.vue
│   │   ├── Section-2.vue
│   │   └── etc.vue
│   ├── pages/
│   │   └── index.vue
│   ├── App.vue
│   └── main.js
├── .gitignore
├── babel.config.js
├── package.json
├── README.md
└── vue.config.js
```

### File & Direktori Penting

- **`src/App.vue`**: Komponen root dari aplikasi.
- **`src/pages/index.vue`**: Halaman utama yang menampung semua bagian (sections) dari aplikasi.
- **`src/components/`**: Direktori ini berisi semua komponen Vue yang dapat digunakan kembali.
- **`src/assets/`**: Direktori ini berisi semua aset statis seperti gambar, font, dan file styling.
- **`public/index.html`**: File HTML utama tempat aplikasi Vue di-mount.
- **`package.json`**: File ini berisi semua informasi proyek, termasuk dependensi dan skrip.

## Komponen

### `App.vue`

Ini adalah komponen utama yang membungkus seluruh aplikasi. Ini hanya merender komponen `index.vue` dari direktori `pages`.

### `pages/index.vue`

Komponen ini berfungsi sebagai halaman utama aplikasi. Ini mengimpor dan merender komponen-komponen berikut:

- `Section-1.vue`
- `Section-2.vue`
- `etc.vue`

Komponen ini juga berisi logika untuk melacak bagian mana yang sedang dilihat oleh pengguna menggunakan `IntersectionObserver`.

### `components/Header.vue`

Komponen header yang menampilkan navigasi atau judul. (Berdasarkan kode yang dikomentari di `index.vue`, komponen ini dimaksudkan untuk menampilkan navigasi tab).

### `components/Section-1.vue`

Bagian pertama dari halaman. Ini adalah komponen yang kompleks dengan fitur-fitur berikut:

- **Layout Sticky**: Konten tetap di layar saat pengguna menggulir melalui bagian tersebut.
- **Animasi Scroll**: Konten dan gambar berubah saat pengguna menggulir. Ini dicapai dengan menggunakan `gsap` dan `ScrollTrigger`.
- **Transisi Konten**: Terdapat beberapa "tab" konten, dan transisi di antara mereka dianimasikan dengan efek fade dan slide.
- **Perubahan Gambar**: Setiap tab konten memiliki gambar yang sesuai, yang juga bertransisi dengan animasi.

### `components/Section-2.vue`

Bagian kedua, yang juga sangat interaktif:

- **Animasi Latar Belakang**: Gambar latar belakang diskalakan dan bertransisi saat pengguna menggulir.
- **Pembaruan Konten Dinamis**: Judul dan penghitung diperbarui secara dinamis berdasarkan kemajuan scroll.
- **Progress Bar**: Bilah kemajuan di bagian atas menunjukkan kemajuan scroll pengguna melalui bagian tersebut.
- **Efek Ken Burns**: Gambar latar belakang memiliki efek zoom halus saat menggulir.

### `components/etx.vue`

Bagian terakhir dan paling sederhana dari halaman. Ini hanya menampilkan pesan "Terima kasih".

## Logika & Fitur Utama

### Animasi Scroll dengan GSAP

Aplikasi ini sangat bergantung pada `gsap` dan plugin `ScrollTrigger`-nya untuk membuat animasi berbasis scroll.

- Di `Section-1.vue`, `ScrollTrigger` digunakan untuk mengubah `activeTabIndex` berdasarkan posisi scroll, yang kemudian memicu transisi antara konten dan gambar.
- Di `Section-2.vue`, `ScrollTrigger` digunakan untuk menganimasikan progress bar, menskalakan gambar latar belakang, dan memperbarui konten dinamis.

### Pelacakan Bagian (Section Tracking)

Di `pages/index.vue`, `IntersectionObserver` digunakan untuk mendeteksi bagian mana yang sedang dilihat oleh pengguna. Informasi ini dapat digunakan untuk memperbarui header atau logika aplikasi lainnya.

## Cara Menjalankan Proyek

1.  **Instal dependensi:**
    ```bash
    npm install
    ```
    atau
    ```bash
    pnpm install
    ```

2.  **Jalankan server pengembangan:**
    ```bash
    npm run serve
    ```

3.  **Build untuk produksi:**
    ```bash
    npm run build
    ```

## Kustomisasi

- **Menambah/Mengubah Konten**: Untuk mengubah konten di `Section-1` atau `Section-2`, Anda dapat memodifikasi array `tabs` di `Section-1.vue` atau array `scrollItems` di `Section-2.vue`.
- **Mengubah Gaya**: Gaya global dapat ditemukan di `src/assets/styles/`. Gaya khusus komponen terletak di dalam file `.vue` masing-masing di bawah tag `<style scoped>`.
- **Mengubah Animasi**: Logika animasi terletak di dalam metode `mounted` dan `methods` dari komponen `Section-1.vue` dan `Section-2.vue`. Anda dapat menyesuaikan parameter `gsap` untuk mengubah perilaku animasi.