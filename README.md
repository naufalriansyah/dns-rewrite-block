# dns-rewrite-block

Halaman web peringatan (*block page*) kustom untuk menunjang fungsi **DNS Rewrite** pada DNS resolver lokal (seperti AdGuard Home / Pi-hole) yang mengutamakan keamanan dan kenyamanan jaringan keluarga.

## 📱 Preview Demo

### Desktop View
<img src="https://github.com/naufalriansyah/dns-rewrite-block/blob/main/d6c43dd8-3dcc-4f08-8c2a-8ebd8de5f9ee.gif" width="900" alt="Desktop Preview"/>

### Mobile View
<img src="https://github.com/naufalriansyah/dns-rewrite-block/blob/main/ezgif-738d04e33258fd66.gif" width="350" alt="Mobile Preview"/>

---

## 🎯 Purpose & Function

| Key Point | Description |
| ----- | ----- |
| **Family Security** | Memberikan notifikasi transparan bahwa akses ke situs tertentu dibatasi demi keamanan jaringan rumah. |
| **User Experience** | Menggantikan pesan error bawaan (*ERR_CONNECTION_REFUSED*) dengan antarmuka kustom yang ramah dan informatif. |
| **Auto Redirect** | Menghitung mundur 10 detik sebelum mengalihkan pengguna secara otomatis ke halaman aman (Google). |
| **Quick Action** | Menyediakan navigasi instan untuk menyalin nama domain, menjeda hitungan pengalihan, atau melapor ke pengelola. |

---

## ⚙️ How It Works

1. **DNS Filter Request**: Perangkat di rumah mengirim permintaan akses domain ke DNS Resolver lokal (AdGuard Home / Pi-hole).
2. **DNS Rewrite Redirection**: Jika domain terdaftar di aturan pemblokiran (*blocklist*), DNS Rewrite mengarahkan lalu lintas ke IP Web Server lokal yang meng-host halaman ini.
3. **Serving Block Page**: Server menyajikan halaman `index.html` ini ke browser pengguna lengkap dengan detail domain yang dibatasi dan hitung mundur pengalihan.

---

## 🛠️ Compatible DNS Resolvers

| Platform | Support | Status |
| ----- | ----- | ----- |
| AdGuard Home | Fully Supported | Tested |
| Pi-hole | Fully Supported | Tested |
| Technitium DNS | Supported | Untested |

---

## ✨ Features

- [x] Header status tegas berlatar merah (`Penjaga Jaringan Keluarga`).
- [x] Deteksi & tampilan otomatis domain/IP yang dibatasi.
- [x] Tombol **Salin Domain** satu-klik dengan fallback clipboard.
- [x] **Pengalihan Otomatis 10 Detik** ke Google dengan indikator *progress bar*.
- [x] Tombol **Jeda / Lanjutkan Hitungan** untuk menghentikan pengalihan sementara.
- [x] Tombol **Kembali ke Google** & **Laporkan ke Pengelola**.
- [x] Dropdown accordion **Detail Teknis Blokir** (Kebijakan, Pengelola, Waktu Tercatat, Tujuan Aman).
- [x] Dukungan fallback `<noscript>` jika JavaScript dinonaktifkan di browser.
- [x] Desain responsif (*Mobile First Stack* hingga *Asymmetric Desktop Layout*).

---

## 👨‍💻 Credits & Special Thanks

* **Created & Maintained by**: [naufalriansyah](https://github.com/naufalriansyah)
* **Development**: AI-Assisted

---

## 📬 Contact

* **GitHub**: [@naufalriansyah](https://github.com/naufalriansyah)
