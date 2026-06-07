<div align="center">

# FNBioscoop

### Aplikasi Kasir Bioskop — Android Point of Sale

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Min SDK](<https://img.shields.io/badge/Min%20SDK-24%20(Android%207.0)-orange?style=for-the-badge>)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)

> Aplikasi kasir untuk kantin/counter bioskop yang memudahkan proses pemesanan makanan & minuman, pembayaran, hingga manajemen stok oleh admin.

[Demo](login.jpg) [Demo](menu.jpg)

[Download APK](#-download) • [Fitur](#-fitur) • [Struktur](#-struktur-project) • [Cara Menjalankan](#-cara-menjalankan)

</div>

---

## Fitur

### Pelanggan

| Fitur                  | Deskripsi                                  |
| ---------------------- | ------------------------------------------ |
| Register & Login       | Daftar dan masuk akun pelanggan            |
| Menu Makanan & Minuman | Lihat menu lengkap dengan harga dan kalori |
| Pencarian Menu         | Cari menu secara real-time                 |
| Keranjang Belanja      | Tambah/kurangi item pesanan                |
| Ringkasan Pesanan      | Review pesanan sebelum bayar               |
| Pilihan Pembayaran     | Bayar tunai atau GoPay                     |
| Detail Pembayaran      | Struk digital setelah transaksi            |
| Riwayat Pesanan        | Lihat histori transaksi sebelumnya         |

### Admin

| Fitur          | Deskripsi                                  |
| -------------- | ------------------------------------------ |
| Login Admin    | Akses khusus admin terpisah dari pelanggan |
| Dashboard      | Ringkasan penjualan dan pesanan masuk      |
| Manajemen Stok | Tandai menu sebagai habis/tersedia         |

---

## Struktur Project

```
fnb_code/
├── app/src/main/
│   ├── java/com/fnbioscoop/
│   │   ├── SplashActivity.kt          # Splash screen
│   │   ├── LoginActivity.kt           # Login pelanggan
│   │   ├── SignUpActivity.kt          # Registrasi
│   │   ├── MenuActivity.kt            # Halaman menu utama
│   │   ├── MenuAdapter.kt             # RecyclerView adapter menu
│   │   ├── MenuItem.kt                # Data class menu
│   │   ├── CartManager.kt             # Manajemen keranjang
│   │   ├── RingkasanPesananActivity.kt # Review pesanan
│   │   ├── PembayaranActivity.kt      # Pilihan pembayaran
│   │   ├── DetailPembayaranActivity.kt # Struk/konfirmasi
│   │   ├── RiwayatActivity.kt         # Histori pesanan
│   │   ├── AdminLoginActivity.kt      # Login admin
│   │   ├── AdminDashboardActivity.kt  # Dashboard admin
│   │   ├── AdminStokActivity.kt       # Kelola stok
│   │   └── UserPrefs.kt               # SharedPreferences helper
│   ├── res/
│   │   ├── layout/                    # XML layout activities
│   │   └── drawable/                  # Icons & backgrounds (SVG)
│   └── AndroidManifest.xml
```

---

## Menu yang Tersedia

| Makanan      | Harga     | Minuman       | Harga     |
| ------------ | --------- | ------------- | --------- |
| Popcorn Salt | Rp 20.000 | Iced Tea      | Rp 14.000 |
| Hot Dog      | Rp 18.000 | Soda          | Rp 15.000 |
| Sistagor     | Rp 25.000 | Mineral Water | Rp 5.000  |
| Nachos       | Rp 18.000 |               |           |
| French Fries | Rp 15.000 |               |           |

---

## Cara Menjalankan

### Prasyarat

- Android Studio Hedgehog atau lebih baru
- JDK 11
- Android SDK 36 (compile) / SDK 24 (minimum device)

### Langkah

```bash
# 1. Clone repository
git clone https://github.com/ayacinnamon/fnbioscoop.git

# 2. Buka di Android Studio
# File → Open → pilih folder fnb_code/

# 3. Sync Gradle
# Klik "Sync Now" saat muncul notifikasi

# 4. Jalankan
# Run → Run 'app' (Shift+F10)
```

### Akun Default

| Role      | Username           | Password   |
| --------- | ------------------ | ---------- |
| Admin     | `admin`            | `admin123` |
| Pelanggan | _(daftar sendiri)_ | _(bebas)_  |

---

## Download

> APK debug tersedia di [Releases](../../releases/latest)

Atau coba langsung di browser (tanpa install) via **Appetize.io**:  
[Coba Langsung di Browser](https://appetize.io/app/b_k3azqqgsnbwi3kgmtovulb5zgu)

---

## Tech Stack

- **Language**: Kotlin
- **UI**: XML Layouts + Material Design Components
- **Storage**: SharedPreferences (lokal, tanpa backend)
- **Architecture**: Activity-based MVC
- **Build**: Gradle (Kotlin DSL)
- **Min Android**: 7.0 Nougat (API 24)

---

## Catatan Pengembangan

- Data pengguna & pesanan disimpan secara **lokal** menggunakan `SharedPreferences`
- Tidak memerlukan koneksi internet (kecuali untuk keperluan resource eksternal)
- APK debug sudah tersedia di `app/build/intermediates/apk/debug/app-debug.apk`

---

## Developer

**Latifa & Tasya**  
alifiyalatifaa@gmail.com  
[LinkedIn](https://linkedin.com/in/allfiyaaa/) • [Portfolio](https://portfolio-latifa.vercel.app/)

---

<div align="center">
  <sub>Dibuat dengan menggunakan Kotlin & Android Studio</sub>
</div>
