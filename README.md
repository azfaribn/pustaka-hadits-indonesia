# Pustaka Hadits Indonesia 🕌

![React](https://img.shields.io/badge/Frontend-React-blue?style=for-the-badge&logo=react)
![TailwindCSS](https://img.shields.io/badge/Style-Tailwind-38bdf8?style=for-the-badge&logo=tailwindcss)
![Supabase](https://img.shields.io/badge/Backend-Supabase-emerald?style=for-the-badge&logo=supabase)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**Pustaka Hadits Indonesia** adalah ensiklopedia hadits digital berbasis web yang dirancang untuk memudahkan umat Muslim mencari, membaca, dan membagikan hadits shahih. Aplikasi ini dibangun dengan React.js dan terhubung langsung ke database cloud Supabase, menawarkan antarmuka yang modern, responsif, dan kaya fitur.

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
* **Real-time Search:** Cari hadits berdasarkan kata kunci (Indonesia/Arab) langsung ke database server-side.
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

* Teks Arab di 7 kitab dicocokkan otomatis dengan terjemahannya; pasangan yang meragukan dikosongkan.
* Terjemahan Hadits Qudsi dibuat dengan bantuan AI dan belum ditinjau ahli.
* Derajat hanya dicantumkan untuk Bukhari, Muslim, dan Hadits Qudsi yang sumbernya menyebutkan.
* Skrip pembuat tabel ada di `database/hadits_rapi.sql`.

---

## 🛠️ Teknologi

* **Frontend Library:** [React 18](https://reactjs.org/)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/)
* **Icons:** [Lucide React](https://lucide.dev/)
* **Backend / Database:** [Supabase](https://supabase.com/) (PostgreSQL via REST API)
* **Data Fetching:** Native Fetch API

---

## 🚀 Cara Menjalankan di Lokal

Ikuti langkah-langkah ini untuk menjalankan proyek di komputer Anda:

### 1. Clone Repository
```bash
git clone [https://github.com/azfaribn/pustaka-hadits-indonesia.git](https://github.com/azfaribn/pustaka-hadits-indonesia.git)
cd pustaka-hadits-indonesia
