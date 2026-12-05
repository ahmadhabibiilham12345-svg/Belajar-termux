# 📱 BELAJAR TERMUX DARI NOL SAMPAI JAGO
### Semua Perintah Termux Bakalan Dijawabin Disini!

> Repo ini dibuat untuk pemula yang baru pertama kali pegang Termux. Dijelasin pelan-pelan, dari 0 sampai bisa bikin proyek sendiri. Bahasa santai, tapi materi serius.

---

## 📚 DAFTAR ISI
1. Apa Itu Termux?
2. Persiapan Awal
3. Perintah Dasar
4. File & Folder
5. Install Aplikasi
6. Belajar Python
7. Belajar Git & GitHub
8. Jaringan & Internet
9. Perintah Sistem
10. Perintah Keren / Hiburan
11. Tips Biar Gak Error
12. Proyek Akhir

---

## 1. APA ITU TERMUX?

Termux itu aplikasi terminal Linux yang jalan di HP Android. Dari Termux, kamu bisa belajar perintah Linux, ngoding, install Python, dan menjalankan server lokal untuk belajar.

Syaratnya cuma 1: NIAT & SABAR.

---

## 2. PERSIAPAN AWAL - WAJIB LAKUIN DULU!

Buka Termux, ketik satu-satu, jangan langsung semua.

### Kode Pertama:
```sh
pkg update
```

Fungsinya: Ngecek update terbaru dari server Termux. Ibarat kamu update Play Store dulu sebelum download game.

Kalau ditanya `[Y/n]`, ketik `y` terus Enter.

### Kode Kedua:
```sh
pkg upgrade
```

Fungsinya: Upgrade semua yang udah keinstall jadi versi terbaru. Biar gak error pas install yang lain.

### Gabungan Biar Cepat (Buat yang udah paham):
```sh
pkg update && pkg upgrade
```

Artinya: Jalanin update, kalau berhasil langsung lanjut upgrade.

### Biar Bisa Akses Penyimpanan HP:
```sh
termux-setup-storage
```

Nanti muncul pop-up izin akses file. Klik **Izinkan**. Setelah ini, folder penyimpanan bersama HP bisa diakses lewat:
```sh
cd /sdcard
# atau
cd ~/storage/shared
```

---

## 3. PERINTAH DASAR - NAVIGASI

Ini fondasi. Kalau ini gak hafal, jangan lanjut ke bawah!

```sh
pwd
```
Artinya: Print Working Directory. Buat tau kamu lagi ada di folder mana. Contoh hasil: `/data/data/com.termux/files/home`.

```sh
ls
```
Artinya: List. Lihat apa aja isi folder ini. Kalau kosong, berarti foldernya emang kosong.

```sh
ls -a
```
Lihat semua file, termasuk file yang disembunyikan (yang depannya ada titik `.`).

```sh
ls -l
```
Lihat lebih detail, ada ukuran file, tanggal dibuat, dll.

```sh
cd belajar
```
Artinya: Change Directory. Masuk ke folder namanya `belajar`. Foldernya harus ada dulu.

```sh
cd ..
```
Balik 1 langkah ke belakang. Contoh kamu di folder belajar, balik ke home.

```sh
cd /
```
Pindah ke folder paling depan (root).

```sh
cd ~
```
Balik ke folder home (tempat awal pas buka Termux).

```sh
cd /sdcard/Download
```
Langsung loncat ke folder Download HP kamu.

```sh
clear
```
Bersihin layar yang penuh tulisan. Layar jadi bersih lagi, enak diliat.

```sh
history
```
Lihat perintah yang pernah kamu ketik. Biar gak lupa.

```sh
exit
```
Keluar dari Termux.

---

## 4. FILE & FOLDER - WAJIB BISA

```sh
mkdir belajar
```
Bikin folder baru namanya `belajar`.

```sh
mkdir -p belajar/python/latihan1
```
Bikin folder berlapis sekaligus. Jadi folder belajar, di dalamnya ada python, di dalamnya ada latihan1. Sekali ketik langsung jadi.

```sh
touch hello.txt
```
Bikin file kosong namanya `hello.txt`. File-nya belum ada isinya.

```sh
nano hello.txt
```
Buka file buat diedit. Ini aplikasi edit teks paling gampang di Termux.
Cara pakai nano:
- Ketik isi file.
- Buat simpan: tekan **Volume Bawah + X**.
- Tekan **Y**.
- Tekan **Enter**.

```sh
cat hello.txt
```
Lihat isi file tanpa ngedit. Cocok buat ngecek.

```sh
echo "Halo bro" > halo.txt
```
Nulis `Halo bro` langsung ke dalam file `halo.txt`. Kalau file-nya belum ada, langsung dibuatin.

```sh
echo "Baris kedua" >> halo.txt
```
Nambahin tulisan ke bawahnya, tanpa hapus yang lama. Bedanya `>` itu nimpa, `>>` itu nambah.

```sh
cp halo.txt halo2.txt
```
Copy file. File `halo.txt` di-copy jadi `halo2.txt`. File aslinya tetap ada.

```sh
cp -r belajar belajar2
```
Copy folder beserta isinya.

```sh
mv halo.txt halo-baru.txt
```
Ganti nama file. Dari `halo.txt` jadi `halo-baru.txt`.

```sh
mv halo.txt /sdcard/Download
```
Pindahin file ke folder Download HP.

```sh
rm halo.txt
```
Hapus file. Hati-hati, file yang dihapus mungkin tidak bisa dibalikin!

```sh
rm -rf belajar
```
Hapus folder `belajar` beserta semua isinya. Periksa nama folder dengan teliti sebelum menjalankan perintah ini. Jangan pernah menjalankan `rm -rf /` atau perintah hapus rekursif pada folder yang tidak kamu maksud.

---

## 5. INSTALL APLIKASI / PACKAGE

Di Termux, install aplikasi pakai `pkg`.

```sh
pkg install python
```
Install Python, bahasa pemrograman yang ramah buat pemula.

```sh
pkg install git
```
Install Git, buat mengelola kode dan terhubung ke GitHub.

```sh
pkg install nano
```
Install Nano, buat edit file.

```sh
pkg install nodejs
```
Install Node.js, buat yang mau belajar JavaScript.

```sh
pkg install php
```
Install PHP.

```sh
pkg install ruby
```
Install Ruby.

```sh
pkg install nmap
```
Install Nmap untuk mempelajari inventaris jaringan di lab milik sendiri atau jaringan yang kamu punya izin eksplisit untuk uji. Jangan scan jaringan/perangkat orang lain.

```sh
pkg install wget
```
Install Wget, buat download file dari internet lewat terminal.

```sh
pkg install curl
```
Install Curl, buat mengambil data dari website atau API.

```sh
pkg search python
```
Cari package yang ada hubungannya sama Python. Kalau bingung nama package-nya apa.

```sh
pkg list-installed
```
Lihat aplikasi apa aja yang udah keinstall di Termux kamu.

```sh
pkg uninstall python
```
Hapus aplikasi Python.

```sh
pkg autoremove
```
Bersihin package yang udah gak kepake.

---

## 6. BELAJAR PYTHON - BAHASA PERTAMA KAMU

Kenapa Python dulu? Karena paling gampang dibaca, kayak bahasa Inggris.

Cek dulu udah keinstall belum:
```sh
python --version
```
Kalau muncul Python 3.xx berarti udah bisa.

Bikin file baru:
```sh
nano hello.py
```

Ketik ini di dalamnya:
```python
print("Halo bro, ini program pertama gue di Termux!")
print("Gue udah bisa ngoding!")
nama = input("Siapa nama lu? ")
print("Salam kenal,", nama)
```

Cara simpan di nano: Volume Bawah + X, Y, Enter.

Jalanin programnya:
```sh
python hello.py
```

Kalau berhasil, dia bakal nanya nama lu, terus nyapa lu balik. KEREN KAN?

### Perintah Python lainnya
```sh
pip install requests
```
Install library tambahan. Library itu kayak mod / tambahan fitur.

```sh
pip list
```
Lihat library apa aja yang udah keinstall.

```sh
python -m http.server 8000
```
Bikin server web sederhana dari folder kamu. Buka browser di HP yang sama, ketik `http://127.0.0.1:8000`. Gunakan untuk pengujian lokal; jangan membuka server ke jaringan publik tanpa memahami pengamanannya.

---

## 7. BELAJAR GIT & GITHUB

Git itu buat nyimpen sejarah kode kamu. GitHub itu tempat nyimpennya di internet.

```sh
git --version
```
Cek Git udah keinstall belum.

```sh
git clone https://github.com/username/repo
```
Download repo publik ke HP kamu. Ganti link-nya dengan URL repo yang mau di-download.

Contoh download repo ini:
```sh
git clone https://github.com/ahmadhabibiilham12345-svg/Belajar-termux
```

Masuk ke foldernya:
```sh
cd Belajar-termux
ls
```

Perintah buat upload kode kamu sendiri (repo perlu dikonfigurasi dan kamu harus punya izin menulis):
```sh
git status
```
Lihat apa aja yang berubah.

```sh
git add .
```
Artinya: Siapin perubahan yang dipilih buat di-commit.

```sh
git commit -m "update pertama"
```
Kasih pesan tentang apa yang kamu ubah.

```sh
git push
```
Upload commit ke GitHub. GitHub mungkin meminta autentikasi; gunakan metode resmi seperti browser login atau token yang disimpan dengan aman. Jangan pernah memasukkan token ke file publik atau membagikannya.

---

## 8. JARINGAN & INTERNET

```sh
ping google.com
```
Ngetes koneksi internet. Kalau muncul reply, berarti koneksi merespons. Berhentiin pakai Volume Bawah + C.

```sh
curl ifconfig.me
```
Lihat IP publik koneksi internet kamu. Hindari membagikannya secara publik.

```sh
wget https://link-file.com/file.zip
```
Download file dari internet. Ganti URL contoh dengan URL tepercaya.

```sh
nmap --version
```
Cek versi Nmap yang terpasang. Untuk praktik pemindaian, gunakan lab lokal milik sendiri atau target yang memberi izin eksplisit; jangan memindai jaringan orang lain.

---

## 9. PERINTAH SISTEM - LIHAT DALEMAN HP

```sh
top
```
Lihat proses yang lagi jalan dan memakai RAM. Buat keluar tekan `q`.

```sh
ps aux
```
Lihat proses yang jalan.

```sh
kill 1234
```
Matiin proses milikmu dengan PID `1234`. Ganti angka contoh dengan PID yang benar dari `ps`.

```sh
df -h
```
Lihat sisa penyimpanan. `-h` artinya human-readable, biar gampang dibaca GB / MB.

```sh
free -h
```
Lihat info RAM (ketersediaan perintah/hasilnya bisa berbeda di Android).

```sh
uname -a
```
Lihat info sistem HP kamu, termasuk versi kernel.

```sh
whoami
```
Lihat nama user Termux kamu. Biasanya muncul seperti `u0_a123`.

```sh
date
```
Lihat tanggal & jam sekarang.

```sh
uptime
```
Lihat info lama sistem berjalan.

---

## 10. PERINTAH KEREN / HIBURAN

```sh
pkg install neofetch
neofetch
```
Nampilin info sistem dengan tampilan keren. Ketersediaan package bisa berbeda menurut repo Termux.

```sh
pkg install cowsay
cowsay "Halo bro!"
```
Bikin sapi ngomong. Lucu buat pamer ke temen.

```sh
pkg install sl
sl
```
Ada kereta api jalan di terminal. Coba aja.

```sh
pkg install figlet
figlet HALO BRO
```
Bikin tulisan gede dari huruf.

```sh
termux-open-url https://google.com
```
Buka browser langsung dari Termux.

Perintah berikut memerlukan aplikasi **Termux:API** yang cocok dan package `termux-api`:
```sh
pkg install termux-api
termux-vibrate
termux-battery-status
termux-tts-speak "Halo bro"
```
`termux-vibrate` bikin HP geter, `termux-battery-status` lihat info baterai, dan `termux-tts-speak` bikin HP ngomong pake suara.

---

## 11. TIPS BIAR GAK ERROR

1. Kalau ada tulisan `Unable to locate package`, ketik `pkg update` dulu dan cek nama package.
2. Kalau ada tulisan `Permission denied` saat mengakses penyimpanan, jalankan `termux-setup-storage` dan berikan izin Android.
3. Kalau Termux tiba-tiba nutup sendiri, HP mungkin kehabisan RAM atau membatasi aplikasi latar belakang. Tutup aplikasi lain.
4. Jangan pernah copy-paste perintah yang kamu gak ngerti dari internet. Bisa bahaya.
5. Kalau bingung, cek bantuan perintah. Contoh: `ls --help`.
6. Gunakan Termux dari sumber resmi yang direkomendasikan proyek Termux; hindari APK lama dari situs yang tidak dikenal.

---

## 12. PROYEK AKHIR - KAMU UDAH JAGO KALAU BISA INI

Coba bikin kalkulator sendiri:
```sh
nano kalkulator.py
```

Isi:
```python
print("=== KALKULATOR TERMUX ===")
a = float(input("Masukin angka pertama: "))
b = float(input("Masukin angka kedua: "))
print("Hasil tambah:", a + b)
print("Hasil kurang:", a - b)
print("Hasil kali:", a * b)
if b != 0:
    print("Hasil bagi:", a / b)
else:
    print("Tidak bisa membagi dengan nol.")
```

Jalanin:
```sh
python kalkulator.py
```

Kalau bisa bikin ini tanpa liat contekan, berarti kamu UDAH LULUS dari repo ini!

---

## 🤝 CARA KONTRIBUSI

Kalau kamu nemu perintah baru yang belum ada di sini, buka Issue atau Pull Request. Kita belajar bareng!

## ⭐ JANGAN LUPA

Kalau repo ini ngebantu kamu, kasih bintang di atas ya bro! Biar makin semangat bikin panduan lain.

Dibuat dengan niat oleh coder1231 - Buat semua pemula Indonesia yang mau belajar Termux.
