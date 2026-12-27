# Pustaka Hadits Indonesia 🕌

![React](https://img.shields.io/badge/Frontend-React-blue?style=for-the-badge&logo=react)
![TailwindCSS](https://img.shields.io/badge/Style-Tailwind-38bdf8?style=for-the-badge&logo=tailwindcss)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**Pustaka Hadits Indonesia** adalah ensiklopedia hadits digital berbasis web yang dirancang untuk memudahkan umat Muslim mencari, membaca, dan membagikan hadits shahih. Aplikasi ini dibangun dengan React.js dan membaca data dari file di repo ini, tanpa server database, serta menawarkan antarmuka yang modern, responsif, dan kaya fitur.

🔗 **Live Demo:** [Lihat Website](https://pustaka-hadits-indonesia.vercel.app/).

---

## ✨ Fitur Unggulan

### 📚 Koleksi 10 Kitab
Akses mudah ke 10 kitab hadits dengan filter instan:
* Shahih Bukhari & Muslim
* Sunan Abu Dawud, An-Nasa'i, Ibnu Majah
* Jami' At-Tirmidzi
* Muwatta Malik
* Musnad Ahmad, Sunan Ad-Darimi, dan Hadits Qudsi

### 🔍 Pencarian & Filter Cerdas
* **Real-time Search:** Cari hadits berdasarkan kata kunci (Indonesia/Arab) langsung di browser.
* **Nomor & Arab:** Cari dengan nomor (contoh: `Bukhari 203`) atau teks Arab tanpa harakat.

### 🛠️ Utilitas Pengguna
* **Copy & Share:** Salin teks hadits atau bagikan langsung ke media sosial via Web Share API.
* **Modal Baca:** Tampilan popup yang nyaman dan fokus untuk membaca detail hadits.
* **SEO Manager:** Meta tags otomatis untuk optimasi mesin pencari dan preview media sosial (Open Graph).

### 🎨 Antarmuka Modern
* **Desain Responsif:** Tampilan optimal di Desktop maupun Mobile.
* **Tipografi Islami:** Menggunakan font *Amiri* untuk teks Arab dan *Inter* untuk terjemahan.
* **Tema Emerald:** Palet warna hijau yang menyejukkan mata.

---

## 📌 Catatan Data

* Data ada di `data/<kitab>/<bagian>.json.gz`. Setiap file berisi 250 nomor berurutan: `1.json.gz` untuk nomor 1-250, `2.json.gz` untuk 251-500, dan seterusnya.
* Kolom: `n` (nomor), `arab`, `terjemah`, `derajat`, `sumber`, dan `ai` (1 jika terjemahannya dibantu AI).
* Untuk mengubah isi: buka dengan `gunzip 1.json.gz`, sunting `1.json`, lalu kompres lagi dengan `gzip -9 1.json`.
* Teks Arab di 7 kitab dicocokkan otomatis dengan terjemahannya; 132 hadits belum memiliki teks Arab yang sepadan.
* 1.009 terjemahan (termasuk seluruh Hadits Qudsi) dibuat dengan bantuan AI, ditandai di aplikasi, dan belum ditinjau ahli.
* 23 nomor (22 di Shahih Muslim, 1 di Muwatta Malik) kosong di sumber data.
* Derajat hanya dicantumkan untuk Bukhari, Muslim, dan Hadits Qudsi yang sumbernya menyebutkan.

---

## 🛠️ Teknologi

* **Frontend Library:** [React 18](https://reactjs.org/)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/)
* **Icons:** [Lucide React](https://lucide.dev/)
* **Data:** File JSON terkompresi di repo ini
* **Data Fetching:** Native Fetch API

---

## 🚀 Cara Menjalankan di Lokal

Ikuti langkah-langkah ini untuk menjalankan proyek di komputer Anda:

### 1. Clone Repository
```bash
git clone [https://github.com/azfaribn/pustaka-hadits-indonesia.git](https://github.com/azfaribn/pustaka-hadits-indonesia.git)
cd pustaka-hadits-indonesia
```

### 2. Jalankan Server Lokal
Aplikasi membaca file data, jadi harus dibuka lewat server, bukan klik dua kali `index.html`:
```bash
npx serve
```
