# PANDUAN LAPANGAN PRAKTIKUM FINAL JARKOM
## Implementasi fisik: 3 MikroTik RouterBOARD, switch, 3 PC, laptop SRV-Yan, laptop manajemen

**Prefix kelompok:** `192.187`  
**Blok:** `192.187.0.0/22`  
**Routing:** OSPFv2  
**Server:** Ubuntu 22.04 pada VMware, bridged ke Ethernet.

> **Aturan praktikum:** PDF menyebut Bagian A dikerjakan di GNS3 terlebih dahulu, Bagian B adalah implementasi riil, dan penggunaan AI/LLM untuk menjawab soal saat pengerjaan dilarang. Panduan ini untuk persiapan dan belajar sebelum sesi. Saat praktikum, ikuti instruksi asisten dan aturan yang berlaku.

## Cara memakai dokumen ini

Setiap langkah menyebutkan:
- **Perangkat:** tempat melakukan pekerjaan.
- **Aplikasi/tempat:** Winbox, CMD Windows, VMware, atau Terminal Ubuntu.
- **Tindakan:** klik, colok kabel, atau ketik perintah.
- **Verifikasi:** hasil yang harus terlihat.

Jangan menyalin perintah ke perangkat yang salah. Jangan lanjut jika hasil verifikasi belum sesuai.

---

# 1. Kenali perangkat dan aplikasi

| Nama topologi | Perangkat fisik | Fungsi |
|---|---|---|
| R1 | MikroTik RouterBOARD 1 | Gateway RhodesIsland |
| R2 | MikroTik RouterBOARD 2 | Gateway Ursus |
| R3 | MikroTik RouterBOARD 3 | Gateway Laterano dan Yan |
| SW-Backbone | Switch Mercusys unmanaged | Menghubungkan ether5 ketiga router dan laptop manajemen |
| RhodesIsland | PC lab 1 | Client LAN R1 |
| Ursus | PC lab 2 | Client LAN R2 |
| Laterano | PC lab 3 | Client LAN R3 |
| SRV-Yan | Laptop kelompok + VM Ubuntu | DNS server dan web server |
| Laptop manajemen | Laptop kelompok lain | Mengakses MikroTik melalui Winbox |
| WAN ITS | Kabel Ethernet ruang LP2 | Uplink ke R1 ether4 |

**Dua laptop yang berbeda:**
- Laptop SRV-Yan menjalankan VMware dan VM Ubuntu.
- Laptop manajemen menjalankan Winbox untuk mengelola router lewat Backbone.

| Aplikasi | Dibuka di | Kegunaan |
|---|---|---|
| Winbox | Laptop manajemen | Konfigurasi MikroTik |
| CMD | PC Windows | `ipconfig`, `ping`, `nslookup` |
| VMware Workstation | Laptop SRV-Yan | Menjalankan Ubuntu |
| Terminal Ubuntu | Di dalam VM | Instal BIND9/NGINX, konfigurasi server |
| Browser | PC client | Membuka `http://www.netics.org` |

**Kenali prompt terminal:**

| Prompt | Artinya |
|---|---|
| `[admin@R1] >` | Terminal RouterOS R1 |
| `[admin@R2] >` | Terminal RouterOS R2 |
| `[admin@R3] >` | Terminal RouterOS R3 |
| `gita@ubuntu:~$` | Terminal Ubuntu |
| `C:\Users\...>` | CMD Windows |

Perintah MikroTik hanya dijalankan di terminal MikroTik. Perintah `sudo`, `apt`, `nano`, `systemctl`, `dig`, dan `curl` dijalankan di Ubuntu. Perintah `ipconfig` dijalankan di CMD Windows.

---

# 2. Siapkan barang dan software

## 2.1 Barang fisik

- [ ] 3 MikroTik RouterBOARD.
- [ ] 1 switch Mercusys unmanaged.
- [ ] 3 PC lab.
- [ ] 1 laptop SRV-Yan.
- [ ] 1 laptop manajemen.
- [ ] Kabel Ethernet untuk semua sambungan.
- [ ] Adaptor daya RouterBOARD dan switch.
- [ ] Kabel WAN ITS dari ruang LP2.
- [ ] VMware + VM Ubuntu 22.04 sudah bisa dijalankan.
- [ ] Winbox tersedia di laptop manajemen.

## 2.2 Software server yang perlu dipasang

Di Ubuntu nanti kita akan memasang:
- `bind9`: DNS server (daemon bernama `named`).
- `bind9-utils`: alat validasi konfigurasi BIND.
- `dnsutils`: menyediakan `dig` dan `nslookup`.
- `nginx`: web server HTTP.

Tidak perlu mengunduh installer dari situs acak. Paket dipasang dari repository Ubuntu menggunakan `apt` setelah Ubuntu memiliki koneksi internet.

---

# 3. Pasang kabel fisik

Ikuti tabel port ini persis. Periksa label ether pada badan router.

| No. | Dari | Ke | Fungsi |
|---:|---|---|---|
| 1 | R1 ether1 | PC RhodesIsland Ethernet | LAN RhodesIsland |
| 2 | R1 ether2 | R2 ether2 | Link R1–R2 |
| 3 | R1 ether3 | R3 ether3 | Link R1–R3 |
| 4 | R2 ether3 | R3 ether2 | Link R2–R3 |
| 5 | R2 ether4 | PC Ursus Ethernet | LAN Ursus |
| 6 | R3 ether1 | Ethernet laptop SRV-Yan | LAN Yan |
| 7 | R3 ether4 | PC Laterano Ethernet | LAN Laterano |
| 8 | R1 ether5 | Port bebas switch | Backbone |
| 9 | R2 ether5 | Port bebas switch | Backbone |
| 10 | R3 ether5 | Port bebas switch | Backbone |
| 11 | Ethernet laptop manajemen | Port bebas switch | Akses Winbox |
| 12 | Kabel WAN ITS | R1 ether4 | Internet/WAN |

Urutan pemasangan:
1. Sambungkan PC RhodesIsland ke R1 ether1.
2. Sambungkan PC Ursus ke R2 ether4.
3. Sambungkan PC Laterano ke R3 ether4.
4. Sambungkan R1 ether2 ke R2 ether2.
5. Sambungkan R1 ether3 ke R3 ether3.
6. Sambungkan R2 ether3 ke R3 ether2.
7. Sambungkan ether5 R1, R2, R3 ke tiga port bebas switch.
8. Sambungkan laptop manajemen ke port bebas switch.
9. Sambungkan Ethernet laptop SRV-Yan ke R3 ether1.
10. Sambungkan WAN ITS ke R1 ether4 hanya pada tahap WAN, sesuai arahan asisten.

Switch adalah unmanaged: tidak perlu dikonfigurasi IP/VLAN. Setelah perangkat menyala, lihat lampu link port. Jika lampu link mati, cek kabel, port, dan daya perangkat sebelum mengatur IP.

---

# 4. Pembagian subnet VLSM dan seluruh IP

## 4.1 Blok kelompok

Sesuai format soal `[IP Prefix].0.0/22`:

- Network: `192.187.0.0/22`
- Mask: `255.255.252.0`
- Rentang: `192.187.0.0`–`192.187.3.255`
- Total: 1024 alamat.

## 4.2 Kebutuhan host

| Segmen | Host |
|---|---:|
| RhodesIsland | 220 |
| Ursus | 150 |
| Laterano | 75 |
| Yan | 20 |
| Backbone | minimal `2^(n+1)`; n=3 router, minimal 16 interface |
| Link R1–R2 | 2 |
| Link R1–R3 | 2 |
| Link R2–R3 | 2 |

## 4.3 Hasil VLSM

| Segmen | Prefix | Mask | Network | Host usable | Broadcast |
|---|---|---|---|---|---|
| RhodesIsland | /24 | 255.255.255.0 | 192.187.0.0 | .0.1–.0.254 | 192.187.0.255 |
| Ursus | /24 | 255.255.255.0 | 192.187.1.0 | .1.1–.1.254 | 192.187.1.255 |
| Laterano | /25 | 255.255.255.128 | 192.187.2.0 | .2.1–.2.126 | 192.187.2.127 |
| Yan | /27 | 255.255.255.224 | 192.187.2.128 | .2.129–.2.158 | 192.187.2.159 |
| Backbone | /27 | 255.255.255.224 | 192.187.2.160 | .2.161–.2.190 | 192.187.2.191 |
| Link R1–R2 | /30 | 255.255.255.252 | 192.187.2.192 | .2.193–.2.194 | 192.187.2.195 |
| Link R1–R3 | /30 | 255.255.255.252 | 192.187.2.196 | .2.197–.2.198 | 192.187.2.199 |
| Link R2–R3 | /30 | 255.255.255.252 | 192.187.2.200 | .2.201–.2.202 | 192.187.2.203 |

## 4.4 IP interface router

| Router | Interface | Tujuan | IP/prefix |
|---|---|---|---|
| R1 | ether1 | RhodesIsland | `192.187.0.1/24` |
| R1 | ether2 | R2 ether2 | `192.187.2.193/30` |
| R1 | ether3 | R3 ether3 | `192.187.2.197/30` |
| R1 | ether4 | WAN ITS | DHCP Client |
| R1 | ether5 | Backbone | `192.187.2.161/27` |
| R2 | ether2 | R1 ether2 | `192.187.2.194/30` |
| R2 | ether3 | R3 ether2 | `192.187.2.201/30` |
| R2 | ether4 | Ursus | `192.187.1.1/24` |
| R2 | ether5 | Backbone | `192.187.2.162/27` |
| R3 | ether1 | SRV-Yan | `192.187.2.129/27` |
| R3 | ether2 | R2 ether3 | `192.187.2.202/30` |
| R3 | ether3 | R1 ether3 | `192.187.2.198/30` |
| R3 | ether4 | Laterano | `192.187.2.1/25` |
| R3 | ether5 | Backbone | `192.187.2.163/27` |

## 4.5 IP client, server, laptop

| Perangkat | IP/cara mendapat IP | Gateway | DNS |
|---|---|---|---|
| RhodesIsland | DHCP `192.187.0.10–254` | `192.187.0.1` | `192.187.2.130` |
| Ursus | DHCP `192.187.1.10–254` | `192.187.1.1` | `192.187.2.130` |
| Laterano | DHCP `192.187.2.10–126` | `192.187.2.1` | `192.187.2.130` |
| VM Ubuntu SRV-Yan | Static lease `192.187.2.130/27` | `192.187.2.129` | `192.187.2.130` |
| Laptop manajemen | Manual `192.187.2.164/27` | `192.187.2.161` | boleh kosong |

## 4.6 DHCP pool

| Router | Pool | Rentang |
|---|---|---|
| R1 | pool-rhodes | `192.187.0.10-192.187.0.254` |
| R2 | pool-ursus | `192.187.1.10-192.187.1.254` |
| R3 | pool-laterano | `192.187.2.10-192.187.2.126` |
| R3 | pool-yan | `192.187.2.131-192.187.2.158` |

`192.187.2.130` sengaja tidak dimasukkan ke pool dinamis karena digunakan static lease SRV-Yan.

---

# 5. Reset router dan siapkan Winbox

## 5.1 Nyalakan perangkat

Nyalakan switch, ketiga router, tiga PC, dan kedua laptop. VM Ubuntu boleh dinyalakan saat masuk tahap SRV-Yan.

## 5.2 Reset RouterBOARD satu per satu

**Perangkat:** laptop manajemen  
**Aplikasi:** Winbox

1. Buka Winbox.
2. Buka tab **Neighbors**.
3. Identifikasi router fisik yang sedang dipegang (R1 dahulu).
4. Cocokkan MAC address yang terlihat.
5. Klik MAC router dan login menggunakan akun yang diberikan asisten.
6. Buka **System → Reset Configuration**.
7. Pastikan benar-benar router yang akan di-reset.
8. Pilih **No Default Configuration** hanya jika asisten meminta/mengizinkan konfigurasi kosong. Jika tidak, ikuti pilihan reset yang diminta asisten.
9. Klik Reset Configuration dan tunggu router reboot.
10. Ulangi untuk R2 dan R3.

Jangan menebak password dan jangan reset router milik kelompok lain. Jika gagal login, minta bantuan asisten.

Setelah reset, buka Neighbors lagi. Jika router di-reset no-defaults, akses awal biasanya memakai MAC address Winbox sampai IP Backbone dibuat.

## 5.3 Atur IP laptop manajemen

**Perangkat:** laptop manajemen  
**Tempat:** Windows

1. Sambungkan Ethernet laptop ke switch Backbone.
2. Tekan `Windows + R`.
3. Ketik `ncpa.cpl`, Enter.
4. Klik kanan adapter **Ethernet** → Properties.
5. Klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.
6. Pilih **Use the following IP address**.
7. Isi:
   - IP: `192.187.2.164`
   - Subnet mask: `255.255.255.224`
   - Gateway: `192.187.2.161`
   - DNS: kosongkan dahulu.
8. Klik OK → Close.

Wi-Fi laptop manajemen boleh tetap aktif, tetapi pastikan IP manual diatur pada Ethernet yang menuju switch, bukan Wi-Fi.

---

# 6. Beri identity dan IP Backbone pada router

Buka Winbox → klik router → **New Terminal**. Pastikan prompt sesuai router.

## 6.1 R1

**Jalankan hanya di terminal R1:**

```routeros
/system identity set name=R1
/ip address add address=192.187.2.161/27 interface=ether5 comment="Backbone"
/system identity print
/ip address print
```

## 6.2 R2

**Jalankan hanya di terminal R2:**

```routeros
/system identity set name=R2
/ip address add address=192.187.2.162/27 interface=ether5 comment="Backbone"
/system identity print
/ip address print
```

## 6.3 R3

**Jalankan hanya di terminal R3:**

```routeros
/system identity set name=R3
/ip address add address=192.187.2.163/27 interface=ether5 comment="Backbone"
/system identity print
/ip address print
```

## 6.4 Tes Backbone

Di terminal R1:

```routeros
/ping 192.187.2.162 count=4
/ping 192.187.2.163 count=4
```

Di terminal R2:

```routeros
/ping 192.187.2.161 count=4
/ping 192.187.2.163 count=4
```

Di terminal R3:

```routeros
/ping 192.187.2.161 count=4
/ping 192.187.2.162 count=4
```

Semua harus mendapat reply. Jika gagal, cek kabel ether5 ke switch, lampu link, IP, dan prefix. Jangan lanjut sebelum Backbone berhasil.

Setelah itu laptop manajemen bisa ping router dari CMD:

```bat
ping 192.187.2.161
ping 192.187.2.162
ping 192.187.2.163
```

---

# 7. Konfigurasi IP interface router

Sebelum menambah IP, cek konfigurasi yang sudah ada. Perintah di bawah mengasumsikan interface yang dipakai belum memiliki IP duplikat dan tidak tergabung dalam bridge default yang mengubah pemetaan port.

Di setiap router:

```routeros
/ip address print
/interface print
/interface bridge print
```

Jika router masih memakai bridge/default config, jangan menghapusnya secara membabi buta. Pastikan dengan asisten apakah perangkat harus di-reset no-defaults atau konfigurasi default harus dibersihkan.

## 7.1 R1

**Winbox → R1 → New Terminal:**

```routeros
/ip address add address=192.187.0.1/24 interface=ether1 comment="LAN RhodesIsland"
/ip address add address=192.187.2.193/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.187.2.197/30 interface=ether3 comment="Link R1-R3"
/ip address print
```

R1 ether5 Backbone sudah diatur.

## 7.2 R2

**Winbox → R2 → New Terminal:**

```routeros
/ip address add address=192.187.2.194/30 interface=ether2 comment="Link R2-R1"
/ip address add address=192.187.2.201/30 interface=ether3 comment="Link R2-R3"
/ip address add address=192.187.1.1/24 interface=ether4 comment="LAN Ursus"
/ip address print
```

## 7.3 R3

**Winbox → R3 → New Terminal:**

```routeros
/ip address add address=192.187.2.129/27 interface=ether1 comment="LAN Yan"
/ip address add address=192.187.2.202/30 interface=ether2 comment="Link R3-R2"
/ip address add address=192.187.2.198/30 interface=ether3 comment="Link R3-R1"
/ip address add address=192.187.2.1/25 interface=ether4 comment="LAN Laterano"
/ip address print
```

## 7.4 Tes link antar-router

R1:

```routeros
/ping 192.187.2.194 count=4
/ping 192.187.2.198 count=4
```

R2:

```routeros
/ping 192.187.2.193 count=4
/ping 192.187.2.202 count=4
```

R3:

```routeros
/ping 192.187.2.197 count=4
/ping 192.187.2.201 count=4
```

Jika gagal, cek kabel dan pasangan IP `/30` sebelum melanjutkan.

---

# 8. Konfigurasi DHCP Server MikroTik

Jalankan tiap blok hanya di router yang disebutkan.

## 8.1 DHCP RhodesIsland — R1

**Winbox → R1 → New Terminal:**

```routeros
/ip pool add name=pool-rhodes ranges=192.187.0.10-192.187.0.254
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
/ip dhcp-server network add address=192.187.0.0/24 gateway=192.187.0.1 dns-server=192.187.2.130
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
```

## 8.2 DHCP Ursus — R2

**Winbox → R2 → New Terminal:**

```routeros
/ip pool add name=pool-ursus ranges=192.187.1.10-192.187.1.254
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
/ip dhcp-server network add address=192.187.1.0/24 gateway=192.187.1.1 dns-server=192.187.2.130
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
```

## 8.3 DHCP Laterano — R3

**Winbox → R3 → New Terminal:**

```routeros
/ip pool add name=pool-laterano ranges=192.187.2.10-192.187.2.126
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no
/ip dhcp-server network add address=192.187.2.0/25 gateway=192.187.2.1 dns-server=192.187.2.130
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
```

## 8.4 DHCP Yan — R3

**Winbox → R3 → New Terminal:**

```routeros
/ip pool add name=pool-yan ranges=192.187.2.131-192.187.2.158
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no
/ip dhcp-server network add address=192.187.2.128/27 gateway=192.187.2.129 dns-server=192.187.2.130
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
```

DHCP server harus aktif. Jika tidak running, periksa IP gateway interface dan link fisik.

---

# 9. Atur tiga PC agar menerima DHCP

Lakukan satu per satu pada PC masing-masing. Ketiga PC harus memakai Automatic DHCP, bukan IP manual.

## 9.1 PC RhodesIsland

**Perangkat:** PC RhodesIsland  
**Tempat:** Windows Settings

1. Pastikan kabel PC ke R1 ether1.
2. Tekan `Windows + R`.
3. Ketik `ncpa.cpl`, Enter.
4. Klik kanan **Ethernet** → Properties.
5. Klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.
6. Pilih **Obtain an IP address automatically**.
7. Pilih **Obtain DNS server address automatically**.
8. Klik OK → Close.

Buka CMD (Start → ketik `cmd`), lalu:

```bat
ipconfig /release
ipconfig /renew
ipconfig /all
```

Harus mendapat:
- IP `192.187.0.x`
- Mask `255.255.255.0`
- Gateway `192.187.0.1`
- DNS `192.187.2.130`

Catat IP aktualnya.

## 9.2 PC Ursus

Kabel PC Ursus harus menuju R2 ether4. Ulangi langkah Ethernet IPv4 Automatic di atas.

Di CMD PC Ursus:

```bat
ipconfig /release
ipconfig /renew
ipconfig /all
```

Harus mendapat:
- IP `192.187.1.x`
- Mask `255.255.255.0`
- Gateway `192.187.1.1`
- DNS `192.187.2.130`

Catat IP aktualnya.

## 9.3 PC Laterano

Kabel PC Laterano harus menuju R3 ether4. Ulangi langkah Ethernet IPv4 Automatic.

Di CMD PC Laterano:

```bat
ipconfig /release
ipconfig /renew
ipconfig /all
```

Harus mendapat:
- IP `192.187.2.10–192.187.2.126`
- Mask `255.255.255.128`
- Gateway `192.187.2.1`
- DNS `192.187.2.130`

Catat IP aktualnya.

## 9.4 Jika PC tidak mendapat IP

Jangan langsung memasukkan IP manual. Cek kabel, port, Automatic DHCP, DHCP server aktif, dan pool. Di router terkait jalankan:

```routeros
/ip dhcp-server lease print
```

Jika PC tidak muncul, router belum menerima permintaan DHCP dari PC tersebut.

---

# 10. Siapkan VMware dan Ubuntu SRV-Yan

Bagian ini dikerjakan di **laptop SRV-Yan**, bukan laptop manajemen.

## 10.1 Sambungkan Ethernet laptop

Sambungkan kabel Ethernet laptop SRV-Yan ke **R3 ether1**. Jangan sambungkan ke switch Backbone.

## 10.2 Atur VMware menjadi Bridged

**Perangkat:** laptop SRV-Yan  
**Aplikasi:** VMware Workstation  
**VM:** Ubuntu 22.04

1. Matikan VM Ubuntu (Power Off), bukan hanya suspend.
2. Buka VMware Workstation.
3. Pilih VM Ubuntu.
4. Klik **Edit virtual machine settings**.
5. Pilih **Network Adapter**.
6. Pilih **Bridged: Connected directly to the physical network**.
7. Jika tersedia, centang **Replicate physical network connection state**.
8. Pastikan adapter Connected.
9. Klik OK.
10. Jalankan VM Ubuntu dan login.

Jangan pilih NAT. Mode NAT tidak menjadikan VM sebagai perangkat langsung di LAN Yan seperti yang diminta soal. Jika VMware menyediakan pilihan adapter fisik tertentu, pilih Ethernet yang benar, bukan Wi-Fi.

## 10.3 Buka Terminal Ubuntu

Di dalam VM Ubuntu tekan `Ctrl + Alt + T`.

Cek interface:

```bash
ip -br link
ip -br address
```

Cari nama Ethernet VM, misalnya `ens33`, `ens160`, atau `enp2s0`. Jangan menebak nama interface.

## 10.4 Catat MAC address VM

Misalnya interface VM bernama `ens33`, jalankan:

```bash
ip link show ens33
```

Ganti `ens33` sesuai nama interface milikmu. Cari bagian `link/ether`, misalnya `00:0c:29:aa:bb:cc`.

Catat MAC address tersebut. Yang dipakai adalah MAC interface VM, bukan MAC Wi-Fi atau Ethernet Windows host.

## 10.5 Atur Ubuntu ke DHCP

Jika Ubuntu Desktop:
1. Klik ikon jaringan di kanan atas.
2. Buka Wired Settings.
3. Klik roda gigi pada koneksi Wired.
4. Tab IPv4.
5. Pilih Automatic (DHCP).
6. Apply.
7. Reconnect Wired.

Jika Ubuntu Server tanpa GUI, lihat dahulu nama interface dan file Netplan:

```bash
ip -br link
ls /etc/netplan/
```

Edit YAML yang memang dipakai, gunakan nama interface yang benar dan `dhcp4: true`. Jangan menimpa konfigurasi lain tanpa memeriksanya. Setelah edit:

```bash
sudo netplan try
```

---

# 11. Buat DHCP static lease untuk SRV-Yan

**Perangkat:** R3  
**Tempat:** Winbox → New Terminal R3

Ganti MAC contoh dengan MAC asli VM Ubuntu:

```routeros
/ip dhcp-server lease add server=dhcp-yan mac-address=00:0c:29:aa:bb:cc address=192.187.2.130 comment="SRV-Yan"
```

Cek:

```routeros
/ip dhcp-server lease print
```

Pastikan MAC VM terikat ke IP `192.187.2.130`. IP tersebut berada di luar pool dinamis `192.187.2.131–192.187.2.158`.

Jika MAC sudah memiliki lease dinamis, cari lease berdasarkan MAC itu. Ubah lease yang benar menjadi static atau hapus lease lama sesuai arahan asisten, lalu tetapkan `.130`. Jangan membuat dua lease untuk MAC yang sama.

Di Terminal Ubuntu, reconnect Wired lalu cek:

```bash
ip -br address
ip route
```

Harus terlihat `192.187.2.130/27` dan default route melalui `192.187.2.129`.

Tes dari Ubuntu:

```bash
ping -c 4 192.187.2.129
```

Jika gagal, cek VMware Bridged, adapter Connected, kabel ke R3 ether1, DHCP Yan, dan kecocokan MAC.

---

# 12. Konfigurasi OSPFv2

Ketentuan soal: OSPF pada R1/R2/R3; link antar-router point-to-point; LAN dan Backbone passive; uplink tidak diikutkan; tidak boleh ada static route antar-router.

## 12.1 R1

**Winbox → R1 → New Terminal:**

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=1.1.1.1 originate-default=if-installed
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add area=backbone interfaces=ether2 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether3 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether1 passive=yes
/routing ospf interface-template add area=backbone interfaces=ether5 passive=yes
```

ether4 adalah WAN, jangan masukkan ke OSPF.

## 12.2 R2

**Winbox → R2 → New Terminal:**

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=2.2.2.2
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add area=backbone interfaces=ether2 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether3 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether4 passive=yes
/routing ospf interface-template add area=backbone interfaces=ether5 passive=yes
```

## 12.3 R3

**Winbox → R3 → New Terminal:**

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=3.3.3.3
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add area=backbone interfaces=ether2 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether3 type=ptp
/routing ospf interface-template add area=backbone interfaces=ether1 passive=yes
/routing ospf interface-template add area=backbone interfaces=ether4 passive=yes
/routing ospf interface-template add area=backbone interfaces=ether5 passive=yes
```

## 12.4 Verifikasi OSPF

Di setiap router:

```routeros
/routing ospf interface-template print
/routing ospf neighbor print
/ip route print
```

Hasil:
- R1 melihat R2 dan R3.
- R2 melihat R1 dan R3.
- R3 melihat R1 dan R2.
- Neighbor harus menjadi `Full`.
- Rute LAN router lain muncul sebagai rute OSPF.

Jika belum Full, periksa kabel, ping link `/30`, router ID unik, area `0.0.0.0`, `type=ptp`, dan firewall input. Jangan membuat static route antar-router untuk menutupi OSPF yang gagal.

---

# 13. Uji ping seluruh client

Lakukan setelah DHCP dan OSPF berhasil.

## 13.1 Catat IP aktual

Pada setiap PC Windows, CMD:

```bat
ipconfig
```

Catat IP RhodesIsland, Ursus, dan Laterano. Pada Ubuntu:

```bash
ip -br address
```

SRV-Yan harus `192.187.2.130`.

## 13.2 Tes gateway

PC RhodesIsland — CMD:

```bat
ping 192.187.0.1
```

PC Ursus — CMD:

```bat
ping 192.187.1.1
```

PC Laterano — CMD:

```bat
ping 192.187.2.1
```

Ubuntu SRV-Yan — Terminal Ubuntu:

```bash
ping -c 4 192.187.2.129
```

## 13.3 Tes antar-client

Ganti placeholder dengan IP aktual.

Dari RhodesIsland — CMD:

```bat
ping IP_URSUS
ping IP_LATERANO
ping 192.187.2.130
```

Dari Ursus — CMD:

```bat
ping IP_RHODES
ping IP_LATERANO
ping 192.187.2.130
```

Dari Laterano — CMD:

```bat
ping IP_RHODES
ping IP_URSUS
ping 192.187.2.130
```

Dari Ubuntu SRV-Yan — Terminal:

```bash
ping -c 4 IP_RHODES
ping -c 4 IP_URSUS
ping -c 4 IP_LATERANO
```

Sebelum firewall policy diterapkan, seluruh client seharusnya bisa saling ping sesuai tugas Bagian A. Jika gateway bisa diping tetapi LAN lain tidak, cek OSPF route, default gateway client, firewall Windows, dan firewall MikroTik.

---

# 14. Sambungkan WAN ITS, DHCP Client, dan NAT

Pada GNS3 soal menggunakan NAT1. Pada perangkat fisik, PDF meminta node NAT diganti WAN ITS dari kabel Ethernet ruang LP2.

## 14.1 Sambungkan WAN

Saat diizinkan asisten, sambungkan kabel WAN ITS ke **R1 ether4**.

## 14.2 DHCP Client pada R1

**Winbox → R1 → New Terminal**

Periksa dahulu:

```routeros
/ip dhcp-client print
```

Jika belum ada DHCP client pada ether4:

```routeros
/ip dhcp-client add interface=ether4 add-default-route=yes default-route-distance=1 use-peer-dns=no disabled=no
```

Cek:

```routeros
/ip dhcp-client print detail
/ip address print
/ip route print where dst-address=0.0.0.0/0
```

R1 harus mendapat alamat dari WAN ITS dan default route.

## 14.3 NAT masquerade pada R1

Periksa:

```routeros
/ip firewall nat print
```

Jika belum ada rule masquerade untuk ether4:

```routeros
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT WAN ITS"
```

Cek:

```routeros
/ip firewall nat print
```

## 14.4 Cek default route R2/R3

R1 sudah memakai `originate-default=if-installed` pada OSPF instance. Setelah R1 menerima default route, periksa di R2 dan R3:

```routeros
/ip route print where dst-address=0.0.0.0/0
```

Default route harus diterima melalui OSPF. Jangan membuat static route antar-router.

---

# 15. Instal BIND9 dan NGINX di Ubuntu SRV-Yan

**Semua perintah pada bagian ini dijalankan di Terminal Ubuntu VM SRV-Yan, bukan CMD Windows dan bukan terminal MikroTik.**

## 15.1 Pastikan Ubuntu punya koneksi

```bash
ip -br address
ip route
ping -c 4 192.187.2.129
```

Setelah WAN/NAT berjalan, tes internet:

```bash
ping -c 4 1.1.1.1
```

Jika internet belum tersedia, selesaikan WAN/NAT/routing atau minta arahan asisten sebelum instal paket.

## 15.2 Update repository

```bash
sudo apt update
```

Jika diminta password Ubuntu, ketik password lalu Enter. Karakter password memang tidak terlihat.

## 15.3 Instal paket DNS dan web server

```bash
sudo apt install bind9 bind9-utils dnsutils nginx -y
```

Paket yang dipasang:
- `bind9`: layanan DNS server.
- `bind9-utils`: validasi file konfigurasi DNS.
- `dnsutils`: perintah `dig` dan `nslookup`.
- `nginx`: web server.

Tunggu sampai instalasi selesai.

## 15.4 Cek service

```bash
systemctl is-active bind9
systemctl is-active nginx
```

Jika belum aktif:

```bash
sudo systemctl enable --now bind9
sudo systemctl enable --now nginx
```

Cek lagi:

```bash
systemctl status bind9
systemctl status nginx
```

Tekan `q` untuk keluar dari tampilan status.

---

# 16. Konfigurasi DNS authoritative BIND9

DNS yang diminta:
- Zona: `netics.org`
- `ns1.netics.org` → `192.187.2.130`
- `www.netics.org` → `192.187.2.130`
- Forwarders: `1.1.1.1` atau `8.8.8.8`.

Semua langkah dilakukan di Terminal Ubuntu SRV-Yan.

## 16.1 Edit named.conf.options

```bash
sudo nano /etc/bind/named.conf.options
```

Cari blok `options { ... };`, selaraskan menjadi:

```conf
options {
        directory "/var/cache/bind";

        recursion yes;
        allow-query { any; };

        forwarders {
                1.1.1.1;
                8.8.8.8;
        };

        dnssec-validation auto;

        listen-on { any; };
        listen-on-v6 { any; };
};
```

Jangan membuat dua blok `options`. Simpan dengan `Ctrl+O`, Enter, lalu `Ctrl+X`.

## 16.2 Edit named.conf.local

```bash
sudo nano /etc/bind/named.conf.local
```

Tambahkan:

```conf
zone "netics.org" {
        type master;
        file "/etc/bind/db.netics.org";
};
```

Simpan `Ctrl+O`, Enter, `Ctrl+X`.

## 16.3 Buat db.netics.org

```bash
sudo nano /etc/bind/db.netics.org
```

Isi:

```dns
$TTL 86400
@       IN      SOA     ns1.netics.org. admin.netics.org. (
                        2026121101 ; Serial
                        3600       ; Refresh
                        1800       ; Retry
                        604800     ; Expire
                        86400 )    ; Negative Cache TTL

@       IN      NS      ns1.netics.org.
ns1     IN      A       192.187.2.130
www     IN      A       192.187.2.130
```

Simpan. Jika file zona diedit lagi, naikkan angka serial.

## 16.4 Validasi konfigurasi

```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
```

`named-checkconf` tidak boleh menampilkan error. `named-checkzone` harus menyatakan zona berhasil dimuat/OK.

Jika error, jangan restart dulu. Periksa tanda titik koma, kurung kurawal, nama file, dan alamat IP.

## 16.5 Restart BIND

```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```

Harus `active (running)`.

## 16.6 Tes DNS dari server sendiri

```bash
dig @127.0.0.1 ns1.netics.org
dig @127.0.0.1 www.netics.org
nslookup www.netics.org 127.0.0.1
```

Jawaban A record untuk keduanya harus `192.187.2.130`.

---

# 17. Konfigurasi NGINX dan file index.html

PDF meminta NGINX melayani `www.netics.org` menggunakan file `index.html` yang ditautkan dari soal.

## 17.1 Unduh file index.html dari PDF

1. Buka PDF Praktikum Final.
2. Buka halaman Bagian A yang berisi tugas DNS dan HTTP.
3. Klik tautan **“ini”** setelah kalimat yang menyebut `file index.html ini`.
4. Unduh `index.html`.
5. Simpan file di laptop SRV-Yan atau langsung di Ubuntu VM.
6. Jangan mengganti file soal dengan halaman buatan sendiri. Jika tautan tidak bisa dibuka, minta file tersebut dari asisten.

## 17.2 Buat folder website

Di Terminal Ubuntu:

```bash
sudo mkdir -p /var/www/netics
```

Jika file berada di folder Downloads Ubuntu, periksa:

```bash
ls ~/Downloads
```

Jika terlihat `index.html`, salin:

```bash
sudo cp ~/Downloads/index.html /var/www/netics/index.html
```

Jika file ada di folder lain, sesuaikan lokasi sumber. Jika file masih di Windows host, gunakan shared folder VMware atau unduh file langsung dari browser Ubuntu VM.

Cek:

```bash
ls -l /var/www/netics/
```

Pastikan `index.html` terlihat.

## 17.3 Buat server block NGINX

```bash
sudo nano /etc/nginx/sites-available/netics.org
```

Isi:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name www.netics.org;

    root /var/www/netics;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Simpan.

## 17.4 Aktifkan konfigurasi website

```bash
sudo ln -s /etc/nginx/sites-available/netics.org /etc/nginx/sites-enabled/netics.org
```

Jika muncul pesan file sudah ada, jangan ulangi terus. Periksa:

```bash
ls -l /etc/nginx/sites-enabled/
```

Jika default site bertabrakan, nonaktifkan symlink default:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Perintah tersebut menghapus symlink default, bukan file website `netics.org`.

## 17.5 Tes dan restart NGINX

```bash
sudo nginx -t
```

Jika syntax OK dan test successful:

```bash
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Harus `active (running)`.

## 17.6 Tes dari Ubuntu

```bash
curl -I http://127.0.0.1
curl http://127.0.0.1
```

Respons HTTP harus berhasil dan isi HTML tampil.

---

# 18. Tes DNS dan website dari tiga PC

Pastikan DHCP network pada setiap router membagikan DNS `192.187.2.130`.

Pada setiap PC Windows, buka CMD:

```bat
ipconfig /release
ipconfig /renew
ipconfig /all
```

Pastikan DNS Servers menunjukkan `192.187.2.130`.

## 18.1 Dari PC RhodesIsland

CMD:

```bat
nslookup www.netics.org
nslookup www.netics.org 192.187.2.130
```

Buka browser dan akses:

```text
http://www.netics.org
```

## 18.2 Dari PC Ursus

CMD:

```bat
nslookup www.netics.org
nslookup www.netics.org 192.187.2.130
```

Buka `http://www.netics.org`.

## 18.3 Dari PC Laterano

CMD:

```bat
nslookup www.netics.org
nslookup www.netics.org 192.187.2.130
```

Buka `http://www.netics.org`.

Hasil yang diharapkan: ketiga PC mendapatkan jawaban DNS `192.187.2.130` dan halaman NGINX tampil.

Jika DNS gagal:
- Cek `systemctl status bind9`.
- Cek `named-checkconf` dan `named-checkzone`.
- Cek DNS yang dibagikan DHCP.
- Cek akses UDP/TCP port 53.

Jika DNS sukses tetapi web gagal:
- Cek `systemctl status nginx`.
- Cek `sudo nginx -t`.
- Cek `curl -I http://127.0.0.1`.
- Cek firewall TCP port 80.

---

# 19. Firewall sesuai Policy Access

Terapkan setelah routing, ping, DNS, dan HTTP berhasil. Firewall dapat mengubah hasil pengujian.

| No. | Sumber → Tujuan | Layanan | Action |
|---:|---|---|---|
| 1 | Seluruh ruang → SRV-Yan | DNS UDP/TCP 53, HTTP TCP 80, ICMP | Accept |
| 2 | RhodesIsland → SRV-Yan | SSH TCP 22 | Accept |
| 3 | Ruang lain → SRV-Yan | Layanan selain yang di atas | Drop |
| 4 | Ursus → semua tujuan selain SRV-Yan | Semua layanan | Drop |
| 5 | RhodesIsland dan Laterano → Ursus | Semua layanan | Accept |

## 19.1 Router yang dilewati

- RhodesIsland masuk ke R1 ether1.
- Ursus masuk ke R2 ether4.
- Laterano masuk ke R3 ether4.
- SRV-Yan berada di belakang R3 ether1.

Kebijakan sumber diterapkan pada router gateway sumber sesuai jalur trafik.

## 19.2 Buat address-list ruang

Jalankan pada R1, R2, dan R3. Pastikan belum ada list dengan nama yang sama agar tidak membuat duplikat.

```routeros
/ip firewall address-list add list=ALL-ROOMS address=192.187.0.0/24 comment="RhodesIsland"
/ip firewall address-list add list=ALL-ROOMS address=192.187.1.0/24 comment="Ursus"
/ip firewall address-list add list=ALL-ROOMS address=192.187.2.0/25 comment="Laterano"
```

## 19.3 Established/related dan invalid

Periksa rule yang sudah ada:

```routeros
/ip firewall filter print
```

Jika belum ada rule setara, tambahkan pada masing-masing router:

```routeros
/ip firewall filter add chain=forward action=accept connection-state=established,related comment="FWD established related"
/ip firewall filter add chain=forward action=drop connection-state=invalid comment="FWD drop invalid"
```

Established/related harus berada sebelum rule drop policy.

## 19.4 Allow DNS UDP 53 ke SRV-Yan

Pada R1, R2, dan R3:

```routeros
/ip firewall filter add chain=forward action=accept src-address-list=ALL-ROOMS dst-address=192.187.2.130 protocol=udp dst-port=53 comment="Allow DNS UDP to SRV-Yan"
```

## 19.5 Allow DNS TCP 53 dan HTTP TCP 80

Pada R1, R2, dan R3:

```routeros
/ip firewall filter add chain=forward action=accept src-address-list=ALL-ROOMS dst-address=192.187.2.130 protocol=tcp dst-port=53,80 comment="Allow DNS TCP and HTTP to SRV-Yan"
```

## 19.6 Allow ICMP ke SRV-Yan

Pada R1, R2, dan R3:

```routeros
/ip firewall filter add chain=forward action=accept src-address-list=ALL-ROOMS dst-address=192.187.2.130 protocol=icmp comment="Allow ICMP to SRV-Yan"
```

## 19.7 Allow SSH hanya RhodesIsland

Pada R1, R2, dan R3:

```routeros
/ip firewall filter add chain=forward action=accept src-address=192.187.0.0/24 dst-address=192.187.2.130 protocol=tcp dst-port=22 comment="Allow SSH RhodesIsland to SRV-Yan"
```

## 19.8 Drop layanan lain ke SRV-Yan

Pada R1, R2, dan R3, setelah seluruh rule allow di atas:

```routeros
/ip firewall filter add chain=forward action=drop src-address-list=ALL-ROOMS dst-address=192.187.2.130 log=yes log-prefix="DROP-SRV-YAN " comment="Drop other services to SRV-Yan"
```

## 19.9 Drop Ursus ke tujuan selain SRV-Yan

Pada R2:

```routeros
/ip firewall filter add chain=forward action=drop src-address=192.187.1.0/24 dst-address=!192.187.2.130 log=yes log-prefix="DROP-URSUS " comment="Ursus drop destinations except SRV-Yan"
```

Rule ini diletakkan setelah allow DNS/HTTP/ICMP menuju SRV-Yan dan drop layanan lain ke SRV-Yan.

## 19.10 Allow RhodesIsland dan Laterano ke Ursus

Pada R1:

```routeros
/ip firewall filter add chain=forward action=accept src-address=192.187.0.0/24 dst-address=192.187.1.0/24 comment="RhodesIsland to Ursus allow"
```

Pada R3:

```routeros
/ip firewall filter add chain=forward action=accept src-address=192.187.2.0/25 dst-address=192.187.1.0/24 comment="Laterano to Ursus allow"
```

Rule allow harus berada sebelum rule drop lain yang bisa cocok dengan trafik tersebut. Balasan koneksi ditangani established/related.

## 19.11 Periksa urutan dan log

Pada masing-masing router:

```routeros
/ip firewall filter print
/ip firewall filter print stats
/log print where message~"DROP"
```

Jangan menebak nomor rule ketika memindahkan urutan. Periksa `print` dan identifikasi rule berdasarkan comment. Hindari duplikasi rule jika rule yang setara sudah ada.

---

# 20. Matriks pengujian firewall: jalankan dari PC mana?

Gunakan IP aktual PC yang dicatat sebelumnya.

| Tes | Jalankan dari | Perintah/aksi | Hasil |
|---|---|---|---|
| DNS ke SRV-Yan | RhodesIsland | `nslookup www.netics.org 192.187.2.130` | Berhasil |
| DNS ke SRV-Yan | Ursus | `nslookup www.netics.org 192.187.2.130` | Berhasil |
| DNS ke SRV-Yan | Laterano | `nslookup www.netics.org 192.187.2.130` | Berhasil |
| HTTP ke SRV-Yan | RhodesIsland | Browser `http://www.netics.org` | Berhasil |
| HTTP ke SRV-Yan | Ursus | Browser `http://www.netics.org` | Berhasil |
| HTTP ke SRV-Yan | Laterano | Browser `http://www.netics.org` | Berhasil |
| ICMP ke SRV-Yan | Semua PC | `ping 192.187.2.130` | Berhasil |
| SSH ke SRV-Yan | RhodesIsland | `ssh <user>@192.187.2.130` | Diizinkan jika SSH server aktif |
| SSH ke SRV-Yan | Ursus | `ssh <user>@192.187.2.130` | Diblokir |
| SSH ke SRV-Yan | Laterano | `ssh <user>@192.187.2.130` | Diblokir |
| RhodesIsland ke Ursus | RhodesIsland | `ping IP_URSUS` | Diizinkan |
| Laterano ke Ursus | Laterano | `ping IP_URSUS` | Diizinkan |
| Ursus ke RhodesIsland | Ursus | `ping IP_RHODES` | Diblokir |
| Ursus ke Laterano | Ursus | `ping IP_LATERANO` | Diblokir |

**Catatan SSH:** pastikan Ubuntu benar-benar memiliki layanan SSH yang berjalan jika pengujian SSH diminta. Jangan menyimpulkan firewall salah sebelum memastikan service port 22 memang aktif. Ikuti arahan asisten untuk menyiapkan OpenSSH Server.

---

# 21. Backup konfigurasi MikroTik

Lakukan setelah semua konfigurasi final selesai.

## 21.1 R1

**Winbox → R1 → New Terminal:**

```routeros
/system backup save name=R1-final
/export file=R1-final
/file print
```

File yang diharapkan: `R1-final.backup` dan `R1-final.rsc`.

## 21.2 R2

**Winbox → R2 → New Terminal:**

```routeros
/system backup save name=R2-final
/export file=R2-final
/file print
```

File: `R2-final.backup` dan `R2-final.rsc`.

## 21.3 R3

**Winbox → R3 → New Terminal:**

```routeros
/system backup save name=R3-final
/export file=R3-final
/file print
```

File: `R3-final.backup` dan `R3-final.rsc`.

## 21.4 Salin file ke laptop manajemen

1. Buka Winbox ke router.
2. Buka menu **Files**.
3. Cari file `.backup` dan `.rsc`.
4. Salin/drag file ke folder laptop manajemen.
5. Buat folder `Backup-Praktikum-Final`.
6. Ulangi untuk R1, R2, R3.
7. Pastikan keenam file ada di laptop dan ukuran file tidak 0 KB.

Jangan hanya membiarkan backup tersimpan di router.

---

# 22. Checklist akhir

## Fisik
- [ ] R1 ether1 ke RhodesIsland.
- [ ] R1 ether2 ke R2 ether2.
- [ ] R1 ether3 ke R3 ether3.
- [ ] R2 ether3 ke R3 ether2.
- [ ] R2 ether4 ke Ursus.
- [ ] R3 ether1 ke laptop SRV-Yan.
- [ ] R3 ether4 ke Laterano.
- [ ] Ether5 R1/R2/R3 ke switch.
- [ ] Laptop manajemen ke switch.
- [ ] R1 ether4 ke WAN ITS saat tahap WAN.

## IP/DHCP
- [ ] Semua IP router sesuai tabel.
- [ ] Backbone saling ping.
- [ ] DHCP keempat segmen aktif.
- [ ] Ketiga PC menerima IP dari pool yang benar.
- [ ] VM Ubuntu memperoleh static lease `192.187.2.130`.
- [ ] MAC static lease cocok dengan MAC VM.
- [ ] DNS client `192.187.2.130`.

## OSPF/WAN
- [ ] Neighbor OSPF R1-R2 Full.
- [ ] Neighbor OSPF R1-R3 Full.
- [ ] Neighbor OSPF R2-R3 Full.
- [ ] Link antar-router point-to-point.
- [ ] LAN dan Backbone passive.
- [ ] WAN tidak diikutkan OSPF.
- [ ] Tidak ada static route antar-router.
- [ ] R1 ether4 mendapat DHCP WAN.
- [ ] NAT masquerade aktif.
- [ ] Default route tersebar ke R2/R3 melalui OSPF.

## DNS/HTTP
- [ ] BIND9 aktif.
- [ ] `named-checkconf` tidak error.
- [ ] `named-checkzone` sukses.
- [ ] `ns1.netics.org` → `192.187.2.130`.
- [ ] `www.netics.org` → `192.187.2.130`.
- [ ] NGINX aktif.
- [ ] File index.html dari PDF berada di `/var/www/netics/index.html`.
- [ ] Website terbuka dari ketiga PC.

## Firewall/backup
- [ ] Established/related diterima.
- [ ] Invalid ditolak.
- [ ] DNS, HTTP, ICMP ke SRV-Yan diterima.
- [ ] SSH ke SRV-Yan hanya dari RhodesIsland.
- [ ] Layanan lain ke SRV-Yan ditolak.
- [ ] Ursus ke tujuan selain SRV-Yan ditolak.
- [ ] RhodesIsland dan Laterano ke Ursus diterima.
- [ ] Log drop terlihat.
- [ ] Backup `.backup` dan `.rsc` ketiga router sudah disalin.

---

# 23. Troubleshooting cepat

## Winbox tidak menemukan router
- Pastikan laptop manajemen tersambung ke switch/router yang benar.
- Pastikan router menyala dan kabel/link aktif.
- Refresh tab Neighbors.
- Setelah reset, coba MAC address Winbox sesuai arahan asisten.

## PC tidak mendapat IP
- Pastikan kabel PC masuk ke port yang benar.
- Pastikan IPv4 Windows Automatic.
- Pastikan DHCP server aktif.
- Cek `/ip dhcp-server lease print` pada router LAN terkait.

## Ubuntu tidak mendapat IP
- VMware harus Bridged, bukan NAT.
- Adapter Connected.
- Bridged memakai Ethernet fisik.
- Kabel laptop menuju R3 ether1.
- Static lease memakai MAC VM yang benar.

## OSPF tidak Full
- Cek kabel dan ping IP link `/30`.
- Cek router ID unik.
- Cek area ID sama `0.0.0.0`.
- Cek interface link `type=ptp`.
- Cek firewall input tidak memblokir OSPF.

## Antar-LAN tidak bisa ping
- Pastikan ping gateway lokal berhasil.
- Pastikan OSPF Full.
- Cek rute OSPF.
- Cek gateway PC.
- Cek firewall OS PC dan firewall MikroTik.

## DNS gagal
Di Ubuntu:

```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
systemctl status bind9
dig @127.0.0.1 www.netics.org
```

Di PC:

```bat
ipconfig /all
nslookup www.netics.org 192.187.2.130
```

## Website gagal
Di Ubuntu:

```bash
sudo nginx -t
systemctl status nginx
curl -I http://127.0.0.1
```

Di PC:

```bat
ping 192.187.2.130
nslookup www.netics.org
```

---

# 24. Ringkasan: perangkat mana menjalankan apa?

| Pekerjaan | Perangkat | Tempat menjalankan |
|---|---|---|
| Reset router | R1/R2/R3 | Winbox |
| Identity + IP router | R1/R2/R3 | Winbox → New Terminal |
| DHCP Server | R1/R2/R3 | Winbox → New Terminal |
| IP otomatis | RhodesIsland/Ursus/Laterano | Windows Ethernet settings |
| Cek IP PC | Masing-masing PC | CMD |
| Bridged VM | Laptop SRV-Yan | VMware Workstation |
| Cek MAC/IP server | VM Ubuntu | Terminal Ubuntu |
| Static lease | R3 | Winbox → New Terminal |
| OSPF | R1/R2/R3 | Winbox → New Terminal |
| Tes ping client | PC sesuai sumber / Ubuntu | CMD / Terminal Ubuntu |
| DHCP WAN + NAT | R1 | Winbox → New Terminal |
| Instal BIND/NGINX | VM Ubuntu | Terminal Ubuntu |
| Edit file DNS/NGINX | VM Ubuntu | Terminal Ubuntu dengan `nano` |
| Tes DNS | Ketiga PC | CMD |
| Tes website | Ketiga PC | Browser |
| Firewall | R1/R2/R3 | Winbox → New Terminal |
| Tes policy | PC sesuai tabel tes | CMD / browser / SSH |
| Backup | R1/R2/R3 | Winbox → New Terminal + Files |

---

# 25. Urutan kerja dari awal sampai akhir

1. Baca topologi dan tabel IP.
2. Siapkan perangkat dan kabel.
3. Reset RouterBOARD sesuai arahan asisten.
4. Beri identity R1/R2/R3.
5. Atur IP ether5 Backbone.
6. Atur IP laptop manajemen dan tes akses ketiga router.
7. Atur IP interface lainnya.
8. Tes link antar-router.
9. Buat DHCP Server di R1, R2, R3.
10. Atur tiga PC ke DHCP otomatis.
11. Atur VMware Ubuntu ke Bridged Ethernet.
12. Catat MAC VM Ubuntu.
13. Buat static lease `192.187.2.130` di R3.
14. Pastikan Ubuntu memperoleh IP tersebut.
15. Konfigurasi OSPF di ketiga router.
16. Pastikan neighbor Full.
17. Tes ping seluruh client.
18. Sambungkan WAN ITS ke R1 ether4.
19. Aktifkan DHCP Client dan NAT di R1.
20. Pastikan default route tersebar melalui OSPF.
21. Di Ubuntu jalankan `sudo apt update`.
22. Instal BIND9, bind9-utils, dnsutils, NGINX.
23. Konfigurasi DNS authoritative `netics.org`.
24. Konfigurasi NGINX menggunakan `index.html` dari PDF.
25. Tes DNS dan website dari ketiga PC.
26. Terapkan firewall.
27. Jalankan seluruh tes firewall dari PC sumber yang benar.
28. Periksa log drop.
29. Simpan backup biner dan export `.rsc` ketiga router.
30. Periksa checklist akhir.

---

## Acuan dokumen

Berdasarkan **Praktikum Final Jaringan Komputer**:
- Halaman 2–3: topologi, node, perangkat, pemetaan port.
- Halaman 3–4: kebutuhan host dan Backbone.
- Halaman 5–6: tugas Bagian A, OSPF, DHCP, WAN/NAT, BIND, NGINX, DNS, firewall, backup, Policy Access.
- Halaman 7: implementasi riil RouterBOARD, switch Mercusys, PC fisik, VM Ubuntu bridged, laptop manajemen, dan WAN ITS.

Tabel IP memakai prefix kelompok `192.187` yang diberikan pengguna. Perintah implementasi harus dicocokkan dengan versi RouterOS, kondisi awal router, versi Ubuntu, dan arahan asisten.
