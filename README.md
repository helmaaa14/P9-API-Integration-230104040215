# P9-API-Integration-230104040222

**Praktikum #9 - Web Service Engineering** Integrasi API Eksternal dengan Arsitektur Modular pada Node.js.

## Deskripsi
Proyek ini adalah backend service berbasis Node.js yang menerapkan arsitektur modular (pemisahan routes, controllers, services). Layanan ini mengintegrasikan dua API eksternal publik:
1.  **REST Countries**: Untuk data negara.
2.  **OpenWeatherMap**: Untuk data cuaca realtime.

Fitur utama meliputi *caching* (untuk performa), *logging*, error handling terpusat, dan dokumentasi API interaktif menggunakan Swagger.

## Teknologi yang Digunakan
Sesuai modul praktikum, proyek ini dibangun menggunakan:
* **Node.js** - Runtime environment.
* **Express.js** - Web framework.
* **Axios** - HTTP Client untuk memanggil API eksternal.
* **Node-Cache** - In-memory caching untuk mengurangi latensi request.
* **Morgan** - HTTP request logger.
* **Swagger UI Express** - Dokumentasi API.
* **Dotenv** - Manajemen variabel lingkungan (Environment Variables).

## Cara Menjalankan (Installation & Setup)

### 1. Prasyarat
Pastikan **Node.js** sudah terinstall di komputer Anda[cite: 22].

### 2. Instalasi Dependensi
Jalankan perintah berikut di terminal untuk mengunduh semua library yang dibutuhkan:
* npm init -y
* npm install express axios morgan node-cache swagger-ui-express
* npm install dotenv

### 3. Konfigurasi Environment (.env)
Buat file .env di direktori utama dan isi konfigurasi berikut. Pastikan Anda memiliki API Key dari OpenWeatherMap:

PORT=3000
OWM_API_KEY=masukkan_api_key_openweathermap_anda_disini

* Catatan: Jika API Key baru dibuat, tunggu 10-60 menit hingga aktif sepenuhnya agar tidak terjadi error 401.

### 4. Jalankan Server
Jalankan server dalam mode development:

npm start

* Server akan berjalan di http://localhost:3000.

## API Endpoints
Berikut adalah daftar endpoint yang tersedia untuk diuji:

## Dokumentasi Swagger
Dokumentasi lengkap dan fitur "Try it out" tersedia di: 👉 http://localhost:3000/docs

## Struktur Proyek (Modular)
Struktur direktori disusun untuk memisahkan tanggung jawab (Separation of Concerns):

P9-API-Integration-230104040222/
├── src/
│   ├── controllers/   # Logika penanganan request & response
│   ├── services/      # Logika bisnis & panggilan API eksternal (Axios)
│   ├── routes/        # Definisi jalur URL endpoint
│   ├── middleware/    # Error handling & 404 handler
│   ├── utils/         # Konfigurasi Cache & Axios Instance
│   └── docs/          # Konfigurasi OpenAPI/Swagger
├── .env               # Variabel sensitif (API Key)
├── server.js          # Entry point aplikasi
└── package.json       # Manajemen dependensi

### Fitur Tambahan
* Caching: Respons disimpan sementara (TTL 60-300 detik). Request kedua ke data yang sama akan jauh lebih cepat karena tidak menghubungi API eksternal lagi.
* Error Handling: Respons error JSON yang rapi dan konsisten .

**Tips Tambahan:**
Karena ini tugas kuliah, bagian "Struktur Proyek" dan "Teknologi" di atas sangat bagus untuk disertakan karena menunjukkan bahwa kamu memahami poin penilaian utama yaitu "Struktur modular tepat".