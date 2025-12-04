# CI/CD Pipeline dengan Jenkins, Docker, dan GitLab

Proyek ini mengimplementasikan **pipeline CI/CD otomatis** menggunakan Jenkins, Docker, dan GitLab untuk frontend dan backend aplikasi. Pipeline ini dirancang agar setiap perubahan pada branch `main` dapat otomatis membangun, mengatur, dan menjalankan aplikasi secara terintegrasi.

---

## Struktur Repository

Repository ini terdiri dari beberapa komponen utama:

- **Nginx**  
  Berfungsi sebagai reverse proxy untuk mengarahkan traffic ke aplikasi frontend. Konfigurasi Nginx memastikan aplikasi dapat diakses melalui domain atau port yang telah ditentukan.

- **Jenkins**  
  Automation server untuk menjalankan pipeline CI/CD. Pipeline ini mencakup tahapan: checkout code, build Docker image, konfigurasi network, dan deployment aplikasi.

- **GitLab**  
  Source code repository untuk frontend dan backend. Setiap push atau merge request ke branch `main` akan memicu pipeline otomatis melalui webhook.

- **Docker Engine**  
  Digunakan untuk membangun Docker image dari frontend dan backend, serta menjalankan container aplikasi.

- **Docker Compose**  
  Mengatur multi-container environment, termasuk frontend, backend, database, dan Nginx, dalam satu file orkestrasi.

- **Ngrok**  
  Digunakan untuk membuka akses Jenkins secara aman ke internet sehingga webhook GitLab dapat memicu pipeline dari repository eksternal. Ngrok membuat URL publik yang bisa digunakan GitLab untuk memanggil Jenkins secara langsung, meskipun Jenkins berada di jaringan lokal.

---

## Alur Pipeline CI/CD

1. **Trigger Pipeline Otomatis**  
   - Pipeline berjalan otomatis saat merge ke branch `main`.
   - GitLab mengirim webhook ke Jenkins menggunakan URL publik Ngrok.

2. **Pull Source Code**  
   - Jenkins menarik (clone/pull) source code terbaru dari repository GitLab (frontend & backend).

3. **Build Docker Image**  
   - Jenkins membangun Docker image untuk frontend dan backend berdasarkan Dockerfile masing-masing.

4. **Konfigurasi Docker Network**  
   - Jenkins mengatur Docker network agar frontend dapat mengakses backend dengan mudah.

5. **Deployment dengan Docker Compose**  
   - Docker Compose menjalankan seluruh container: frontend, backend, database, dan Nginx.
   - Aplikasi dapat diakses melalui alamat yang sudah dikonfigurasi di Nginx.

---