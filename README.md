# Jarkom-Modul-5-2026-K-21
# Soal 1: Subnetting VLSM
[Hasil Subnetting VLSM K21](https://docs.google.com/spreadsheets/d/1-ahuSv7Fk623vsa5SYlGUh162Nc1hW0h/edit?usp=sharing&ouid=102900172779478181126&rtpof=true&sd=true)

## Pohon VLSM
Pohon dibangun dengan membelah blok 10.74.0.0/21 menjadi dua sampai tiap daun berisi satu subnet. Kotak putus-putus adalah blok yang masih kosong.
<img src="assets/soal1/pohon.png">
Subnet yang dilingkari (warna merah) adalah jalur Dummy-Plug ke Armisael:
Dummy-Plug → Switch-Lab → Ritsuko → Asuka → Gendou → Shigeru → Switch-Monolith → Armisael
<img src="assets/soal1/pohon-rute.png">

| Subnet | Network | Peran di jalur |
|---|---|---|
| Lab | 10.74.4.48/29 | LAN tempat Dummy-Plug berada |
| L13 (Asuka - Ritsuko) | 10.74.4.156/30 | Link Ritsuko ke Asuka |
| L3 (Gendou - Asuka) | 10.74.4.116/30 | Link Asuka ke Gendou |
| L6 (Gendou - Shigeru) | 10.74.4.128/30 | Link Gendou ke Shigeru |
| Monolith | 10.74.4.80/29 | LAN tempat Armisael berada |
 
## 4. Penjelasan hitungan satu subnet: Quarters
Langkah hitungnya:
 
1. **Kebutuhan IP.** Quarters berisi 500 host. Router Rei memerlukan satu IP sebagai gateway. IP terpakai = 500 + 1 = **501**.
2. **Tambah alamat network dan broadcast.** Setiap subnet menyimpan dua alamat yang tidak bisa dipakai host: alamat network (paling awal) dan broadcast (paling akhir). Jumlah alamat yang diperlukan = 501 + 2 = **503**.
3. **Cari bit host terkecil.** Dicari pangkat dua terkecil yang ≥ 503. <br>
2^8 = 256 masih kurang, 2^9 = 512 sudah cukup. Jadi bit host **h = 9**.
4. **Prefix.** Prefix = 32 − 9 = **/23** (netmask 255.255.254.0). Ukuran blok = 512 alamat.
5. **IP usable dan sisa.** IP usable = 512 − 2 = **510**. Sisa = 510 − 501 = **9**.
6. **Alamat konkret.** Quarters mendapat blok pertama, jadi network = **10.74.0.0**. <br>
Gateway = IP usable pertama = **10.74.0.1**. <br>
Blok 512 alamat melewati batas oktet ketiga, sehingga broadcast = 10.74.0.0 + 511 = **10.74.1.255**. <br> 
Range host = **10.74.0.1 – 10.74.1.254**. Node Quarters memakai 10.74.0.2. <br>
Hasil: **10.74.0.0/23**, gateway 10.74.0.1, broadcast 10.74.1.255, IP terpakai 501, sisa 9.
 

# Soal 2: Konfigurasi Router Geofront (K-21, prefix 10.74.0.0/21)


 
## Langkah umum di setiap router
IP forwarding ditulis lewat baris `post-up sysctl -w net.ipv4.ip_forward=1` di interface pertama, jadi aktif otomatis setiap node menyala.
 
## Gendou
 
```
auto eth0
iface eth0 inet dhcp
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.109
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.4.113
  netmask 255.255.255.252
 
auto eth3
iface eth3 inet static
  address 10.74.4.117
  netmask 255.255.255.252
 
auto eth4
iface eth4 inet static
  address 10.74.4.121
  netmask 255.255.255.252
 
auto eth5
iface eth5 inet static
  address 10.74.4.125
  netmask 255.255.255.252
 
auto eth6
iface eth6 inet static
  address 10.74.4.129
  netmask 255.255.255.252
 
auto eth7
iface eth7 inet static
  address 10.74.4.133
  netmask 255.255.255.252
 
auto eth8
iface eth8 inet static
  address 10.74.4.105
  netmask 255.255.255.252
```
 
## Yui
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.110
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.137
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.4.141
  netmask 255.255.255.252
 
auto eth3
iface eth3 inet static
  address 10.74.4.145
  netmask 255.255.255.252
 
auto eth4
iface eth4 inet static
  address 10.74.3.1
  netmask 255.255.255.128
```
 
## Hikari
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.114
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.149
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.2.1
  netmask 255.255.255.0
```
 
## Asuka
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.118
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.153
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.4.157
  netmask 255.255.255.252
 
auto eth3
iface eth3 inet static
  address 10.74.4.97
  netmask 255.255.255.252
```
 
## Kaji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.122
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.101
  netmask 255.255.255.252
```
 
## Misato
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.126
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.65
  netmask 255.255.255.248
```
 
## Shigeru
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.130
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.161
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.4.81
  netmask 255.255.255.248
```
 
## Fuyutsuki
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.134
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.165
  netmask 255.255.255.252
 
auto eth2
iface eth2 inet static
  address 10.74.4.169
  netmask 255.255.255.252
 
auto eth3
iface eth3 inet static
  address 10.74.4.57
  netmask 255.255.255.248
```
 
## Shinji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.138
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.1
  netmask 255.255.255.224
```
 
## Rei
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.142
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.0.1
  netmask 255.255.254.0
```
 
## Mari
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.146
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.33
  netmask 255.255.255.240
```
 
## Kaworu
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.150
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.225
  netmask 255.255.255.224
```
 
## Kensuke
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.154
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.129
  netmask 255.255.255.192
```
 
## Ritsuko
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.158
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.49
  netmask 255.255.255.248
```
 
## Makoto
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.162
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.89
  netmask 255.255.255.248
```
 
## Toji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.166
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.73
  netmask 255.255.255.248
```
 
## Maya
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.170
  netmask 255.255.255.252
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.193
  netmask 255.255.255.224
```
 
## Cek per Route
```bash
# Cek IP forwarding aktif di setiap router
sysctl net.ipv4.ip_forward

# Cek IP interface tiap router
ip -br addr
```
- gendou <br>
<img src="assets/soal2/gendou.png"> 

- yui <br>
<img src="assets/soal2/yui.png">

- hikari<br>
<img src="assets/soal2/hikari.png">
- asuka<br>
<img src="assets/soal2/asuka.png">

- misato<br>
<img src="assets/soal2/misato.png">

- shigeru<br>
<img src="assets/soal2/shigeru.png">

- fuyutsuki<br>
<img src="assets/soal2/fuyutsuki.png">

- shinji<br>
<img src="assets/soal2/shinji.png">

- rei<br>
<img src="assets/soal2/rei.png">

- mari<br>
<img src="assets/soal2/mari.png">

- kaworu<br>
<img src="assets/soal2/kaworu.png">

- kensuke<br>
<img src="assets/soal2/kensuke.png">

- ritsuko<br>
<img src="assets/soal2/ritsuko.png">

- makoto<br>
<img src="assets/soal2/makoto.png">

- toji<br>
<img src="assets/soal2/toji.png">

- maya<br>
<img src="assets/soal2/maya.png">

# SOAL 3
 Aturan:
- Router selain Gendou: **satu default route ke atas** + rute hanya untuk subnet di bawahnya.
- Gendou: default route ke NAT1 (didapat otomatis dari DHCP, **jangan ditulis manual**) + rute ke tiap cabang.
- Subnet dalam satu cabang yang bisa digabung **tepat** menjadi satu CIDR sudah diringkas.


## Peringkasan CIDR 
 
| Cabang | Subnet asli | Hasil | Keterangan |
|---|---|---|---|
| Yui | L8 10.74.4.136/30 + L9 10.74.4.140/30 | **10.74.4.136/29** | 136 kelipatan 8, tepat 136 sampai 143 |
| Asuka | L12 10.74.4.152/30 + L13 10.74.4.156/30 | **10.74.4.152/29** | 152 kelipatan 8, tepat 152 sampai 159 |
| Shigeru | Monolith 10.74.4.80/29 + Radar 10.74.4.88/29 | **10.74.4.80/28** | 80 kelipatan 16, tepat 80 sampai 95 |
 
Yang **tidak** boleh digabung (jebakan):
- **L15 (10.74.4.164/30) + L16 (10.74.4.168/30)** di cabang Fuyutsuki: terlihat bersebelahan, tapi 164 bukan kelipatan 8, jadi tidak bisa jadi /29. Tetap dua rute.
- **Garden (4.0/27) + Dock (4.32/28)** di cabang Yui: totalnya 48 alamat, bukan pangkat dua.
- **L10 (4.144/30) + L11 (4.148/30)**: bersebelahan dan sejajar, tapi beda cabang (Yui dan Hikari) dengan next hop berbeda.
## Tabel rute Gendou (22 rute statis + 1 default dari DHCP)
 
| Next hop | Cabang | Rute |
|---|---|---|
| 10.74.4.110 (Yui, eth1) | Yui | 10.74.0.0/23, 10.74.3.0/25, 10.74.4.0/27, 10.74.4.32/28, 10.74.4.136/29, 10.74.4.144/30 |
| 10.74.4.114 (Hikari, eth2) | Hikari | 10.74.2.0/24, 10.74.3.224/27, 10.74.4.148/30 |
| 10.74.4.118 (Asuka, eth3) | Asuka | 10.74.3.128/26, 10.74.4.48/29, 10.74.4.96/30, 10.74.4.152/29 |
| 10.74.4.122 (Kaji, eth4) | Kaji | 10.74.4.100/30 |
| 10.74.4.126 (Misato, eth5) | Misato | 10.74.4.64/29 |
| 10.74.4.130 (Shigeru, eth6) | Shigeru | 10.74.4.80/28, 10.74.4.160/30 |
| 10.74.4.134 (Fuyutsuki, eth7) | Fuyutsuki | 10.74.3.192/27, 10.74.4.56/29, 10.74.4.72/29, 10.74.4.164/30, 10.74.4.168/30 |
 
Total 6 + 3 + 4 + 1 + 1 + 2 + 5 = 22. Cmd (10.74.4.104/30) dan link L1 sampai L7 sudah connected di Gendou.
 
##  Rute router lain
 
| Router | Default via | Rute ke bawah |
|---|---|---|
| Yui | 10.74.4.109 | 10.74.4.0/27 via .138 (Shinji), 10.74.0.0/23 via .142 (Rei), 10.74.4.32/28 via .146 (Mari) |
| Hikari | 10.74.4.113 | 10.74.3.224/27 via .150 (Kaworu) |
| Asuka | 10.74.4.117 | 10.74.3.128/26 via .154 (Kensuke), 10.74.4.48/29 via .158 (Ritsuko) |
| Shigeru | 10.74.4.129 | 10.74.4.88/29 via .162 (Makoto) |
| Fuyutsuki | 10.74.4.133 | 10.74.4.72/29 via .166 (Toji), 10.74.3.192/27 via .170 (Maya) |
| Kaji | 10.74.4.121 | - |
| Misato | 10.74.4.125 | - |
| Shinji | 10.74.4.137 | - |
| Rei | 10.74.4.141 | - |
| Mari | 10.74.4.145 | - |
| Kaworu | 10.74.4.149 | - |
| Kensuke | 10.74.4.153 | - |
| Ritsuko | 10.74.4.157 | - |
| Makoto | 10.74.4.161 | - |
| Toji | 10.74.4.165 | - |
| Maya | 10.74.4.169 | - |
 
---
### Gendou
 
```
auto eth0
iface eth0 inet dhcp
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.109
  netmask 255.255.255.252
  up ip route add 10.74.0.0/23 via 10.74.4.110
  up ip route add 10.74.3.0/25 via 10.74.4.110
  up ip route add 10.74.4.0/27 via 10.74.4.110
  up ip route add 10.74.4.32/28 via 10.74.4.110
  up ip route add 10.74.4.136/29 via 10.74.4.110
  up ip route add 10.74.4.144/30 via 10.74.4.110
 
auto eth2
iface eth2 inet static
  address 10.74.4.113
  netmask 255.255.255.252
  up ip route add 10.74.2.0/24 via 10.74.4.114
  up ip route add 10.74.3.224/27 via 10.74.4.114
  up ip route add 10.74.4.148/30 via 10.74.4.114
 
auto eth3
iface eth3 inet static
  address 10.74.4.117
  netmask 255.255.255.252
  up ip route add 10.74.3.128/26 via 10.74.4.118
  up ip route add 10.74.4.48/29 via 10.74.4.118
  up ip route add 10.74.4.96/30 via 10.74.4.118
  up ip route add 10.74.4.152/29 via 10.74.4.118
 
auto eth4
iface eth4 inet static
  address 10.74.4.121
  netmask 255.255.255.252
  up ip route add 10.74.4.100/30 via 10.74.4.122
 
auto eth5
iface eth5 inet static
  address 10.74.4.125
  netmask 255.255.255.252
  up ip route add 10.74.4.64/29 via 10.74.4.126
 
auto eth6
iface eth6 inet static
  address 10.74.4.129
  netmask 255.255.255.252
  up ip route add 10.74.4.80/28 via 10.74.4.130
  up ip route add 10.74.4.160/30 via 10.74.4.130
 
auto eth7
iface eth7 inet static
  address 10.74.4.133
  netmask 255.255.255.252
  up ip route add 10.74.3.192/27 via 10.74.4.134
  up ip route add 10.74.4.56/29 via 10.74.4.134
  up ip route add 10.74.4.72/29 via 10.74.4.134
  up ip route add 10.74.4.164/30 via 10.74.4.134
  up ip route add 10.74.4.168/30 via 10.74.4.134
 
auto eth8
iface eth8 inet static
  address 10.74.4.105
  netmask 255.255.255.252
```
 
### Yui
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.110
  netmask 255.255.255.252
  gateway 10.74.4.109
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.137
  netmask 255.255.255.252
  up ip route add 10.74.4.0/27 via 10.74.4.138
 
auto eth2
iface eth2 inet static
  address 10.74.4.141
  netmask 255.255.255.252
  up ip route add 10.74.0.0/23 via 10.74.4.142
 
auto eth3
iface eth3 inet static
  address 10.74.4.145
  netmask 255.255.255.252
  up ip route add 10.74.4.32/28 via 10.74.4.146
 
auto eth4
iface eth4 inet static
  address 10.74.3.1
  netmask 255.255.255.128
```
 
### Hikari
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.114
  netmask 255.255.255.252
  gateway 10.74.4.113
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.149
  netmask 255.255.255.252
  up ip route add 10.74.3.224/27 via 10.74.4.150
 
auto eth2
iface eth2 inet static
  address 10.74.2.1
  netmask 255.255.255.0
```
 
### Asuka
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.118
  netmask 255.255.255.252
  gateway 10.74.4.117
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.153
  netmask 255.255.255.252
  up ip route add 10.74.3.128/26 via 10.74.4.154
 
auto eth2
iface eth2 inet static
  address 10.74.4.157
  netmask 255.255.255.252
  up ip route add 10.74.4.48/29 via 10.74.4.158
 
auto eth3
iface eth3 inet static
  address 10.74.4.97
  netmask 255.255.255.252
```
 
### Kaji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.122
  netmask 255.255.255.252
  gateway 10.74.4.121
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.101
  netmask 255.255.255.252
```
 
### Misato
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.126
  netmask 255.255.255.252
  gateway 10.74.4.125
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.65
  netmask 255.255.255.248
```
 
### Shigeru
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.130
  netmask 255.255.255.252
  gateway 10.74.4.129
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.161
  netmask 255.255.255.252
  up ip route add 10.74.4.88/29 via 10.74.4.162
 
auto eth2
iface eth2 inet static
  address 10.74.4.81
  netmask 255.255.255.248
```
 
### Fuyutsuki
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.134
  netmask 255.255.255.252
  gateway 10.74.4.133
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.165
  netmask 255.255.255.252
  up ip route add 10.74.4.72/29 via 10.74.4.166
 
auto eth2
iface eth2 inet static
  address 10.74.4.169
  netmask 255.255.255.252
  up ip route add 10.74.3.192/27 via 10.74.4.170
 
auto eth3
iface eth3 inet static
  address 10.74.4.57
  netmask 255.255.255.248
```
 
### Shinji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.138
  netmask 255.255.255.252
  gateway 10.74.4.137
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.1
  netmask 255.255.255.224
```
 
### Rei
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.142
  netmask 255.255.255.252
  gateway 10.74.4.141
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.0.1
  netmask 255.255.254.0
```
 
### Mari
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.146
  netmask 255.255.255.252
  gateway 10.74.4.145
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.33
  netmask 255.255.255.240
```
 
### Kaworu
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.150
  netmask 255.255.255.252
  gateway 10.74.4.149
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.225
  netmask 255.255.255.224
```
 
### Kensuke
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.154
  netmask 255.255.255.252
  gateway 10.74.4.153
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.129
  netmask 255.255.255.192
```
 
### Ritsuko
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.158
  netmask 255.255.255.252
  gateway 10.74.4.157
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.49
  netmask 255.255.255.248
```
 
### Makoto
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.162
  netmask 255.255.255.252
  gateway 10.74.4.161
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.89
  netmask 255.255.255.248
```
 
### Toji
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.166
  netmask 255.255.255.252
  gateway 10.74.4.165
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.4.73
  netmask 255.255.255.248
```
 
### Maya
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.170
  netmask 255.255.255.252
  gateway 10.74.4.169
  post-up sysctl -w net.ipv4.ip_forward=1
 
auto eth1
iface eth1 inet static
  address 10.74.3.193
  netmask 255.255.255.224
```
## Node uji dengan IP sementara
 
**Armisael** (Monolith, gateway 10.74.4.81):
```sh
ip addr add 10.74.4.86/29 dev eth0
ip link set eth0 up
ip route add default via 10.74.4.81
```
 
**Lilith** (Dogma, gateway 10.74.4.73):
```sh
ip addr add 10.74.4.78/29 dev eth0
ip link set eth0 up
ip route add default via 10.74.4.73
```
 
**Sachiel** (Bunker, gateway 10.74.3.129):
```sh
ip addr add 10.74.3.190/26 dev eth0
ip link set eth0 up
ip route add default via 10.74.3.129
```
 
**Comm-Net** (Comm, gateway 10.74.2.1):
```sh
ip addr add 10.74.2.254/24 dev eth0
ip link set eth0 up
ip route add default via 10.74.2.1
```
 
## Pembuktian 
 
Di **Armisael**:
```sh
ping -c 3 10.74.4.78     # Lilith
ping -c 3 10.74.3.190    # Sachiel
ping -c 3 10.74.2.254    # Comm-Net
```
<img src="assets/soal3/tes-dari-armisael.png">
<img src="assets/soal3/route-gendou.png">

# SOAL 4 
membuat router melakukan NAT (Network Address Translation) supaya seluruh jaringan internal 10.74.0.0/16 bisa mengakses jaringan luar (Internet/NAT Cloud). 

Menambahkan konfigurasi pada **Gendou**
```bash
  up iptables -t nat -C POSTROUTING -o eth0 -s 10.74.0.0/16 -j MASQUERADE || iptables -t nat -A POSTROUTING -o eth0 -s 10.74.0.0/16 -j MASQUERADE
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
**Semua node** yang nanti memasang paket harus bisa me-resolve nama domain. Penambahan Konfigurasi:
```sh
up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
## Bukti yang diminta
 
Di **Armisael** dan **Lilith**
 
```sh
ping -c 3 8.8.8.8
ping -c 3 deb.debian.org
```
 <img src="assets/soal4/tes-dari-armisael.png">
<img src="assets/soal4/tes-dari-lilith.png">

Di **Gendou**:
 
```sh
iptables -t nat -S
iptables -t nat -L POSTROUTING -n -v
```
<img src="assets/soal4/cek-gendou.png">

<img src="assets/soal4/uji-gendou-armisael.png">

# SOAL 5
Kaji memperingatkan Kaworu bahwa SEELE cukup mengetuk pintu depan. Gendo mengunci NAT1: boleh keluar, tidak boleh dimasuki. Di Gendo, ubah policy INPUT dan FORWARD menjadi DROP. Lalu izinkan empat hal: 
(a) balasan koneksi yang sudah ada, <br>
(b) traffic dari jaringan internal ke internet, <br>
(c) traffic antar-LAN, dan <br>
(d) traffic dari jaringan internal ke Gendo sendiri. <br>
### 5.1 Persiapan: policy sementara ACCEPT dan kosongkan chain
 
```sh
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -F INPUT
iptables -F FORWARD
```
 
Chain dikosongkan lalu dibangun ulang, sehingga skrip aman dijalankan berulang kali tanpa rule ganda. Policy dibuat ACCEPT dulu agar Gendou tidak terputus selama rule dibangun, lalu DROP dipasang paling akhir.
 
### 5.2 Chain INPUT (traffic menuju Gendou sendiri)
 
| Rule | Perintah | Memenuhi |
|---|---|---|
| Loopback | `iptables -A INPUT -i lo -j ACCEPT` | Loopback tetap jalan |
| Balasan koneksi | `iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` | (a) |
| DHCP dari NAT1 | `iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT` | DHCP tetap jalan |
| Internal ke Gendou | `iptables -A INPUT ! -i eth0 -s 10.74.0.0/16 -j ACCEPT` | (d) |
 
### 5.3 Chain FORWARD (traffic yang lewat Gendou)
 
| Rule | Perintah | Memenuhi |
|---|---|---|
| Balasan koneksi | `iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` | (a) |
| Internal ke internet | `iptables -A FORWARD ! -i eth0 -o eth0 -s 10.74.0.0/16 -j ACCEPT` | (b) |
| Antar-LAN | `iptables -A FORWARD ! -i eth0 ! -o eth0 -s 10.74.0.0/16 -d 10.74.0.0/16 -j ACCEPT` | (c) |
 
### 5.4 Kunci
 
```sh
iptables -P INPUT DROP
iptables -P FORWARD DROP
```
 
Paket yang tidak cocok dengan rule mana pun jatuh ke policy DROP. Koneksi **baru** dari sisi NAT1 tidak cocok dengan rule INPUT maupun FORWARD (bukan ESTABLISHED, interface masuknya `eth0`), jadi dibuang.

```bash
#!/bin/sh
INTERNAL=10.74.0.0/16
WAN=eth0

# Soal 2: forwarding, DHCP ke NAT1, IP interface
sysctl -w net.ipv4.ip_forward=1

ip link set $WAN up
if ! ip -4 addr show dev $WAN | grep -q 'inet '; then
  if command -v dhclient >/dev/null 2>&1; then dhclient $WAN; else udhcpc -i $WAN; fi
fi

ip addr replace 10.74.4.109/30 dev eth1; ip link set eth1 up
ip addr replace 10.74.4.113/30 dev eth2; ip link set eth2 up
ip addr replace 10.74.4.117/30 dev eth3; ip link set eth3 up
ip addr replace 10.74.4.121/30 dev eth4; ip link set eth4 up
ip addr replace 10.74.4.125/30 dev eth5; ip link set eth5 up
ip addr replace 10.74.4.129/30 dev eth6; ip link set eth6 up
ip addr replace 10.74.4.133/30 dev eth7; ip link set eth7 up
ip addr replace 10.74.4.105/30 dev eth8; ip link set eth8 up

# Soal 3: routing statis (default route ke NAT1 datang dari DHCP, tidak ditulis)
# via Yui
for n in 10.74.0.0/23 10.74.3.0/25 10.74.4.0/27 10.74.4.32/28 10.74.4.136/29 10.74.4.144/30; do
  ip route replace $n via 10.74.4.110
done
# via Hikari
for n in 10.74.2.0/24 10.74.3.224/27 10.74.4.148/30; do
  ip route replace $n via 10.74.4.114
done
# via Asuka
for n in 10.74.3.128/26 10.74.4.48/29 10.74.4.96/30 10.74.4.152/29; do
  ip route replace $n via 10.74.4.118
done
# via Kaji
ip route replace 10.74.4.100/30 via 10.74.4.122
# via Misato
ip route replace 10.74.4.64/29 via 10.74.4.126
# via Shigeru
for n in 10.74.4.80/28 10.74.4.160/30; do
  ip route replace $n via 10.74.4.130
done
# via Fuyutsuki
for n in 10.74.3.192/27 10.74.4.56/29 10.74.4.72/29 10.74.4.164/30 10.74.4.168/30; do
  ip route replace $n via 10.74.4.134
done

# Soal 4: DNS, iptables, NAT (MASQUERADE)
# DNS: 8.8.8.8 (Seele). Tidak memakai IP NAT1 karena bisa berganti.
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang iptables kalau belum ada (Gendou sudah punya internet lewat DHCP)
command -v iptables >/dev/null 2>&1 || { apt-get update && apt-get install -y iptables; }

# Hanya traffic dari prefix internal yang KELUAR lewat NAT1 (-o eth0) yang
# diterjemahkan. MASQUERADE otomatis memakai IP eth0 saat ini, jadi tidak
# perlu diubah kalau IP NAT1 berganti. Traffic antar-LAN tidak keluar lewat
# eth0, jadi alamat aslinya tetap.
iptables -t nat -F POSTROUTING
iptables -t nat -A POSTROUTING -s $INTERNAL -o $WAN -j MASQUERADE


# Soal 5: firewall Gendou (boleh keluar, tidak boleh dimasuki dari NAT1)
# eth0 = sisi NAT1. Interface lain (eth1 sampai eth8) = sisi internal.
# Policy sementara ACCEPT supaya tidak terputus saat rule dibangun ulang
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -F INPUT
iptables -F FORWARD

# --- INPUT (traffic menuju Gendou sendiri) ---
# Loopback tetap jalan
iptables -A INPUT -i lo -j ACCEPT
# (a) balasan koneksi yang sudah ada
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# DHCP dari NAT1 tetap jalan (server port 67 ke client port 68)
iptables -A INPUT -i $WAN -p udp --sport 67 --dport 68 -j ACCEPT
# (d) traffic dari jaringan internal ke Gendou sendiri (bukan dari sisi NAT1)
iptables -A INPUT ! -i $WAN -s $INTERNAL -j ACCEPT

# --- FORWARD (traffic yang lewat Gendou) ---
# (a) balasan koneksi yang sudah ada
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# (b) internal ke internet
iptables -A FORWARD ! -i $WAN -o $WAN -s $INTERNAL -j ACCEPT
# (c) antar-LAN
iptables -A FORWARD ! -i $WAN ! -o $WAN -s $INTERNAL -d $INTERNAL -j ACCEPT

# Kunci: koneksi baru dari sisi NAT1 jatuh ke policy DROP
iptables -P INPUT DROP
iptables -P FORWARD DROP
```
## Bukti yang diminta
Di **Gendou**:
 
```sh
iptables -S
iptables -t nat -S
```

<img src="assets/soal5/gendou.png">
<img src="assets/soal5/gendou-1.png">
<img src="assets/soal5/amrisael-lilith.png">

# SOAL 6
Aturan glosarium: <br> gateway = IP usable pertama subnet. <br> Node di switch yang sama diberi IP usable berikutnya, berurutan sesuai urutan node di Tabel Host soal. Satu container = satu IP (jumlah host hanya untuk hitungan VLSM).

## Edit config tiap node
 
### Quarters
 
```
auto eth0
iface eth0 inet static
  address 10.74.0.2
  netmask 255.255.254.0
  gateway 10.74.0.1
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Comm-Net
 
```
auto eth0
iface eth0 inet static
  address 10.74.2.2
  netmask 255.255.255.0
  gateway 10.74.2.1
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Hangar-Crew
 
```
auto eth0
iface eth0 inet static
  address 10.74.3.2
  netmask 255.255.255.128
  gateway 10.74.3.1
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Sachiel
 
```
auto eth0
iface eth0 inet static
  address 10.74.3.130
  netmask 255.255.255.192
  gateway 10.74.3.129
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Pen-Pen
 
```
auto eth0
iface eth0 inet static
  address 10.74.3.194
  netmask 255.255.255.224
  gateway 10.74.3.193
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Medic-Bay
 
```
auto eth0
iface eth0 inet static
  address 10.74.3.195
  netmask 255.255.255.224
  gateway 10.74.3.193
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Relay-Node
 
```
auto eth0
iface eth0 inet static
  address 10.74.3.226
  netmask 255.255.255.224
  gateway 10.74.3.225
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Garden-Staff
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.2
  netmask 255.255.255.224
  gateway 10.74.4.1
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Dock-Crew
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.34
  netmask 255.255.255.240
  gateway 10.74.4.33
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Entry-Plug
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.50
  netmask 255.255.255.248
  gateway 10.74.4.49
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Dummy-Plug
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.51
  netmask 255.255.255.248
  gateway 10.74.4.49
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Magi-Casper
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.58
  netmask 255.255.255.248
  gateway 10.74.4.57
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Magi-Balthasar
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.59
  netmask 255.255.255.248
  gateway 10.74.4.57
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Magi-Melchior
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.60
  netmask 255.255.255.248
  gateway 10.74.4.57
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Unit-01
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.66
  netmask 255.255.255.248
  gateway 10.74.4.65
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Unit-02
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.67
  netmask 255.255.255.248
  gateway 10.74.4.65
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Unit-00
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.68
  netmask 255.255.255.248
  gateway 10.74.4.65
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Lilith
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.74
  netmask 255.255.255.248
  gateway 10.74.4.73
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Adam
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.75
  netmask 255.255.255.248
  gateway 10.74.4.73
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Zeruel
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.82
  netmask 255.255.255.248
  gateway 10.74.4.81
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Armisael
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.83
  netmask 255.255.255.248
  gateway 10.74.4.81
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Radar-Array
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.90
  netmask 255.255.255.248
  gateway 10.74.4.89
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Archive-Vault
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.98
  netmask 255.255.255.252
  gateway 10.74.4.97
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Spy
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.102
  netmask 255.255.255.252
  gateway 10.74.4.101
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
### Tokyo3-Core
 
```
auto eth0
iface eth0 inet static
  address 10.74.4.106
  netmask 255.255.255.252
  gateway 10.74.4.105
  up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```
 
---
 
## Bukti yang diminta
 
Di **Unit-01** (setelah stop dan start, untuk membuktikan IP bertahan setelah restart):
 
```sh
ip -br a
ping -c 3 10.74.4.65     # gateway Unit-01 (Misato)
```
```sh
# di Armisael
ping -c 3 8.8.8.8
ping -c 3 10.74.4.74     # Lilith
ping -c 3 10.74.3.130    # Sachiel
ping -c 3 10.74.2.2      # Comm-Net
```
<img src="assets/soal6/unit01-dan-armisael.png">

# SOAL 7  
1. Memasang **iptables** dan **netcat-traditional** lewat skrip `/root/<nama>.sh`.
2. Menyalakan **listener `nc`** sesuai port di glosarium.
3. Dari **Lilith**, mengirim pesan ke ketiganya dan ke **port 5001 Balthasar**.
4. **Menampilkan pesan yang diterima** di tiap node.
| Node | IP | Port TCP (glosarium) |
|---|---|---|
| Magi-Casper | 10.74.4.58 | 5000 |
| Magi-Balthasar | 10.74.4.59 | 5000 dan 5001 |
| Magi-Melchior | 10.74.4.60 | 5000 |
 
## magi-balthasar
 ```bash
 #!/bin/sh
PORTS="5000 5001"

# DNS 
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama supaya tidak bentrok saat skrip dijalankan ulang
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q "nc -l -p $1"; then
      kill $pid 2>/dev/null
    fi
  done
}

# Nyalakan listener di latar belakang (loop supaya hidup lagi setelah tiap koneksi)
for p in $PORTS; do
  stop_listener $p
  nohup sh -c "while true; do nc -l -p $p >> /root/nc_$p.log; done" >/dev/null 2>&1 &
done

echo "Listener aktif di port: $PORTS"
```
## magi-casper
```bash
#!/bin/sh
PORTS="5000"

# DNS 
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama supaya tidak bentrok saat skrip dijalankan ulang
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q "nc -l -p $1"; then
      kill $pid 2>/dev/null
    fi
  done
}

# Nyalakan listener di latar belakang (loop supaya hidup lagi setelah tiap koneksi)
for p in $PORTS; do
  stop_listener $p
  nohup sh -c "while true; do nc -l -p $p >> /root/nc_$p.log; done" >/dev/null 2>&1 &
done

echo "Listener aktif di port: $PORTS"
```
## magi-melchior
```bash
#!/bin/sh
PORTS="5000"

echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama supaya tidak bentrok saat skrip dijalankan ulang
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q "nc -l -p $1"; then
      kill $pid 2>/dev/null
    fi
  done
}

# Nyalakan listener di latar belakang (loop supaya hidup lagi setelah tiap koneksi)
for p in $PORTS; do
  stop_listener $p
  nohup sh -c "while true; do nc -l -p $p >> /root/nc_$p.log; done" >/dev/null 2>&1 &
done

echo "Listener aktif di port: $PORTS"
```
## pembuktian
- Cek listener
```bash
ss -ltn 
```
- Kirim pesan dari Lilith
```bash
for t in 10.74.4.58:5000 10.74.4.59:5000 10.74.4.59:5001 10.74.4.60:5000; do
  h=${t%:*}; p=${t#*:}
  s=$(date +%s)
  echo "Pesan dari Lilith ke $t" | nc -w 3 $h $p
  rc=$?
  echo "$t exit=$rc durasi=$(( $(date +%s) - s ))s"
done
```
- Tampilkan pesan yang diterima di tiap node
```bash
# Magi-Casper dan Magi-Melchior
cat /root/nc_5000.log

# Magi-Balthasar
echo "--- port 5000 ---"; cat /root/nc_5000.log
echo "--- port 5001 ---"; cat /root/nc_5001.log
```
<img src="assets/soal7/cek.png">

# SOAL 8 
Pen-Pen dan Tokyo3-Core sudah ditandai sebagai calon sasaran pertama SEELE. Sebelum dilindungi, keduanya harus melayani dulu agar kondisi normalnya diketahui. Yang diminta:

- Koneksi ke port 80 dijawab Welcome to {hostname}.
- Koneksi ke port 8080 di Tokyo3-Core dijawab syifa imutz.
- Tunjukkan nc dari Lilith ke ketiga port itu.
- Tunjukkan bahwa port yang tidak dilayani, misalnya 22, langsung gagal, bukan menggantung.
## pen-pen
```bash
#!/bin/sh

# DNS 
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada (iptables dipakai di soal 14)
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama untuk port tertentu (spasi di akhir pola mencegah
# port 80 ikut mematikan port 8080)
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q -e "-l -p $1 "; then
      kill $pid 2>/dev/null
    fi
  done
}


# Soal 8: layanan
# Port 80. Pesan dibuat tiap koneksi supaya hostname selalu terbaru.
# -q 1: tutup koneksi 1 detik setelah pesan terkirim.
stop_listener 80
nohup sh -c 'while true; do echo "Welcome to $(hostname)" | nc -q 1 -l -p 80 || sleep 1; done' >/dev/null 2>&1 &

echo "Pen-Pen melayani TCP 80"
```

## tokyo3-core
```bash
#!/bin/sh

# DNS 
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada (iptables dipakai di soal 15 dan 16)
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama untuk port tertentu (spasi di akhir pola mencegah
# port 80 ikut mematikan port 8080)
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q -e "-l -p $1 "; then
      kill $pid 2>/dev/null
    fi
  done
}

# Soal 8: layanan
# -q 1: tutup koneksi 1 detik setelah pesan terkirim.
stop_listener 80
nohup sh -c 'while true; do echo "Welcome to $(hostname)" | nc -q 1 -l -p 80 || sleep 1; done' >/dev/null 2>&1 &

stop_listener 8080
nohup sh -c 'while true; do echo "syifa imutz" | nc -q 1 -l -p 8080 || sleep 1; done' >/dev/null 2>&1 &

echo "Tokyo3-Core melayani TCP 80 dan 8080"
```

## pembuktian
```bash
ss -ltn 
# UJI DARI LILITH
for t in 10.74.3.194:80 10.74.4.106:80 10.74.4.106:8080 10.74.3.194:22 10.74.4.106:22; do
  h=${t%:*}; p=${t#*:}
  s=$(date +%s)
  out=$(echo "tes" | nc -w 3 $h $p 2>&1)
  rc=$?
  echo "$t -> [$out] exit=$rc durasi=$(( $(date +%s) - s ))s"
done

```
<img src="assets/soal8/tes-port.png">

# SOAL 9
# SOAL 10
# SOAL 11
# SOAL 12
# SOAL 13

## 13.1 Tujuan
Balthasar menyimpan seluruh data Geofront, sehingga akses ke layanannya harus dibatasi:

- Hanya **Casper** dan **semua Pilot** yang boleh menyambung ke **TCP 5000 dan 5001**.
- Node lain (termasuk yang satu switch) harus **langsung ditolak**, bukan dibiarkan menggantung sampai timeout.
- Lalu lintas lain tidak boleh terganggu (Balthasar tetap bisa `ping 8.8.8.8` dan menerima balasannya).

## 13.2 Topologi dan Daftar IP

| Node | IP | Status akses ke TCP 5000/5001 |
|------|----|-------------------------------|
| Balthasar | 10.74.4.59 | Server (target) |
| Casper | 10.74.4.58 | Diizinkan |
| Unit-01 (Pilot) | 10.74.4.66 | Diizinkan |
| Unit-02 (Pilot) | 10.74.4.67 | Diizinkan |
| Unit-00 (Pilot) | 10.74.4.68 | Diizinkan |
| Sachiel (Pilot) | 10.74.3.130 | Diizinkan |
| Lilith | - | Ditolak |
| Melchior | - | Ditolak |
| Node lain | - | Ditolak |

## 13.3 Rancangan Solusi
Firewall dibuat dengan **iptables** pada Balthasar menggunakan chain khusus bernama `BRANKAS`:

1. Paket TCP ke port 5000 dan 5001 pada chain `INPUT` dilempar ke chain `BRANKAS`.
2. Di `BRANKAS`, setiap IP yang diizinkan (Casper + semua Pilot) di-`ACCEPT`.
3. Rule terakhir di `BRANKAS` adalah `REJECT --reject-with tcp-reset`, sehingga node lain langsung menerima **RST** dan koneksi gagal seketika.
4. Policy `INPUT` **tidak diubah** (tetap `ACCEPT`), jadi lalu lintas selain port 5000/5001 (ICMP, DNS, balasan ke 8.8.8.8) tidak terganggu.

### Alasan memilih REJECT, bukan DROP
- `DROP` membuang paket tanpa balasan, sehingga klien menunggu sampai timeout.
- `REJECT --reject-with tcp-reset` mengirim RST, sehingga klien langsung mendapat `Connection refused`.

### Alasan memakai chain terpisah
- Rule mudah dibangun ulang (`iptables -F BRANKAS`) tanpa menyentuh rule lain.
- Skrip aman dijalankan berulang kali (idempoten), tanpa rule dobel.

```bash
#!/bin/sh

PORTS="5000 5001"

# Soal 13: yang boleh ke TCP 5000 dan 5001 (Casper + semua Pilot)
CASPER=10.74.4.58
PILOTS="10.74.4.66 10.74.4.67 10.74.4.68 10.74.3.130"   # Unit-01, Unit-02, Unit-00, Sachiel
ALLOWED="$CASPER $PILOTS"

# DNS 
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Pasang paket kalau belum ada
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update && apt-get install -y iptables netcat-traditional
fi
# Pastikan perintah "nc" adalah netcat-traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# Hentikan listener lama supaya tidak bentrok saat skrip dijalankan ulang
stop_listener() {
  for d in /proc/[0-9]*; do
    pid=${d#/proc/}
    [ "$pid" = "$$" ] && continue
    if tr '\0' ' ' 2>/dev/null < $d/cmdline | grep -q "nc -l -p $1"; then
      kill $pid 2>/dev/null
    fi
  done
}

# Nyalakan listener di latar belakang (loop supaya hidup lagi setelah tiap koneksi)
for p in $PORTS; do
  stop_listener $p
  nohup sh -c "while true; do nc -l -p $p >> /root/nc_$p.log; done" >/dev/null 2>&1 &
done

echo "Listener aktif di port: $PORTS"


# Soal 13: brankas Balthasar
# membuat chain baru bernama BRANKAS
iptables -N BRANKAS 2>/dev/null

# menghapus semua rule lama pada chain tersebut.
iptables -F BRANKAS

# Hanya Casper dan semua Pilot yang boleh menyambung ke TCP 5000 dan 5001.
for s in $ALLOWED; do
  iptables -A BRANKAS -s $s -j ACCEPT
done

#menolak koneksi TCP dengan mengirim RST
iptables -A BRANKAS -p tcp -j REJECT --reject-with tcp-reset

# mengecek rule sudah ada atau belum, jika belum maka menambahkannya
iptables -C INPUT -p tcp -m multiport --dports 5000,5001 -j BRANKAS 2>/dev/null || \
iptables -I INPUT 1 -p tcp -m multiport --dports 5000,5001 -j BRANKAS

echo "Brankas aktif: hanya $ALLOWED boleh ke TCP 5000 dan 5001"

```

# PENGECEKAN
```bash 
# UNIT-01 (succeded), LILITH (ditolak), MELCHIOR (ditolak)
nc -vz 10.74.4.59 5000
nc -vz 10.74.4.59 5001

# BALTHASAR
ping -c 4 8.8.8.8
```

<img src="assets/soal13/balthasar-unit01-lilith-melchior.png">