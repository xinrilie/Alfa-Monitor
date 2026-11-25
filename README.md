# Merchants Monitor

Scraper promo Alfamart, Alfamidi, dan Indomaret dari [KatalogPromosi](https://katalogpromosi.com/). Scraper membaca halaman kategori dan mengambil nama serta harga produk dari teks artikel.

## Menjalankan

Gunakan Python 3.10 atau lebih baru.

```powershell
python -m pip install -r requirements.txt
python run_promo_monitor.py
```

Untuk mengambil data saja tanpa normalisasi:

```powershell
python src/scraper.py
```

## Struktur

```text
merchants-monitor/
├── data/
│   ├── raw/                 # Data langsung dari scraper
│   └── processed/           # Katalog dan CSV hasil normalisasi
├── reports/
│   └── run_latest.json       # Status pipeline terakhir
├── src/
│   ├── scraper.py             # Ambil promo dari KatalogPromosi
│   └── normalizer.py          # Rapikan data dan hitung flag harga
├── run_promo_monitor.py     # Entry point pipeline
└── requirements.txt
```

Workbook hasil pipeline berada di `data/processed/promo_products.xlsx`. Isinya hanya baris produk yang terbaca dari teks artikel, termasuk keterangan penawaran seperti “Beli 5” atau diskon yang dinyatakan sumber. Diskon dihitung dari harga hanya jika harga normal dan promo tersedia. File data mentah dan laporan run tersimpan lokal dan diabaikan Git.
