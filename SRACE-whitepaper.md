# Scooter Racing ($SRACE) — Whitepaper

**Versi 1.0 — 16 Desember 2026**
**Status: eksperimen testnet di Kenomic (Arbitrum Sepolia). Bukan penawaran investasi.**

## Ringkasan

Scooter Racing ($SRACE) menguji gagasan musim balap skuter versi digital: kompetisi berkala di mana setiap musim punya penanda partisipasinya sendiri. Token presale dipakai sebagai tiket musim — masuk sebelum musim dimulai, tercatat terbuka, dan terikat lockup selama musim berjalan. Seluruhnya diuji di testnet Kenomic dengan aset mock, sebagai bahan belajar tentang desain kompetisi komunitas, bukan sebagai produk balap sungguhan.

## Masalah yang diamati

Kompetisi komunitas, baik balap sungguhan maupun gim, punya masalah yang sama: pendaftaran manual, catatan peserta yang tersebar, dan sulit membuktikan siapa ikut musim yang mana ketika musim berikutnya dimulai. Token per musim yang tercatat on-chain bisa menjadi arsip partisipasi yang rapi. Tetapi desainnya harus diuji: apakah lockup membuat peserta bertahan, atau justru membuat orang enggan masuk sejak awal?

## Konsep dan mekanisme

$SRACE diluncurkan lewat presale Kenomic di Arbitrum Sepolia dengan base asset K2USD (mock), memakai template gaming. Parameter presale: harga minimum 0,005, harga maksimum 0,01, alokasi presale 20% dari supply, durasi 7 hari, dengan lockup dan vesting mengikuti konfigurasi launch yang tercatat di halaman token. Dalam pemetaan konsep ini, presale adalah jendela pendaftaran musim, harga bertingkat memberi keuntungan kecil bagi pendaftar awal, dan lockup menjaga peserta tetap terikat sampai musim selesai. Tidak ada balapan, hadiah, atau layanan apa pun yang dijanjikan.

## Spesifikasi

| Item | Nilai |
|---|---|
| Nama / simbol | Scooter Racing / $SRACE |
| Jaringan | Arbitrum Sepolia (testnet) |
| Tipe launch | Presale (template gaming) |
| Base asset | K2USD (mock testnet) |
| Supply maksimum | 1.000.000.000 |
| Harga presale | 0,005 – 0,01 |
| Alokasi presale | 20% supply |
| Durasi presale | 7 hari |
| Alamat token | `0x46cea35dd4e4a88d1ad2ef07d634a248ccbfbec1` |
| Halaman token | https://app.kenomic.ai/tokens/381733 |

## Rencana pengujian

Pengujian berjalan tiga tahap. Pertama, mencatat pola masuk presale dan membandingkannya dengan token presale gim lain di hari yang sama. Kedua, mensimulasikan pergantian musim: token musim ini diarsipkan sebagai bukti partisipasi, lalu dinilai apakah arsip itu mudah diverifikasi pihak ketiga hanya dari data publik. Ketiga, mengevaluasi apakah parameter lockup dan alokasi 20% terasa pas, terlalu ketat, atau terlalu longgar untuk skala komunitas kecil.

## Risiko dan penafian

$SRACE adalah token testnet dengan aset mock tanpa nilai pasar. Tidak ada balapan, tiket, hadiah, airdrop, atau konversi mainnet yang dijanjikan. Kenomic masih dalam tahap pengujian; aturan dan data dapat berubah. Jangan mengirim dana asli ke alamat testnet ini.
