## 3.1 Auto Collect System
Pada sesi ini membuat auto collect sytem dimana ketika player meng-klik coin maka coin akan otomatis tercollect dan tersimpan kemudian ditampilkan ke interface.

* 3.1.1 Persiapan Pertama menyiapkan toggle mode lain pada resource UI, kemudian menambahkan script untuk mengubah tampilan resource UI.
* 3.1.2 Menampilkan Info Gold Membuat game object baru yang nantinya akan menampilkan gold info kemudian memodifikasi script pada game manager
* 3.1.3 Selected Implementation Implementasi yang digunakan adalah membuat UI terlebih dahulu dan membuat script gamemanager.cs yang berisi tentang modifikasi script untuk menyimpan dan menampilkan fitur auto collect system. Solusi yang dipilih dan alasannya.

## 3.2 Incremental Tap
Penjelasan fitur dan problem yang dihadapi, dan solusinya Pada fitur ini memuat tentang cara agar object coin dapat di tap dan coin akan bertambah.

* 3.2.1 Menambahkan fungsi tap collect Membuat game object baru yang menampilkan tap text ketika di klik, kemudian menambahkan script bernama TapText.cs lalu dimasukkan ke dalam game object Tap Text.
* 3.2.2 Selected Implementation Memasukkan script TapText.cs dalam game object Tap Text dan memodifikasi script GameManager agar dapat meng-generate coin ketika di tap oleh player.

## 3.3 Upgrade Resource
fitur ketika player dapat upgrade level ketika memperoleh coin yang sudah ditentukan.

* 3.3.1 Button Resource UI Memodifikasi kode pada ResourceController untuk menambahkan button dan listener pada UI sehingga dapat di klik.
* 3.3.2 Menambahkan perbedaan warna upgrade Menambahkan kode pada script GameManager untuk menambahkan perubahan sprite pada resource. Kemudian memasukkan seluruh script pada array ResourcesSprites.
* 3.3.3 Selected Implementation Pada modifikasi script ResourceController dan GameManager kali ini akan mebambahkan button dan listener pada UI sehingga dapat di klik dan juga menambahkan perubahan sprite pada resource.

## 3.4 Unlock Resources
Fitur ketika player dapat meng-unlock resources yang tersedia menggunakan coin yang diperoleh.

* 3.4.1 Menambahkan Resource baru Memodifikasi kode pada ResourceController untuk menambahkan system unlock ketika resource UI di klik pada waktu resource belum di unlock.
* 3.4.2 Memodifikasi Script GameManager.cs Menambahkan kode pada script GameManager untuk memunculkan hanya satu buah resource yang dapat di unlock selanjutnya saja, bukan menampilkan semuanya.
* 3.4.3 Selected Implementation Pada modifikasi script ResourceController dan GameManager kali ini akan mebambahkan system unlock ketika resource UI di klik pada waktu resource belum di unlock dan meunculkan haya satu buah resource yang dapat di unlock.

## 3.5 Achievement
Fitur ketika player dapat melihat pop up achievement ketika meng-unlock achievement

* 3.5.1 Mempersiapkan UI Achievement Membuat game object baru dengan mengatur Rect-Transform agar peletakan pop up sesuai dengan yang diinginkan.
* 3.5.2 Membuat Script AchievementController.cs Membuat script ini dibuat sebagai singleton, agar memudahkan pemanggilan event achievement yang terlalu beragam. Script ini juga sekaligus memunculkan pop up achievement ketika achievement berhasil dicapai. Kemudian memasukkan script ini pada game object Achievement Controller.
* 3.5.3 Selected Implementation Solusi yang digunakan adalah membuat UI Achievement dengan menggunakan Rect-Transform bottom-center dengan POS Y = 25 dan paragraph middle. Kemudian memasukkan script AchievementController.cs ke game object Achievement Controller.

## 3.6 Save Data to Cloud and Local
Save data seperti data banyak koin dan level resource di Cloud Storage dan Local Storage. Data ini juga nanti akan digunakan untuk meload data ke local device. Ketika data yang ada di local storage dihapus, maka data bisa dipulihkan dengan mengambil data dari cloud.
* 3.6.1 Buat class UserProgressData yang menampung variabel-variabel yang akan di save, misalnya banyak koin, level resource. 
* 3.6.2 Setelah itu, ubah class tersebut menjadi JSON. Lalu dapatkan storage cloud. Data JSON tersebut yang nantinya akan disimpan di storage cloud yang didapatkan tadi. Data JSON juga akan disimpan di local storage dengan menggunakan PlayerPrefs.

## 3.7 Load Data from Local
Load data dari storage local.
* 3.7.1 Pertama-tama, cek key data di PlayerPrefs. Jika didapatkan key data, maka load data tersebut menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. 
* 3.7.2 Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

## 3.8 Load Data from Cloud
Load data dari storage cloud.
* 3.8.1 Pertama-tama, dapatkan cloud storage-nya terlebih dahulu. 
* 3.8.2 Kemudian dapatkan datanya dalam bentuk JSON. 
* 3.8.3 Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.