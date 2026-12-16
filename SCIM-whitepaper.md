# Scooter Imut ($SCIM) — Whitepaper

**Versi 1.0 — 16 Desember 2026**
**Status: eksperimen testnet di Kenomic (Arbitrum Sepolia). Bukan penawaran investasi.**

## Ringkasan

Scooter Imut ($SCIM) menguji satu gagasan sederhana: bisakah token testnet dipakai sebagai buku catatan perawatan skuter yang menyenangkan? Pemilik skuter sering lupa kapan terakhir ganti oli, servis CVT, atau ganti ban. $SCIM membayangkan komunitas di mana catatan perawatan dan kegiatan riding bersama diberi tanda pengenal on-chain, lalu token menjadi penanda keanggotaan komunitas yang rajin merawat kendaraannya — semua diuji dulu di testnet sebelum ada yang berpikir soal dunia nyata.

## Masalah yang diamati

Catatan perawatan kendaraan pribadi biasanya tersebar di stiker bengkel, nota kertas, dan ingatan. Saat skuter dijual, riwayat itu hilang. Di sisi lain, komunitas skuter sudah punya budaya kopdar dan touring, tetapi tidak punya cara ringan untuk mengapresiasi anggota yang rajin merawat motor dan membantu anggota lain. $SCIM mengeksplorasi apakah token bonding curve bisa menjadi lapisan apresiasi itu tanpa perlu aplikasi rumit.

## Konsep dan mekanisme

$SCIM diluncurkan di bonding curve Kenomic dengan base asset K2USD (mock) di Arbitrum Sepolia. Dalam skenario uji ini, memegang $SCIM adalah penanda partisipasi komunitas, bukan hak atas layanan bengkel atau diskon apa pun. Mekanisme yang diamati murni perilaku kurva: bagaimana harga bereaksi terhadap pembelian kecil yang berulang, dan apakah pola itu berbeda dari token yang dibeli sekali dalam jumlah besar. Tidak ada staking, burn, atau janji imbal hasil yang diaktifkan.

## Spesifikasi

| Item | Nilai |
|---|---|
| Nama / simbol | Scooter Imut / $SCIM |
| Jaringan | Arbitrum Sepolia (testnet) |
| Tipe launch | Bonding curve |
| Base asset | K2USD (mock testnet) |
| Supply maksimum | 1.000.000.000 |
| Harga awal desain | 0,01 |
| Alamat token | `0xe30caa731c9a54b8c35f2a2d1ae9c043d2e029ba` |
| Halaman token | https://app.kenomic.ai/tokens/379071 |

## Rencana pengujian

Pengujian dilakukan dalam tiga langkah. Pertama, mengamati transaksi awal di kurva selama beberapa hari testnet. Kedua, mensimulasikan skenario "catatan perawatan" secara manual: setiap kegiatan komunitas yang dicatat di luar chain dipasangkan dengan transaksi kecil, lalu dilihat apakah pola transaksinya terbaca sebagai riwayat yang masuk akal. Ketiga, mengevaluasi apakah konsep ini layak diteruskan sebagai proyek komunitas sungguhan atau cukup berhenti sebagai eksperimen testnet.

## Risiko dan penafian

$SCIM adalah token testnet dengan aset mock tanpa nilai pasar. Tidak ada layanan perawatan, diskon, airdrop, atau konversi mainnet yang dijanjikan. Platform Kenomic masih dalam tahap uji; aturan dan data dapat berubah. Jangan mengirim dana asli ke alamat testnet ini.
