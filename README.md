# Latihan Mandiri Pertemuan 23–24–25: CRUD Full Stack (Mahasiswa & Prodi)

Repository ini berisi hasil pengerjaan Latihan Penugasan Mandiri Pertemuan 23–24–25: fitur Edit dan Hapus pada modul Mahasiswa serta CRUD lengkap pada modul Prodi.

## Identitas Diri
- Nama: Darren Ariyo JT
- NIM: 2428240018

## Stack yang Dipilih
- Frontend: React (Vite), `react-router-dom`, dan Axios
- Backend: Node.js, Express.js, JWT (`jsonwebtoken`), dan MongoDB Atlas (`mongoose`)

## Langkah Menjalankan Project
1. Salin atau clone repository ke perangkat lokal.
2. Di `backend/`, salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dan ganti `JWT_SECRET` dengan string acak yang rahasia.
3. Dari folder `backend/`, jalankan `npm install`, lalu `npm start`.
4. Di `frontend/react/`, salin `.env.example` menjadi `.env`. Sesuaikan `VITE_API_BASE_URL` jika backend tidak berjalan di `http://localhost:3000`.
5. Dari folder `frontend/react/`, jalankan `npm install`, lalu `npm run dev`. Buka alamat yang ditampilkan Vite.
6. Pengunjung dapat melihat data, tetapi perlu login untuk menambah, mengubah, atau menghapus data Mahasiswa dan Prodi.
7. Buat akun terlebih dahulu dengan `POST /auth/register` (misalnya melalui Postman), lalu login menggunakan akun tersebut.

## Pengujian API

Import `backend/Postman/Latihan Mandiri 23-25 - CRUD Prodi.postman_collection.json` ke Postman. Setelah membuat akun dan mengisi username/password pada collection variables, jalankan request secara berurutan; request Login menyimpan token dan request tambah Prodi menyimpan ID untuk skenario berikutnya.