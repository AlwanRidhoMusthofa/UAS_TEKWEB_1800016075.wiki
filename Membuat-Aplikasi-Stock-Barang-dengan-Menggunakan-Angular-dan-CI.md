Halo semua saya Alwan dan ini adalah langkah - langkah dari membuat aplikasi Stock Barang menggunakan Angular dan CodeIgniter. Disini saya menggunakan Node Js, Angular CLI, Material for design, dan xampp Membuat Aplikasi dengan menggunakan angular dan CI.

## Bagian Pertama : Membuat Bagian Front End (Angular)

1. Pertama seperti biasa membuat file project didalam cmd, setelah itu membuat component login dan stock. lakukan langkahya dengan menggunakan perintah ng g c login dan ng g c stock seperti dibawah didalam cmd. Maka akan tercipta dua file yang ada didalam projek.

![1](https://user-images.githubusercontent.com/62320587/88663284-8daa2080-d105-11ea-8212-65a75a2d3abf.JPG)

2. Install material designnya dengan perintah ng add @angular/material, setelah install lalu kita membuat folder material yang berisikan material.ts, beberapa komponen material angular.

![2](https://user-images.githubusercontent.com/62320587/88663578-0a3cff00-d106-11ea-80ea-a3d07a4f533f.JPG)

3. Buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

![3](https://user-images.githubusercontent.com/62320587/88663787-52f4b800-d106-11ea-8251-83e0ccebe026.JPG)

4. Mengatur routing guna mempermudahkan navigasi antar halaman.

![4](https://user-images.githubusercontent.com/62320587/88663932-83d4ed00-d106-11ea-894d-161764e4dbbb.JPG)

5. Membuat desain halaman utamanya, didalam file app.component.html. 

![5](https://user-images.githubusercontent.com/62320587/88664128-c4cd0180-d106-11ea-9953-b9da50fbb17d.JPG)

6. Membuat tampilan login form yang sederhana pada login-component.html. 

![6](https://user-images.githubusercontent.com/62320587/88664285-0eb5e780-d107-11ea-9af4-e7d16bf64ac9.JPG)

7. Mengatur css nya

![7](https://user-images.githubusercontent.com/62320587/88664414-3c9b2c00-d107-11ea-938d-15594c1d7020.JPG)

8. Buka file login.component.ts untuk menambahkan fungsi agar bisa terhubung ke admin.

![8](https://user-images.githubusercontent.com/62320587/88664660-9ac80f00-d107-11ea-9eb1-325839b9857b.JPG)

9. Masuk kedalam file stock.component.html untuk mengatur tampilan halamannya.

![9](https://user-images.githubusercontent.com/62320587/88664771-c814bd00-d107-11ea-850c-58549cab9a0f.JPG)

10. Sesuaikan pada file stock.component.css

![10](https://user-images.githubusercontent.com/62320587/88664945-0b6f2b80-d108-11ea-80ae-6596f45b363c.JPG)

11. Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Lakukan dengan perintah ng g c tambah-data, lalu buka file tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya

![11](https://user-images.githubusercontent.com/62320587/88665345-abc55000-d108-11ea-86e1-8b8cb11a641a.JPG)

12. Update kode yang ada di app.module.ts

![12](https://user-images.githubusercontent.com/62320587/88665514-ec24ce00-d108-11ea-958f-eada9b2930df.JPG)

Berikut adalah hasil bagian pertama kita dalam membuat front end.

![Hasil1](https://user-images.githubusercontent.com/62320587/88665847-75d49b80-d109-11ea-9d67-826e2c1616ba.JPG)

## Bagian Kedua : Membuat Bagian Back End (CI)

1. Masukkan File CI Ke htdocs didalam xampp, kemudian mengatur Koneksi HTTP Angular.

![2 1](https://user-images.githubusercontent.com/62320587/88666242-00b59600-d10a-11ea-9762-b12b72ad1934.JPG)

2. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![2 2](https://user-images.githubusercontent.com/62320587/88666663-96512580-d10a-11ea-89c3-bb8fd3571bd4.jpg)

3. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.

![2 3](https://user-images.githubusercontent.com/62320587/88666933-e92add00-d10a-11ea-9caf-b875d4f66242.JPG)

4. Setelah itu, memanggil data pada server melalui komponen stock.component.ts

![2 4](https://user-images.githubusercontent.com/62320587/88667318-66eee880-d10b-11ea-89f9-5d7b4fbf5f9e.JPG)

5. Lalu hubungkan database kedalam file database yang sudah kita buat didalam file config database

![2 5](https://user-images.githubusercontent.com/62320587/88668601-082a6e80-d10d-11ea-8cf5-81de008b7052.JPG)

6. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

 ![2 6](https://user-images.githubusercontent.com/62320587/88668755-3ad46700-d10d-11ea-8133-dd93fbee063b.JPG)

7. Update file api.service.ts sehingga menjadi seperti kode berikut:

![2 7](https://user-images.githubusercontent.com/62320587/88668924-72dbaa00-d10d-11ea-888c-772cb4864e2e.JPG)

8. Update file stock.component.html sehingga seperti pada kode berikut:

![2 8](https://user-images.githubusercontent.com/62320587/88669392-09a86680-d10e-11ea-99da-2ae61402d779.JPG)

9. Terakhir buat fungsi tambah, edit, dan hapus data kedalam file tersebut.

![2 9](https://user-images.githubusercontent.com/62320587/88669682-67d54980-d10e-11ea-857c-d22834f4e689.JPG)

![2 10](https://user-images.githubusercontent.com/62320587/88669783-876c7200-d10e-11ea-8e10-342f6597fb8d.jpg)

![2 11](https://user-images.githubusercontent.com/62320587/88669963-baaf0100-d10e-11ea-9fb2-27e4e6394544.jpg)

10. Setelah itu kembali update dibagian html dari stock agar fungsi bisa digunakan dan diakses.

![2 12](https://user-images.githubusercontent.com/62320587/88670157-efbb5380-d10e-11ea-961b-90072475f093.JPG)

Berikut adalah hasilnya : 

![Hasil2](https://user-images.githubusercontent.com/62320587/88671000-f5fdff80-d10f-11ea-8788-b5de95961457.JPG)

![Hasil3](https://user-images.githubusercontent.com/62320587/88671111-1a59dc00-d110-11ea-8517-3379fa5e755d.JPG)

- Tambah Data. 

![Hasil4](https://user-images.githubusercontent.com/62320587/88671445-82a8bd80-d110-11ea-9ce4-09f9de9774fe.JPG)

![Hasil5](https://user-images.githubusercontent.com/62320587/88671626-b7b51000-d110-11ea-8664-c7d1888e7074.JPG)

- Edit Data, mengedit data Sampoerna menjadi Sampoerna Mentol.

![Hasil6](https://user-images.githubusercontent.com/62320587/88671835-f8ad2480-d110-11ea-8fb3-13da4572fb10.JPG)

- Hapus Data, menghapus data Minyak Goreng Fortune

![Hasil7](https://user-images.githubusercontent.com/62320587/88672105-47f35500-d111-11ea-8cb8-6a393f0c98e7.JPG)


Made with love by Alwan Ridho Musthofa.

