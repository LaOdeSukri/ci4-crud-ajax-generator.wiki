![alt](https://drive.google.com/file/d/1A7iXyaEpv-BruiXq_qvVeLbBb0AFeNgh/view?usp=drive_link)

# 📦 Instalasi

Clone repo:
```bash
git clone https://github.com/username/ci4-crud-ajax-generator.git
cd ci4-crud-ajax-generator

## Install dependencies:
composer install

## Copy .env:
cp env .env

## Atur database di .env:

database.default.hostname = localhost
database.default.database = ci4crud
database.default.username = root
database.default.password = 
database.default.DBDriver = MySQLi

## Jalankan server:
php spark serve

## Akses aplikasi di:
http://localhost:8080/