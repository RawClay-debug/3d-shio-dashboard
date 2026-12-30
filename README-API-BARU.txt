# 3D SHIO Dashboard — API terbaru

Tampilan halaman situs diambil dari proyek 3D SHIO. Logika session, captcha, login, dan pencarian kode round diganti dengan versi multi-site dari DASHBOARD HS.

## Halaman
- index.html — Overview asli 3D SHIO
- djarum4d.html — Djarum4D (site code: regc)
- tayo4d.html — Tayo4D (site code: tayo4d)
- bigo4d.html — Bigo4D (site code: bigo4d)
- ayutogel.html — AyuTogel (site code: ayutogel)

## Catatan penting
Frontend mengirim parameter `situs` ke endpoint:
`https://bknew.ithsgroup.com/cek_round`

Backend endpoint tersebut harus sudah menggunakan versi terbaru yang mendukung session/captcha/login dan pencarian round terpisah berdasarkan `situs` (`regc`, `tayo4d`, `bigo4d`, `ayutogel`). Source backend tidak ada di dua ZIP yang diberikan, sehingga koneksi live dan login tiap situs belum dapat diuji di sini.

## Upload
Ekstrak seluruh isi ZIP, lalu upload semua file dan aset ke folder website yang sama. Jangan upload HTML saja karena halaman memakai aset GIF/WEBP.
