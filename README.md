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

* Data ada di `data/<kitab>/<bagian>.json.gz`. Setiap file memuat 250 nomor berurutan: `1.json.gz` untuk nomor 1-250, `2.json.gz` untuk 251-500, dan seterusnya.
* Kolom: `n` (nomor), `no` (nomor lain; di Shahih Muslim nomor Abdul Baqi), `arab`, `terjemah`, `derajat`, `sumber`, `ket` (keterangan), `ai` (1 jika terjemahannya dibuat AI), dan `tb` (1 jika sebagian terjemahannya dilengkapi AI).
* Untuk mengubah isi: buka dengan `gunzip 1.json.gz`, sunting `1.json`, lalu kompres lagi dengan `gzip -9 1.json`.
* Penomoran tujuh kitab (Bukhari, Muslim, Abu Dawud, Tirmidzi, Nasa'i, Ibnu Majah, Malik) mengikuti [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api).
* Nomor tanpa teks di sumber rujukan: Bukhari 8, Muslim 166, Tirmidzi 1, Nasa'i 56, Malik 21. Aplikasi menampilkan pesan untuk nomor ini.
* Nomor persis Nasa'i 3862-3871 belum dapat dipastikan dan diberi keterangan.
* 2.058 terjemahan dibuat AI dan 109 dilengkapi AI. Semuanya belum ditinjau ahli.
* 127 terjemahan sumber yang tidak sesuai dengan teks Arab sudah dikoreksi dan diberi keterangan. Terjemahan lain masih mungkin memuat kata yang kurang tepat; rujuk teks Arab atau ahlinya untuk keperluan penting.
* Derajat hanya dicantumkan jika sumbernya menyebutkan.

### Sumber
* [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api): penomoran, teks Arab, dan terjemahan
* [gadingnst/hadith-api](https://github.com/gadingnst/hadith-api): teks Arab dan terjemahan
* [Open-Hadith-Data](https://github.com/mhashim6/Open-Hadith-Data): teks Arab, lisensi [ODbL](https://opendatacommons.org/licenses/odbl/)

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
