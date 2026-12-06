# Forkumindra

**Forkumindra (Forum Komunikasi Mahasiswa Unindra)** adalah forum daring bagi mahasiswa Universitas Indraprasta PGRI untuk berbagi informasi, bertanya, dan berdiskusi.

🌐 **Situs:** [https://forkumindra.web.id/](https://forkumindra.web.id/)

## Tentang proyek

Forkumindra dibuat sebagai **tugas mata kuliah Pemrograman**. Sesuai ketentuan tugas, antarmuka dan logika sisi pengguna dibuat menggunakan **HTML5, CSS, dan JavaScript**, tanpa framework frontend seperti React atau Vue. Struktur, styling, dan JavaScript aplikasi dikemas dalam satu halaman, `index.html`.

Untuk menyimpan akun dan data forum, aplikasi terhubung ke layanan backend **Supabase** menggunakan Supabase JavaScript SDK. SDK tersebut menjadi penghubung dari JavaScript ke database dan layanan backend; bukan framework yang digunakan untuk membangun antarmuka.

Tujuan proyek ini adalah menyediakan satu tempat bagi mahasiswa untuk menemukan diskusi kampus, berbagi pengetahuan, dan berinteraksi.

## Fitur utama

- **Diskusi berdasarkan kategori:** buat, cari, dan jelajahi postingan bertopik Akademik, Teknologi, Karier, Tutorial, Umum, dan kategori lainnya.
- **Interaksi forum:** beri suka, tulis komentar, bagikan ulang, dan salin tautan langsung ke postingan.
- **Media:** tambahkan gambar atau video dan lihat pratinjau media yang didukung.
- **Akun dan profil:** daftar, masuk, mengelola profil, dan mencari pengguna.
- **Fitur komunitas:** tambahkan teman, bertukar pesan langsung, dan menerima pemberitahuan aktivitas.
- **Tampilan responsif:** dapat digunakan melalui desktop, tablet, maupun ponsel, dengan tema terang dan gelap.

## Cara kerja

1. Browser memuat halaman `index.html`, lalu menampilkan antarmuka yang dibentuk dengan HTML5 dan CSS.
2. JavaScript mengatur interaksi, seperti navigasi kategori, pencarian, autentikasi, formulir postingan, komentar, dan tema.
3. Saat diperlukan, JavaScript berkomunikasi dengan Supabase untuk membaca atau menyimpan data akun dan forum.
4. Data yang diterima ditampilkan sebagai postingan, komentar, profil, notifikasi, atau pesan. Tautan berbagi dapat membuka postingan tertentu.

## Teknologi

- **HTML5** — menyusun struktur dan konten halaman.
- **CSS** — mengatur tata letak, responsivitas, warna, tema, dan animasi.
- **JavaScript** — menangani interaksi dan logika aplikasi di browser.
- **Supabase** — menyediakan database dan layanan backend untuk data forum.
- **Supabase JavaScript SDK v2** — menghubungkan JavaScript aplikasi dengan Supabase.
- **Google Fonts (Plus Jakarta Sans)** — menyediakan jenis huruf yang digunakan pada antarmuka.
