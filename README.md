# Laporan Praktikum 8: PHP dan Database MySQL

**Nama:** Restu Aji Prasetyo  
**NIM:** 312510034  
**Kelas:** I253C 
**Mata Kuliah:** Pemrograman Web  

---

## Tujuan Praktikum
1. Memahami konsep dasar Database menggunakan MySQL.
2. Memahami konsep dasar CRUD (*Create, Read, Update, Delete*) menggunakan PHP.
3. Membuat program CRUD sederhana dengan PHP dan database MySQL.

---

## Langkah-Langkah Praktikum

### 1. Menjalankan Server Apache dan MySQL
Buka **XAMPP Control Panel**, lalu klik tombol **Start** pada modul **Apache** dan **MySQL** hingga keduanya berjalan dengan indikator hijau.

![Mengaktifkan Apache dan MySQL](media/mengaktifkan_apache_mysql.png)

---

### 2. Mengakses phpMyAdmin
Buka browser dan akses `http://localhost/phpmyadmin/` untuk masuk ke antarmuka pengelolaan database MySQL/MariaDB.

![Masuk phpMyAdmin](media/masuk_phpmyadmin.png)

---

### 3. Membuat Database `latihan1`
Masuk ke tab **Basis data**, masukkan nama database **`latihan1`**, lalu klik tombol **Buat**.

![Membuat Database](media/membuat_database.png)

---

### 4. Membuat Tabel `data_barang`
Pilih database **`latihan1`**, buka tab **SQL**, lalu jalankan perintah DDL untuk membuat tabel **`data_barang`** beserta kolom-kolomnya:

```sql
CREATE TABLE data_barang (
    id_barang int(10) auto_increment Primary Key,
    kategori varchar(30),
    nama varchar(30),
    gambar varchar(100),
    harga_beli decimal(10,0),
    harga_jual decimal(10,0),
    stok int(4)
);
```

![Membuat Tabel Database](media/membuat_table_database.png)

---

### 5. Mengisi Data Awal Tabel `data_barang`
Jalankan perintah `INSERT INTO` pada tab **SQL** di database **`latihan1`** untuk menambahkan data awal barang, lalu klik **Kirim**:

```sql
INSERT INTO data_barang (kategori, nama, gambar, harga_beli, harga_jual, stok)
VALUES ('Elektronik', 'HP Samsung Android', 'hp_samsung.jpg', 2000000, 2400000, 5),
('Elektronik', 'HP Xiaomi Android', 'hp_xiaomi.jpg', 1000000, 1400000, 5),
('Elektronik', 'HP OPPO Android', 'hp_oppo.jpg', 1800000, 2300000, 5);
```

![Isi Awal Database](media/isi_awal_database.png)

---

### 6. Verifikasi Isi Tabel `data_barang`
Buka tab **Jelajahi** pada tabel `data_barang` untuk memastikan data awal sudah tersimpan ke database.

![Struktur dan Isi Database](media/struktur_database.png)

---

### 7. Membuat Folder Proyek di `htdocs`
Buat folder baru bernama **`lab8_php_database`** di dalam direktori `htdocs` pada instalasi XAMPP.

![Membuat Folder Proyek](media/membuat_folder.png)

---

### 8. Pengujian Direktori Proyek di Browser
Akses `http://localhost/lab8_php_database/` melalui browser untuk memastikan direktori proyek dapat diakses melalui web server Apache.

![Tampilan Awal Direktori](media/tampilan_awal.png)

---

### 9. Membuat File Koneksi Database (`koneksi.php`)
Buat file **`koneksi.php`** di dalam folder `lab8_php_database` untuk menghubungkan PHP dengan database `latihan1`.

```php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "latihan1";

$conn = mysqli_connect($host, $user, $pass, $db);

if ($conn == false) {
    echo "Koneksi ke server gagal.";
    die();
}
// echo "Koneksi Berhasil";
?>
```

![Kode Koneksi PHP](media/code_koneksi.png)

---

### 10. Pengujian Koneksi Database
Akses `http://localhost/lab8_php_database/koneksi.php` di browser untuk memastikan koneksi ke database berhasil.

![Koneksi Database Berhasil](media/koneksi_database_berhasil.png)

---

### 11. Menampilkan Data Barang (`index.php`)
Buat file **`index.php`** dan **`style.css`** untuk menampilkan daftar data barang dari tabel `data_barang` sekaligus menyediakan tautan **Tambah Barang**, **Ubah**, dan **Hapus**.

```php
<?php
include_once "koneksi.php";

$sql = "SELECT * FROM data_barang ORDER BY id_barang ASC";
$result = mysqli_query($conn, $sql);
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <link href="style.css" rel="stylesheet" type="text/css" />
    <title>Data Barang</title>
</head>
<body>
    <div class="container">
        <h1>Data Barang</h1>
        <p><a href="tambah.php">Tambah Barang</a></p>
        <div class="main">
            <table>
                <tr>
                    <th>Gambar</th>
                    <th>Nama Barang</th>
                    <th>Katagori</th>
                    <th>Harga Jual</th>
                    <th>Harga Beli</th>
                    <th>Stok</th>
                    <th>Aksi</th>
                </tr>
                <?php if ($result && mysqli_num_rows($result) > 0): ?>
                    <?php while ($row = mysqli_fetch_assoc($result)): ?>
                        <tr>
                            <td>
                                <?php if (!empty($row['gambar']) && file_exists($row['gambar'])): ?>
                                    <img src="<?= htmlspecialchars($row['gambar']); ?>" alt="<?= htmlspecialchars($row['nama']); ?>" width="60">
                                <?php else: ?>
                                    <?= htmlspecialchars($row['nama']); ?>
                                <?php endif; ?>
                            </td>
                            <td><?= htmlspecialchars($row['nama']); ?></td>
                            <td><?= htmlspecialchars($row['kategori']); ?></td>
                            <td><?= htmlspecialchars($row['harga_jual']); ?></td>
                            <td><?= htmlspecialchars($row['harga_beli']); ?></td>
                            <td><?= htmlspecialchars($row['stok']); ?></td>
                            <td>
                                <a href="ubah.php?id=<?= $row['id_barang']; ?>">Ubah</a>
                                <a href="hapus.php?id=<?= $row['id_barang']; ?>" onclick="return confirm('Hapus data ini?');">Hapus</a>
                            </td>
                        </tr>
                    <?php endwhile; ?>
                <?php else: ?>
                    <tr>
                        <td colspan="7">Belum ada data</td>
                    </tr>
                <?php endif; ?>
            </table>
        </div>
    </div>
</body>
</html>
```

![Tampilan Direktori Proyek](media/index_php.png)

---

### 12. Menambah Data Barang (`tambah.php`)
Buat file **`tambah.php`** untuk menambahkan data barang baru ke database beserta proses unggah file gambar ke folder `gambar/`.

```php
<?php
error_reporting(E_ALL);
include_once 'koneksi.php';

if (isset($_POST['submit'])) {
    $nama        = mysqli_real_escape_string($conn, $_POST['nama']);
    $kategori    = mysqli_real_escape_string($conn, $_POST['kategori']);
    $harga_jual  = (int) $_POST['harga_jual'];
    $harga_beli  = (int) $_POST['harga_beli'];
    $stok        = (int) $_POST['stok'];
    $file_gambar = $_FILES['file_gambar'];
    $gambar      = null;

    if ($file_gambar['error'] === 0) {
        $filename    = time() . '_' . preg_replace('/[^A-Za-z0-9._-]/', '_', $file_gambar['name']);
        $destination = __DIR__ . '/gambar/' . $filename;
        if (move_uploaded_file($file_gambar['tmp_name'], $destination)) {
            $gambar = 'gambar/' . $filename;
        }
    }

    $sql = "INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar)
            VALUES ('{$nama}', '{$kategori}', {$harga_jual}, {$harga_beli}, {$stok}, '{$gambar}')";
    mysqli_query($conn, $sql);
    header('location: index.php');
    exit;
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <link href="style.css" rel="stylesheet" type="text/css" />
    <title>Tambah Barang</title>
</head>
<body>
    <div class="container">
        <h1>Tambah Barang</h1>
        <div class="main">
            <form method="post" action="tambah.php" enctype="multipart/form-data">
                <div class="input">
                    <label>Nama Barang</label>
                    <input type="text" name="nama" required />
                </div>
                <div class="input">
                    <label>Kategori</label>
                    <select name="kategori">
                        <option value="Komputer">Komputer</option>
                        <option value="Elektronik">Elektronik</option>
                        <option value="Hand Phone">Hand Phone</option>
                    </select>
                </div>
                <div class="input">
                    <label>Harga Jual</label>
                    <input type="text" name="harga_jual" required />
                </div>
                <div class="input">
                    <label>Harga Beli</label>
                    <input type="text" name="harga_beli" required />
                </div>
                <div class="input">
                    <label>Stok</label>
                    <input type="text" name="stok" required />
                </div>
                <div class="input">
                    <label>File Gambar</label>
                    <input type="file" name="file_gambar" accept="image/*" />
                </div>
                <div class="submit">
                    <input type="submit" name="submit" value="Simpan" />
                    <a href="index.php">Kembali</a>
                </div>
            </form>
        </div>
    </div>
</body>
</html>
```

![Form Tambah Barang](media/tambah_barang.png)
![Hasil Tambah Barang](media/setelah_ditambah_barang.png)
---

### 13. Mengubah Data Barang (`ubah.php`)
Buat file **`ubah.php`** untuk mengambil data barang berdasarkan `id` dan memperbarui nilainya di tabel `data_barang`.

```php
<?php
error_reporting(E_ALL);
include_once 'koneksi.php';

if (isset($_POST['submit'])) {
    $id          = (int) $_POST['id'];
    $nama        = mysqli_real_escape_string($conn, $_POST['nama']);
    $kategori    = mysqli_real_escape_string($conn, $_POST['kategori']);
    $harga_jual  = (int) $_POST['harga_jual'];
    $harga_beli  = (int) $_POST['harga_beli'];
    $stok        = (int) $_POST['stok'];
    $file_gambar = $_FILES['file_gambar'];
    $gambar      = null;

    if ($file_gambar['error'] === 0) {
        $filename    = time() . '_' . preg_replace('/[^A-Za-z0-9._-]/', '_', $file_gambar['name']);
        $destination = __DIR__ . '/gambar/' . $filename;
        if (move_uploaded_file($file_gambar['tmp_name'], $destination)) {
            $gambar = 'gambar/' . $filename;
        }
    }

    $sql  = "UPDATE data_barang SET ";
    $sql .= "nama = '{$nama}', kategori = '{$kategori}', ";
    $sql .= "harga_jual = {$harga_jual}, harga_beli = {$harga_beli}, stok = {$stok} ";
    if (!empty($gambar)) {
        $sql .= ", gambar = '{$gambar}' ";
    }
    $sql .= "WHERE id_barang = {$id}";

    mysqli_query($conn, $sql);
    header('location: index.php');
    exit;
}

$id = isset($_GET['id']) ? (int) $_GET['id'] : 0;
$sql = "SELECT * FROM data_barang WHERE id_barang = {$id}";
$result = mysqli_query($conn, $sql);
if (!$result || mysqli_num_rows($result) === 0) {
    die('Error: Data tidak tersedia');
}
$data = mysqli_fetch_assoc($result);

function is_select($var, $val) {
    return ($var == $val) ? 'selected="selected"' : '';
}
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <link href="style.css" rel="stylesheet" type="text/css" />
    <title>Ubah Barang</title>
</head>
<body>
    <div class="container">
        <h1>Ubah Barang</h1>
        <div class="main">
            <form method="post" action="ubah.php" enctype="multipart/form-data">
                <div class="input">
                    <label>Nama Barang</label>
                    <input type="text" name="nama" value="<?= htmlspecialchars($data['nama']); ?>" required />
                </div>
                <div class="input">
                    <label>Kategori</label>
                    <select name="kategori">
                        <option value="Komputer" <?= is_select('Komputer', $data['kategori']); ?>>Komputer</option>
                        <option value="Elektronik" <?= is_select('Elektronik', $data['kategori']); ?>>Elektronik</option>
                        <option value="Hand Phone" <?= is_select('Hand Phone', $data['kategori']); ?>>Hand Phone</option>
                    </select>
                </div>
                <div class="input">
                    <label>Harga Jual</label>
                    <input type="text" name="harga_jual" value="<?= htmlspecialchars($data['harga_jual']); ?>" required />
                </div>
                <div class="input">
                    <label>Harga Beli</label>
                    <input type="text" name="harga_beli" value="<?= htmlspecialchars($data['harga_beli']); ?>" required />
                </div>
                <div class="input">
                    <label>Stok</label>
                    <input type="text" name="stok" value="<?= htmlspecialchars($data['stok']); ?>" required />
                </div>
                <div class="input">
                    <label>File Gambar</label>
                    <input type="file" name="file_gambar" accept="image/*" />
                </div>
                <div class="submit">
                    <input type="hidden" name="id" value="<?= $data['id_barang']; ?>" />
                    <input type="submit" name="submit" value="Simpan" />
                    <a href="index.php">Kembali</a>
                </div>
            </form>
        </div>
    </div>
</body>
</html>
```

![Form Ubah Barang](media/ubah_barang.png)

Setelah proses ubah data dijalankan, perubahan langsung tampil pada halaman `index.php`.

![Data Barang Setelah Diubah](media/setelah_ubah_barang.png)

---

### 14. Menghapus Data Barang (`hapus.php`)
Buat file **`hapus.php`** untuk menghapus data barang berdasarkan parameter `id` yang dikirim dari tombol **Hapus** di `index.php`.

```php
<?php
include_once 'koneksi.php';

$id = isset($_GET['id']) ? (int) $_GET['id'] : 0;
if ($id > 0) {
    $sql = "DELETE FROM data_barang WHERE id_barang = {$id}";
    mysqli_query($conn, $sql);
}

header('location: index.php');
exit;
?>
```

Konfirmasi penghapusan data muncul sebelum data dihapus dari database.

![Konfirmasi Hapus Barang](media/hapus_barang.png)

Setelah dikonfirmasi, baris data yang dipilih terhapus dan daftar barang pada `index.php` diperbarui.

![Data Barang Setelah Dihapus](media/setelah_hapus_barang.png)

---

### 15. Verifikasi Akhir di phpMyAdmin
Cek kembali tabel `data_barang` di phpMyAdmin untuk memastikan struktur dan data di database sesuai dengan kondisi terkini.

![Struktur Database Akhir](media/struktur_database.png)