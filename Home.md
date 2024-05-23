<?php

require 'data.php';
$mhs = query("SELECT * FROM datamhs");


?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Daftar Mahasiswa</title>
    <style>
        table {
            border-collapse: collapse;
        }
        table, th, td {
            border: 1px solid black;
        }
        th, td {
            padding: 10px;
        }
        th {
            background-color: #4CAF50;
            color: white;
        }
    </style>
</head>
<body>
<h1>Daftar Mahasiswa</h1>
    <table>
        <tr>
		    <th>Aksi</th>
            <th>NIM</th>
            <th>Nama</th>
            <th>JenisKelamin</th>
            <th>Jurusan</th>
            <th>Alamat</th>
        </tr>
        <?php foreach($datamhs as $row): ?>
        <tr>
            <td>
			<a href="">Ubah</a> |
			<a href="">Hapus</a>
		</td>
            <td><?= $row['NIM']; ?></td>
            <td><?= $row['Nama']; ?></td>
            <td><?= $row['JenisKelamin']; ?></td>
            <td><?= $row['Jurusan']; ?></td>
            <td><?= $row['alamat']; ?></td>
        </tr>

        <?php endforeach; ?>

    </table>
</body>
</html>