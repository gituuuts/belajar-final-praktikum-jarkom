# Panduan Hands-On Praktikum Final Jarkom (v2)
### MikroTik + OSPF + DHCP + DNS/NGINX + Firewall | Prefix `192.187.0.0/22`

> Ikuti dari atas ke bawah. Setiap blok perintah diawali **📍 Jalankan di:** supaya jelas diketik di perangkat mana dan terminal yang mana.
>
> Versi ini sudah memakai **pembagian subnet milikmu** (urutan link: R1–R3, R2–R3, R1–R2; pool Yan mulai `.131`), service **`named`**, dan alur **semua kabel dicolok sekaligus** (router dikenali lewat MAC).

---

## 0. Baca ini dulu

### 0.1 Perangkat

| Nama di panduan | Perangkat fisik | Keterangan |
|---|---|---|
| **R1, R2, R3** | 3 MikroTik RouterBOARD | R1: RhodesIsland + uplink ITS. R2: Ursus. R3: Laterano + SRV-Yan |
| **SW-Backbone** | Switch Mercusys (unmanaged) | Tinggal colok |
| **PC-Rhodes, PC-Laterano, PC-Ursus** | 3 PC lab | Client uji, set DHCP |
| **SRV-Yan** | **Laptopmu** (VM Ubuntu, bridged lewat **dongle USB-C ke LAN**) | DNS (named) + web (nginx) |
| **Laptop-MGMT** | Laptop teman kelompok (**bukan laptopmu**) | WinBox ke semua router lewat backbone |

### 0.2 Asumsi (cek, sesuaikan kalau beda)
1. RouterOS kemungkinan **v7** (cek `/system resource print`). Kalau v6, sintaks OSPF di Tahap 3 berbeda.
2. Laptop-MGMT **Windows** (WinBox). Kalau Linux, pakai SSH.
3. PC lab **Linux**. Versi Windows disebutkan di bagian PC.
4. Firewall memakai desain **"default accept, drop yang dilarang di tabel"** (alasan di Bagian 11).
5. `index.html` diambil dari link "ini" di soal nomor 8.
6. Laptop-MGMT juga butuh **port/dongle Ethernet** untuk colok ke switch.

---

## 1. Rancangan jaringan

### 1.1 Hitung subnet (VLSM)
Rumus: **host + 2** (network & broadcast) → bulatkan ke pangkat 2.

| Segmen | Kebutuhan | Hitung | Prefix |
|---|---|---|---|
| Yan | 20 | 22 → 32 | **/27** |
| Laterano | 75 | 77 → 128 | **/25** |
| RhodesIsland | 220 | 222 → 256 | **/24** |
| Ursus | 150 | 152 → 256 | **/24** |
| Link R1–R3, R2–R3, R1–R2 | 2 | 4 | **/30** |
| Backbone | ≥ 2^(3+1) = **16** interface | 18 → 32 | **/27** (/28 hanya 14 usable) |

### 1.2 Tabel subnet (format soal)

| Segmen | Kebutuhan Host | Prefix | Network Address | Broadcast Address | Pool DHCP |
|---|---|---|---|---|---|
| Yan | 20 | /27 | 192.187.2.128 | 192.187.2.159 | 192.187.2.131 – 192.187.2.158 |
| Laterano | 75 | /25 | 192.187.2.0 | 192.187.2.127 | 192.187.2.10 – 192.187.2.126 |
| RhodesIsland | 220 | /24 | 192.187.0.0 | 192.187.0.255 | 192.187.0.10 – 192.187.0.254 |
| Ursus | 150 | /24 | 192.187.1.0 | 192.187.1.255 | 192.187.1.10 – 192.187.1.254 |
| Link R1 – R3 | 2 | /30 | 192.187.2.192 | 192.187.2.195 | – |
| Link R2 – R3 | 2 | /30 | 192.187.2.196 | 192.187.2.199 | – |
| Link R1 – R2 | 2 | /30 | 192.187.2.200 | 192.187.2.203 | – |
| Backbone | ≥ 2^(n+1) interface | /27 | 192.187.2.160 | 192.187.2.191 | – |

### 1.3 Gateway dan range usable

| Segmen | Gateway (di router) | Range usable |
|---|---|---|
| Yan | 192.187.2.129 (R3 ether1) | .129 – .158 (SRV-Yan **.130** static lease, di luar pool) |
| Laterano | 192.187.2.1 (R3 ether4) | .1 – .126 |
| RhodesIsland | 192.187.0.1 (R1 ether1) | 192.187.0.1 – .254 |
| Ursus | 192.187.1.1 (R2 ether4) | 192.187.1.1 – .254 |
| Link R1–R3 | – | 192.187.2.193 – .194 |
| Link R2–R3 | – | 192.187.2.197 – .198 |
| Link R1–R2 | – | 192.187.2.201 – .202 |
| Backbone | – | 192.187.2.161 – .190 |

Semua muat di `192.187.0.0/22` (192.187.0.0 – 192.187.3.255).

### 1.4 Alamat IP setiap perangkat

| Perangkat | Interface | Alamat IP | Cara |
|---|---|---|---|
| **R1** | ether1 (PC-Rhodes) | 192.187.0.1/24 | manual |
| | ether2 (ke R2) | 192.187.2.201/30 | manual |
| | ether3 (ke R3) | 192.187.2.193/30 | manual |
| | ether4 (uplink ITS) | dari ITS | **DHCP client** |
| | ether5 (backbone) | 192.187.2.161/27 | manual |
| **R2** | ether2 (ke R1) | 192.187.2.202/30 | manual |
| | ether3 (ke R3) | 192.187.2.197/30 | manual |
| | ether4 (PC-Ursus) | 192.187.1.1/24 | manual |
| | ether5 (backbone) | 192.187.2.162/27 | manual |
| **R3** | ether1 (SRV-Yan) | 192.187.2.129/27 | manual |
| | ether2 (ke R2) | 192.187.2.198/30 | manual |
| | ether3 (ke R1) | 192.187.2.194/30 | manual |
| | ether4 (PC-Laterano) | 192.187.2.1/25 | manual |
| | ether5 (backbone) | 192.187.2.163/27 | manual |
| **Laptop-MGMT** | Ethernet → switch | 192.187.2.164/27 | manual, **tanpa gateway** |
| **SW-Backbone** | – | tanpa IP | unmanaged |
| **PC-Rhodes** | eth | ±192.187.0.10 | DHCP |
| **PC-Ursus** | eth | ±192.187.1.10 | DHCP |
| **PC-Laterano** | eth | ±192.187.2.10 | DHCP |
| **SRV-Yan** (VM) | eth | **192.187.2.130** | DHCP **static lease** (MAC VM) |

> IP backbone (`.161/.162/.163/.164`) adalah pilihan sendiri dari range usable `.161 – .190`. Boleh diganti, asal tidak kembar dan konsisten.

Router-ID OSPF: R1 = `1.1.1.1`, R2 = `2.2.2.2`, R3 = `3.3.3.3`.

### 1.5 Pemetaan kabel (±12 kabel LAN)

| No | Dari | Ke | Fungsi |
|---|---|---|---|
| 1 | PC-Rhodes | R1 **ether1** | LAN RhodesIsland |
| 2 | R1 **ether2** | R2 **ether2** | Link R1–R2 |
| 3 | R1 **ether3** | R3 **ether3** | Link R1–R3 |
| 4 | R2 **ether3** | R3 **ether2** | Link R2–R3 |
| 5 | PC-Ursus | R2 **ether4** | LAN Ursus |
| 6 | Laptopmu (dongle LAN) | R3 **ether1** | LAN Yan (SRV-Yan) |
| 7 | PC-Laterano | R3 **ether4** | LAN Laterano |
| 8 | R1 **ether5** | SW-Backbone | Backbone |
| 9 | R2 **ether5** | SW-Backbone | Backbone |
| 10 | R3 **ether5** | SW-Backbone | Backbone |
| 11 | Laptop-MGMT | SW-Backbone | Manajemen |
| 12 | R1 **ether4** | Kabel Ethernet ITS di LP2 | Uplink / WAN |

---

## 2. Persiapan di rumah

### 2.1 Checklist bawa
- [ ] **Dongle USB-C ke LAN** (wajib, laptopmu tidak punya port LAN)
- [ ] Laptop-MGMT: WinBox sudah ter-download ([mikrotik.com/download/winbox](https://mikrotik.com/download/winbox)), dan punya port/dongle LAN
- [ ] VM Ubuntu: bind9 + nginx + ssh terpasang dan lolos tes 2.5
- [ ] MAC VM sudah dicatat (2.6)
- [ ] File `index.html` asli dari soal ada di VM
- [ ] Penjepit kertas untuk tombol reset fisik RouterBOARD (cadangan)

### 2.2 Install paket di VM

📍 **Jalankan di:** terminal **VM Ubuntu** (bukan Windows)
```bash
sudo apt update
sudo apt install -y bind9 bind9utils dnsutils nginx openssh-server
sudo systemctl enable --now ssh nginx
```
> `openssh-server` supaya policy "RhodesIsland → SRV-Yan SSH" bisa diuji benar.

### 2.3 Konfigurasi BIND

📍 **Jalankan di:** terminal VM Ubuntu

**(a) `named.conf.options`**
```bash
sudo tee /etc/bind/named.conf.options > /dev/null <<'EOF'
options {
    directory "/var/cache/bind";

    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    recursion yes;
    allow-recursion { 192.187.0.0/22; localhost; };

    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    forward only;

    dnssec-validation no;
};
EOF
```

**(b) `named.conf.local`**
```bash
sudo tee /etc/bind/named.conf.local > /dev/null <<'EOF'
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
EOF
```

**(c) `db.netics.org`**
```bash
sudo tee /etc/bind/db.netics.org > /dev/null <<'EOF'
$TTL    604800
@       IN      SOA     ns1.netics.org. admin.netics.org. (
                        2026121201      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Negative Cache TTL
;
@       IN      NS      ns1.netics.org.
@       IN      A       192.187.2.130
ns1     IN      A       192.187.2.130
www     IN      A       192.187.2.130
EOF
```

**(d) Cek dan jalankan** (di Ubuntu, service aslinya bernama `named`; `bind9` hanya alias, jadi `enable` harus lewat `named`)
```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl restart named
sudo systemctl enable named
sudo systemctl status named --no-pager | head -n 8
```
`named-checkzone` harus `OK`, status **active (running)**.

### 2.4 Konfigurasi NGINX

📍 **Jalankan di:** terminal VM Ubuntu

**(a) Folder dan `index.html`** (pilih **salah satu**: A atau B)
```bash
sudo mkdir -p /var/www/netics.org
```
**A. File asli dari soal** (download di dalam VM, klik "ini" pada soal nomor 8):
```bash
ls ~/Downloads
sudo cp ~/Downloads/index.html /var/www/netics.org/index.html
```
**B. Fallback sementara:**
```bash
sudo tee /var/www/netics.org/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="id"><head><meta charset="UTF-8"><title>netics.org</title></head>
<body><h1>www.netics.org</h1><p>Served by SRV-Yan (NGINX)</p></body></html>
EOF
```
Lihat isi file: `cat /var/www/netics.org/index.html`

**(b) Server block**
```bash
sudo tee /etc/nginx/sites-available/netics.org > /dev/null <<'EOF'
server {
    listen 80;
    server_name www.netics.org netics.org;

    root /var/www/netics.org;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/netics.org /etc/nginx/sites-enabled/netics.org
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```
`nginx -t` harus `syntax is ok` dan `test is successful`.

### 2.5 Tes lokal di VM (semua lewat `127.0.0.1`, tidak perlu router)

📍 **Jalankan di:** terminal VM Ubuntu
```bash
dig @127.0.0.1 www.netics.org +short        # 192.187.2.130
dig @127.0.0.1 ns1.netics.org +short        # 192.187.2.130
dig @127.0.0.1 google.com +short            # tes forwarder (butuh internet)
curl -H "Host: www.netics.org" http://127.0.0.1
sudo ss -lntup | grep -E ':53|:80|:22'      # 53, 80, 22 harus LISTEN
sudo ufw status                             # idealnya inactive
```
Kalau `ufw` aktif: `sudo ufw disable`.

> IP `192.187.2.130` belum dimiliki VM sekarang, dan itu normal. Itu IP yang **kita tetapkan lewat static lease di R3**; di file BIND hanya berupa data teks.

### 2.6 VM bridged lewat dongle + catat MAC

**Colok dongle ke laptop dulu**, baru buka VMware.

📍 **Jalankan di:** Windows (host)
1. `Win + R` → `ncpa.cpl`. Harus muncul adapter baru (misal `Ethernet`/`Ethernet 2`). Pastikan **VMware Bridge Protocol** tercentang di Properties adapter itu.
2. Buka **VMware → Edit → Virtual Network Editor** (jalankan VMware sebagai **Administrator**) → klik **Change Settings** → pilih **VMnet0** (kalau tidak ada, **Add Network → VMnet0**) → **Bridged** → *Bridged to:* **adapter dongle** (bukan Wi-Fi, bukan TAP, bukan Automatic) → **Apply → OK**.
3. Matikan VM → *VM → Settings → Network Adapter → Custom: Specific virtual network → VMnet0* → OK.

📍 **Jalankan di:** terminal VM Ubuntu
```bash
ip -br link
```
Kolom ketiga baris `ens33` (atau nama lain) adalah **MAC VM**.

> ✍️ **MAC VM SRV-Yan: `__:__:__:__:__:__`** (dipakai di static lease R3)

Pastikan VM memakai DHCP:
```bash
ls /etc/netplan/
sudo cat /etc/netplan/*.yaml
```
Harus `dhcp4: true` (atau, di Ubuntu Desktop, NetworkManager *Automatic (DHCP)*).

> Jangan clone VM atau ganti tipe adapter setelah MAC dicatat. Cek ulang `ip -br link` di hari H.
>
> Tes opsional di rumah: colok dongle ke router/modem rumah. Kalau VM dapat IP rumahan (`192.168.x.x`), bridged sudah benar.

---

## 3. Hari H: pasang kabel

1. Taruh R1, R2, R3, switch. Beri label kertas **R1/R2/R3**.
2. Colok listrik semuanya.
3. **Pasang semua kabel sesuai Tabel 1.5** (nasdos meminta langsung tancap semua). Router dikenali lewat **MAC** (Bagian 5).
4. Matikan **Wi-Fi** di PC lab dan laptop yang dipakai uji supaya tidak membingungkan routing.

> ⚠️ **Loop L2:** kalau RouterBOARD masih berkonfigurasi default (ether2–ether5 dalam satu bridge) dan semua kabel sudah tertancap, terbentuk loop (R1↔R2↔R3 + switch). Gejala: lampu switch berkedip terus, WinBox putus-putus. Solusi: cabut dulu kabel link antar-router (nomor 2, 3, 4) sampai ketiga router di-reset `no-defaults`, lalu pasang lagi.

---

## 4. Setup Laptop-MGMT (Windows)

📍 **Jalankan di:** Laptop-MGMT
1. `Win + R` → `ncpa.cpl`.
2. Klik kanan adapter **Ethernet** (atau dongle LAN) → *Properties* → *Internet Protocol Version 4 (TCP/IPv4)* → *Properties*.
3. *Use the following IP address*:
   - IP address: `192.187.2.164`
   - Subnet mask: `255.255.255.224`
   - Default gateway: **kosong**, DNS: **kosong**
4. OK. Pastikan port Ethernet **tidak DOWN** (lampu switch menyala).

*(Linux)*:
```bash
ip -br link
sudo ip addr add 192.187.2.164/27 dev enp3s0
sudo ip link set enp3s0 up
```

---

## 5. Tahap 0: Reset + identitas + IP ether5

Tujuan: setiap router kosong, punya nama (R1/R2/R3), dan punya IP ether5 untuk manajemen via backbone.

### 5.1 Lihat semua router di WinBox

📍 **Jalankan di:** Laptop-MGMT, **WinBox**
1. Tab **Neighbors** → **Refresh**. Akan muncul **3 entri** (MAC, Identity `MikroTik`).
2. Entri itu menampilkan **MAC ether5** (jalur yang menyambung ke switch). MAC di **stiker router** biasanya milik **ether1**, jadi keduanya beda.

### 5.2 Kenali router fisik lewat MAC

Kerjakan **satu router sampai tuntas** (5.2 → 5.4), baru router berikutnya.

1. Klik satu entri → login `admin`, password kosong → **Connect**.
2. Pop-up ganti password → **Cancel**. Terminal minta ganti password → `Ctrl+C`.
3. Buka **New Terminal**:

📍 **Jalankan di:** terminal WinBox router tersebut
```
/interface ethernet print
```
Cocokkan MAC `ether1` dengan **stiker** di badan router → itu R1, R2, atau R3?

> ✍️ **Catat pemetaan:**
> MAC ether5 (di Neighbors) `____________` = router **___**
> MAC ether5 `____________` = router **___**
> MAC ether5 `____________` = router **___**

Kalau stiker tidak terbaca: setelah memberi nama (5.4), cabut kabel ether5 router itu sebentar; entri yang hilang di Neighbors adalah router fisiknya.

### 5.3 Reset konfigurasi ke kosong

📍 **Jalankan di:** terminal WinBox router yang sedang dikerjakan
```
/system reset-configuration no-defaults=yes skip-backup=yes
```
Jawab `y`. Router reboot (±1 menit), WinBox putus. **Reconnect lewat Neighbors (MAC)** lagi, buka **New Terminal**.

> **Ini sudah mencakup README bagian 0.4:** bridge default, IP `192.168.88.1`, DHCP client/server, dan firewall bawaan **semuanya hilang**. Jadi kamu **tidak perlu** menghapus manual, dan tidak perlu IP temporary (kita masuk lewat MAC lalu IP ether5).

Cek benar-benar kosong:
```
/interface bridge print
/ip address print
/ip dhcp-client print
/ip firewall filter print
/ip route print
```
Semuanya harus kosong. Kalau masih ada bridge atau `192.168.88.1`, ulangi reset.

### 5.4 Beri nama dan IP ether5

📍 **Jalankan di:** terminal WinBox, **sesuai router-nya**

**R1:**
```
/system identity set name=R1
/ip address add address=192.187.2.161/27 interface=ether5 comment="Backbone"
```
**R2:**
```
/system identity set name=R2
/ip address add address=192.187.2.162/27 interface=ether5 comment="Backbone"
```
**R3:**
```
/system identity set name=R3
/ip address add address=192.187.2.163/27 interface=ether5 comment="Backbone"
```
Cek:
```
/system identity print
/ip address print
```
Setelah ini entri di Neighbors akan menampilkan identity **R1/R2/R3**. Ulangi 5.2–5.4 untuk router berikutnya.

### 5.5 Pindah ke IP backbone

📍 **Jalankan di:** Laptop-MGMT, WinBox
1. Tutup koneksi MAC. Di **Connect To** ketik `192.187.2.161` (R1) / `192.187.2.162` (R2) / `192.187.2.163` (R3), `admin`, password kosong → **Connect**.
2. Tersambung = **manajemen via backbone sudah jalan** ✅.

> **Aturan emas:** jangan pernah menghapus atau menonaktifkan IP ether5. Itu jalur manajemenmu.

### 5.6 Buka 3 terminal sekaligus
Buka koneksi R1, R2, R3 (IP backbone) lalu **New Terminal** di masing-masing. Terminal ini dipakai sampai selesai.

> 💡 **Safe Mode:** `Ctrl+X` di terminal (atau tombol *Safe Mode*). Kalau koneksi putus, perubahan di-undo otomatis.

### 5.7 Bukti: R1, R2, R3 saling ping lewat backbone (Soal A-3)

📍 **R1**
```
/ping 192.187.2.162 count=4
/ping 192.187.2.163 count=4
```
📍 **R2**
```
/ping 192.187.2.161 count=4
/ping 192.187.2.163 count=4
```
📍 **R3**
```
/ping 192.187.2.161 count=4
/ping 192.187.2.162 count=4
```
Harus `received=4`. **📸 Screenshot.**

---

## 6. Tahap 1: Alamat IP interface lainnya

> **Cara paste:** copy per blok → klik terminal WinBox → klik kanan / `Ctrl+V` → Enter.
> **Cara .rsc:** simpan blok di Notepad (`R1-tahap1.rsc`), drag ke jendela **Files** WinBox, lalu `/import file-name=R1-tahap1.rsc`.

📍 **R1**
```
/ip address
add address=192.187.0.1/24 interface=ether1 comment="LAN RhodesIsland"
add address=192.187.2.201/30 interface=ether2 comment="Link R1-R2"
add address=192.187.2.193/30 interface=ether3 comment="Link R1-R3"
```
📍 **R2**
```
/ip address
add address=192.187.2.202/30 interface=ether2 comment="Link R1-R2"
add address=192.187.2.197/30 interface=ether3 comment="Link R2-R3"
add address=192.187.1.1/24 interface=ether4 comment="LAN Ursus"
```
📍 **R3**
```
/ip address
add address=192.187.2.129/27 interface=ether1 comment="LAN Yan"
add address=192.187.2.198/30 interface=ether2 comment="Link R2-R3"
add address=192.187.2.194/30 interface=ether3 comment="Link R1-R3"
add address=192.187.2.1/25 interface=ether4 comment="LAN Laterano"
```
Cek di tiap router: `/ip address print`.

Tes tetangga langsung (setelah kabel 2, 3, 4 terpasang):

📍 **R1:** `/ping 192.187.2.202 count=3` (ke R2) dan `/ping 192.187.2.194 count=3` (ke R3)
📍 **R2:** `/ping 192.187.2.198 count=3` (ke R3)

### Route yang muncul sendiri (jangan ditambah manual)

| Setelah | Route | Flag |
|---|---|---|
| Reset | tidak ada | – |
| IP ether5 | `192.187.2.160/27` | `DAc` |
| Tahap 1 | subnet LAN dan link /30 milik router itu | `DAc` |
| Tahap 3 (OSPF) | subnet router lain | `DAo` |
| Tahap 4 | R1: `0.0.0.0/0` dari DHCP ITS (`DAd`); R2 dan R3: dari OSPF (`DAo`) | |

`/ip route print where static` harus tetap **kosong** (soal melarang static route antar-router).

---

## 7. Tahap 2: DHCP server (+ DNS ke client, Soal 9)

📍 **R1** (RhodesIsland)
```
/ip pool add name=pool-rhodes ranges=192.187.0.10-192.187.0.254
/ip dhcp-server network add address=192.187.0.0/24 gateway=192.187.0.1 dns-server=192.187.2.130 comment="RhodesIsland"
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes lease-time=1h disabled=no
```
📍 **R2** (Ursus)
```
/ip pool add name=pool-ursus ranges=192.187.1.10-192.187.1.254
/ip dhcp-server network add address=192.187.1.0/24 gateway=192.187.1.1 dns-server=192.187.2.130 comment="Ursus"
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus lease-time=1h disabled=no
```
📍 **R3** (Laterano + Yan + static lease)
```
/ip pool add name=pool-laterano ranges=192.187.2.10-192.187.2.126
/ip dhcp-server network add address=192.187.2.0/25 gateway=192.187.2.1 dns-server=192.187.2.130 comment="Laterano"
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano lease-time=1h disabled=no

/ip pool add name=pool-yan ranges=192.187.2.131-192.187.2.158
/ip dhcp-server network add address=192.187.2.128/27 gateway=192.187.2.129 dns-server=192.187.2.130 comment="Yan"
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan lease-time=1h disabled=no

/ip dhcp-server lease add address=192.187.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="SRV-Yan static lease"
```
> ⚠️ **Ganti `AA:BB:CC:DD:EE:FF` dengan MAC VM** (Bagian 2.6). Pakai MAC **VM**, bukan MAC laptop/dongle.

Cek:
```
/ip dhcp-server print
/ip dhcp-server network print
/ip dhcp-server lease print
```

---

## 8. Tahap 3: OSPF (tanpa static route)

Link antar-router **ptp**; LAN dan backbone **passive**; uplink (R1 ether4) **tidak diikutkan**.

📍 **R1**
```
/routing ospf instance add name=ospf-netics version=2 router-id=1.1.1.1
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether1,ether5 passive=yes
```
📍 **R2**
```
/routing ospf instance add name=ospf-netics version=2 router-id=2.2.2.2
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether4,ether5 passive=yes
```
📍 **R3**
```
/routing ospf instance add name=ospf-netics version=2 router-id=3.3.3.3
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether1,ether4,ether5 passive=yes
```
Tunggu ±30 detik, cek di tiap router:
```
/routing ospf neighbor print
/ip route print where ospf
/routing ospf interface-template print
```
Tiap router harus punya **2 neighbor `Full`**, dan route `DAo` untuk semua subnet lain.

---

## 9. Setup client + SRV-Yan, tes ping (Soal A-4 s.d. A-6)

### 9.1 PC-Rhodes, PC-Laterano, PC-Ursus (PC lab Linux)

📍 **Jalankan di:** terminal **masing-masing PC lab**
```bash
ip -br link                      # cari nama interface ethernet
sudo dhclient -r enp3s0          # ganti nama interface
sudo dhclient -v enp3s0
ip -br a
ip route
resolvectl status 2>/dev/null | head -n 20 || cat /etc/resolv.conf
```
Kalau tidak ada `dhclient`: `sudo nmcli device reapply <iface>` atau cabut-colok kabel. *(Windows: `ipconfig /release` lalu `ipconfig /renew`.)*

| PC | IP kira-kira | Gateway | DNS |
|---|---|---|---|
| PC-Rhodes | 192.187.0.10 | 192.187.0.1 | 192.187.2.130 |
| PC-Ursus | 192.187.1.10 | 192.187.1.1 | 192.187.2.130 |
| PC-Laterano | 192.187.2.10 | 192.187.2.1 | 192.187.2.130 |

> ✍️ **IP asli:** Rhodes `__________`, Ursus `__________`, Laterano `__________`.

### 9.2 SRV-Yan (laptopmu)

1. Dongle LAN tercolok ke **R3 ether1**.
2. Nyalakan **VM Ubuntu** (VMnet0 bridged ke dongle).

📍 **Jalankan di:** terminal **VM Ubuntu**
```bash
ip -br a                         # harus 192.187.2.130/27
ip route                         # default via 192.187.2.129
ping -c 3 192.187.2.129
```
Kalau belum dapat IP (Ubuntu Desktop / NetworkManager):
```bash
sudo nmcli device disconnect ens33
sudo nmcli device connect ens33
```
atau `sudo netplan apply`. *(Ganti `ens33` dengan nama interface dari `ip -br link`.)*

Verifikasi di router:

📍 **R3:** `/ip dhcp-server lease print` → SRV-Yan `bound` dengan `192.187.2.130`.

### 9.3 Tes ping antar semua client (sebelum firewall)

📍 **PC-Rhodes:** ping Ursus, Laterano, `192.187.2.130`
📍 **PC-Ursus:** ping Rhodes, Laterano, `192.187.2.130`
📍 **PC-Laterano:** ping Rhodes, Ursus, `192.187.2.130`
📍 **VM SRV-Yan:** ping Rhodes, Ursus, Laterano

Semua harus reply. **📸 Screenshot.**

### 9.4 Tes DNS dan web

📍 **PC mana saja**
```bash
dig @192.187.2.130 www.netics.org +short
dig @192.187.2.130 ns1.netics.org +short
dig www.netics.org +short
curl -s http://www.netics.org | head
```
Tanpa `dig`: `nslookup www.netics.org 192.187.2.130`.

---

## 10. Tahap 4: Uplink ITS + NAT + default route OSPF (Soal A-7)

Pasang kabel **R1 ether4 ke kabel ITS** di LP2 (kabel 12).

📍 **R1**
```
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=no disabled=no comment="Uplink ITS"
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT ke ITS"
/routing ospf instance set ospf-netics originate-default=if-installed
```
Cek R1:
```
/ip dhcp-client print            # bound
/ip route print where dst-address=0.0.0.0/0
/ping 8.8.8.8 count=4
```
📍 **R2 dan R3:** `/ip route print where dst-address=0.0.0.0/0` (harus `DAo`) dan `/ping 8.8.8.8 count=4`
📍 **PC-Rhodes / PC-Laterano / SRV-Yan:** `ping -c 3 8.8.8.8` dan `ping -c 3 google.com`

> `dhcp-client` tidak `bound`? Coba port kabel ITS lain atau tanya asisten. Ether4 R1 **tidak boleh** ada di template OSPF.

---

## 11. Tahap 5: Firewall (Soal A-10)

### 11.1 Logika
| No | Sumber → Tujuan | Layanan | Action |
|---|---|---|---|
| 1 | Seluruh ruang → SRV-Yan | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | Accept |
| 2 | RhodesIsland → SRV-Yan | SSH (TCP 22) | Accept |
| 3 | Ruang lain → SRV-Yan | selain di atas | Drop |
| 4 | Ursus → semua selain SRV-Yan | semua | Drop |
| 5 | RhodesIsland dan Laterano → Ursus | semua | Accept |

Pembagian (semua trafik ke SRV-Yan keluar lewat **R3 ether1**; semua trafik dari Ursus masuk lewat **R2 ether4**):
- **R3**: policy 1, 2, 3
- **R2**: policy 4 dan 5
- **R1**: aturan dasar (stateful + invalid)

Urutan (first match): **(1) established,related accept → (2) invalid drop → (3) aturan spesifik → (4) drop terakhir + log**.

> Desain **default accept**: trafik yang tidak disebut di tabel (Rhodes ↔ Laterano, SRV-Yan → forwarder 8.8.8.8, client → internet) tetap lewat. Kalau "drop semua", DNS forwarder dan internet ikut mati.

### 11.2 Konfigurasi
📍 **R1**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop log=yes log-prefix="DROP-INVALID-R1: " comment="drop invalid"
```
📍 **R2**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop comment="drop invalid"
add chain=forward in-interface=ether4 dst-address=192.187.2.130 action=accept comment="Ursus -> SRV-Yan (filter layanan di R3)"
add chain=forward src-address=192.187.0.0/24 dst-address=192.187.1.0/24 action=accept comment="RhodesIsland -> Ursus"
add chain=forward src-address=192.187.2.0/25 dst-address=192.187.1.0/24 action=accept comment="Laterano -> Ursus"
add chain=forward in-interface=ether4 action=drop log=yes log-prefix="DROP-URSUS: " comment="Ursus -> selain SRV-Yan (DROP)"
```
📍 **R3**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop comment="drop invalid"
add chain=forward dst-address=192.187.2.130 protocol=icmp action=accept comment="Semua ruang -> SRV-Yan ICMP"
add chain=forward dst-address=192.187.2.130 protocol=udp dst-port=53 action=accept comment="Semua ruang -> SRV-Yan DNS UDP"
add chain=forward dst-address=192.187.2.130 protocol=tcp dst-port=53,80 action=accept comment="Semua ruang -> SRV-Yan DNS TCP + HTTP"
add chain=forward src-address=192.187.0.0/24 dst-address=192.187.2.130 protocol=tcp dst-port=22 action=accept comment="RhodesIsland -> SRV-Yan SSH"
add chain=forward dst-address=192.187.2.130 action=drop log=yes log-prefix="DROP-SRVYAN: " comment="Ruang lain -> SRV-Yan selain di atas (DROP)"
```
Cek urutan di tiap router: `/ip firewall filter print`

### 11.3 Tes firewall
**OK** = lolos, **BLOK** = timeout.

| # | Jalankan di | Perintah | Hasil |
|---|---|---|---|
| 1 | PC-Rhodes | `ping -c 3 192.187.2.130` | OK |
| 2 | PC-Rhodes | `dig @192.187.2.130 www.netics.org +short` | OK |
| 3 | PC-Rhodes | `curl -s http://www.netics.org \| head` | OK |
| 4 | PC-Rhodes | `nc -vz -w 3 192.187.2.130 22` | **OK** |
| 5 | PC-Laterano | `ping -c 3 192.187.2.130` | OK |
| 6 | PC-Laterano | `nc -vz -w 3 192.187.2.130 22` | **BLOK** |
| 7 | PC-Ursus | `ping -c 3 192.187.2.130` dan `curl -s http://www.netics.org` | OK |
| 8 | PC-Ursus | `nc -vz -w 3 192.187.2.130 22` | **BLOK** |
| 9 | PC-Ursus | ping Rhodes, ping Laterano, `ping -c 3 8.8.8.8` | **BLOK** semua |
| 10 | PC-Rhodes | `ping -c 3 <IP-Ursus>` | OK |
| 11 | PC-Laterano | `ping -c 3 <IP-Ursus>` | OK |
| 12 | PC-Rhodes | `ping -c 3 <IP-Laterano>` | OK |
| 13 | SRV-Yan | `dig @127.0.0.1 google.com +short` | OK |

> **Timeout** = dibuang firewall. **Refused** = lolos firewall, tapi tidak ada layanan.

Policy 5 (semua layanan ke Ursus): 📍 PC-Ursus `nc -l -p 5555`, 📍 PC-Rhodes `nc <IP-Ursus> 5555`, ketik teks, harus muncul di Ursus. Ulangi dari PC-Laterano.

### 11.4 Log dan counter
📍 **R1/R2/R3**
```
/log print where message~"DROP"
/ip firewall filter print stats
```
Setelah tes #6, #8, #9 harus ada log `DROP-SRVYAN:` di R3 dan `DROP-URSUS:` di R2. **📸 Screenshot.**

---

## 12. Tahap 6: Simpan konfigurasi (Soal A-11)

`.backup` = biner, untuk memulihkan **router yang sama persis**. `.rsc` = teks perintah, bisa dibaca asisten, diedit, dan dipindah ke router lain. Soal meminta keduanya.

📍 **R1**
```
/system backup save name=R1-backup
/export file=R1-config
/file print
```
📍 **R2**
```
/system backup save name=R2-backup
/export file=R2-config
/file print
```
📍 **R3**
```
/system backup save name=R3-backup
/export file=R3-config
/file print
```
**Ambil ke laptop:** 📍 Laptop-MGMT, WinBox → **Files** → drag file `.backup` dan `.rsc` ke Desktop. (File tersimpan **di dalam router**, hilang kalau router di-reset.)

Alternatif SCP:
```
scp -o HostKeyAlgorithms=ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa admin@192.187.2.161:R1-config.rsc .
```
Pemulihan: `/system backup load name=R1-backup` atau `/import file-name=R1-config.rsc`.

---

## 13. Checklist bukti (screenshot)

- [ ] `/ip address print` R1, R2, R3 (termasuk ether5)
- [ ] Ping R1↔R2↔R3 lewat backbone (5.7)
- [ ] `/ip dhcp-server lease print` di R3 (SRV-Yan `bound` 192.187.2.130)
- [ ] `/routing ospf neighbor print` (Full) dan `/ip route print where ospf`
- [ ] Ping antar semua client (9.3)
- [ ] `dig` dan `curl www.netics.org` dari client
- [ ] Uplink `bound`, ping 8.8.8.8 dari R1 dan client, default route DAo di R2 dan R3
- [ ] `/ip firewall filter print` R1, R2, R3
- [ ] Tabel tes firewall (11.3) + `/log print where message~"DROP"`
- [ ] File `.backup` dan `.rsc`

---

## 14. Troubleshooting

| Gejala | Kemungkinan penyebab dan solusi |
|---|---|
| WinBox tidak melihat router | ether5 belum ke switch; port Ethernet laptop DOWN; Refresh Neighbors |
| WinBox putus-putus, lampu switch berkedip terus | Loop L2 (router belum di-reset, semua kabel tertancap). Cabut kabel 2, 3, 4 dulu, reset, pasang lagi |
| 3 entri `MikroTik` membingungkan | Pakai Bagian 5.2: cocokkan MAC ether1 dengan stiker; setelah rename identity berubah |
| Connect via IP backbone gagal | IP laptop belum `192.187.2.164/27`; salah ketik IP ether5; coba via MAC |
| Masih ada bridge/`192.168.88.1` | Router belum benar-benar kosong. Ulangi reset `no-defaults` |
| OSPF neighbor tidak Full | Interface link belum masuk template, `type=ptp` belum ada, salah port, salah IP /30 |
| PC tidak dapat IP | DHCP server `I`/invalid; IP gateway belum terpasang; kabel; NIC lain aktif |
| SRV-Yan dapat IP pool, bukan `.130` | MAC lease salah (harus MAC **VM**). `/ip dhcp-server lease remove [find mac-address=<MAC>]` lalu renew di VM |
| VM tidak dapat IP | Bridged ke adapter salah (Wi-Fi), dongle belum link-up, VMnet0 belum di-bridge ke dongle, VM belum diset Custom VMnet0 |
| `dig` gagal ke 192.187.2.130 | `sudo systemctl status named`; `sudo ss -lntup \| grep :53`; `sudo ufw status`; `named-checkconf` |
| `www.netics.org` tidak resolve di client | DNS DHCP belum terpakai di PC (`resolvectl status`); tes `dig @192.187.2.130` dulu |
| Ursus tidak bisa ke SRV-Yan | Urutan rule R2: accept ke `192.187.2.130` harus **sebelum** drop Ursus |
| SRV-Yan tidak resolve google.com | Cek NAT R1, default route OSPF, dan R3 tidak boleh drop trafik SRV→internet |
| Salah parah | `/system reset-configuration no-defaults=yes skip-backup=yes`, lalu mulai Tahap 0 atau import `.rsc` |

---

## 15. (Opsional) Bagian A di GNS3

Konfigurasi router **sama** dengan panduan ini:
- R1–R3 = **MikroTik-CHR**, SW-Backbone = **Switch**, client dan SRV-Yan = **netics-pc**, NAT1 ke R1 ether4. Kabel mengikuti Tabel 1.5.
- Login CHR `admin` / password kosong. Tanpa WinBox-MAC, set identity dan ether5 dari console, lalu paste Tahap 1–5.
- `netics-pc` client ke DHCP (`/etc/network/interfaces`: `auto eth0` / `iface eth0 inet dhcp`).
- SRV-Yan di GNS3: bind dan nginx sesuai OS image (jika Alpine: `apk add bind nginx`; isi konfigurasi sama, **lokasi file bisa berbeda**).

---

## 16. Cheat-sheet hari H

1. Tancap semua kabel, colok listrik.
2. Laptop-MGMT: IP `192.187.2.164/27`, buka WinBox → Neighbors.
3. **Per router:** connect MAC → `/interface ethernet print` (cocokkan stiker) → `reset-configuration no-defaults=yes` → reconnect → `identity` + IP ether5 → connect via IP backbone.
4. Ping R1↔R2↔R3 (bukti).
5. **Tahap 1** (IP), **Tahap 2** (DHCP, isi MAC VM), **Tahap 3** (OSPF) → neighbor Full.
6. Laptopmu: dongle ke R3 ether1, VMnet0 → dongle, nyalakan VM → dapat `192.187.2.130`.
7. PC lab ke DHCP → ping antar semua → `dig`/`curl`.
8. Colok uplink ITS → **Tahap 4** → tes internet.
9. **Tahap 5** firewall → tabel tes 11.3 → log.
10. `backup save` + `export` di ketiga router → ambil file.
