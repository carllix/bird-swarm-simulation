# Leader–Follower

Simulasi berbasis agen tentang bagaimana burung menyesuaikan arah terbang setelah mengamati pemimpin terdekat. Pemimpin bergerak sendiri, lalu pengikut mencatat arah pemimpin setiap tick dan memakai catatan itu setelah jeda 6–18 tick. Warna pengikut menunjukkan pemimpin yang sedang diamati.

| File | Isi |
| --- | --- |
| [leader-followers.nlogox](leader-followers.nlogox) | Model tampak samping 2D. Pengikut menyesuaikan arah terbangnya. |
| [leader-followers.nlogox3d](leader-followers.nlogox3d) | Model 3D. Pengikut menyesuaikan arah mendatar dan sudut naik atau turun. |
| [docs/main.pdf](docs/main.pdf) | Laporan proyek dalam bahasa Indonesia. Sumber LaTeX ada di [docs/main.tex](docs/main.tex). |
| [experiments/tracking-delay.csv](experiments/tracking-delay.csv) | Selisih arah rata-rata dengan dan tanpa jeda, untuk lima seed pada model 2D. |
| [experiments/validation.csv](experiments/validation.csv) | Hasil pemeriksaan enam run dengan 100 burung dan beberapa jumlah pemimpin. |

## Menjalankan simulasi

1. Buka file `.nlogox` di **NetLogo 7.0.4** atau file `.nlogox3d` di **NetLogo 3D 7.0.4**.
2. Pilih `population` untuk jumlah total burung dan `leader-count` untuk jumlah pemimpin. Coba 100 burung dengan dua pemimpin agar perubahan warna mudah diamati.
3. Klik **setup**, lalu **go**. Klik **go** lagi untuk jeda. Gunakan **setup** lagi setelah mengganti jumlah burung atau pemimpin.

## Membaca kode

Mulai dari `go` untuk melihat urutan gerak pemimpin dan pengikut. `choose-leader` memilih pemimpin terdekat, lalu `respond-to-bearing` menyimpan arah dan membatasi besar koreksi. `fly` menjalankan gerakan serta menangani batas dunia.

Pengikut menyesuaikan arah terbang. Jarak dipakai untuk memilih pemimpin, sehingga pengikut dapat terbang sejajar tanpa mendekati posisi pemimpin. Ketika warnanya berganti, pengamatan dari pemimpin sebelumnya masih bisa tersimpan dalam antrean.

## Mengulang percobaan jeda

Jalankan kedua konfigurasi BehaviorSpace berikut dari folder ini. Pakai path ke `netlogo-headless.sh` di instalasi NetLogo 7.0.4 jika perintah itu belum ada di PATH.

```sh
netlogo-headless.sh --model leader-followers.nlogox --setup-file experiments/built-in-delay.xml --table /tmp/built-in-delay.csv
netlogo-headless.sh --model leader-followers.nlogox --setup-file experiments/zero-delay.xml --table /tmp/zero-delay.csv
```

Pada tiap run, ambil rata-rata kolom selisih sudut dari tick 101–500. Nomor run 1–5 sesuai dengan seed 42–46. Ringkasan per seed ada di [tracking-delay.csv](experiments/tracking-delay.csv).

## Membuat PDF

Jalankan `latexmk -pdf -cd docs/main.tex` dari folder ini.
