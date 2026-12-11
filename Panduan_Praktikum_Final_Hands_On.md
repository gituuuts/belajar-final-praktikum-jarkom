# Panduan Praktikum Final Jaringan Komputer --- Implementasi Fisik

> **Target:** membangun topologi Bagian B menggunakan 3 MikroTik
> RouterBOARD, 1 switch Mercusys unmanaged, 3 PC lab (RhodesIsland,
> Laterano, Ursus), 1 laptop server SRV-Yan, dan 1 laptop manajemen
> MikroTik.
>
> **Prefix kelompok yang dipakai:** `192.187.0.0/22` (mengikuti prefix
> kelompok `192.187` dan format soal `[IP Prefix].0.0/22`).
>
> **PENTING:** panduan ini memakai rancangan alamat konkret agar bisa
> langsung diikuti. Cocokkan nomor port fisik yang tertulis pada casing
> RouterBOARD dengan nama `ether1`--`ether5`. Jangan mencolok kabel WAN
> ITS sebelum konfigurasi dasar dan persetujuan asisten.

## 0. Pahami perangkat dan peran

  -----------------------------------------------------------------------
  Nama di topologi        Perangkat fisik         Peran
  ----------------------- ----------------------- -----------------------
  R1                      MikroTik RouterBOARD    Gateway LAN
                                                  RhodesIsland dan
                                                  gateway WAN ITS

  R2                      MikroTik RouterBOARD    Gateway LAN Ursus

  R3                      MikroTik RouterBOARD    Gateway LAN Laterano
                                                  dan Yan

  SW-Backbone             Switch Mercusys         Menghubungkan ether5
                          unmanaged               R1/R2/R3 dan laptop
                                                  manajemen

  RhodesIsland            PC lab                  Client LAN RhodesIsland

  Laterano                PC lab                  Client LAN Laterano

  Ursus                   PC lab                  Client LAN Ursus

  SRV-Yan                 Laptop kelompok + VM    Server DNS BIND9 dan
                          Ubuntu                  web NGINX; mendapat IP
                                                  tetap melalui DHCP
                                                  static lease

  Laptop manajemen        Laptop kelompok lain    Menjalankan WinBox
                                                  untuk mengelola ketiga
                                                  MikroTik melalui
                                                  backbone
  -----------------------------------------------------------------------

**Ada dua fungsi laptop yang harus dibedakan.** Sesuai instruksi Bagian
B PDF, VM Ubuntu SRV-Yan harus berada pada laptop yang berbeda dari
laptop manajemen MikroTik. Jadi idealnya siapkan: 1. Laptop A: VM Ubuntu
SRV-Yan, Ethernet fisik menuju R3 ether1. 2. Laptop B: WinBox, Ethernet
fisik menuju switch backbone.

Kalau kelompok hanya membawa satu laptop, konfirmasikan ke asisten
sebelum praktikum karena instruksi soal menyebut keduanya berbeda.

## 1. Rancangan VLSM dan tabel IP

### 1.1 Perhitungan kebutuhan

Urutan alokasi dibuat dari kebutuhan host terbesar ke terkecil.

  -------------------------------------------------------------------------------
  Segmen          Kebutuhan host          Prefix       Kapasitas Alasan
                                                          usable 
  -------------- --------------- --------------- --------------- ----------------
  RhodesIsland               220             /24             254 220 host +
                                                                 gateway

  Ursus                      150             /24             254 150 host +
                                                                 gateway

  Laterano                    75             /25             126 75 host +
                                                                 gateway

  Yan                         20             /27              30 20 host +
                                                                 gateway

  Link R1--R3                  2             /30               2 point-to-point

  Link R2--R3                  2             /30               2 point-to-point

  Link R1--R2                  2             /30               2 point-to-point

  Backbone            minimal 16             /27              30 2\^(n+1), n=3
                       interface                                 router, sehingga
                                                                 minimal 16
                                                                 interface
  -------------------------------------------------------------------------------

### 1.2 Network, broadcast, gateway, dan pool DHCP

  ---------------------------------------------------------------------------------------------------------------------------
  Segmen         Network/prefix       Subnet mask         Gateway/router    Broadcast         Pool DHCP
  -------------- -------------------- ------------------- ----------------- ----------------- -------------------------------
  RhodesIsland   `192.187.0.0/24`     `255.255.255.0`     `192.187.0.1`     `192.187.0.255`   `192.187.0.50–192.187.0.254`

  Ursus          `192.187.1.0/24`     `255.255.255.0`     `192.187.1.1`     `192.187.1.255`   `192.187.1.50–192.187.1.254`

  Laterano       `192.187.2.0/25`     `255.255.255.128`   `192.187.2.1`     `192.187.2.127`   `192.187.2.20–192.187.2.126`

  Yan            `192.187.2.128/27`   `255.255.255.224`   `192.187.2.129`   `192.187.2.159`   `192.187.2.140–192.187.2.158`

  R1--R3         `192.187.2.160/30`   `255.255.255.252`   R1 `.161`, R3     `192.187.2.163`   ---
                                                          `.162`                              

  R2--R3         `192.187.2.164/30`   `255.255.255.252`   R2 `.165`, R3     `192.187.2.167`   ---
                                                          `.166`                              

  R1--R2         `192.187.2.168/30`   `255.255.255.252`   R1 `.169`, R2     `192.187.2.171`   ---
                                                          `.170`                              

  Backbone       `192.187.2.192/27`   `255.255.255.224`   R1 `.193`, R2     `192.187.2.223`   tidak memakai DHCP pada router
                                                          `.194`, R3 `.195`                   
  ---------------------------------------------------------------------------------------------------------------------------

Alamat yang disiapkan untuk perangkat: - SRV-Yan VM: `192.187.2.130`
(DHCP static lease berdasarkan MAC VM; alamat di luar pool). - Laptop
manajemen: `192.187.2.196/27`, gateway `192.187.2.193` (atur manual). -
IP PC RhodesIsland, Ursus, Laterano: otomatis DHCP dari router
masing-masing. - DNS yang dibagikan ke semua client: `192.187.2.130`.

### 1.3 Pemetaan IP setiap interface router

  Router   Interface   Terhubung ke                  IP/prefix
  -------- ----------- ----------------------------- --------------------
  R1       ether1      PC RhodesIsland               `192.187.0.1/24`
  R1       ether2      R2 ether2                     `192.187.2.169/30`
  R1       ether3      R3 ether3                     `192.187.2.161/30`
  R1       ether4      WAN ITS                       DHCP client
  R1       ether5      SW-Backbone                   `192.187.2.193/27`
  R2       ether2      R1 ether2                     `192.187.2.170/30`
  R2       ether3      R3 ether2                     `192.187.2.165/30`
  R2       ether4      PC Ursus                      `192.187.1.1/24`
  R2       ether5      SW-Backbone                   `192.187.2.194/27`
  R3       ether1      Laptop SRV-Yan (VM bridged)   `192.187.2.129/27`
  R3       ether2      R2 ether3                     `192.187.2.166/30`
  R3       ether3      R1 ether3                     `192.187.2.162/30`
  R3       ether4      PC Laterano                   `192.187.2.1/25`
  R3       ether5      SW-Backbone                   `192.187.2.195/27`

## 2. Siapkan alat dan kabel sebelum menyalakan perangkat

### 2.1 Yang perlu disiapkan

-   3 MikroTik RouterBOARD (R1, R2, R3) beserta adaptor daya.
-   1 switch Mercusys unmanaged beserta adaptor daya.
-   3 PC lab dan kabel Ethernet.
-   Laptop SRV-Yan dengan Ubuntu VM.
-   Laptop manajemen dengan WinBox.
-   Kabel Ethernet secukupnya untuk semua link.
-   Kabel WAN ITS dari titik yang diarahkan asisten.
-   Akses admin pada laptop/VM.

### 2.2 Peta kabel --- ikuti satu per satu

  ------------------------------------------------------------------------
                    No. Dari             Ke               Fungsi
  --------------------- ---------------- ---------------- ----------------
                      1 R1 ether1        PC RhodesIsland  LAN RhodesIsland
                                         Ethernet         

                      2 R1 ether2        R2 ether2        Link R1--R2

                      3 R1 ether3        R3 ether3        Link R1--R3

                      4 R2 ether3        R3 ether2        Link R2--R3

                      5 R2 ether4        PC Ursus         LAN Ursus
                                         Ethernet         

                      6 R3 ether1        Port Ethernet    LAN Yan
                                         laptop SRV-Yan   

                      7 R3 ether4        PC Laterano      LAN Laterano
                                         Ethernet         

                      8 R1 ether5        Salah satu port  Backbone
                                         switch Mercusys  

                      9 R2 ether5        Port switch      Backbone
                                         Mercusys yang    
                                         kosong           

                     10 R3 ether5        Port switch      Backbone
                                         Mercusys yang    
                                         kosong           

                     11 Laptop manajemen Port switch      Akses WinBox
                        Ethernet         Mercusys yang    melalui backbone
                                         kosong           

                     12 Kabel WAN ITS    R1 ether4        Uplink internet
                                                          ITS
  ------------------------------------------------------------------------

Switch Mercusys pada topologi adalah **unmanaged**, jadi tidak perlu
mengatur VLAN/IP switch. Cukup sambungkan kabel. Port switch untuk
R1/R2/R3 ether5 dan laptop manajemen boleh memakai port bebas.

**Jangan tertukar:** - Kabel PC RhodesIsland masuk ke R1 ether1, bukan
switch backbone. - Kabel PC Ursus masuk ke R2 ether4. - Kabel PC
Laterano masuk ke R3 ether4. - Laptop server masuk ke R3 ether1. - Hanya
ether5 ketiga router dan laptop manajemen yang masuk switch backbone. -
R1 ether4 khusus WAN ITS.

Sebelum konfigurasi, foto topologi kabel agar mudah melacak jika salah
port.

## 3. Persiapan laptop

### 3.1 Laptop manajemen MikroTik (Windows)

1.  Sambungkan kabel Ethernet laptop ke switch backbone.
2.  Unduh WinBox dari halaman resmi:
    https://mikrotik.com/download/winbox
3.  Extract ZIP jika hasil unduhan berupa ZIP, lalu jalankan
    `WinBox.exe`.
4.  Atur IPv4 Ethernet laptop secara manual:
    -   IP address: `192.187.2.196`
    -   Subnet mask: `255.255.255.224`
    -   Default gateway: `192.187.2.193`
    -   DNS: `192.187.2.130` (boleh diisi setelah DNS server aktif).
5.  Windows: Settings → Network & Internet → Advanced network settings →
    More network adapter options → klik kanan Ethernet → Properties →
    Internet Protocol Version 4 (TCP/IPv4) → Properties.
6.  Pilih "Use the following IP address", isi nilai di atas, lalu OK.
7.  Buka WinBox. Tab Neighbors akan menampilkan router yang tersambung
    ke backbone setelah ether5 diberi IP dan kabel terpasang.

### 3.2 Laptop SRV-Yan (Ubuntu VM)

Sesuai soal, gunakan VM Ubuntu yang network adapter-nya **Bridged ke
port Ethernet fisik**, bukan NAT dan bukan Wi-Fi.

1.  Pastikan laptop SRV-Yan berbeda dari laptop manajemen.

2.  Sambungkan kabel Ethernet laptop server ke R3 ether1.

3.  Buka VMware → pilih VM Ubuntu → Edit virtual machine settings →
    Network Adapter.

4.  Pilih **Bridged: Connected directly to the physical network**. Jika
    ada pilihan "Replicate physical network connection state", aktifkan.

5.  Pastikan bridge diarahkan ke Ethernet fisik laptop, bukan Wi-Fi
    (gunakan pengaturan Virtual Network Editor bila VMware menyediakan
    pemilihan adapter).

6.  Centang Connected dan Connect at power on.

7.  Nyalakan Ubuntu VM.

8.  Di terminal Ubuntu VM, cek nama interface:

    ``` bash
    ip -br link
    ip -br address
    ```

    Interface bisa bernama `ens33`, `ens160`, atau nama lain. Catat nama
    interface Ethernet VM.

9.  Catat MAC address interface VM:

    ``` bash
    ip link show
    ```

    Cari baris `link/ether aa:bb:cc:dd:ee:ff`. MAC inilah yang
    dimasukkan ke DHCP static lease R3.

10. Untuk awal, biarkan IPv4 VM memperoleh alamat otomatis (DHCP).
    Setelah DHCP R3 aktif, VM harus mendapat `192.187.2.130` melalui
    static lease.

### 3.3 Siapkan paket di Ubuntu

Jalankan di **Terminal Ubuntu VM SRV-Yan**, bukan terminal Windows dan
bukan terminal MikroTik. Koneksi WAN dan DNS sementara mungkin
diperlukan agar `apt` dapat mengunduh paket. Jika belum ada internet,
selesaikan WAN/DNS sementara dahulu atau minta asisten menyediakan akses
paket.

``` bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils nginx -y
```

Paket yang diperlukan: - `bind9`: DNS server. - `bind9-utils` dan
`dnsutils`: alat pemeriksaan DNS (`named-checkconf`, `named-checkzone`,
`dig`). - `nginx`: web server HTTP.

Cek:

``` bash
systemctl status bind9
systemctl status nginx
```

## 4. Reset dan identifikasi ketiga MikroTik

> Lakukan satu router pada satu waktu. Reset menghapus konfigurasi
> router. Pastikan asisten mengizinkan reset dan tidak ada konfigurasi
> penting yang harus dipertahankan.

### 4.1 Cara masuk pertama kali

1.  Hubungkan laptop manajemen langsung ke salah satu port LAN router
    (umumnya ether2--ether5) untuk akses awal, atau gunakan switch
    sesuai arahan asisten.
2.  Buka WinBox → tab Neighbors.
3.  Klik MAC Address router yang benar.
4.  Login menggunakan username `admin`; password mengikuti kondisi
    RouterOS (versi lama dapat kosong, versi baru mungkin meminta
    password awal).
5.  Pastikan identitas perangkat agar tidak salah konfigurasi.

### 4.2 Reset router

Jika router masih berisi konfigurasi praktikum sebelumnya dan asisten
meminta konfigurasi kosong, dari Terminal WinBox jalankan:

``` routeros
/system reset-configuration no-defaults=yes
```

Konfirmasi jika diminta. Router akan restart dan koneksi WinBox
terputus. Tunggu boot selesai, lalu temukan kembali router melalui tab
Neighbors/MAC WinBox.

**Jangan lakukan reset berulang kali.** Setelah reset, beri identitas
dan konfigurasi router yang sedang dikerjakan. Jangan reset router lain
tanpa memastikan sesi yang aktif.

### 4.3 Beri identitas router

Pada Terminal WinBox router pertama:

``` routeros
/system identity set name=R1
/system identity print
```

Pada router kedua:

``` routeros
/system identity set name=R2
/system identity print
```

Pada router ketiga:

``` routeros
/system identity set name=R3
/system identity print
```

Simpan catatan router mana yang sedang dibuka. Prompt terminal
seharusnya menampilkan `[admin@R1]`, `[admin@R2]`, atau `[admin@R3]`.

## 5. Konfigurasi dasar router melalui WinBox

### 5.1 Urutan pengerjaan yang disarankan

1.  Reset dan identifikasi R1, R2, R3.
2.  Sambungkan ether5 ketiga router ke switch backbone.
3.  Beri IP backbone pada ketiganya.
4.  Atur IP laptop manajemen.
5.  Pastikan laptop manajemen dapat ping ketiga router.
6.  Setelah itu, konfigurasi router satu per satu dari laptop manajemen
    melalui WinBox.

Ini membuat pengelolaan router dilakukan melalui backbone seperti
diminta Bagian B.

### 5.2 Perintah awal untuk masing-masing router

Jalankan di **Terminal WinBox router yang sedang dibuka**. Karena
konfigurasi kosong, perintah ini membersihkan sisa DHCP client jika ada
dan memberi IP backbone.

**R1:**

``` routeros
/ip dhcp-client remove [find]
/ip address add address=192.187.2.193/27 interface=ether5 comment="Backbone"
/ip address print
```

**R2:**

``` routeros
/ip dhcp-client remove [find]
/ip address add address=192.187.2.194/27 interface=ether5 comment="Backbone"
/ip address print
```

**R3:**

``` routeros
/ip dhcp-client remove [find]
/ip address add address=192.187.2.195/27 interface=ether5 comment="Backbone"
/ip address print
```

Dari Command Prompt/PowerShell **laptop manajemen Windows**, uji:

``` powershell
ping 192.187.2.193
ping 192.187.2.194
ping 192.187.2.195
```

Jika belum reply: - Periksa kabel ether5 masing-masing router menuju
switch. - Periksa lampu link pada port router dan switch. - Periksa IPv4
laptop manajemen `192.187.2.196/27`. - Pastikan IP backbone router tidak
salah. - Pastikan laptop benar-benar tersambung melalui Ethernet, bukan
Wi-Fi.

Setelah ketiga ping berhasil, buka WinBox dan koneksikan ke IP backbone
masing-masing: `.193`, `.194`, `.195`.

## 6. Konfigurasi IP seluruh interface

Perintah berikut dijalankan pada **Terminal WinBox** masing-masing
router. Pastikan prompt router sesuai sebelum paste.

### 6.1 R1

``` routeros
/ip address add address=192.187.0.1/24 interface=ether1 comment="LAN RhodesIsland"
/ip address add address=192.187.2.169/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.187.2.161/30 interface=ether3 comment="Link R1-R3"
/ip address add address=192.187.2.193/27 interface=ether5 comment="Backbone"
```

Ether4 tidak diberi IP manual karena akan memperoleh alamat dari DHCP
WAN ITS.

### 6.2 R2

``` routeros
/ip address add address=192.187.2.170/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.187.2.165/30 interface=ether3 comment="Link R2-R3"
/ip address add address=192.187.1.1/24 interface=ether4 comment="LAN Ursus"
/ip address add address=192.187.2.194/27 interface=ether5 comment="Backbone"
```

### 6.3 R3

``` routeros
/ip address add address=192.187.2.129/27 interface=ether1 comment="LAN Yan"
/ip address add address=192.187.2.166/30 interface=ether2 comment="Link R2-R3"
/ip address add address=192.187.2.162/30 interface=ether3 comment="Link R1-R3"
/ip address add address=192.187.2.1/25 interface=ether4 comment="LAN Laterano"
/ip address add address=192.187.2.195/27 interface=ether5 comment="Backbone"
```

Cek pada setiap router:

``` routeros
/ip address print
/interface ethernet print
```

Pastikan interface yang terhubung menunjukkan link aktif/running. Jika
tidak, periksa kabel dan port.

## 7. Konfigurasi DHCP server pada setiap LAN

DHCP server dibuat pada router yang langsung terhubung ke LAN
tersebut: - R1 melayani RhodesIsland. - R2 melayani Ursus. - R3 melayani
Laterano dan Yan.

DNS yang dibagikan adalah `192.187.2.130` (SRV-Yan). Jika server DNS
belum selesai disiapkan, DHCP boleh dibuat dahulu; client baru akan
dapat melakukan resolusi nama setelah BIND aktif.

### 7.1 DHCP R1 untuk RhodesIsland

Jalankan di Terminal WinBox R1:

``` routeros
/ip pool add name=pool-rhodes ranges=192.187.0.50-192.187.0.254
/ip dhcp-server network add address=192.187.0.0/24 gateway=192.187.0.1 dns-server=192.187.2.130
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
/ip dhcp-server print
/ip dhcp-server lease print
```

### 7.2 DHCP R2 untuk Ursus

Jalankan di Terminal WinBox R2:

``` routeros
/ip pool add name=pool-ursus ranges=192.187.1.50-192.187.1.254
/ip dhcp-server network add address=192.187.1.0/24 gateway=192.187.1.1 dns-server=192.187.2.130
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
/ip dhcp-server print
/ip dhcp-server lease print
```

### 7.3 DHCP R3 untuk Laterano dan Yan

Jalankan di Terminal WinBox R3:

``` routeros
/ip pool add name=pool-laterano ranges=192.187.2.20-192.187.2.126
/ip dhcp-server network add address=192.187.2.0/25 gateway=192.187.2.1 dns-server=192.187.2.130
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no

/ip pool add name=pool-yan ranges=192.187.2.140-192.187.2.158
/ip dhcp-server network add address=192.187.2.128/27 gateway=192.187.2.129 dns-server=192.187.2.130
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no

/ip dhcp-server print
/ip dhcp-server lease print
```

### 7.4 Buat static lease SRV-Yan

1.  Di Ubuntu VM SRV-Yan, jalankan:

    ``` bash
    ip link show
    ```

2.  Salin MAC address interface Ethernet VM (format
    `aa:bb:cc:dd:ee:ff`).

3.  Buka Terminal WinBox R3.

4.  Tambahkan static lease berikut dengan mengganti `MAC_VM_SR V_YAN`
    menggunakan MAC asli tanpa typo:

``` routeros
/ip dhcp-server lease add address=192.187.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="Static lease SRV-Yan"
```

5.  Pastikan alamat tersebut berada di luar pool DHCP Yan (`.140–.158`).

6.  Restart koneksi jaringan VM atau jalankan:

    ``` bash
    sudo dhclient -r
    sudo dhclient
    ip -br address
    ```

    Jika `dhclient` tidak tersedia, gunakan Settings jaringan Ubuntu
    untuk disconnect/connect atau restart VM.

7.  Pastikan VM memperoleh `192.187.2.130/27`.

Cek dari R3:

``` routeros
/ip dhcp-server lease print detail
```

Lease SRV-Yan harus berstatus bound dan bertanda static.

### 7.5 Atur PC lab sebagai DHCP client

Lakukan pada masing-masing PC lab, bukan di terminal MikroTik.

-   **RhodesIsland:** sambungkan kabel PC ke R1 ether1; atur IPv4
    Ethernet menjadi otomatis/DHCP.
-   **Ursus:** sambungkan kabel PC ke R2 ether4; atur IPv4 Ethernet
    menjadi otomatis/DHCP.
-   **Laterano:** sambungkan kabel PC ke R3 ether4; atur IPv4 Ethernet
    menjadi otomatis/DHCP.

Di Windows: Settings → Network & Internet → Ethernet → IP assignment →
Edit → Automatic (DHCP). Jika memakai Linux, gunakan DHCP pada koneksi
Ethernet.

Periksa alamat yang diterima: - RhodesIsland: `192.187.0.x/24`, gateway
`192.187.0.1`. - Ursus: `192.187.1.x/24`, gateway `192.187.1.1`. -
Laterano: `192.187.2.x/25`, gateway `192.187.2.1`.

Di PC Windows, jalankan Command Prompt:

``` powershell
ipconfig /all
```

Catat IPv4, Default Gateway, DNS Servers. Jika mendapat `169.254.x.x`,
DHCP belum berhasil: cek kabel, port router, DHCP server, dan status
interface.

## 8. Dynamic Routing OSPF

Soal Bagian A meminta OSPF, link antar-router point-to-point, LAN dan
backbone diiklankan sebagai passive, dan uplink tidak ikut OSPF. Tidak
boleh membuat static route antar-router.

**Catatan penting:** gunakan RouterOS v7. Perintah OSPF dapat sedikit
berbeda pada versi RouterOS. Pastikan versi dengan
`/system resource print`. Konfigurasi di bawah menggunakan
interface-template RouterOS v7.

### 8.1 Izinkan paket OSPF ke router

Pada R1, R2, dan R3, jalankan:

``` routeros
/ip firewall filter add chain=input action=accept protocol=ospf comment="Allow OSPF"
```

Rule ini untuk trafik protokol OSPF yang ditujukan ke router. Jangan
membuat rule drop input umum yang menutup OSPF sebelum rule ini.

### 8.2 Buat OSPF instance dan backbone area

**R1:**

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=1.1.1.1
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add interfaces=ether2 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether3 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether1 passive=yes area=backbone
/routing ospf interface-template add interfaces=ether5 passive=yes area=backbone
```

**R2:**

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=2.2.2.2
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add interfaces=ether2 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether3 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether4 passive=yes area=backbone
/routing ospf interface-template add interfaces=ether5 passive=yes area=backbone
```

**R3:**

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=3.3.3.3
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing ospf interface-template add interfaces=ether2 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether3 type=ptp area=backbone
/routing ospf interface-template add interfaces=ether1 passive=yes area=backbone
/routing ospf interface-template add interfaces=ether4 passive=yes area=backbone
/routing ospf interface-template add interfaces=ether5 passive=yes area=backbone
```

Ether4 R1 (WAN ITS) **tidak dimasukkan** ke OSPF. Ether5 backbone
diiklankan passive; router tetap mengiklankan jaringan backbone tetapi
tidak membentuk adjacency OSPF pada interface itu.

### 8.3 Verifikasi OSPF

Tunggu beberapa saat, lalu pada setiap router:

``` routeros
/routing ospf neighbor print
/routing ospf route print
/ip route print
```

Harapan adjacency: - R1 bertetangga dengan R2 dan R3. - R2 bertetangga
dengan R1 dan R3. - R3 bertetangga dengan R1 dan R2.

Jika neighbor kosong: 1. Pastikan kabel link antar-router sesuai tabel
port. 2. Pastikan kedua ujung link memiliki IP dalam subnet /30 yang
sama. 3. Ping IP ujung link lawan. 4. Pastikan OSPF diizinkan pada chain
input. 5. Pastikan interface-template menunjuk ke port yang benar dan
tidak passive pada link antar-router.

### 8.4 Tes routing antarsubnet

Setelah OSPF terbentuk, tes dari router:

**Dari R1:**

``` routeros
/ping 192.187.1.1
/ping 192.187.2.1
/ping 192.187.2.129
```

**Dari R2:**

``` routeros
/ping 192.187.0.1
/ping 192.187.2.1
/ping 192.187.2.129
```

**Dari R3:**

``` routeros
/ping 192.187.0.1
/ping 192.187.1.1
```

Jangan lanjut ke firewall sebelum routing dasar berfungsi.

## 9. WAN ITS dan NAT di R1

Pada Bagian B, NAT1 di simulasi diganti kabel WAN ITS dari ruang LP2.
Hubungkan kabel WAN ITS ke **R1 ether4** hanya setelah diarahkan
asisten.

Di Terminal WinBox R1:

``` routeros
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=yes disabled=no
/ip dhcp-client print detail
/ip address print
/ip route print
```

Tunggu sampai status DHCP client bound dan R1 mendapat IP WAN serta
default route. Lalu buat masquerade:

``` routeros
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT to WAN ITS"
```

Uji dari R1:

``` routeros
/ping 1.1.1.1
```

Jika gagal, cek status DHCP client, kabel WAN, dan arahan asisten.
Jangan mengubah konfigurasi jaringan kampus atau mencoba melewati
pembatasan akses.

### 9.1 Sebarkan default route melalui OSPF

Jika R1 sudah memiliki default route aktif dari DHCP WAN, aktifkan
originate default pada instance OSPF R1:

``` routeros
/routing ospf instance set [find name=ospf-v2] originate-default=if-installed
```

Pastikan R2 dan R3 mempelajari default route melalui OSPF:

``` routeros
/ip route print where dst-address=0.0.0.0/0
```

Route default yang dipelajari OSPF akan memiliki penanda routing
dinamis. Jangan menambahkan static route antar-router.

## 10. Konfigurasi DNS authoritative BIND9 di SRV-Yan

Semua perintah bagian ini dijalankan di **Terminal Ubuntu VM SRV-Yan**.

### 10.1 Pastikan IP server

``` bash
ip -br address
ip route
```

Pastikan interface VM memiliki `192.187.2.130/27` dan default gateway
`192.187.2.129`.

### 10.2 Konfigurasi named.conf.local

Buka file:

``` bash
sudo nano /etc/bind/named.conf.local
```

Tambahkan:

``` bind
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
```

Simpan nano: `Ctrl+O`, Enter, lalu `Ctrl+X`.

### 10.3 Buat file zona db.netics.org

``` bash
sudo nano /etc/bind/db.netics.org
```

Isi:

``` dns
$TTL 604800
@       IN      SOA     ns1.netics.org. admin.netics.org. (
                        2026121201
                        604800
                        86400
                        2419200
                        604800 )

@       IN      NS      ns1.netics.org.
ns1     IN      A       192.187.2.130
www     IN      A       192.187.2.130
```

Perhatikan titik di akhir nama domain pada record SOA/NS. Jika mengubah
isi zona setelah konfigurasi pertama, naikkan angka serial SOA, misalnya
menjadi `2026121202`.

### 10.4 Konfigurasi named.conf.options

``` bash
sudo nano /etc/bind/named.conf.options
```

Pastikan bagian `options` memuat konfigurasi berikut (jangan membuat dua
blok `options`; sesuaikan blok yang sudah ada):

``` bind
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

### 10.5 Periksa dan jalankan BIND

``` bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl restart bind9
sudo systemctl enable bind9
sudo systemctl status bind9
```

`named-checkconf` tidak boleh mengeluarkan error. `named-checkzone`
harus menyatakan zona loaded/OK.

### 10.6 Tes DNS dari SRV-Yan

``` bash
dig @127.0.0.1 ns1.netics.org
dig @127.0.0.1 www.netics.org
```

Jawaban A untuk keduanya harus `192.187.2.130`.

Tes dari PC client setelah routing dan DHCP DNS aktif:

``` bash
nslookup www.netics.org
```

atau:

``` bash
nslookup www.netics.org 192.187.2.130
```

## 11. Konfigurasi web server NGINX di SRV-Yan

Semua perintah dijalankan di **Terminal Ubuntu VM SRV-Yan**.

### 11.1 Buat direktori website

``` bash
sudo mkdir -p /var/www/netics.org
```

Buat halaman:

``` bash
sudo nano /var/www/netics.org/index.html
```

Masukkan file `index.html` yang disediakan pada soal (tautan "ini" di
halaman PDF Bagian A). Jika file tersebut diberikan terpisah oleh
asisten, salin isi file itu ke sini; jangan mengganti dengan halaman
lain jika penilaian mengharuskan file yang persis sama.

Jika file belum tersedia, gunakan halaman sementara berikut hanya untuk
menguji NGINX:

``` html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>SRV-Yan - netics.org</title>
</head>
<body>
    <h1>SRV-Yan</h1>
    <p>DNS dan HTTP server netics.org berhasil diakses.</p>
</body>
</html>
```

### 11.2 Buat konfigurasi virtual host

``` bash
sudo nano /etc/nginx/sites-available/netics.org
```

Isi:

``` nginx
server {
    listen 80;
    listen [::]:80;

    server_name www.netics.org netics.org;

    root /var/www/netics.org;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Aktifkan:

``` bash
sudo ln -s /etc/nginx/sites-available/netics.org /etc/nginx/sites-enabled/netics.org
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

### 11.3 Tes web server dari SRV-Yan

``` bash
curl -I http://127.0.0.1
curl http://127.0.0.1
```

Pastikan respons HTTP berhasil dan isi halaman tampil.

### 11.4 Tes dari PC lain

Dari RhodesIsland, Laterano, dan Ursus, buka browser dan kunjungi: -
`http://192.187.2.130` - `http://www.netics.org`

Keduanya harus menampilkan halaman NGINX yang sama. Jika IP berhasil
tetapi domain gagal, masalahnya kemungkinan DNS. Jika keduanya gagal,
cek routing, firewall, service NGINX, dan IP SRV-Yan.

## 12. Pastikan DNS dibagikan melalui DHCP

Periksa konfigurasi network DHCP pada router:

**R1**

``` routeros
/ip dhcp-server network print
```

Harus ada `192.187.0.0/24` dengan `dns-server=192.187.2.130`.

**R2**

``` routeros
/ip dhcp-server network print
```

Harus ada `192.187.1.0/24` dengan `dns-server=192.187.2.130`.

**R3**

``` routeros
/ip dhcp-server network print
```

Harus ada: - `192.187.2.0/25` DNS `192.187.2.130`. - `192.187.2.128/27`
DNS `192.187.2.130`.

Jika client memperoleh DNS lama, renew DHCP pada PC atau
disconnect/connect Ethernet. Periksa lagi dengan `ipconfig /all`
(Windows).

## 13. Firewall policy access --- chain forward

Soal meminta urutan rule diperhatikan (first match), stateful
`established,related`, drop `invalid`, dan log pada rule penolakan
terakhir.

**Penting:** firewall `forward` memeriksa trafik yang melewati router,
bukan trafik menuju router itu sendiri. Karena ketiga router berada pada
jalur yang berbeda, kebijakan perlu diterapkan pada router yang dilewati
trafik terkait. Jangan mengunci akses manajemen WinBox pada chain input
saat sedang mengonfigurasi router.

### 13.1 Alamat sumber dan tujuan policy

-   RhodesIsland: `192.187.0.0/24`
-   Ursus: `192.187.1.0/24`
-   Laterano: `192.187.2.0/25`
-   SRV-Yan: `192.187.2.130`

### 13.2 Urutan logika policy yang harus tercermin

1.  Terima koneksi `established,related`.
2.  Drop koneksi `invalid`.
3.  Izinkan semua ruang menuju SRV-Yan untuk DNS UDP/53, DNS TCP/53,
    HTTP TCP/80, dan ICMP.
4.  Izinkan RhodesIsland menuju SRV-Yan untuk SSH TCP/22.
5.  Drop ruang selain RhodesIsland yang mencoba layanan lain ke SRV-Yan.
6.  Drop seluruh trafik dari Ursus ke tujuan selain SRV-Yan.
7.  Izinkan RhodesIsland dan Laterano menuju Ursus.
8.  Trafik lain mengikuti kebijakan default yang ditentukan
    asisten/soal; jangan menambahkan drop global yang tidak diminta
    karena dapat memutus DHCP, OSPF, atau akses manajemen.

**Perhatian terhadap cakupan router:** R1 berada di jalur RhodesIsland
dan link ke R2/R3; R2 berada di jalur Ursus; R3 berada di jalur Laterano
dan Yan. Terapkan aturan pada router yang benar-benar dilalui paket.
Untuk menghindari salah blokir, aktifkan firewall setelah semua tes
ping, DNS, HTTP, dan routing berhasil; tambahkan dan uji rule satu per
satu sambil memeriksa counter.

### 13.3 Contoh rule dasar stateful pada setiap router

Jalankan pada R1, R2, dan R3 setelah memastikan tidak ada rule duplikat.
Ini adalah fondasi stateful; aturan policy spesifik perlu ditambahkan
sesuai jalur paket.

``` routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="F: established related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="F: drop invalid"
```

Tambahkan rule policy spesifik setelah dua rule dasar tersebut. Pastikan
urutannya diperiksa:

``` routeros
/ip firewall filter print
/ip firewall filter print stats
```

### 13.4 Template rule layanan menuju SRV-Yan

Rule layanan berikut harus berada di router yang dilalui trafik menuju
SRV-Yan. Untuk layanan DNS, HTTP, dan ICMP, sumbernya seluruh LAN. SSH
hanya dari RhodesIsland.

``` routeros
/ip firewall filter add chain=forward dst-address=192.187.2.130 protocol=udp dst-port=53 action=accept comment="F: DNS UDP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.187.2.130 protocol=tcp dst-port=53 action=accept comment="F: DNS TCP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.187.2.130 protocol=tcp dst-port=80 action=accept comment="F: HTTP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.187.2.130 protocol=icmp action=accept comment="F: ICMP to SRV-Yan"
/ip firewall filter add chain=forward src-address=192.187.0.0/24 dst-address=192.187.2.130 protocol=tcp dst-port=22 action=accept comment="F: Rhodes SSH to SRV-Yan"
```

Rule ini hanya contoh pencocokan tujuan/layanan. Agar policy "ruang lain
ke SRV-Yan selain layanan yang diizinkan" benar-benar ditegakkan,
diperlukan drop rule setelah accept yang membatasi sumber yang tidak
berhak. Jangan menyalin drop tersebut secara membabi buta ke semua
router: periksa jalur paket dan pastikan rule tidak memblokir layanan
yang sudah diizinkan.

### 13.5 Uji policy satu per satu

-   Dari setiap PC, ping `192.187.2.130`.

-   Dari setiap PC, buka `http://www.netics.org`.

-   Dari RhodesIsland, uji akses SSH TCP/22 ke SRV-Yan hanya jika
    service SSH memang disiapkan/diminta asisten.

-   Dari Ursus, uji akses ke tujuan selain SRV-Yan dan pastikan
    terblokir sesuai policy.

-   Dari RhodesIsland dan Laterano, uji konektivitas ke PC Ursus.

-   Periksa counter:

    ``` routeros
    /ip firewall filter print stats
    ```

-   Periksa log rule drop:

    ``` routeros
    /log print where message~"F:"
    ```

Jika satu tes yang seharusnya diizinkan ikut gagal, cek urutan rule.
MikroTik memeriksa rule dari atas ke bawah; rule drop yang terlalu awal
dapat menutupi rule accept di bawahnya.

## 14. Pengujian akhir --- jalankan dari perangkat yang tepat

Jangan hanya menguji dari router. Soal meminta semua client saling ping
dan DNS/web dapat diakses.

### 14.1 Dari laptop manajemen (Windows)

Command Prompt/PowerShell:

``` powershell
ping 192.187.2.193
ping 192.187.2.194
ping 192.187.2.195
```

Bukti: laptop manajemen dapat menjangkau ketiga router melalui backbone.

### 14.2 Dari Terminal WinBox masing-masing router

R1:

``` routeros
/ping 192.187.2.194
/ping 192.187.2.195
/routing ospf neighbor print
/ip route print
```

R2:

``` routeros
/ping 192.187.2.193
/ping 192.187.2.195
/routing ospf neighbor print
/ip route print
```

R3:

``` routeros
/ping 192.187.2.193
/ping 192.187.2.194
/routing ospf neighbor print
/ip route print
```

### 14.3 Dari PC RhodesIsland (Command Prompt Windows)

``` powershell
ipconfig /all
ping 192.187.0.1
ping 192.187.1.1
ping 192.187.2.1
ping 192.187.2.130
nslookup www.netics.org
```

Lalu buka browser ke `http://www.netics.org`.

### 14.4 Dari PC Ursus

``` powershell
ipconfig /all
ping 192.187.1.1
ping 192.187.0.1
ping 192.187.2.1
ping 192.187.2.130
nslookup www.netics.org
```

Lalu buka browser ke `http://www.netics.org`.

### 14.5 Dari PC Laterano

``` powershell
ipconfig /all
ping 192.187.2.1
ping 192.187.0.1
ping 192.187.1.1
ping 192.187.2.130
nslookup www.netics.org
```

Lalu buka browser ke `http://www.netics.org`.

### 14.6 Dari Ubuntu VM SRV-Yan

Terminal Ubuntu:

``` bash
ip -br address
ip route
ping -c 4 192.187.2.129
ping -c 4 192.187.0.1
ping -c 4 192.187.1.1
ping -c 4 192.187.2.1
dig @127.0.0.1 www.netics.org
curl -I http://127.0.0.1
```

### 14.7 Tes akses internet

Dari setiap PC atau VM (setelah default route OSPF aktif):

``` bash
ping 1.1.1.1
```

Pada Windows gunakan:

``` powershell
ping 1.1.1.1
```

Jika ping IP internet berhasil tetapi nama domain gagal, periksa
DNS/forwarder. Jika ping IP internet gagal, periksa WAN DHCP R1, NAT
masquerade, dan default route OSPF.

## 15. Simpan backup konfigurasi ketiga router

Lakukan pada **masing-masing** R1, R2, dan R3 di Terminal WinBox.

R1:

``` routeros
/system backup save name=R1-final
/export file=R1-final
/file print
```

R2:

``` routeros
/system backup save name=R2-final
/export file=R2-final
/file print
```

R3:

``` routeros
/system backup save name=R3-final
/export file=R3-final
/file print
```

File backup biner `.backup` dan export teks `.rsc` akan terlihat pada
menu Files WinBox. Unduh keduanya ke laptop manajemen dan simpan
salinan. File `.backup` untuk restore perangkat sejenis; file `.rsc`
berupa konfigurasi teks.

## 16. Checklist bukti/screenshot

  ------------------------------------------------------------------------
                           No. Bukti yang diambil    Dari perangkat
  ---------------------------- --------------------- ---------------------
                             1 Foto seluruh topologi Kamera/HP
                               fisik dan kabel       
                               terpasang             

                             2 Identitas R1, R2, R3  Terminal WinBox

                             3 IP address seluruh    Terminal WinBox tiap
                               interface             router

                             4 Ping laptop manajemen PowerShell laptop
                               ke IP backbone ketiga manajemen
                               router                

                             5 DHCP pool, DHCP       Terminal WinBox tiap
                               server, dan lease     router

                             6 Lease static SRV-Yan  R3 WinBox
                               `192.187.2.130` dan   
                               MAC VM                

                             7 IP DHCP yang diterima `ipconfig /all` tiap
                               RhodesIsland, Ursus,  PC
                               Laterano              

                             8 OSPF neighbor dan     Terminal WinBox tiap
                               route                 router

                             9 WAN DHCP client dan   Terminal WinBox R1
                               default route R1      

                            10 NAT masquerade        Terminal WinBox R1

                            11 `named-checkconf`,    Terminal Ubuntu
                               `named-checkzone`,    SRV-Yan
                               status BIND           

                            12 Hasil `dig` untuk ns1 Terminal Ubuntu
                               dan www               SRV-Yan

                            13 Status NGINX dan      Terminal Ubuntu
                               hasil `curl`          SRV-Yan

                            14 Website               PC client
                               `www.netics.org`      
                               terbuka dari browser  
                               client                

                            15 Hasil ping            Masing-masing PC
                               antar-client          

                            16 Hasil uji firewall    PC penguji + WinBox
                               dan counter/log       router

                            17 File `.backup` dan    WinBox Files/laptop
                               `.rsc` untuk R1/R2/R3 manajemen
  ------------------------------------------------------------------------

## 17. Troubleshooting cepat

  -----------------------------------------------------------------------------------
  Gejala                  Kemungkinan penyebab    Yang dicek
  ----------------------- ----------------------- -----------------------------------
  Router tidak muncul di  Kabel/port/link down,   Lampu port, kabel, adapter Ethernet
  WinBox Neighbors        laptop bukan di         
                          Ethernet                

  Laptop manajemen tidak  IP/mask salah atau      `ipconfig`, `/ip address print`,
  ping router             ether5 belum terhubung  kabel backbone
                          switch                  

  PC mendapat             DHCP tidak sampai ke PC Port LAN, DHCP server, pool,
  `169.254.x.x`                                   interface

  SRV-Yan tidak mendapat  MAC lease salah, VM     `ip link`, lease R3, VMware network
  `.130`                  bukan bridged Ethernet, adapter
                          DHCP Yan mati           

  OSPF neighbor kosong    IP link salah,          Ping /30, interface-template,
                          interface salah, OSPF   firewall input
                          terblokir               

  Antar-LAN tidak bisa    OSPF belum membentuk    OSPF routes, gateway client,
  ping                    adjacency atau firewall firewall counters
                          forward                 

  Bisa ping IP server     BIND/DNS DHCP salah     `dig`, `named-checkzone`, DNS
  tetapi domain gagal                             client

  IP server bisa dibuka   DNS record atau DNS     `nslookup www.netics.org`
  tetapi domain tidak     client salah            

  NGINX tidak bisa dibuka Service mati, virtual   `nginx -t`,
                          host salah, firewall    `systemctl status nginx`, TCP/80
                          drop                    

  Internet tidak bisa     WAN DHCP, NAT, atau     DHCP client R1, NAT rule, OSPF
                          default route           default route

  Setelah firewall, tes   Urutan rule salah /     `/ip firewall filter print stats`
  yang tadinya berhasil   drop terlalu luas       
  gagal                                           
  -----------------------------------------------------------------------------------

## 18. Urutan kerja paling aman saat hari praktikum

Gunakan urutan ini; jangan melompat ke firewall ketika routing dasar
belum selesai.

1.  **Identifikasi dan foto alat.** Cocokkan nama router, PC, dan port.
2.  **Pasang kabel LAN dan backbone** sesuai tabel. WAN ITS dipasang
    saat diarahkan asisten.
3.  **Siapkan laptop manajemen** (WinBox + IP `192.187.2.196/27`).
4.  **Reset router** sesuai arahan asisten, lalu beri identity R1/R2/R3.
5.  **Konfigurasi IP ether5** ketiga router dan buktikan laptop
    manajemen bisa ping semuanya.
6.  **Konfigurasi semua IP interface** R1/R2/R3.
7.  **Konfigurasi DHCP** pada RhodesIsland, Ursus, Laterano, dan Yan.
8.  **Buat static lease SRV-Yan** memakai MAC address VM.
9.  **Pastikan semua client mendapat IP dan gateway yang benar.**
10. **Konfigurasi OSPF**, cek neighbor dan route.
11. **Uji ping antar-client** sebelum memasang firewall.
12. **Sambungkan WAN ITS ke R1 ether4**, DHCP client, NAT masquerade,
    dan default route OSPF.
13. **Konfigurasi BIND9 dan NGINX** pada Ubuntu VM SRV-Yan.
14. **Pastikan DHCP membagikan DNS SRV-Yan** dan domain `www.netics.org`
    dapat diakses.
15. **Terapkan firewall bertahap**, uji setiap policy dan periksa
    log/counter.
16. **Simpan backup dan export** R1, R2, R3.
17. **Ambil semua screenshot bukti** sesuai checklist.

------------------------------------------------------------------------

## Catatan penting sebelum praktikum

1.  Tabel IP di atas adalah rancangan kerja berdasarkan prefix
    `192.187.0.0/22`. Jika asisten mengumumkan prefix berbeda atau
    meminta alokasi lain, seluruh alamat harus disesuaikan sebelum
    konfigurasi.
2.  PDF menyebut file `index.html` khusus yang ditautkan pada soal.
    Pastikan file tersebut diunduh/diberikan asisten; halaman sementara
    di panduan ini hanya untuk pengujian.
3.  Kebijakan firewall soal memiliki beberapa aturan lintas-subnet yang
    jalurnya melewati router berbeda. Konfigurasi final harus diuji
    berdasarkan jalur aktual dan arahan asisten. Jangan menerapkan drop
    global secara membabi buta.
4.  Untuk administrasi RouterBOARD, gunakan WinBox melalui backbone
    seperti instruksi Bagian B. Jangan mengandalkan akses langsung satu
    kabel setelah jaringan backbone sudah berfungsi.
5.  Jangan mengubah konfigurasi WAN ITS di luar kebutuhan DHCP client
    dan NAT yang diminta.
