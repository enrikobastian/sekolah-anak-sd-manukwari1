# FLOP Belanja - Live Log

> Update terakhir: **2026-12-18 18:52:41** WIB

## Ringkasan

```
Total Wallet   : 1,000
Claim sukses   : 2 wallet
Spend sukses   : 0 wallet
FLOP masuk     : 10.00 FLOP  (grant faucet)
FLOP keluar    : 0.00 FLOP  (bayar miner)
Selisih        : 10.00 FLOP
Progress claim : [░░░░░░░░░░░░░░░░░░░░░] 0.2%
Hari ini (2026-12-18) : OK=2  Gagal=1
Total aksi     : 3 baris log
```

## Cara kerja

```
ST1/ST3 (saldo kurang) -> CLAIM  (grant pertama 1 FLOP,
                           berikutnya 2x belanja, min 10 FLOP)
ST2 PUNYA (saldo cukup) -> SPEND  (bayar miner, fee <= 50x)
syarat claim berikut    -> 0.425 FLOP pembayaran sudah settle
```

## Semua Aksi (3 baris)

| No | Waktu | Nama | Alamat | Aksi | Hasil | FLOP | Tier | Durasi |
|---:|:---|:---|:---|:---:|:---:|---:|:---:|:---:|
| 1 | 2026-12-18 18:44:29 | `abadieko` | `5CuzmE5VK1...L3Vqf2` | CLAIM | OK | 5 | T0 | 3m59s |
| 2 | 2026-12-18 18:36:44 | `aaron90kingfisher` | `5Ek3sveuda...RX1mrY` | CLAIM | OK | 5 | - | 2m8s |
| 3 | 2026-12-18 18:22:05 | `aaron90kingfisher` | `5Ek3sveuda...RX1mrY` | CLAIM | DAILY CAP FAUCET PENUH | 0 | T0 | 0m12s |
