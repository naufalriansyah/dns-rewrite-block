![License](https://img.shields.io/static/v1?label=License&message=MIT&color=blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

# dns-rewrite-block

Halaman peringatan (*block page*) kustom untuk menunjang fungsi **DNS Rewrite** pada DNS resolver lokal (seperti AdGuard Home / Pi-hole) yang mengutamakan keamanan dan kenyamanan jaringan keluarga.

## Demo & Preview

<img src="https://github.com/naufalriansyah/dns-rewrite-block/blob/main/d6c43dd8-3dcc-4f08-8c2a-8ebd8de5f9ee.gif" width="700" alt="DNS Rewrite Demo"/>

---

## 🎯 Purpose & Function

| Key Point | Description |
|---|---|
| **Family Security** | Memberikan notifikasi transparan bahwa akses ke situs tertentu dibatasi demi keamanan jaringan rumah. |
| **User Experience** | Menggantikan pesan error (*ERR_CONNECTION_REFUSED*) dengan antarmuka kustom yang ramah. |
| **Quick Action** | Menyediakan navigasi instan untuk kembali ke Google, salin domain, dan hitung mundur pengalihan. |

---

## ⚙️ How It Works

1. **DNS Filter Request**: Perangkat di rumah mengirim permintaan DNS ke DNS Resolver lokal (AdGuard Home / Pi-hole).
2. **DNS Rewrite Redirection**: Jika domain terdaftar di *blocklist*, DNS Rewrite mengarahkan domain ke IP Web Server lokal yang meng-host halaman ini.
3. **Serving Block Page**: Server menyajikan halaman `index.html` ini ke browser pengguna.

---

## 🛠️ Compatible DNS Resolvers

| Platform | Support | Status |
|---|---|---|
| AdGuard Home | Fully Supported | Tested |
| Pi-hole | Fully Supported | Tested |
| Technitium DNS | Supported | Untested |

---

## ✨ Features

- [x] Header status tegas berlatar merah (`Penjaga Jaringan Keluarga`).
- [x] Tampilan domain/IP yang dibatasi.
- [x] Tombol **Salin Domain** satu-klik.
- [x] Penghitung jeda pengalihan otomatis dengan tombol pause/resume.
- [x] Tombol navigasi **Kembali ke Google**.
- [x] Tombol **Laporkan ke Pengelola**.
- [x] Dropdown menu **Detail Teknis Blokir**.

---

## 👨‍💻 Credits & Special Thanks

- **Created & Maintained by**: [naufalriansyah](https://github.com/naufalriansyah)
- **Development**: AI-Assisted

---

## 📬 Contact & Support

- **GitHub**: [@naufalriansyah](https://github.com/naufalriansyah)
- **Support Me**: [Saweria](https://saweria.co/Naufaal)
