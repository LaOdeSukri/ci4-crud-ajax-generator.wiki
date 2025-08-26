
---

## 4. Buat Halaman `Cara-Generate-CRUD`

```markdown
# ⚡ Cara Generate CRUD

1. Buat file JSON schema tabel, contoh `pegawai.json`:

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
