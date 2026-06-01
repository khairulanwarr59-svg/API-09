# API-09
Website API yang menghubungkan data finansial kripto dan saham.

## Demo Aplikasi
- `index.html` : halaman statis yang menampilkan harga aset kripto real-time menggunakan CoinGecko API.
- `style.css` : styling tampilan dashboard.

## Fitur
- Menampilkan harga kripto langsung dari CoinGecko.
- Menampilkan harga saham dari Alpha Vantage dengan input API key dan simbol saham.
- Refresh otomatis setiap 15 detik untuk data kripto.

## Cara Menggunakan
1. Buka `index.html` di browser.
2. Masukkan `API Key Alpha Vantage` dan `Simbol Saham` (misalnya `IBM,AAPL,MSFT`) lalu klik tombol.
3. Data kripto akan otomatis diperbarui setiap 15 detik.

## API yang digunakan
- CoinGecko API (Kripto): `https://api.coingecko.com/api/v3/coins/markets`
- Alpha Vantage (Saham): `https://www.alphavantage.co/query?function=GLOBAL_QUOTE`
