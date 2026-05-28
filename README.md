# Pertemuan 8 - Pemrograman Mobile
## NIM: 2306089

Aplikasi Flutter yang mengonsumsi data dari Public API.

## Fitur
- **Halaman Home** — Navigasi ke dua halaman utama
- **Halaman Postingan** — Menampilkan daftar 100 postingan dari [JSONPlaceholder API](https://jsonplaceholder.typicode.com/posts)
- **Halaman Foto** — Menampilkan 100 foto dalam grid dari [Picsum Photos API](https://picsum.photos/v2/list?page=2&limit=100)
- **Button Navigasi** — Tombol untuk berpindah antar halaman di setiap halaman
- **Styling** — Setiap halaman memiliki desain yang berbeda dan menarik
- **Detail Foto** — Tap foto untuk melihat preview ukuran penuh

## Struktur Proyek
```
lib/
├── main.dart              # Entry point + HomePage
├── models/
│   ├── post_model.dart    # Model untuk data postingan
│   └── photo_model.dart   # Model untuk data foto
├── services/
│   ├── post_service.dart  # Service fetch postingan dari API
│   └── photo_service.dart # Service fetch foto dari API
└── pages/
    ├── post_page.dart     # Halaman daftar postingan
    └── photo_page.dart    # Halaman daftar foto (grid)
```

## API yang Digunakan
- Posts: `https://jsonplaceholder.typicode.com/posts`
- Photos: `https://picsum.photos/v2/list?page=2&limit=100`

## Cara Menjalankan
```bash
flutter pub get
flutter run
```
