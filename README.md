# Identitas

**Nama** : Revaldi Enzha Agviandry P.  
**NIM** : H1D024094  
**Shift Awal** : I  
**Shift Baru** : H  

# Pertemuan 4

## Screenshots Pertemuan 4

| registrasi | login | list-produk |
|---|---|---|
| ![](screenshots/registrasi.png) | ![](screenshots/login-pert4.png) | ![](screenshots/list-produk.png) |

| form-tambah | detail | form-ubah |
|---|---|---|
| ![](screenshots/form-tambah.png) | ![](screenshots/detail-produk.png) | ![](screenshots/form-ubah.png) |

## Backend
**Database `toko_api`:** tabel `member`, `member_token`, `produk`
(lihat `toko-api/toko_api.sql`).

| Endpoint | Method | Fungsi |
|---|---|---|
| `/registrasi` | POST | Registrasi member |
| `/login` | POST | Login, mengembalikan token |
| `/produk` | GET | List produk |
| `/produk` | POST | Tambah produk |
| `/produk/{id}` | GET | Detail produk |
| `/produk/{id}/update` | POST | Ubah produk |
| `/produk/{id}` | DELETE | Hapus produk |

Format response seragam: `{ "code": int, "status": bool, "data": ... }`
(dibuat oleh `RestfulController::responseHasil`). Password disimpan dalam
bentuk hash (`password_hash`).

Base URL lokal: `http://localhost/toko-api/public`


| api registrasi | api login | api create |
|---|---|---|
| ![](screenshots/api-registrasi.png) | ![](screenshots/api-login.png) | ![](screenshots/api-create.png) |

| api list produk | api detail | api update |
|---|---|---|
| ![](screenshots/api-list-produk.png) | ![](screenshots/api-detail.png) | ![](screenshots/api-update.png) |

| api delete |
|---|
| ![](screenshots/api-delete.png) |

# Pertemuan 5
## Screenshots Pertemuan 5

| registrasi | login | login berhasil (list produk) | login gagal |
|---|---|---|---|
| ![](screenshots/registrasi-pert5.png) | ![](screenshots/hal-login.png) | ![](screenshots/list-pert5.png) | ![](screenshots/login-gagal-pert5.png) |

| form-tambah | list bertambah | detail |
|---|---|---|
| ![](screenshots/form-tambah-pert5.png) | ![](screenshots/list-bertambah.png) | ![](screenshots/detail-pert5.png) |

| ubah | hapus |
|---|---|
| ![](screenshots/ubah.png) | ![](screenshots/hapus.png) |