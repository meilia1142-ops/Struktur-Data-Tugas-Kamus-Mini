# Struktur-Data-Tugas-Kamus-Mini
Nama Kelompok: Meiliawati (202510370110178)
               Sabrina Kartika Arum (202510370110195)
               
Fitur utama pada aplikasi

a. Input Kata
Pengguna dapat memasukkan kata dalam bahasa Inggris melalui kolom input yang tersedia. Kata yang dimasukkan akan digunakan sebagai kata kunci untuk proses pencarian.

b. Tombol Cari
Tombol Cari digunakan untuk menjalankan proses pencarian kata. Ketika tombol diklik, program akan mengambil kata dari input dan mencari artinya di dalam HashMap.

c. Menampilkan Hasil Terjemahan
Jika kata ditemukan, aplikasi akan menampilkan kata beserta arti bahasa Indonesianya.

Contoh:
Input: car
Output: car = mobil

d. Peringatan Kata Tidak Ditemukan
Jika pengguna memasukkan kata yang tidak tersedia di dalam kamus, aplikasi akan menampilkan pesan peringatan "Kata tidak ada di kamus!". Hasil pencarian juga akan berubah menjadi "Kata tidak ditemukan".

e. Validasi Input Kosong
Jika pengguna menekan tombol Cari tanpa memasukkan kata, aplikasi akan menampilkan peringatan agar pengguna memasukkan kata terlebih dahulu.

f. Pencarian Menggunakan HashMap
Aplikasi menggunakan HashMap<String, String> untuk menyimpan minimal 250 kosakata bahasa Inggris beserta terjemahannya. Proses pencarian dilakukan menggunakan method get() berdasarkan kata yang dimasukkan pengguna.

g. Pencarian Tidak Membedakan Huruf Besar dan Kecil
Program mengubah input menjadi huruf kecil menggunakan toLowerCase(), sehingga kata seperti CAR, Car, dan car tetap dapat ditemukan.

h. Pencarian dengan Tombol Enter
Selain menggunakan tombol Cari, pengguna juga dapat menekan tombol Enter pada keyboard untuk menjalankan pencarian.

2. Tampilan Aplikasi

Aplikasi memiliki tampilan sederhana dengan beberapa komponen, yaitu:
Judul aplikasi "KAMUS MINI".
Kolom input untuk memasukkan kosakata.
Tombol Cari untuk menjalankan pencarian.
Label hasil untuk menampilkan terjemahan.
Dialog peringatan untuk menampilkan pesan kesalahan.

3. Penerapan Materi Java

Dalam aplikasi ini terdapat beberapa konsep pemrograman Java yang diterapkan:
Komponen
Kegunaan

HashMap
Menyimpan pasangan kosakata dan arti

put()
Menambahkan data ke kamus

get()
Mencari arti kata

JFrame
Membuat jendela aplikasi

JTextField
Menerima input pengguna

JButton
Menjalankan pencarian

JLabel
Menampilkan informasi dan hasil

try-catch
Menangani kesalahan atau Exception

JOptionPane
Menampilkan pesan peringatan


