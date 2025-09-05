

## Cara-Generate-CRUD
---

Buat file JSON schema tabel, contoh `pegawai.json`:

```json
{
  "table": "pegawai",
  "primaryKey": "id",
  "columns": [
    {"name": "id", "type": "int", "hidden": true},
    {"name": "nama", "type": "text", "label": "Nama", "col_md": 6},
    {"name": "jabatan", "type": "text", "label": "Jabatan", "col_md": 6},
    {"name": "photo", "type": "file", "label": "Foto", "accept": "image/*"}
  ]
}
---

# Struktur Project

Berikut folder utama CI4 Secure Auth System:

| Folder / File        | Keterangan                          |
|---------------------|------------------------------------|
| app/Controllers/     | Controller (Auth, Captcha, OTP)    |
| app/Models/          | Model (User, LoginAttempt, Role)   |
| app/Views/           | View (login.php, register.php, otp_verify.php) |
| app/Helpers/         | Helper tambahan (auth, mail, tfa) |
| app/Filters/         | Filter custom (CekLogin, CekRole, SecureHeaders) |
| public/assets/       | JS, CSS, gambar                     |
| writable/            | Logs, session                       |
| .env.example         | Template konfigurasi environment    |
| composer.json        | Dependency project                  |

**Visualisasi**
![Project Structure](images/project-structure.png)

