# Imut Scooter ($IMTS) — Whitepaper

**Versi 1.0 — 16 Desember 2026**
**Status: eksperimen testnet di Kenomic (Arbitrum Sepolia). Bukan penawaran investasi.**

## Ringkasan

Imut Scooter ($IMTS) adalah eksperimen token koleksi digital bertema skuter lucu. Budaya skuter penuh dengan stiker, emblem, dan modifikasi kecil yang menunjukkan identitas pemiliknya. $IMTS bertanya: kalau identitas itu dipindah ke token testnet, apakah orang memperlakukannya seperti koleksi — dibeli sedikit, disimpan, dipamerkan — atau tetap seperti token dagang biasa yang cepat dijual lagi? Jawabannya dicari lewat data transaksi bonding curve, bukan lewat klaim pemasaran.

## Masalah yang diamati

Koleksi digital sering gagal karena dibuat rumit: minting bertahap, rarity yang membingungkan, dan janji utilitas yang tidak pernah datang. Sementara itu, kesenangan mengoleksi stiker skuter justru datang dari kesederhanaannya. $IMTS menguji pendekatan paling polos: satu token fungible di bonding curve, tema yang jelas, tanpa rarity, tanpa janji utilitas, lalu lihat apakah kesederhanaan itu sendiri cukup menarik partisipasi di testnet.

## Konsep dan mekanisme

$IMTS berjalan di bonding curve Kenomic dengan base asset K2USD (mock) di Arbitrum Sepolia. Pembelian dan penjualan mengikuti kurva kontrak secara transparan. Dalam kerangka eksperimen ini, saldo $IMTS dibaca sebagai "koleksi" pemiliknya: jumlah kecil yang ditahan lama dianggap perilaku kolektor, sedangkan perputaran cepat dianggap perilaku trader. Tidak ada fitur staking, burn, atau reward yang diaktifkan pada peluncuran awal, agar sinyal perilakunya bersih.

## Spesifikasi

| Item | Nilai |
|---|---|
| Nama / simbol | Imut Scooter / $IMTS |
| Jaringan | Arbitrum Sepolia (testnet) |
| Tipe launch | Bonding curve |
| Base asset | K2USD (mock testnet) |
| Supply maksimum | 1.000.000.000 |
| Harga awal desain | 0,01 |
| Alamat token | `0x98ab044ce27cb2b6d1b649edcb3729db99cdb4ae` |
| Halaman token | https://app.kenomic.ai/tokens/379193 |

## Rencana pengujian

Fase pertama mencatat distribusi saldo awal: berapa dompet yang membeli, dan seberapa merata jumlahnya. Fase kedua membandingkan pola tahan-versus-jual $IMTS dengan token bertema balap dan token komunitas yang diluncurkan pada hari yang sama. Fase ketiga menyimpulkan apakah tema koleksi mengubah perilaku, atau apakah semua token testnet berperilaku sama terlepas dari temanya. Hasil negatif pun dicatat sebagai temuan.

## Risiko dan penafian

$IMTS adalah token testnet dengan aset mock yang tidak bernilai pasar. Tidak ada koleksi fisik, NFT, airdrop, atau konversi ke mainnet yang dijanjikan. Kenomic masih dalam tahap pengujian dan datanya dapat berubah atau direset. Jangan mengirim dana asli ke alamat testnet ini.
