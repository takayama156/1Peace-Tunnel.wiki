Panduan cepat setup proxy

### Daftar Isi
- Sistem Operasi
    - [Linux](https://gist.github.com/takayama156/b2ace5020004dfb8c39fdf3eb3a202ed)
    - Windows
    - Android
- Peramban Desktop
    - [Firefox](https://gist.github.com/takayama156/25d00ace491269869e4df322ea2f850e)

## Sistem Operasi
### Linux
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

##### Arti
Value diatas adalah contoh, ganti dengan yang anda miliki.

| Value       | Mangsud       |
| ----------- | ------------- |
| user        | Nama pengguna |
| password    | Kata sandi    |
| proxy.local | Domain proxy  |
| 0000        | Port          |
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

