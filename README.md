# Coach Vinna

Personal training app for **Coach Vinna** at **https://coachvin.my.id**, powered by [XNK Coach](https://xnkcoach.id).

- `/`: coach panel (PIN login)
- `/klien/`: client portal (WhatsApp number login). Share this link with clients.

Since 13 Dec 2026 the data runs on the XNK Coach engine (Supabase). Since 16 Dec 2026 the site is served by Cloudflare
(Worker `xnkcoach-d-vinna`), built and deployed from the XNK repo with every XNK release, so it always runs the newest
app. The same app also opens at https://coach.xnkcoach.id/vinna/ (panel) and https://app.xnkcoach.id/vinna/klien/
(clients). No PINs or client data are stored in this repo.

This repo is an archive now: the old GitHub Pages build (`situs.yml`) is switched off and nothing here is deployed.

---

## Catatan teknis (Indonesia)

**Di mana situs dibuat sekarang**

| Mau mengubah | Caranya |
| --- | --- |
| Nama usaha, link engine | `apps-script/platform/app/coaches.json` di repo XNK (entri `vinna`, isian `domain: coachvin.my.id`). |
| Isi aplikasi | Kode XNK biasa; setiap rilis XNK (`xnkcoach.yml`) membangun dan memasang coachvin.my.id juga. |
| Domain / DNS | Zona `coachvin.my.id` ada di akun Cloudflare (nameserver Cloudflare, terdaftar di IDwebhost). Deploy XNK memasang `coachvin.my.id` dan `www` sendiri. |

`config.json` dan folder `custom/` di repo ini tidak dipakai lagi; disimpan hanya sebagai catatan.

**Login tetap.** Berkas di coachvin.my.id sama dengan situs lama (penyimpanan tanpa awalan), jadi coach dan klien yang
sudah masuk tidak perlu masuk ulang.

**Kalau ada masalah**

- **Halaman lama masih tampil**: tutup lalu buka lagi situsnya (salinan offline diperbarui di latar).
- **Situs tidak terbuka**: cek run terakhir workflow **xnkcoach** di repo XNK, langkah "Deploy own domains to Cloudflare".
