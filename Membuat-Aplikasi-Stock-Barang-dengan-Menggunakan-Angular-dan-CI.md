Halo semua saya Alwan dan ini adalah langkah - langkah dari membuat aplikasi Stock Barang menggunakan Angular dan CodeIgniter. Disini saya menggunakan Node Js, Angular CLI, Material for design, dan xampp Membuat Aplikasi dengan menggunakan angular dan CI.

## Bagian Pertama : Membuat front end (angular)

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


