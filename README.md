# Zentra Landing Page

Ini adalah kode sumber untuk _landing page_ proyek Zentra, sebuah platform manajemen keuangan. Proyek ini dibuat menggunakan **Astro.js** dan **Tailwind CSS** untuk performa yang ringan dan cepat.

## Teknologi yang Digunakan

- **Astro.js**: Framework frontend _static-first_ untuk kecepatan.
- **Tailwind CSS**: Utility-first CSS framework untuk styling.
- **Embla Carousel**: Plugin untuk _slider_ testimoni yang interaktif.
- **Yarn**: Sebagai _package manager_.

---

## Memulai Proyek

Berikut adalah langkah-langkah untuk menjalankan proyek ini di komputer lokal Anda.

### 1. Clone Repositori

Pertama, clone repositori ini ke mesin lokal Anda menggunakan Git.

```bash
git clone [https://github.com/qhiyn/Zentra_landing_page](https://github.com/qhiyn/Zentra_landing_page)
```

````

### 2\. Masuk ke Direktori Proyek

Setelah proses clone selesai, masuk ke dalam folder proyek.

```bash
cd Zentra_landing_page
```

### 3\. Install Dependensi

Proyek ini menggunakan **Yarn** sebagai _package manager_. Jalankan perintah berikut untuk menginstal semua dependensi yang diperlukan (seperti Astro, Tailwind, Embla, dll.) yang tercantum dalam `package.json`.

```bash
yarn install
```

**Penting:** Jika Anda memiliki file `package-lock.json`, harap hapus file tersebut dan pastikan Anda hanya menggunakan `yarn.lock` untuk konsistensi dependensi.

### 4\. Jalankan Server Development

Setelah semua dependensi terinstal, Anda siap menjalankan server _development_ lokal.

```bash
yarn run dev
```

### 5\. Buka di Browser

Astro akan menjalankan server di `http://localhost:4321` secara default. Buka URL tersebut di browser Anda untuk melihat _landing page_-nya.

Server ini memiliki fitur _hot-reloading_, jadi setiap perubahan yang Anda simpan di editor kode akan langsung terlihat di browser.

---

## Available Scripts

- `yarn run dev`: Menjalankan server development lokal.
- `yarn run build`: Membuat _build_ statis yang siap untuk di-deploy ke dalam folder `dist/`.
- `yarn run preview`: Menjalankan server lokal untuk melihat hasil _build_ produksi Anda.

<!-- end list -->

```

```
````
