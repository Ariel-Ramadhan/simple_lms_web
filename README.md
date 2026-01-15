##Simple LMS Backend (Django Ninja + JWT + Redis)

Backend sistem Learning Management System (LMS) sederhana menggunakan Django, Django Ninja, JWT Authentication, RBAC, Redis Cache, dan Rate Limiting.
Project ini dijalankan menggunakan Docker Compose.

**Nama : Ariel Ramadhan Diva Aretha Putra Retnawan**
**NIM  : A11.2022.14297**

##Teknologi yang Digunakan
* Python 3.11
* Django
* Django Ninja
* PostgreSQL
* Redis
* JWT Authentication
* Docker & Docker Compose

##Pastikan software berikut sudah terinstall:
* Docker
* Docker Compose
* Git
cek versi dengan :
docker --version
docker compose version
git --version

##Cara Menjalankan
buka terminal :
docker compose up --build

##Buka Tampilan Web
http://localhost:8000/api/docs#/

##Menjalankan Gaji Migrasi Database
buka terminal baru :
docker compose exec web python manage.py migrate

##Buat SuperUser
docker compose exec web python manage.py createsuperuser

