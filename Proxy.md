Panduan cepat setup proxy

### Daftar Isi
- [Arti](#arti)
- [Sistem Operasi](#sistem-operasi)
  - [Linux](#linux)
    - [Distro](#distro)
        - [Persiapan](#persiapan)
    - [Lingkungan Desktop](#lingkungan-desktop)
        - [KDE](#kde)
        - [Gnome](#gnome)
    - [Manajer Aplikasi](#manajer-aplikasi)
        - [APT](#apt)
        - [SNAP](#snap)
  - [Windows](#windows)
  - [Android](#android)
    - [Wifi](#wifi)
- [Peramban](#peramban)
  - [Firefox](#firefox)

# Arti

```
http://user:password@proxy.local:0000/
```

Diatas adalah contoh sebuah proxy, ganti dengan yang anda miliki.

| Value       | Mangsud       |
| ----------- | ------------- |
| user        | Nama pengguna |
| password    | Kata sandi    |
| proxy.local | Domain proxy  |
| 0000        | Port          |

# Sistem Operasi

## Linux

### Distro

Setiap package di Linux bisa memiliki konfigurasi proxy-nya sendiri-sendiri
##### Persiapan
Hampir semua distro mengkonfigurasikan proxy pada `/etc/environment`
untuk terminal-nya.

Untuk Pengguna Sudo:
```
sudo nano /etc/environment
```

Letakkan ini di paling bawah script apapun sesudah `ENTER`

```
HTTP_PROXY="http://user:password@proxy.local:0000/"
HTTPS_PROXY="http://user:password@proxy.local:0000/"
FTP_PROXY="http://user:password@proxy.local:0000/"
```

Untuk Pengguna Biasa:

```
export http_proxy="http://user:password@proxy.local:0000/"
export https_proxy="http://user:password@proxy.local:0000/"
export ftp_proxy="http://user:password@proxy.local:0000/0"
export all_proxy="http://user:password@proxy.local:0000/"
```

### Lingkungan Desktop
##### KDE
Untuk pengguna Kubuntu, Ubuntu Studio dan Fedora Spin
1. Pergi ke `System Settings` 
2. Cari sub Network lalu pilih `Settings` 
3. Pilih tipe dan masukkan proxy yang sesuai dengan yang anda miliki
4. Jika sudah klik Apply
##### Gnome
Untuk pengguna Ubuntu dan Fedora Workstation
1. Pergi ke `Settings` 
2. Klik `Network` lalu pilih `Proxy`
3. Nyalakan toggle `Network Proxy`
4. Pilih tipe dan masukkan proxy yang sesuai dengan yang anda miliki
### Manajer Aplikasi
##### APT
Manajer default di Debian dan Ubuntu

```
sudo nano /etc/apt/apt.conf
```

Letakkan ini di paling bawah script apapun sesudah `ENTER`

```
Acquire::http::Proxy "http://user:password@proxy.local:0000/";
Acquire::https::Proxy "http://user:password@proxy.local:0000/";
```

Cek atau hapus proxy:

```
sudo nano /etc/apt/apt.conf
sudo nano /etc/apt/apt.conf.d/01proxy
```

Hapus semua value yang berisi:

```
Acquire::http::Proxy "http://user:password@proxy.local:0000/";
Acquire::https::Proxy "http://user:password@proxy.local:0000/";
```

##### SNAP
Manajer rolling di Ubuntu

```
sudo snap set system proxy.http="http://user:password@proxy.local:0000/"
sudo snap set system proxy.https="http://user:password@proxy.local:0000/"
```

Cek proxy:

```
snap get system proxy
```

Hapus proxy:

```
sudo snap unset system proxy.http
sudo snap unset system proxy.https
```
## Windows
Untuk pengguna Windows 10
1. Pergi ke `Settings`
2. Pilih `Network & Internet` lalu klik `Proxy`
3. Aktifkan toggle proxy yang sesuai dengan yang anda miliki
4. Jika sudah klik `Save`
## Android
Untuk One UI 3 dengan Android 11
### Wifi
1. Pergi ke `Pengaturan Wifi`, lalu pilih ikon `gear`![[
![Screenshot_20260209-155103_Settings](https://github.com/user-attachments/assets/e4b3e646-fc17-4299-8d02-c51ecc2a1b2c)
]]
2. Pilih `Tingkat lanjut` lalu pilih `Proksi`![[
![Screenshot_20260209-155111_Settings](https://github.com/user-attachments/assets/d6453dea-57bb-4872-8076-b61f16c55a5b)
]]
3. Pilih tipe dan masukkan proxy yang sesuai dengan yang anda miliki
4. Jika sudah klik `Simpan`

# Peramban

## Firefox

Jika proxy system tidak berdampak pada browser, ikuti langkah dibawah

1. Klik ikon `garis tiga` di kanan atas lalu pilih `Pengaturan`, bisa juga melalui url `about:preferences`
2. Di tab `Umum` cari `Setelan jaringan`
3. Klik `Setelan`
4. Pilih tipe dan masukkan proxy yang sesuai dengan yang anda miliki
5. Jika sudah klik `Oke`