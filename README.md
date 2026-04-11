# MikroTik Hotspot Login - Direct Trial Access 🚀

Template halaman login hotspot MikroTik yang modern, responsif, dan ringan. Didesain khusus untuk memberikan akses internet instan menggunakan fitur **Trial** dari MikroTik, sehingga pengunjung tidak perlu ribet memasukkan *username* dan *password*.

Dikembangkan dengan UI/UX modern (Glassmorphism), animasi interaktif, dan dukungan Dark/Light mode.

## ✨ Fitur Utama

- **One-Click Connect:** Akses internet langsung menggunakan sistem Trial MikroTik.
- **Modern UI/UX:** Desain *glassmorphism* dengan animasi grid dan partikel *background*.
- **Dark & Light Mode:** Dilengkapi tombol *toggle* tema yang responsif.
- **Interactive Audio:** Efek suara *click*, *success*, dan *error* saat pengguna berinteraksi.
- **Fully Responsive:** Tampilan rapi di semua ukuran layar (Mobile, Tablet, Desktop).
- **Daftar Harga Dinamis:** *Dropdown* interaktif untuk menampilkan paket internet/voucher.

## 📋 Persyaratan Sistem

1. Router MikroTik dengan fitur Hotspot yang sudah dikonfigurasi.
2. Fitur **Trial** wajib diaktifkan pada pengaturan **Hotspot Server Profile**.

## 🛠️ Cara Pemasangan

1. Unduh atau *clone* repositori ini.
2. Buka Winbox atau WebFig MikroTik Anda.
3. Masuk ke menu **Files**.
4. Cari folder hotspot direktori Anda (biasanya bernama `hotspot` atau `flash/hotspot`).
5. Hapus atau *backup* file `login.html` bawaan MikroTik.
6. *Upload* atau *Drag & Drop* file `login.html` dari repositori ini ke dalam folder hotspot tersebut.
7. Selesai! Coba sambungkan perangkat ke jaringan Hotspot Anda untuk melihat hasilnya.

## ⚙️ Konfigurasi & Kustomisasi

Anda bisa menyesuaikan template ini dengan mengedit file `login.html` menggunakan *text editor* (VS Code, Notepad++, dll):

- **Mengubah Nama Brand:** Cari baris `<h1>KONEKSI TANPA BATAS</h1>` dan `<h2>By Farhan Ale</h2>` lalu ubah sesuai nama usaha jaringan Anda.
- **Mengubah Kontak WhatsApp:** Cari teks `082129448933` dan ganti dengan nomor aktif Anda.
- **Mengedit Harga & Paket:** Cari bagian `<div class="dropdown-content" id="priceDropdown">` dan ubah teks seperti `Rp 3.000` atau `Paket 3 Jam` sesuai tarif yang Anda terapkan.

## ⚠️ Catatan Penting

- Jika fitur Trial di MikroTik **tidak diaktifkan** atau kuota/waktu Trial *user* sudah habis, halaman akan otomatis menampilkan pesan *error* berwarna merah yang mengatakan: "Maaf, fitur Trial saat ini sedang tidak aktif."
- Pastikan pengaturan `Trial Uptime Limit` dan `Trial Mac Limit` di MikroTik sudah diatur sesuai kebijakan jaringan Anda agar pengguna tidak bisa terus-terusan internetan gratis.

---
**Powered by Farhan Ale**
