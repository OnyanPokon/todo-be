# 🧠 TodoApp Backend – Technical Test (Full Stack Developer)

Halo Hiring Tim 👋,

Terima kasih atas kesempatan yang diberikan. Ini adalah repository backend untuk todo web-app yang saya kerjakan sebagai bagian dari technical test melamar posisi fullstack developer.

## ✨ Deskripsi Singkat

Project backend ini mencakup fitur:
- **Data Todo**
- **Manajemen kategori**

---

## ⚙️ Cara Instalasi & Menjalankan Backend

Ikuti langkah-langkah berikut untuk menjalankan project ini secara lokal:

1. **Clone repository ini** ke dalam direktori lokal:
   
   ```bash
   git clone https://github.com/OnyanPokon/todo-be.git
2. Buat database baru di MySQL dengan nama:
   
   ```bash
   todo
3. Salin file .env.example menjadi .env:
4. Install seluruh dependency Laravel:

   ```bash
   composer install
5. Generate app key Laravel (jika belum):
   
   ```bash
   php artisan key:generate
6. Migrasi dan seed database untuk mengisi data awal:
   
    ```bash
   php artisan migrate:fresh --seed
7. Jalankan project lokal:

   ```bash
   php artisan serve

