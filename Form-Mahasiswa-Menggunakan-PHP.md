Berikut adalah cara membuat form mahasiswa menggunakan php dengan metode post untuk submit data ke file php.

## 1. Buat form untuk input data pada html  

Pada file html tersebut berisi form NIM, Nama, Jenis Kelamin, Prodi, dan Bahasa pemrogaman yang dikuasasi

Berikut adalah kode html form :

```
<html>
    <body>
        <form action="mhs.php" method="POST">
            NIM  : <input type="text" name="nim"><br><br>
            Nama : <input type="text" name="nama"><br><br>
            Jenis Kelamin : <br><br>
                <input type="radio" name="kelamin" value="Laki-laki">Laki - laki<br><br>
                <input type="radio" name="kelamin" value="Perempuan">Perempuan<br><br>
            Alamat : <br><br>
                <textarea name="alamat" rows="2" cols="50"></textarea><br><br>
            Program Studi : <br><br> 
                <select name="prodi">
                    <option value="Fisika">Fisika</option>
                    <option value="Biologi">Biologi</option>
                    <option value="Matematika">Matematika</option>
                    <option value="Sistem Informasi">Sistem Informasi</option>
                </select>     
            <br><br>
            Bahasa Pemrogaman yang dikuasai : <br><br>
                <input type="checkbox" name="bahasapemrogaman[]" value="pascal/Delphi">Pascal/Delphi<br>
                <input type="checkbox" name="bahasapemrogaman[]" value="C/C++">C/C++<br>
                <input type="checkbox" name="bahasapemrogaman[]" value="Visual Basic">Visual Basic<br><br>
                <input type="submit" value="kirim!"><br> 
        </form>
    </body>
</html>

```

Pada kode html  `<form action="mhs.php" method="POST">`  tersebut teradapat `form action="mhs.php` dan `method="POST"`. Maksud kode mhs.php tersebut adalah merupakan target tujuan data dikirim dan ditampilkan, sedangakan maksud kode method="POST" adalah merupakan metode untuk mengirimkan data dari html ke php. 

Berikut adalah gambar dari form html :

![html](https://user-images.githubusercontent.com/62317015/84586747-3d704b00-ae44-11ea-94ab-ddc2dfeb8dc6.PNG)
6

## 2.Buat file php untuk menerima data dari form html

Berikut adalah kode php nya :

```
<html>
    <head>
        <style>
            table, tr, td { border: 1px solid;
                            border-collapse: collapse;             
            }
         </style>
    </head>
    <body>
        <table style="width:50%">
            <tr> 
                <td>NIM</td>
                <td><?php echo $_POST['nim']; ?>
            </tr>
            <tr>
                <td>Nama</td>
                <td><?php echo $_POST['nama'];?>
            </tr>
            <tr> 
                <td>Jenis kelamin</td>
                <td><?php echo $_POST['kelamin'];?>
            </tr>
            <tr>
                <td>Alamat</td>
                <td><?php  echo $_POST['alamat'];?>
            </tr>
            <tr>
                <td>Program Studi</td>
                <td><?php echo $_POST['prodi'];?>
            </tr>
            <tr>
                <td>Bahasa Pemrogaman yang disukai</td>
                <td><?php  $bahasapemrogaman = $_POST['bahasapemrogaman'];
					       foreach ($bahasapemrogaman as $bhs) {
                             echo "$bhs<br>";
                           } ?>
            </tr>
            </table>
    </body>
</html>
```
Pada kode php `$_POST['name']` tersebut adalah metode untuk menerima inputan dari kode form html. Pada kode php tersebut juga terdapat kode `foreach` adalah untuk  menerima inputan data dari kode html yang data tersebut berupa array dan juga dapat menampilkan data berupa array.

Berikut adalah  gambar hasil php yang sebelumnya telah meng input form pada html :
![php](https://user-images.githubusercontent.com/62317015/84587205-7231d180-ae47-11ea-9a2d-33d641a345b8.PNG)


