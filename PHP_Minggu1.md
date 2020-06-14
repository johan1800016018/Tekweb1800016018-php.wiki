# Menulis Sript PHP dan HTML
untuk menulis script program PHP atau HTML dapat mengunakan teks editor seperti  Notepad++, sublime , VS dll atau dapat menggunakan editr khusus PHP seperti Dreamweaver, phpedit dll. kali ini saya akan menoba menggunakan editor teks **sublime** . buat tampilan web seperti gambar di bawah ini.
![antarmuka](https://user-images.githubusercontent.com/62320775/84584604-a64dc800-ae30-11ea-8f62-44a887d1a95b.JPG)

untuk menulis script HTML nya saya menggunakan editor teks sublime. tulis sript dibawah ini dan simpan menggunakan ektensi (.html) ex : form.html
![html](https://user-images.githubusercontent.com/62320775/84584668-515e8180-ae31-11ea-9074-d857234673c4.JPG)

kemudian buat PHP untuk menangani input dari form diatas sehingga dapat menampilkan output sebagai berikut :
![php](https://user-images.githubusercontent.com/62320775/84584717-dba6e580-ae31-11ea-9b21-06f5c411ac46.JPG)

Script php untuk menangani form diatas sebagai berikut simpan dengan ektensi (.php) ex : mhs.php . ingat php sangat sensitive besar kecilnya huruf sangat berpengaruh. 
![phps](https://user-images.githubusercontent.com/62320775/84584763-769fbf80-ae32-11ea-8b6f-bfde5210fede.JPG)

# Menjalankan program PHP
 Program PHP dijalankan di WebServer, seperti XAMPP. untuk menjalankannya program PHP harus diletakkan di folder C:\Xampp\htdocs yang meupakan lokasi default untuk meletakan halaman web dan aplikasi web di Xampp. buatlah folder test di htdocs. kemudian buka Web Broswer dan ketik alamat http://localhost/test/form.html .

# Test Koneksi Form dan PHP
Kemudian test apakah form sudah terhubung dengan php, beri input form lalu kirim jika sudah berhasil akan muncul hasil table seperti ini : 
![php](https://user-images.githubusercontent.com/62320775/84584717-dba6e580-ae31-11ea-9b21-06f5c411ac46.JPG)

namun, jika muncul source code script php saat anda menekan tombol kirim, seperti yang saya alami itu dikarenkan web broswesr tidak bisa mengekseskusi file php jadi anda harus mengunakan web server untuk menjalankanya, dengan koneksi localhost.
ex : error yang disebabkan php tidak bisa dieksekusi oleh web broswer (chrom)
![error](https://user-images.githubusercontent.com/62320775/84584938-5ffa6800-ae34-11ea-848b-569d1d1d4f6b.JPG)
)

# Lanjutan
kemudian tambahkan sript berikut ini di form.html, untuk menambah menu **bahasa pemrograman yang dikuasai.**
![html2](https://user-images.githubusercontent.com/62320775/84584989-ce3f2a80-ae34-11ea-8085-98cbb1e37e2e.JPG)

sehingga akan tampilan antarmukanya akan seperti ini.
![antarmuka2](https://user-images.githubusercontent.com/62320775/84585004-03e41380-ae35-11ea-9c88-c16d6935e903.JPG)

kemudian tambah script berikt di mhs.php untuk menangani input dari **bahasa pemrograman di kuasai** , scriptnya sebagai berikut : 
![php2](https://user-images.githubusercontent.com/62320775/84585036-8240b580-ae35-11ea-9635-7cd839ecb02f.JPG)

kemudian test apakah kedunya sudah tersambung , jika output seperti gambar dibawah ini artinya form.html dan php.html sudah terkoneksi.
![output2](https://user-images.githubusercontent.com/62320775/84585117-76092800-ae36-11ea-8672-3aa50cfbef72.JPG)


