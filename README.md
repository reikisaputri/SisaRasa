# SisaRasa: Solusi Website untuk Masalah Food Waste

**Mata Kuliah:** Artificial Intelligence
**Nama:** Reiki Dwi Saputri
**NIM:** 12010224140082
**Program Studi:** Bisnis Digital, Universitas Diponegoro

🌐 **Website:** `https://<username>.github.io/SisaRasa/` (aktif setelah GitHub Pages dinyalakan)

---

## 1. Sepuluh Permasalahan di Sekitar Kita

Lingkup pengamatan: lingkungan Fakultas Ekonomika dan Bisnis (FEB) Universitas Diponegoro, Tembalang, Semarang.

| No | Permasalahan | Keterangan singkat |
|----|--------------|--------------------|
| 1 | Makanan terbuang (food waste) di kantin kampus | Makanan layak makan yang tidak laku di stan kantin dibuang saat tutup |
| 2 | Sampah plastik sekali pakai menumpuk | Kemasan makanan dan minuman dari usaha di sekitar kos dan kampus |
| 3 | Banjir dan genangan saat hujan deras | Saluran air tersumbat sampah, jalan tergenang |
| 4 | Polusi udara dari kendaraan bermotor | Kepadatan motor di jalan utama sekitar kampus |
| 5 | Krisis air bersih dan penurunan muka tanah di Semarang | Pengambilan air tanah berlebihan |
| 6 | Pemborosan listrik di kos-kosan | Lampu, AC, dan charger dibiarkan menyala |
| 7 | Kemacetan di sekitar kampus pada jam sibuk | Volume kendaraan tinggi, lahan parkir terbatas |
| 8 | Minimnya ruang terbuka hijau | Lahan banyak beralih menjadi kos dan ruko |
| 9 | Minyak jelantah dibuang ke saluran air | Mencemari air dan menyumbat saluran |
| 10 | Mahasiswa sulit mendapat makanan layak dengan harga murah | Harga makanan naik, uang saku terbatas |

## 2. Penentuan 5 Permasalahan Prioritas

Setiap masalah dinilai dengan skor 1–5 pada lima kriteria:

- **Dampak**: seberapa besar pengaruhnya terhadap lingkungan dan masyarakat
- **Urgensi**: seberapa mendesak untuk segera diatasi
- **Kedekatan**: seberapa dekat dengan kehidupan mahasiswa sehari-hari
- **Kelayakan solusi website**: apakah bisa diselesaikan dengan sebuah website
- **Potensi bisnis**: apakah solusinya bisa menghasilkan pendapatan

| No | Permasalahan | Dampak | Urgensi | Kedekatan | Kelayakan Web | Potensi Bisnis | **Total** |
|----|--------------|:-----:|:------:|:--------:|:------------:|:-------------:|:---------:|
| 1 | Food waste | 5 | 4 | 5 | 5 | 5 | **24** |
| 10 | Makanan murah sulit didapat | 4 | 4 | 5 | 5 | 4 | **22** |
| 2 | Sampah plastik | 5 | 4 | 5 | 4 | 3 | **21** |
| 9 | Minyak jelantah | 4 | 3 | 4 | 4 | 4 | **19** |
| 3 | Banjir dan genangan | 5 | 5 | 3 | 3 | 2 | **18** |
| 6 | Pemborosan listrik di kos | 3 | 3 | 5 | 4 | 3 | 18 |
| 4 | Polusi udara | 4 | 3 | 4 | 2 | 2 | 15 |
| 5 | Krisis air bersih | 5 | 4 | 2 | 2 | 2 | 15 |
| 7 | Kemacetan | 3 | 3 | 5 | 2 | 2 | 15 |
| 8 | Minim ruang terbuka hijau | 3 | 2 | 3 | 2 | 1 | 11 |

*Banjir dan pemborosan listrik sama-sama bernilai 18. Banjir dipilih karena skor dampaknya lebih tinggi.*

### Lima masalah prioritas

1. **Food waste di kantin kampus (24)**
2. **Mahasiswa sulit mendapat makanan layak dengan harga murah (22)**
3. **Sampah plastik sekali pakai (21)**
4. **Minyak jelantah dibuang ke saluran air (19)**
5. **Banjir dan genangan saat hujan (18)**

## 3. Solusi Terpilih: Website SisaRasa

Masalah nomor 1 dipilih karena skornya paling tinggi. Solusinya juga sekaligus menjawab masalah nomor 2: makanan berlebih dari stan kantin dijual murah kepada mahasiswa. Uji coba dimulai dari Kantin FEB Undip, lalu dapat diperluas ke kantin fakultas lain.

**SisaRasa** adalah marketplace makanan berlebih. Mitra (stan-stan kantin) mengunggah makanan layak makan yang belum laku menjelang tutup, lalu mahasiswa memesan dengan diskon 30–70% dan mengambilnya langsung di stan.

| Pihak | Manfaat |
|-------|---------|
| Stan kantin | Dapat pemasukan dari makanan yang biasanya terbuang |
| Mahasiswa | Makan enak dengan harga jauh lebih murah |
| Lingkungan | Sampah makanan dan emisi gas rumah kaca dari TPA berkurang |

### Fitur website

- **Katalog makanan** dengan pencarian, filter kategori, pengurutan, sisa stok, dan hitung mundur jam tutup
- **Keranjang dan checkout** yang menghasilkan kode ambil dan pesan konfirmasi WhatsApp ke admin
- **Formulir mitra** untuk mengunggah sisa stok ke katalog (simulasi)
- **Penghitung dampak**: porsi terselamatkan, estimasi CO₂e yang dicegah, dan uang yang dihemat
- **Simulator model bisnis** untuk menghitung estimasi pendapatan bulanan

### Unsur Artificial Intelligence

1. **Smart Pricing (dynamic pricing berbasis aturan)**
   Diskon naik otomatis selama 3 jam terakhir sebelum toko tutup, dari diskon awal mitra hingga maksimal 70%.
   `diskon = diskon_awal + (70 − diskon_awal) × progres_waktu`
2. **Sistem rekomendasi menu (content-based scoring)**
   Setiap menu diberi skor kecocokan berdasarkan selera, budget, tingkat lapar (ukuran porsi), jarak, dan besar diskon. Tiga menu dengan skor tertinggi ditampilkan beserta alasannya.

## 4. Model Bisnis

SisaRasa berperan sebagai **platform perantara** antara stan kantin dan mahasiswa. Tidak perlu memasak, menyetok, atau mengantar makanan, sehingga modalnya kecil.

| Sumber pendapatan | Tarif |
|-------------------|-------|
| Komisi transaksi | 15% dari setiap pesanan |
| Langganan mitra Pro | Rp49.000 per bulan |
| Listing unggulan | Rp25.000 per minggu |
| Iklan brand ramah lingkungan | Sesuai kesepakatan |

**Contoh estimasi (asumsi):**

Tahap awal di Kantin FEB:

- 15 stan × 10 porsi/hari × 30 hari = 4.500 porsi/bulan
- Harga rata-rata setelah diskon Rp7.000 × komisi 15% = Rp1.050/porsi → **Rp4.725.000**
- 8 stan berlangganan Pro × Rp49.000 → **Rp392.000**
- 2 listing unggulan × 4 minggu × Rp25.000 → **Rp200.000**
- **Total ± Rp5.317.000 per bulan**, belum dikurangi biaya hosting, payment gateway, dan promosi

Pendapatan bertambah jika SisaRasa diperluas ke kantin fakultas lain. Angka ini bisa dicoba di simulator pada website.

## 5. Cara Menjalankan

1. Unduh atau clone repository ini.
2. Buka `index.html` di browser. Tidak perlu instalasi apa pun.

### Mengaktifkan GitHub Pages

1. Buka **Settings → Pages** di repository ini.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/ (root)**, lalu klik **Save**.
4. Tunggu 1–2 menit, lalu buka `https://<username>.github.io/SisaRasa/`.

## 6. Peran Hermes

Website ini dibuat dengan bantuan **Hermes** sebagai asisten AI. Prompt yang digunakan tersimpan di [`HERMES_PROMPT.md`](HERMES_PROMPT.md).

## 7. Struktur File

```
SisaRasa/
├── index.html         # Website SisaRasa (HTML, CSS, JavaScript dalam satu file)
├── README.md          # Dokumentasi tugas: 10 masalah, 5 prioritas, solusi, model bisnis
└── HERMES_PROMPT.md   # Prompt yang digunakan untuk membangun website bersama Hermes
```

## Sumber Data

- Bappenas (2021). *Kajian Food Loss and Waste di Indonesia dalam Rangka Mendukung Penerapan Ekonomi Sirkular dan Pembangunan Rendah Karbon.*
- Stok, harga, dan transaksi di website merupakan simulasi prototipe.
