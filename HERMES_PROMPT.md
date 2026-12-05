# Prompt untuk Hermes

Prompt di bawah ini digunakan untuk membangun website SisaRasa bersama Hermes.

---

## Prompt utama

```
Kamu adalah web developer dan UI designer. Buatkan website satu halaman (index.html)
bernama "SisaRasa", yaitu marketplace makanan berlebih (food waste) untuk Kantin
Fakultas Ekonomika dan Bisnis (FEB) Universitas Diponegoro, Semarang.

Konsep:
- Stan-stan Kantin FEB (mitra) mengunggah makanan layak makan yang belum laku
  menjelang jam tutup.
- Mahasiswa membeli dengan diskon 30–70%, lalu mengambil sendiri di stan dengan kode ambil.
- SisaRasa adalah platform perantara yang mendapat pemasukan dari komisi 15% per transaksi,
  langganan mitra Pro Rp49.000/bulan, dan listing unggulan Rp25.000/minggu.

Ketentuan teknis:
- Satu file index.html berisi HTML, CSS, dan JavaScript murni (tanpa framework), sehingga
  bisa langsung di-hosting di GitHub Pages.
- Responsif untuk HP dan laptop.
- Bahasa Indonesia.

Desain:
- Nuansa hangat dan segar: krem (#FFF7EC), hijau tua (#1F4D3A), oranye tomat (#EE5A36),
  kuning mustard (#F4B740).
- Font Fraunces untuk judul dan Plus Jakarta Sans untuk teks.
- Gunakan emoji sebagai ilustrasi makanan, sudut membulat, dan animasi halus.

Bagian halaman:
1. Navbar dengan logo, menu, tombol "Daftar Mitra", dan ikon keranjang.
2. Hero dengan judul menarik dan penghitung dampak (porsi diselamatkan, CO2e dicegah,
   uang dihemat).
3. Data masalah food waste di Indonesia (Bappenas 2021).
4. Cara kerja dalam 3 langkah.
5. Katalog menu: pencarian, filter kategori, urutkan, sisa stok, hitung mundur jam tutup.
6. Fitur AI rekomendasi menu berdasarkan budget, selera, tingkat lapar, dan jarak.
7. Paket mitra (Basic, Pro, Listing Unggulan) dan formulir unggah menu yang langsung
   menambah item ke katalog.
8. Simulator model bisnis dengan slider (jumlah mitra, porsi per hari, harga rata-rata,
   komisi, persentase mitra Pro) yang menghitung estimasi pendapatan bulanan.
9. Dampak pengguna dan FAQ.
10. Footer berisi identitas: Mata Kuliah Artificial Intelligence, nama, NIM, Program Studi
    Bisnis Digital Universitas Diponegoro.

Fitur AI yang wajib ada:
- Smart Pricing: diskon naik otomatis dalam 3 jam terakhir sebelum tutup, dari diskon awal
  sampai maksimal 70%. Rumus: diskon = diskon_awal + (70 - diskon_awal) x progres_waktu.
- Rekomendasi menu: beri skor tiap menu berdasarkan kecocokan selera, budget, ukuran porsi,
  jarak, dan diskon. Tampilkan 3 teratas beserta persentase kecocokan dan alasannya.

Keranjang:
- Drawer keranjang dengan jumlah item, total harga normal, total hemat, dan total bayar.
- Checkout menghasilkan kode ambil (format SR-XXXX) dan tautan WhatsApp ke admin berisi
  rincian pesanan.

Gunakan 10 menu khas kantin kampus, misalnya nasi ayam penyet, soto ayam, mie ayam bakso,
nasi rames, pecel, gorengan, risol mayo, roti bakar, es teh jumbo, dan jus alpukat,
dengan harga ala kantin mahasiswa (Rp5.000–Rp13.000). Tampilkan jarak stan dalam meter
dari gedung kuliah.
```

## Prompt revisi

```
Rapikan tampilan kartu katalog agar ada badge diskon, hitung mundur yang berwarna oranye
jika kurang dari 45 menit, dan bar sisa stok. Pastikan harga diperbarui tiap menit
mengikuti Smart Pricing.
```

```
Tambahkan alasan pada setiap hasil rekomendasi, misalnya "Cocok karena sesuai selera gurih,
masuk budget, porsinya pas".
```
