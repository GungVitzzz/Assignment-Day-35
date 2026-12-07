# Marketplace Catalog Product

Aplikasi katalog produk berbasis web yang dibuat dengan React dan Vite. Pengguna harus login terlebih dahulu untuk melihat daftar produk, yang bisa disaring berdasarkan kategori, merek, dan harga, lalu dibagi per halaman. Setiap produk punya halaman detail, dan ADMIN bisa menambah, memperbarui serta menghapus produk. ADMIN juga bisa membuka daftar dan detail user. Semua data diambil dari Fake Store API, dan aplikasi ini sudah di-deploy ke Netlify. Untuk username admin bisa dilihat pada file roles.js dan sesuaikan passwordnya dari fake store api

## Demo

https://marketplace-catalog-product.netlify.app

## Teknologi

- React
- Vite
- Tailwind CSS
- shadcn/ui
- React Router

## Fitur

- Login
- Katalog produk dengan filter dan pagination
- Detail produk
- Daftar dan detail user (khusus admin)

## Cara Menjalankan

1. Clone repository
2. Masuk ke folder project dan install dependency
3. Salin `.env.example` menjadi `.env`
4. Jalankan development server

## Environment Variable

| Nama                | Keterangan                                |
| ------------------- | ----------------------------------------- |
| `VITE_API_BASE_URL` | Base URL API (`https://fakestoreapi.com`) |

## Sumber Data

Data produk dan user berasal dari [Fake Store API](https://fakestoreapi.com).

## Link pengumpulan tugas

- Github: https://github.com/GungVitzzz/Assignment-Day-35
- Netlify: https://marketplace-catalog-product.netlify.app/
