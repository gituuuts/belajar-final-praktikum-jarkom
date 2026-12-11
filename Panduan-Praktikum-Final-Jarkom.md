# Panduan Hands-On Praktikum Final Jarkom (MikroTik + OSPF + DHCP + DNS/NGINX + Firewall)

> Panduan ini dibuat supaya kamu tinggal **ikutin urutan dari atas ke bawah**. Setiap blok perintah selalu diawali label **📍 Jalankan di:** supaya jelas perintahnya diketik di perangkat mana dan di terminal yang mana.

---

## 0. Baca ini dulu (penting)

### 0.1 Placeholder prefix IP
Soal bilang prefix kelompok adalah `[IP Prefix].0.0/22` (diumumkan asisten). Di panduan ini aku pakai **contoh `10.99.0.0/22`**.

> ✅ **Cara ganti:** buka file ini di editor, pakai *Find & Replace*, ganti semua `10.99.` dengan dua oktet pertama prefix kelompokmu (misal `10.15.`). Selesai, semua tabel dan perintah ikut berubah.

### 0.2 Daftar perangkat dan istilah

| Nama di panduan | Perangkat fisik | Keterangan |
|---|---|---|
| **R1, R2, R3** | 3 MikroTik RouterBOARD | R1 melayani RhodesIsland + uplink ITS, R2 melayani Ursus, R3 melayani Laterano + SRV-Yan |
| **SW-Backbone** | Switch Mercusys (unmanaged) | Tinggal colok, tanpa konfigurasi |
| **PC-Rhodes, PC-Laterano, PC-Ursus** | 3 PC lab | Cuma client uji, set ke DHCP |
| **SRV-Yan** | **Laptop kamu** (VM Ubuntu, bridged ke port Ethernet) | DNS (bind9/named) + web (nginx) |
| **Laptop-MGMT** | Laptop teman satu kelompok (**bukan laptop kamu**) | Dipakai untuk WinBox ke semua router lewat backbone |

### 0.3 Asumsi yang aku pakai (cek, sesuaikan kalau beda)
1. RouterOS di RouterBOARD kemungkinan **v7** (sintaks OSPF/RIP di modul pakai `interface-template`). Cek dengan `/system resource print`. Kalau ternyata v6, bilang ke aku, sintaks OSPF-nya beda.
2. Laptop-MGMT pakai **Windows** (WinBox). Kalau Linux, pakai SSH (ada catatannya).
3. PC lab pakai **Linux**. Kalau Windows, ada versi Windows-nya di bagian PC.
4. Firewall kuberi desain **"default accept, drop yang dilarang di tabel"** (alasannya ada di Bagian 9).
5. File `index.html` untuk NGINX diambil dari link "ini" di soal nomor 8. Aku tidak punya isinya, jadi ada fallback sederhana.

---

## 1. Rancangan jaringan

### 1.1 Hitung subnet (VLSM)

Rumus: **jumlah host + 2** (network & broadcast) → bulatkan ke pangkat 2 terdekat.

| Segmen | Kebutuhan | Hitung | Prefix | Alamat usable |
|---|---|---|---|---|
| RhodesIsland | 220 | 220 + 2 = 222 → 256 | **/24** | 254 |
| Ursus | 150 | 150 + 2 = 152 → 256 | **/24** | 254 |
| Laterano | 75 | 75 + 2 = 77 → 128 | **/25** | 126 |
| Yan | 20 | 20 + 2 = 22 → 32 | **/27** | 30 |
| Backbone | ≥ 2^(n+1), n = 3 router → **16** interface | 16 + 2 = 18 → 32 | **/27** | 30 |
| Link R1–R2 | 2 | 2 + 2 = 4 | **/30** | 2 |
| Link R1–R3 | 2 | 2 + 2 = 4 | **/30** | 2 |
| Link R2–R3 | 2 | 2 + 2 = 4 | **/30** | 2 |

> Kenapa Backbone **/27**, bukan /28? /28 cuma punya 14 usable (< 16). /27 punya 30 usable, cukup.

### 1.2 Tabel subnet lengkap (alokasi urut dari yang terbesar)

| Segmen | Network | Prefix | Broadcast | Gateway (router) | Range usable | Pool DHCP |
|---|---|---|---|---|---|---|
| RhodesIsland | 10.99.0.0 | /24 | 10.99.0.255 | 10.99.0.1 (R1 ether1) | 10.99.0.1 – 10.99.0.254 | **10.99.0.10 – 10.99.0.254** |
| Ursus | 10.99.1.0 | /24 | 10.99.1.255 | 10.99.1.1 (R2 ether4) | 10.99.1.1 – 10.99.1.254 | **10.99.1.10 – 10.99.1.254** |
| Laterano | 10.99.2.0 | /25 | 10.99.2.127 | 10.99.2.1 (R3 ether4) | 10.99.2.1 – 10.99.2.126 | **10.99.2.10 – 10.99.2.126** |
| Yan | 10.99.2.128 | /27 | 10.99.2.159 | 10.99.2.129 (R3 ether1) | 10.99.2.129 – 10.99.2.158 | **10.99.2.135 – 10.99.2.158** |
| Backbone | 10.99.2.160 | /27 | 10.99.2.191 | (tanpa gateway) | 10.99.2.161 – 10.99.2.190 | tidak ada DHCP |
| Link R1–R2 | 10.99.2.192 | /30 | 10.99.2.195 | – | 10.99.2.193 – .194 | tidak ada |
| Link R1–R3 | 10.99.2.196 | /30 | 10.99.2.199 | – | 10.99.2.197 – .198 | tidak ada |
| Link R2–R3 | 10.99.2.200 | /30 | 10.99.2.203 | – | 10.99.2.201 – .202 | tidak ada |

Catatan:
- Semua muat di `10.99.0.0/22` (10.99.0.0 – 10.99.3.255). Sisa 10.99.2.204 – 10.99.3.255 masih kosong.
- Segmen Yan: `10.99.2.130` **dikosongkan dari pool** untuk static lease SRV-Yan (alamat .130–.134 dicadangkan, pool mulai .135).

### 1.3 Alamat IP setiap perangkat

| Perangkat | Interface | Alamat IP | Cara dapat IP |
|---|---|---|---|
| **R1** | ether1 (ke PC-Rhodes) | 10.99.0.1/24 | manual |
| | ether2 (ke R2) | 10.99.2.193/30 | manual |
| | ether3 (ke R3) | 10.99.2.197/30 | manual |
| | ether4 (uplink ITS) | dari ITS | **DHCP client** |
| | ether5 (backbone) | 10.99.2.161/27 | manual |
| **R2** | ether2 (ke R1) | 10.99.2.194/30 | manual |
| | ether3 (ke R3) | 10.99.2.201/30 | manual |
| | ether4 (ke PC-Ursus) | 10.99.1.1/24 | manual |
| | ether5 (backbone) | 10.99.2.162/27 | manual |
| **R3** | ether1 (ke SRV-Yan) | 10.99.2.129/27 | manual |
| | ether2 (ke R2) | 10.99.2.202/30 | manual |
| | ether3 (ke R1) | 10.99.2.198/30 | manual |
| | ether4 (ke PC-Laterano) | 10.99.2.1/25 | manual |
| | ether5 (backbone) | 10.99.2.163/27 | manual |
| **Laptop-MGMT** | port Ethernet → switch | 10.99.2.164/27 | **manual** (tanpa gateway) |
| **SW-Backbone** | – | tidak punya IP | unmanaged |
| **PC-Rhodes** | eth | 10.99.0.10 (kemungkinan, pool pertama) | DHCP |
| **PC-Ursus** | eth | 10.99.1.10 (kemungkinan) | DHCP |
| **PC-Laterano** | eth | 10.99.2.10 (kemungkinan) | DHCP |
| **SRV-Yan** (VM) | eth | **10.99.2.130** | DHCP **static lease** (by MAC VM) |

Router-ID OSPF: R1 = `1.1.1.1`, R2 = `2.2.2.2`, R3 = `3.3.3.3`.

### 1.4 Pemetaan kabel (kamu butuh ±12 kabel LAN)

| No | Dari | Ke | Fungsi |
|---|---|---|---|
| 1 | PC-Rhodes (LAN card) | R1 **ether1** | LAN RhodesIsland |
| 2 | R1 **ether2** | R2 **ether2** | Link R1–R2 |
| 3 | R1 **ether3** | R3 **ether3** | Link R1–R3 |
| 4 | R2 **ether3** | R3 **ether2** | Link R2–R3 |
| 5 | PC-Ursus | R2 **ether4** | LAN Ursus |
| 6 | Laptop kamu (SRV-Yan, port Ethernet) | R3 **ether1** | LAN Yan |
| 7 | PC-Laterano | R3 **ether4** | LAN Laterano |
| 8 | R1 **ether5** | SW-Backbone (port bebas) | Backbone |
| 9 | R2 **ether5** | SW-Backbone (port bebas) | Backbone |
| 10 | R3 **ether5** | SW-Backbone (port bebas) | Backbone |
| 11 | Laptop-MGMT | SW-Backbone (port bebas) | Manajemen |
| 12 | R1 **ether4** | Kabel Ethernet ITS di ruang LP2 | Uplink / WAN |

---

## 2. Persiapan sebelum hari H (kerjakan di rumah)

### 2.1 Bawa / siapkan
- [ ] 3 RouterBOARD + adaptor/PoE-nya, 1 switch Mercusys + adaptornya
- [ ] ±12 kabel LAN (bawa cadangan 2–3)
- [ ] **Adapter USB-LAN** kalau laptop kamu tidak punya port RJ45 (banyak yang lupa!)
- [ ] Laptop-MGMT: **WinBox** sudah di-download ([mikrotik.com/download/winbox](https://mikrotik.com/download/winbox)), extract, bisa dibuka
- [ ] Laptop kamu: VM Ubuntu sudah jalan, sudah ada bind9 + nginx (Bagian 2.2 s.d. 2.5)
- [ ] Catat **MAC address VM** (Bagian 2.6)
- [ ] Tooth-pick/penjepit kertas untuk tombol reset fisik RouterBOARD (jaga-jaga)

### 2.2 Install paket di VM Ubuntu (SRV-Yan)

Di tahap ini VM masih bisa pakai internet biasa (Wi-Fi/NAT), jadi **kerjakan di rumah**.

📍 **Jalankan di:** terminal **di dalam VM Ubuntu** (bukan di Windows/host laptopmu)
```bash
sudo apt update
sudo apt install -y bind9 bind9utils dnsutils nginx openssh-server
sudo systemctl enable --now ssh nginx
```
> `openssh-server` dipasang supaya aturan firewall "RhodesIsland → SRV-Yan SSH" bisa diuji dengan benar.

Cek versi/paket:
```bash
named -v
nginx -v
systemctl status ssh --no-pager | head -n 5
```

### 2.3 Konfigurasi BIND (DNS authoritative zona `netics.org`)

📍 **Jalankan di:** terminal VM Ubuntu (SRV-Yan)

**(a) `named.conf.options`**
```bash
sudo tee /etc/bind/named.conf.options > /dev/null <<'EOF'
options {
    directory "/var/cache/bind";

    // DNS server utama untuk client di semua ruang
    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    recursion yes;
    allow-recursion { 10.99.0.0/22; localhost; };

    // Forwarders (syarat soal)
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

**(c) `db.netics.org`** (isi zona; `ns1` dan `www` menunjuk ke IP SRV-Yan sendiri)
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
@       IN      A       10.99.2.130
ns1     IN      A       10.99.2.130
www     IN      A       10.99.2.130
EOF
```

**(d) Cek sintaks lalu jalankan**
```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl restart bind9
sudo systemctl enable bind9
sudo systemctl status bind9 --no-pager | head -n 8
```
Harus muncul `OK` di `named-checkzone` dan status **active (running)**.

> Kalau `systemctl restart bind9` tidak dikenali, ganti dengan `named`: `sudo systemctl restart named`.

### 2.4 Konfigurasi NGINX (`www.netics.org`)

📍 **Jalankan di:** terminal VM Ubuntu (SRV-Yan)

**(a) Siapkan folder & file `index.html`**
```bash
sudo mkdir -p /var/www/netics.org
```
Download `index.html` dari link di soal nomor 8 (klik kata "ini" di PDF), lalu salin ke folder tadi:
```bash
sudo cp ~/Downloads/index.html /var/www/netics.org/index.html
```
Kalau filenya belum ada / lupa, pakai fallback ini (nanti ganti dengan file asli dari soal):
```bash
sudo tee /var/www/netics.org/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="id"><head><meta charset="UTF-8"><title>netics.org</title></head>
<body><h1>www.netics.org</h1><p>Served by SRV-Yan (NGINX)</p></body></html>
EOF
```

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
`nginx -t` harus bilang `syntax is ok` dan `test is successful`.

### 2.5 Tes lokal di VM (sebelum dibawa)

📍 **Jalankan di:** terminal VM Ubuntu (SRV-Yan)
```bash
dig @127.0.0.1 www.netics.org +short        # harus 10.99.2.130
dig @127.0.0.1 ns1.netics.org +short        # harus 10.99.2.130
dig @127.0.0.1 google.com +short            # tes forwarders (butuh internet)
curl -H "Host: www.netics.org" http://127.0.0.1
sudo ss -lntup | grep -E ':53|:80|:22'      # port 53, 80, 22 harus LISTEN
sudo ufw status                             # idealnya "inactive"
```
Kalau `ufw` aktif, matikan: `sudo ufw disable` (atau allow 22, 53, 80).

### 2.6 Atur network VM jadi *bridged* + catat MAC

📍 **Jalankan di:** aplikasi VirtualBox / VMware di **laptopmu** (host)

- **VirtualBox:** matikan VM → *Settings → Network → Adapter 1* → *Attached to:* **Bridged Adapter** → *Name:* pilih **adapter Ethernet fisik** (bukan Wi-Fi; kalau pakai USB-LAN pilih yang itu). Klik *Advanced* → *Promiscuous Mode:* **Allow All**. **Catat "MAC Address"** yang tertulis di sini (atau ambil di langkah berikutnya).
- **VMware:** *VM Settings → Network Adapter → Bridged*. Lalu *Edit → Virtual Network Editor → VMnet0* → *Bridged to:* pilih adapter Ethernet fisik.

Nyalakan VM, lalu:

📍 **Jalankan di:** terminal VM Ubuntu (SRV-Yan)
```bash
ip -br link
```
Cari baris interface Ethernet (misal `enp0s3`), MAC-nya yang setelah `link/ether` / kolom ketiga. Contoh `08:00:27:ab:cd:ef`.

> ✍️ **Tulis di sini → MAC VM SRV-Yan: `__:__:__:__:__:__`** (dipakai untuk static lease di R3 nanti)

Pastikan VM minta IP lewat **DHCP** (jangan static):
```bash
ls /etc/netplan/
sudo cat /etc/netplan/*.yaml
```
Isinya harus ada `dhcp4: true` di interface Ethernet-nya. Kalau Ubuntu Desktop (NetworkManager), biarkan *Automatic (DHCP)*.

---

## 3. Hari H: pasang kabel & nyalakan perangkat

1. Letakkan R1, R2, R3, switch di meja. Beri label kertas **R1/R2/R3** di router supaya tidak tertukar.
2. Colokkan listrik: R1, R2, R3, switch.
3. Pasang kabel **sesuai Tabel 1.4**, **tapi tahan dulu** kabel nomor **8, 9, 10** (ether5 → switch) dan nomor **12** (uplink ITS). Pasang kabel lain secara bertahap saja.
4. Matikan **Wi-Fi** di PC lab/laptop yang dipakai uji supaya tidak membingungkan routing (PC lab kadang punya NIC lain ke jaringan lab).

---

## 4. Setup Laptop-MGMT (laptop teman, Windows)

### 4.1 Set IP statis ke port Ethernet

📍 **Jalankan di:** Laptop-MGMT, **Windows**
1. Tekan `Win + R`, ketik `ncpa.cpl`, Enter.
2. Klik kanan adapter **Ethernet** (atau USB-LAN) → *Properties* → *Internet Protocol Version 4 (TCP/IPv4)* → *Properties*.
3. Pilih *Use the following IP address*:
   - IP address: `10.99.2.164`
   - Subnet mask: `255.255.255.224`
   - Default gateway: **kosongkan**
   - DNS: kosongkan
4. OK. Biarkan Wi-Fi tetap terhubung internet kalau perlu browsing.

> Kenapa tanpa gateway? Supaya internet laptop tetap lewat Wi-Fi.

*(Kalau Linux)*: 📍 terminal Laptop-MGMT:
```bash
ip -br link                                  # cari nama interface ethernet (misal enp3s0)
sudo ip addr add 10.99.2.164/27 dev enp3s0
sudo ip link set enp3s0 up
```

### 4.2 Pastikan kabel link-up
Port Ethernet laptop harus **tidak DOWN** (README: kalau DOWN, WinBox tidak bisa melihat router). Colok kabel ke switch, lampu port harus menyala.

---

## 5. Tahap 0: Reset + identitas + alamat ether5 (satu router satu-satu)

Tujuan: setiap router bersih, punya nama (R1/R2/R3) dan IP ether5 supaya bisa dikelola lewat backbone.

> ⚠️ **Kerjakan satu router per satu**: colok **hanya ether5 router yang sedang dikerjakan** ke switch. Setelah reset, semua router bernama sama `MikroTik` di WinBox, jadi kalau tiga-tiganya colok sekaligus kamu bisa salah router.

Urutan: **R1 → R2 → R3**. Ulangi langkah 5.1–5.4 untuk masing-masing.

### 5.1 Hubungkan ke router via WinBox (MAC)

📍 **Jalankan di:** Laptop-MGMT
1. Colok ether5 router ke switch (laptop-MGMT sudah di switch).
2. Buka **WinBox**, tab **Neighbors**, klik **Refresh**. Akan muncul 1 router (MAC address saja).
3. Klik baris itu (kolom MAC), isi **Login:** `admin`, **Password:** *kosong* → **Connect**.
4. Kalau muncul pop-up minta ganti password → **Cancel**.
5. Buka **New Terminal** (menu kiri). Kalau terminal minta ganti password → tekan `Ctrl+C`.

### 5.2 Reset konfigurasi ke kosong

📍 **Jalankan di:** terminal WinBox router yang sedang dikerjakan
```
/system reset-configuration no-defaults=yes skip-backup=yes
```
Jawab `y`. Router reboot (±1 menit). WinBox akan putus, **reconnect lewat Neighbors (MAC)** lagi, buka New Terminal.

> Setelah reset tanpa default: tidak ada IP, tidak ada bridge, tidak ada DHCP, firewall kosong. Ini bagus, **OSPF tidak diblok firewall bawaan**.

### 5.3 Beri nama + alamat ether5

📍 **Jalankan di:** terminal WinBox, **sesuai router-nya**

**R1:**
```
/system identity set name=R1
/ip address add address=10.99.2.161/27 interface=ether5 comment="Backbone"
```
**R2:**
```
/system identity set name=R2
/ip address add address=10.99.2.162/27 interface=ether5 comment="Backbone"
```
**R3:**
```
/system identity set name=R3
/ip address add address=10.99.2.163/27 interface=ether5 comment="Backbone"
```
Cek:
```
/system identity print
/ip address print
```
Prompt terminal harus berubah jadi `[admin@R1] >` (dst).

### 5.4 Pindah sambungan WinBox ke IP backbone

📍 **Jalankan di:** Laptop-MGMT, WinBox
1. Tutup koneksi MAC. Di kolom **Connect To** ketik `10.99.2.161` (R1) / `10.99.2.162` (R2) / `10.99.2.163` (R3), `admin`, password kosong → **Connect**.
2. Kalau tersambung, artinya **manajemen via backbone sudah jalan** ✅.

> Setelah R1 selesai, colok ether5 R2 ke switch, ulangi 5.1–5.4 untuk R2, lalu R3.
>
> Aturan emas: **jangan pernah menghapus/menonaktifkan IP ether5**. Itu jalur manajemenmu.

### 5.5 Buka 3 terminal sekaligus
Di WinBox, tambahkan 3 koneksi (R1, R2, R3) lewat IP backbone. Buka **New Terminal** di masing-masing. Ketiga terminal ini dipakai terus sampai selesai. Kamu bisa buka 3 jendela WinBox (WinBox v3: jalankan 3 kali; v4: tab terpisah).

> 💡 **Safe Mode:** kalau mau eksperimen berisiko, tekan `Ctrl+X` di terminal (atau tombol *Safe Mode* WinBox). Kalau koneksi putus, perubahan otomatis di-undo.

### 5.6 Bukti: R1, R2, R3 saling ping lewat backbone (Soal A-3)

📍 **Jalankan di:** terminal WinBox **R1**
```
/ping 10.99.2.162 count=4
/ping 10.99.2.163 count=4
```
📍 **R2**
```
/ping 10.99.2.161 count=4
/ping 10.99.2.163 count=4
```
📍 **R3**
```
/ping 10.99.2.161 count=4
/ping 10.99.2.162 count=4
```
Harus `sent=4 received=4`. **📸 Screenshot** ketiganya untuk bukti.

---

## 6. Tahap 1: Alamat IP interface lainnya

> **Cara paste:** copy per-blok → klik di terminal WinBox → klik kanan / `Ctrl+V` → Enter. Baris `add ...` mengikuti konteks baris `/ip address` di atasnya.
>
> Alternatif cepat (Cara .rsc): simpan blok jadi file `R1-tahap1.rsc` di Notepad, drag file ke jendela **Files** WinBox, lalu di terminal `/import file-name=R1-tahap1.rsc`.

📍 **R1:**
```
/ip address
add address=10.99.0.1/24 interface=ether1 comment="LAN RhodesIsland"
add address=10.99.2.193/30 interface=ether2 comment="Link R1-R2"
add address=10.99.2.197/30 interface=ether3 comment="Link R1-R3"
```
📍 **R2:**
```
/ip address
add address=10.99.2.194/30 interface=ether2 comment="Link R1-R2"
add address=10.99.2.201/30 interface=ether3 comment="Link R2-R3"
add address=10.99.1.1/24 interface=ether4 comment="LAN Ursus"
```
📍 **R3:**
```
/ip address
add address=10.99.2.129/27 interface=ether1 comment="LAN Yan"
add address=10.99.2.202/30 interface=ether2 comment="Link R2-R3"
add address=10.99.2.198/30 interface=ether3 comment="Link R1-R3"
add address=10.99.2.1/25 interface=ether4 comment="LAN Laterano"
```
Cek di tiap router: `/ip address print` (semua `D`/`X` flag tidak boleh ada, dan semua interface `R` running).

Setelah semua kabel link antar-router terpasang (kabel 2, 3, 4), tes tetangga langsung:

📍 **R1:** `/ping 10.99.2.194 count=3` dan `/ping 10.99.2.198 count=3`
📍 **R2:** `/ping 10.99.2.202 count=3`

---

## 7. Tahap 2: DHCP server (+ DNS untuk client)

Di sini sekaligus menyelesaikan **Soal 9** (distribusi DNS server `10.99.2.130` ke seluruh LAN).

📍 **R1** (RhodesIsland)
```
/ip pool add name=pool-rhodes ranges=10.99.0.10-10.99.0.254
/ip dhcp-server network add address=10.99.0.0/24 gateway=10.99.0.1 dns-server=10.99.2.130 comment="RhodesIsland"
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes lease-time=1h disabled=no
```
📍 **R2** (Ursus)
```
/ip pool add name=pool-ursus ranges=10.99.1.10-10.99.1.254
/ip dhcp-server network add address=10.99.1.0/24 gateway=10.99.1.1 dns-server=10.99.2.130 comment="Ursus"
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus lease-time=1h disabled=no
```
📍 **R3** (Laterano + Yan + static lease SRV-Yan)
```
/ip pool add name=pool-laterano ranges=10.99.2.10-10.99.2.126
/ip dhcp-server network add address=10.99.2.0/25 gateway=10.99.2.1 dns-server=10.99.2.130 comment="Laterano"
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano lease-time=1h disabled=no

/ip pool add name=pool-yan ranges=10.99.2.135-10.99.2.158
/ip dhcp-server network add address=10.99.2.128/27 gateway=10.99.2.129 dns-server=10.99.2.130 comment="Yan"
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan lease-time=1h disabled=no

/ip dhcp-server lease add address=10.99.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="SRV-Yan static lease"
```
> ⚠️ **Ganti `AA:BB:CC:DD:EE:FF` dengan MAC VM SRV-Yan** yang kamu catat di Bagian 2.6.

Cek:
```
/ip dhcp-server print
/ip dhcp-server network print
/ip dhcp-server lease print
```
Semua server harus **tidak** berstatus `I` (invalid) dan tidak ada tulisan "interface not running".

---

## 8. Tahap 3: OSPF (tanpa static route)

Aturan soal: link antar-router **point-to-point**; LAN & backbone di-advertise sebagai **passive**; uplink (ether4 R1) **tidak** diikutkan.

📍 **R1:**
```
/routing ospf instance add name=ospf-netics version=2 router-id=1.1.1.1
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether1,ether5 passive=yes
```
📍 **R2:**
```
/routing ospf instance add name=ospf-netics version=2 router-id=2.2.2.2
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether4,ether5 passive=yes
```
📍 **R3:**
```
/routing ospf instance add name=ospf-netics version=2 router-id=3.3.3.3
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-netics
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=area0 interfaces=ether1,ether4,ether5 passive=yes
```

Tunggu ±30 detik, lalu cek di **tiap router**:
```
/routing ospf neighbor print
/ip route print where ospf
```
- Tiap router harus punya **2 neighbor berstatus `Full`** (lewat ether2 & ether3).
- Tabel route harus berisi rute-rute `DAo` untuk semua subnet LAN & link lain.

> Cek juga ether4 R1 **tidak** ada di template OSPF (uplink tidak ikut) → `/routing ospf interface-template print`.

---

## 9. Setup PC client + SRV-Yan, lalu tes ping antar client (Soal A-4 s.d. A-6)

### 9.1 PC-Rhodes, PC-Laterano, PC-Ursus (PC lab Linux)

Colok kabel PC ke router sesuai Tabel 1.4 (kabel 1, 5, 7).

📍 **Jalankan di:** terminal **masing-masing PC lab** (Rhodes / Laterano / Ursus)
```bash
ip -br link                      # cari nama interface ethernet, misal enp3s0 / eth0
sudo dhclient -r enp3s0          # lepas lease lama (ganti nama interface)
sudo dhclient -v enp3s0          # minta IP baru dari router
ip -br a                         # catat IP yang didapat
ip route                         # default via harus gateway router (x.x.x.1)
resolvectl status 2>/dev/null | head -n 20 || cat /etc/resolv.conf
```
Hasil yang diharapkan:

| PC | IP kira-kira | Gateway | DNS |
|---|---|---|---|
| PC-Rhodes | 10.99.0.10 | 10.99.0.1 | 10.99.2.130 |
| PC-Ursus | 10.99.1.10 | 10.99.1.1 | 10.99.2.130 |
| PC-Laterano | 10.99.2.10 | 10.99.2.1 | 10.99.2.130 |

> ✍️ **Catat IP asli:** Rhodes `__________`, Ursus `__________`, Laterano `__________`.

*(Kalau PC lab ternyata Windows)*: 📍 CMD → `ipconfig /release` lalu `ipconfig /renew`, lalu `ipconfig /all`. Pastikan adapter diset **Obtain automatically**.

*(Kalau `dhclient` tidak ada)*: `nmcli device status` lalu `sudo nmcli device reapply <iface>` atau cabut-colok kabel.

### 9.2 SRV-Yan (laptopmu)

1. Pastikan laptop Ethernet (atau USB-LAN) tercolok ke **R3 ether1**.
2. Nyalakan **VM Ubuntu** (bridged ke Ethernet tadi).

📍 **Jalankan di:** terminal **VM Ubuntu**
```bash
ip -br a                         # harus 10.99.2.130/27
ip route                         # default via 10.99.2.129
sudo netplan apply               # kalau IP belum muncul
ping -c 3 10.99.2.129
```
Kalau belum dapat IP: cabut-colok kabel, atau `sudo dhclient -v <iface>`.

Verifikasi di router:

📍 **R3:** `/ip dhcp-server lease print` → baris SRV-Yan statusnya `bound` dengan IP `10.99.2.130`.

### 9.3 Tes ping antar semua client (Soal A-6)

📍 **Jalankan di:** terminal PC-Rhodes
```bash
ping -c 3 <IP-Ursus>
ping -c 3 <IP-Laterano>
ping -c 3 10.99.2.130
```
📍 **Jalankan di:** terminal PC-Ursus → ping Rhodes, Laterano, 10.99.2.130
📍 **Jalankan di:** terminal PC-Laterano → ping Rhodes, Ursus, 10.99.2.130
📍 **Jalankan di:** terminal VM SRV-Yan → ping IP Rhodes, Ursus, Laterano

Semua harus reply. **📸 Screenshot.** (Ini dikerjakan **sebelum** firewall dipasang, karena firewall akan memblokir sebagian.)

### 9.4 Tes DNS & web dari client

📍 **Jalankan di:** terminal PC-Rhodes (atau PC mana saja)
```bash
dig @10.99.2.130 www.netics.org +short       # → 10.99.2.130
dig @10.99.2.130 ns1.netics.org +short       # → 10.99.2.130
dig www.netics.org +short                    # lewat DNS dari DHCP
curl -s http://www.netics.org | head
```
Kalau `dig` tidak ada: `nslookup www.netics.org 10.99.2.130`.
Kalau `curl` pakai nama gagal tetapi `dig @10.99.2.130` berhasil → DNS dari DHCP belum terpakai di PC; cek `resolvectl status`.

---

## 10. Tahap 4: Uplink ITS + NAT + default route via OSPF (Soal A-7)

1. Pasang kabel **R1 ether4 ke kabel Ethernet ITS** di ruang LP2 (kabel nomor 12).

📍 **R1:**
```
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=no disabled=no comment="Uplink ITS"
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT ke ITS"
/routing ospf instance set ospf-netics originate-default=if-installed
```
Cek di R1:
```
/ip dhcp-client print            # status harus "bound", ada address dari ITS
/ip route print where dst-address=0.0.0.0/0
/ping 8.8.8.8 count=4
```
📍 **R2 dan R3:**
```
/ip route print where dst-address=0.0.0.0/0     # harus ada default via OSPF (DAo)
/ping 8.8.8.8 count=4
```
Dari client:

📍 PC-Rhodes / PC-Laterano / SRV-Yan: `ping -c 3 8.8.8.8` lalu `ping -c 3 google.com`

> Kalau `dhcp-client` tidak `bound`: pindah ke port kabel ITS lain / tanya asisten (kadang ITS butuh registrasi atau port tertentu). Pastikan di R1 **bukan** `ether4` yang dimasukkan OSPF.
>
> Sebelum firewall, Ursus masih bisa ke internet. Setelah firewall, Ursus akan di-drop (sesuai tabel policy).

---

## 11. Tahap 5: Firewall (Soal A-10)

### 11.1 Logika desain

Tabel policy:

| No | Sumber → Tujuan | Layanan | Action |
|---|---|---|---|
| 1 | Seluruh ruang → SRV-Yan | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | Accept |
| 2 | RhodesIsland → SRV-Yan | SSH (TCP 22) | Accept |
| 3 | Ruang lain → SRV-Yan | selain di atas | Drop |
| 4 | Ursus → semua tujuan selain SRV-Yan | semua | Drop |
| 5 | RhodesIsland & Laterano → Ursus | semua | Accept |

Pembagian tugas router (karena semua trafik ke SRV-Yan **pasti keluar lewat R3 ether1**, dan semua trafik dari Ursus **pasti masuk lewat R2 ether4**):
- **R3** menegakkan policy 1, 2, 3 (semua ke SRV-Yan).
- **R2** menegakkan policy 4 dan 5 (Ursus keluar / masuk ke Ursus).
- **R1** hanya aturan dasar (stateful + invalid), karena tidak ada policy yang cuma bisa ditegakkan di R1.

Urutan wajib (first match): **(1) established,related accept → (2) invalid drop → (3) aturan spesifik → (4) drop terakhir + log**.

> Desain "default accept": trafik yang **tidak disebut** di tabel (misal Rhodes ↔ Laterano, SRV-Yan → forwarder DNS 8.8.8.8, client → internet) tetap lewat. Kalau dibuat "drop semua", DNS forwarder SRV-Yan dan internet akan ikut mati. Rule drop terakhir di tiap router diberi **log** (`log=yes`).

### 11.2 Konfigurasi

📍 **R1:**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop log=yes log-prefix="DROP-INVALID-R1: " comment="drop invalid"
```
📍 **R2:**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop comment="drop invalid"
add chain=forward in-interface=ether4 dst-address=10.99.2.130 action=accept comment="Ursus -> SRV-Yan (filter layanan di R3)"
add chain=forward src-address=10.99.0.0/24 dst-address=10.99.1.0/24 action=accept comment="RhodesIsland -> Ursus"
add chain=forward src-address=10.99.2.0/25 dst-address=10.99.1.0/24 action=accept comment="Laterano -> Ursus"
add chain=forward in-interface=ether4 action=drop log=yes log-prefix="DROP-URSUS: " comment="Ursus -> selain SRV-Yan (DROP)"
```
📍 **R3:**
```
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="allow established,related"
add chain=forward connection-state=invalid action=drop comment="drop invalid"
add chain=forward dst-address=10.99.2.130 protocol=icmp action=accept comment="Semua ruang -> SRV-Yan ICMP"
add chain=forward dst-address=10.99.2.130 protocol=udp dst-port=53 action=accept comment="Semua ruang -> SRV-Yan DNS UDP"
add chain=forward dst-address=10.99.2.130 protocol=tcp dst-port=53,80 action=accept comment="Semua ruang -> SRV-Yan DNS TCP + HTTP"
add chain=forward src-address=10.99.0.0/24 dst-address=10.99.2.130 protocol=tcp dst-port=22 action=accept comment="RhodesIsland -> SRV-Yan SSH"
add chain=forward dst-address=10.99.2.130 action=drop log=yes log-prefix="DROP-SRVYAN: " comment="Ruang lain -> SRV-Yan selain di atas (DROP)"
```
Cek urutan di tiap router:
```
/ip firewall filter print
```
Pastikan nomor urut sesuai tulisan di atas (jangan ada rule lain yang menyela).

### 11.3 Tes firewall

📍 Jalankan di perangkat yang tertulis. Hasil **OK** = lolos, **BLOK** = timeout (tidak ada respons).

| # | Jalankan di | Perintah | Hasil |
|---|---|---|---|
| 1 | PC-Rhodes | `ping -c 3 10.99.2.130` | OK |
| 2 | PC-Rhodes | `dig @10.99.2.130 www.netics.org +short` | OK |
| 3 | PC-Rhodes | `curl -s http://www.netics.org \| head` | OK |
| 4 | PC-Rhodes | `nc -vz -w 3 10.99.2.130 22` | **OK** (SSH diizinkan) |
| 5 | PC-Laterano | `ping -c 3 10.99.2.130` | OK |
| 6 | PC-Laterano | `nc -vz -w 3 10.99.2.130 22` | **BLOK** (timeout) |
| 7 | PC-Ursus | `ping -c 3 10.99.2.130` dan `curl -s http://www.netics.org` | OK |
| 8 | PC-Ursus | `nc -vz -w 3 10.99.2.130 22` | **BLOK** |
| 9 | PC-Ursus | `ping -c 3 <IP-Rhodes>` , `ping -c 3 <IP-Laterano>`, `ping -c 3 8.8.8.8` | **BLOK** semua |
| 10 | PC-Rhodes | `ping -c 3 <IP-Ursus>` | OK |
| 11 | PC-Laterano | `ping -c 3 <IP-Ursus>` | OK |
| 12 | PC-Rhodes | `ping -c 3 <IP-Laterano>` | OK (tidak diatur policy) |
| 13 | SRV-Yan | `dig @127.0.0.1 google.com +short` | OK (forwarder jalan) |

> Beda **timeout** vs **refused**: `Connection timed out` = dibuang firewall. `Connection refused` = lolos firewall tetapi tidak ada layanan. Kalau `openssh-server` sudah aktif di SRV-Yan, tes #4 akan `succeeded`.

Tes port acak "Rhodes/Laterano → Ursus semua layanan" (Policy 5):

📍 PC-Ursus: `nc -l -p 5555`
📍 PC-Rhodes: `nc <IP-Ursus> 5555` lalu ketik teks, harus muncul di PC-Ursus. Ulangi dari PC-Laterano.

### 11.4 Lihat log & counter

📍 **R2 / R3 / R1:**
```
/log print where message~"DROP"
/ip firewall filter print stats
```
Setelah tes #6, #8, #9, harus ada log `DROP-SRVYAN:` di R3 dan `DROP-URSUS:` di R2. **📸 Screenshot** log ini sebagai bukti.

---

## 12. Tahap 6: Simpan konfigurasi (Soal A-11)

📍 **R1:**
```
/system backup save name=R1-backup
/export file=R1-config
/file print
```
📍 **R2:**
```
/system backup save name=R2-backup
/export file=R2-config
/file print
```
📍 **R3:**
```
/system backup save name=R3-backup
/export file=R3-config
/file print
```
Menghasilkan **`R*-backup.backup`** (biner) dan **`R*-config.rsc`** (teks).

### Ambil file ke laptop
📍 **Jalankan di:** Laptop-MGMT, WinBox → menu **Files** → drag file `.backup` dan `.rsc` ke Desktop.
Alternatif lewat SSH (kalau drag gagal), di terminal Laptop-MGMT:
```
scp -o HostKeyAlgorithms=ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa admin@10.99.2.161:R1-config.rsc .
```
(ganti IP/nama file untuk R2, R3).

Kalau perlu **mengembalikan** konfigurasi:
```
/system reset-configuration no-defaults=yes skip-backup=yes run-after-reset=R1-config.rsc
```
atau restore backup: `/system backup load name=R1-backup`.

---

## 13. Checklist bukti (screenshot) untuk laporan / asisten

- [ ] `/ip address print` di R1, R2, R3 (alamat semua interface, termasuk ether5)
- [ ] Ping R1↔R2↔R3 lewat backbone (Bagian 5.6)
- [ ] `/ip dhcp-server lease print` di R3 (SRV-Yan `bound` 10.99.2.130)
- [ ] `/routing ospf neighbor print` (semua `Full`) dan `/ip route print where ospf`
- [ ] Ping antar semua client (Bagian 9.3)
- [ ] `dig`/`curl www.netics.org` dari client
- [ ] Uplink `bound`, ping 8.8.8.8 dari R1 dan client; default route DAo di R2 & R3
- [ ] `/ip firewall filter print` di R1, R2, R3
- [ ] Tabel tes firewall (Bagian 11.3) + `/log print where message~"DROP"`
- [ ] File `.backup` & `.rsc` hasil export

---

## 14. Troubleshooting cepat

| Gejala | Kemungkinan penyebab & solusi |
|---|---|
| WinBox tidak melihat router di Neighbors | Kabel salah/ether5 belum ke switch; port Ethernet laptop DOWN; Wi-Fi laptop ikut aktif lalu bentrok (matikan sementara); coba `Refresh` |
| Muncul 3 router bernama `MikroTik` | Kamu colok semua ether5 sebelum rename. Cabut dua, kerjakan satu-satu |
| WinBox via IP tidak connect (`10.99.2.16x`) | IP laptop belum `10.99.2.164/27`; salah ketik IP ether5; coba via MAC lagi |
| OSPF neighbor tidak Full | Interface link tidak masuk template, `type=ptp` belum dipasang, kabel salah port, subnet /30 salah. Cek `/routing ospf interface-template print` |
| OSPF stuck / firewall | Setelah reset no-defaults firewall kosong. Kalau tidak reset, input chain default bisa memblok OSPF (protokol 89), tambahkan accept protocol=ospf |
| PC tidak dapat IP | DHCP server `I`/invalid; IP gateway belum terpasang di interface itu; kabel; ada NIC/Wi-Fi lain yang mengganggu |
| SRV-Yan dapat IP dari pool, bukan `.130` | MAC di lease salah (pakai MAC **VM**, bukan MAC laptop). Hapus lease dinamis: `/ip dhcp-server lease remove [find mac-address=<MAC>]`, lalu `sudo dhclient -r && sudo dhclient -v` di VM |
| VM tidak dapat IP | Bridged ke adapter yang salah (Wi-Fi), kabel belum link up, promiscuous mode belum "Allow All", driver USB-LAN |
| `dig` gagal ke 10.99.2.130 | `sudo systemctl status bind9`; `sudo ss -lntup \| grep :53`; `sudo ufw status`; `named-checkconf` |
| `www.netics.org` tidak resolve di client | DNS dari DHCP tidak terpakai di PC (`resolvectl status`); tes dulu pakai `dig @10.99.2.130` |
| Ursus tidak bisa ke SRV-Yan | Cek urutan rule R2 (accept ke 10.99.2.130 harus **sebelum** drop Ursus) |
| SRV-Yan tidak bisa resolve google.com | Forwarder tidak jalan: SRV-Yan butuh jalur internet (cek NAT R1 dan default route OSPF); firewall R3 tidak boleh drop trafik SRV→internet |
| Salah konfigurasi parah | `/system reset-configuration no-defaults=yes skip-backup=yes` lalu mulai dari Tahap 0, atau import `.rsc` yang sudah disimpan |

---

## 15. (Opsional) Bagian A di GNS3

Konfigurasi router **sama persis** dengan panduan ini, hanya medianya GNS3:
- Node: R1–R3 = **MikroTik-CHR**, SW-Backbone = **Switch**, client dan SRV-Yan = **netics-pc**, NAT1 ke R1 ether4.
- Kabel mengikuti **Tabel 1.4** (di GNS3 tidak perlu laptop-MGMT; konfigurasi lewat console node).
- Login CHR: `admin` / password kosong. Karena tidak ada WinBox via MAC, set identity & ether5 dari console, lalu paste Tahap 1–5 yang sama.
- Node `netics-pc` (client): ubah ke DHCP, misal di `/etc/network/interfaces`:
  ```
  auto eth0
  iface eth0 inet dhcp
  ```
  lalu restart networking node (atau stop/start node).
- SRV-Yan di GNS3: instal bind & nginx sesuai OS image netics-pc (kalau Alpine: `apk add bind nginx`; isi konfigurasi sama, **nama/lokasi file bisa berbeda**, cek `/etc/bind/`).
- Di GNS3 R1 ether4 mendapat IP dari NAT1 otomatis lewat DHCP client.

---

## 16. Ringkasan urutan super singkat (cheat-sheet hari H)

1. Pasang kabel → colok listrik.
2. Laptop-MGMT: IP `10.99.2.164/27`, buka WinBox.
3. **Per router (R1→R2→R3):** WinBox via MAC → `reset-configuration no-defaults=yes` → reconnect → `identity` + IP ether5 → connect via IP backbone.
4. Ping R1↔R2↔R3 (bukti).
5. Paste **Tahap 1** (IP) di R1, R2, R3.
6. Paste **Tahap 2** (DHCP; isi MAC VM di R3).
7. Paste **Tahap 3** (OSPF) → cek neighbor Full.
8. PC lab ke DHCP; nyalakan VM SRV-Yan → cek dapat `10.99.2.130`.
9. Ping antar semua client; tes `dig`/`curl`.
10. Colok uplink ITS → **Tahap 4** (DHCP client, NAT, originate-default) → tes internet.
11. **Tahap 5** firewall di R1, R2, R3 → tabel tes 11.3 → lihat log.
12. `backup save` + `export` di ketiga router → unduh file.
