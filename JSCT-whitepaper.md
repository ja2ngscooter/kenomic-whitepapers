# Jajang Scooter ($JSCT) — Whitepaper

**Versi 1.0 — 16 Desember 2026**
**Status: eksperimen testnet di Kenomic (Arbitrum Sepolia). Bukan penawaran investasi.**

## Ringkasan

Jajang Scooter ($JSCT) menguji model presale untuk klub touring skuter. Touring bersama butuh iuran: bensin, penginapan, konsumsi, dan dana darurat di jalan. Biasanya iuran dikumpulkan manual oleh satu orang dan dicatat di spreadsheet. $JSCT membayangkan alternatif yang transparan — peserta menyetor di awal lewat mekanisme presale, semua tercatat on-chain — dan menguji mekanismenya di testnet Kenomic dengan aset mock, jauh sebelum ada uang sungguhan yang terlibat.

## Masalah yang diamati

Pengelolaan iuran komunitas kecil rawan salah catat dan rawan curiga, bukan karena orangnya jahat, tetapi karena catatannya tidak bisa dilihat semua peserta secara real time. Mekanisme presale on-chain menawarkan catatan yang terbuka: siapa menyetor, berapa, dan kapan. Namun presale juga punya risiko sendiri, misalnya peserta awal yang hanya ikut untuk menjual cepat. $JSCT ada untuk mempelajari kedua sisi itu di lingkungan testnet yang aman.

## Konsep dan mekanisme

$JSCT diluncurkan lewat presale Kenomic di Arbitrum Sepolia dengan base asset K2USD (mock). Parameter presale yang dipakai: harga minimum 0,005, harga maksimum 0,01, alokasi presale 20% dari supply, durasi 7 hari, dengan ketentuan lockup dan vesting mengikuti konfigurasi launch yang tercatat di halaman token. Dalam skenario klub touring, setoran presale dibaca sebagai iuran peserta, dan alokasi yang terkunci dibaca sebagai dana kegiatan yang tidak bisa ditarik sepihak. Ini pemetaan konsep untuk pengujian, bukan layanan keuangan sungguhan.

## Spesifikasi

| Item | Nilai |
|---|---|
| Nama / simbol | Jajang Scooter / $JSCT |
| Jaringan | Arbitrum Sepolia (testnet) |
| Tipe launch | Presale |
| Base asset | K2USD (mock testnet) |
| Supply maksimum | 1.000.000.000 |
| Harga presale | 0,005 – 0,01 |
| Alokasi presale | 20% supply |
| Durasi presale | 7 hari |
| Alamat token | `0x02b3dd27e07be51ec95e679e77633df6be038b3f` |
| Halaman token | https://app.kenomic.ai/tokens/379080 |

## Rencana pengujian

Pengujian fokus pada tiga hal: apakah parameter harga bertingkat (0,005 ke 0,01) terasa adil bagi peserta yang datang di waktu berbeda, apakah alokasi 20% cukup untuk skenario iuran kelompok kecil, dan bagaimana lockup memengaruhi perilaku peserta selama masa presale. Temuan dicatat untuk dibandingkan dengan dua token presale lain yang diluncurkan di hari yang sama dengan tema berbeda.

## Risiko dan penafian

$JSCT adalah token testnet dengan aset mock tanpa nilai pasar. Tidak ada touring, iuran, pengembalian dana, airdrop, atau konversi mainnet yang dijanjikan. Mekanisme presale di platform uji dapat berubah. Jangan mengirim dana asli ke alamat testnet ini.
