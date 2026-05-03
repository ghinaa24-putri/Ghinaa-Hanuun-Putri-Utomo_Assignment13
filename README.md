# Dokumentasi CRUD dengan localStorage

## Fitur yang Telah Diimplementasikan

### 1. CREATE (Tambah Data)

- Mengambil data dari input form (title & description)
- Membuat object baru dengan ID otomatis
- Menambahkan data ke array `dataPost`
- Menyimpan ke localStorage
- Menampilkan data baru di halaman

### 2. READ (Tampilkan Data)

- Membaca data dari localStorage saat halaman dibuka
- Jika localStorage kosong, menggunakan data dummy awal
- Menampilkan semua data dalam bentuk card
- Menampilkan pesan "Belum ada Content..." jika data kosong

### 3. UPDATE (Edit Data)

- Klik tombol "Edit" untuk mengambil data yang akan diedit
- Data ditampilkan di form input
- Form berubah menjadi "Edit Post" dan tombol menjadi "Update"
- Menggunakan filter untuk mengganti data berdasarkan ID
- Menyimpan perubahan ke localStorage
- Form kembali ke mode "Tambah Post" setelah selesai

### 4. DELETE (Hapus Data)

- Klik tombol "Delete" untuk menghapus data
- Menampilkan konfirmasi sebelum menghapus
- Menggunakan filter untuk menghapus data berdasarkan ID
- Menyimpan perubahan ke localStorage
- Data dihapus dari tampilan

### 5. localStorage (Penyimpanan Data)

- Data disimpan ke localStorage dengan key "dataPost"
- Data dikonversi ke JSON saat disimpan
- Data dibaca dari localStorage saat halaman dibuka
- Data persisten (tidak hilang saat refresh halaman)

---

## Penjelasan Kode

### Inisialisasi Data

```javascript
let dataPost = JSON.parse(localStorage.getItem("dataPost")) || dataPostDefault;
```

- Membaca data dari localStorage
- Jika tidak ada, menggunakan data dummy awal

### Fungsi Simpan ke localStorage

```javascript
function saveToLocalStorage() {
  localStorage.setItem("dataPost", JSON.stringify(dataPost));
}
```

- Mengkonversi array ke JSON
- Menyimpan ke localStorage

### Fungsi Edit

```javascript
function editPost(id) {
  const post = dataPost.find((p) => p.id === id);
  // Mengisi form dengan data yang dipilih
  // Mengubah form ke mode edit
}
```

### Fungsi Delete

```javascript
function deletePost(id) {
  dataPost = dataPost.filter((post) => post.id !== id);
  // Menghapus data berdasarkan ID
  // Menyimpan ke localStorage
}
```

---

## Cara Menggunakan

1. **Tambah Data**: Isi form dan klik "Save"
2. **Edit Data**: Klik tombol "Edit" pada card, ubah data, klik "Update"
3. **Hapus Data**: Klik tombol "Delete" pada card, konfirmasi penghapusan
4. **Refresh Halaman**: Data tetap ada karena tersimpan di localStorage

---

## Teknologi yang Digunakan

- HTML5
- CSS (Tailwind)
- JavaScript (ES6+)
- localStorage API

---

## Catatan Penting

- Data disimpan di browser (localStorage)
- Data akan hilang jika cache browser dihapus
- Setiap browser memiliki localStorage terpisah
- Maksimal ukuran localStorage ~5-10MB tergantung browser
