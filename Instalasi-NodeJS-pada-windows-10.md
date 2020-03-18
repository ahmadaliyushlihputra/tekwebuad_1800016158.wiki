Instalasi NodeJS pada windows 10

Ulasan mengenai teknologi nodeJS

Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

Bagaimana Node.js Bekerja?
Berbeda dengan bahasa pemrograman sisi server pada umumnya yang bersifat blocking, Node.js bersifat non-blocking, sebagaimana halnya JavaScript bekerja. Node.js berjalan dengan basis event (event-driven). Maksud dari Blocking secara sederhana adalah, bahwa suatu kode program akan dijalankan hingga selesai, baru kemudian beralih ke kode program selanjutnya.

Siapa Pembuat Node.js?
Node.js pertama kali diciptakan dan diperkenalkan oleh Ryan Dahl, pada tahun 2009 sehingga JavaScript bisa digunakan sebagai bahasa pemrograman di sisi server, sekelas dengan PHP, ASP, C#, Ruby dan lain sebagainya. Ryan Dahl adalah seorang pengembang dari Joyent yang merupakan sebuah perusahaan perangkat lunak dan infrasturktur Cloud. Ia memiliki ketertarikan dengan penerapan single-threaded pada bahasa pemrograman sisi server dan akhirnya memilih JavaScript sebagai bahasa untuk Node, setelah sebelumnya mencoba menggunakan Haskell, Lua dan C.

Kelebihan Memakai Node.js
1. Node.js menggunakan bahasa pemrograman JavaScript yang diklaim sebagai bahasa pemrograman yang paling populer dan banyak dikenal oleh masyarakat luas
2. Node.js mampu menangani ribuan koneksi bersamaan dengan penggunaan resource minimum untuk setiap prosesnya
3. Node.js sangat diandalkan terutama untuk membuat aplikasi real-time
4. Node.js adalah project open source, sehingga siapapun dapat melihat struktur kode dan juga dapat berkontribusi untuk pengembangannya
5. Penggunaan JavaScript di sisi server dan juga client meminimalisir ketidakcocokan antar dua sisi lingkungan pemrograman, seperti terkait komunikasi data yang mana menggunakan struktur JSON yang sama di kedua sisi, validasi form yang sama yang dapat dijalankan di sisi server dan client, dan sebagainya.
6. Database NoSQL seperti MongoDB dan CouchDB mendukung langsung Javascript sehingga interfacing dengan database ini akan jauh lebih mudah.
7. Node.js memakai V8 yang selalu mengikuti perkembangan standar ECMAScript (nama standar resmi dari JavaScript, Namun JavaScript yang lebih dikenal dalam implementasinya), sehingga tidak perlu ada kekhawatiran bahwa browser tidak mendukung fitur-fitur di Node.js.

Ekosistem sistem operasi pada perangkat Anda

Ekosistem pada perangkat ini menggunakan Sistem Operasi Microsoft Windows 10 pro x64 untuk processornya sendiri mengunakan Intel® Core™ i7-5500U quad-core 1, 

Langkah-langkah untuk melakukan istalasi NodeJS pada sistem operasi komputer Anda.

Langkah 1 : Download Node.JS
Untuk Download Node.JS Saya Menggunakan Windows Installer(.msi) 64-bit
Link download Node.JS terdapat di website resmi Node.Js : https://nodejs.org/en/download/


Langkah 2 : Install Node.JS
1. Setelah Download selesai jalankan file Node.JS Installer(.msi)

2. Pilih Direktori untuk menyimpan Node.JS

3. Sesampainya di Custom Step Pembaca alangkah baiknya memahami
bahwa Installer Node.JS melakukan pengesetan otomatis Path NPM/Node pada environment variable Windows.

4. Next, Kemudian pilih Install dan Run Administrator

5. Tunggu hingga Installasi selesai dan tekan finish.

6. Cek Installasi Node.JS
Untuk cek Installasi Node.JS telah terpasang dengan sempurna di Windows, Pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah
node -v
npm -v

