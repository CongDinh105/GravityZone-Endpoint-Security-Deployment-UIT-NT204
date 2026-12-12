# TRIỂN KHAI HỆ THỐNG

Triển khai hệ thống ứng với sơ đồ:

![Sơ đồ triển khai](../gallery/DeploymentModelDiagram.drawio.svg)

Vì các máy ảo không nằm cùng trên 1 máy thật, các máy ảo sẽ được kết nối mạng thông qua mạng ảo.

IP các máy trong sơ đồ:

Máy | Adapter 1 | Adapter 2 | Adapter 3
--- | --- | --- | ---
Router | DHCP | 192.168.192.5 | 192.168.194.5
VM nhân viên 1 | 192.168.192.10 | 
VM nhân viên 2 | 192.168.192.20 | 
VM Server | 192.168.194.10 | 

Với những kịch bản cần Attacker, máy VM Attacker sẽ nằm ở mạng Vùng LAN nhân viên, với IP 192.168.192.99.

## 1. Cấu hình mạng

### 1.1. Router

Set Router để thực hiện chức năng routing giữa các VLAN và cho các thiết bị kết nối với Internet.

1. Set IP
* Mở file config Netplan:

```shell
# Terminal
sudo nano /etc/netplan/00-installer-config.yaml
```

* Sửa file với nội dung sau:

```
# /etc/netplan/00-installer-config.yaml

network:
  ethernets:
    ens33:
      dhcp4: true

    ens36:
      addresses:
      - 192.168.192.5/24

    ens37:
      addresses:
      - 192.168.194.5/24

  version: 2
```

* Áp dụng:

```shell
# Terminal
sudo netplan apply
```

1. Cấu hình routing

* Bật IP Forwarding

```shell
sudo sysctl -w net.ipv4.ip_forward=1
```

* Routing giữa 2 mạng

```shell
# Terminal

# Cho phép forwarding giữa hai mạng
sudo iptables -A FORWARD -i ens36 -o ens37 -j ACCEPT
sudo iptables -A FORWARD -i ens37 -o ens36 -j ACCEPT

# Kiểm tra
ip route
cat /proc/sys/net/ipv4/ip_forward
sudo iptables -L FORWARD -n -v
```

3. Cấu hình cho 2 mạng ra Internet

```shell
# Terminal

# Cho phép máy LAN 1 đi ra Internet
sudo iptables -t nat -A POSTROUTING \
-s 192.168.192.0/24 -o ens33 -j MASQUERADE

# Cho phép máy LAN 2 đi ra Internet
sudo iptables -t nat -A POSTROUTING \
-s 192.168.194.0/24 -o ens33 -j MASQUERADE

# LAN 1 -> WAN
sudo iptables -A FORWARD \
-i ens36 -o ens33 -j ACCEPT

# LAN 2 -> WAN
sudo iptables -A FORWARD \
-i ens37 -o ens33 -j ACCEPT

# Cho phép packet phản hồi từ Internet
sudo iptables -A FORWARD \
-i ens33 -o ens36 \
-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo iptables -A FORWARD \
-i ens33 -o ens37 \
-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

## 2. Cài đặt BEST (Bitdefender Endpoint Security Tools)

### 2.1. Môi trường Windows

1. Trên Gravity Console, tạo Installation Package

![](../gallery/2026-12-12_18-07.png)

2. Tải package về ở phần Windows Installers

![](../gallery/2026-12-12_18-09.png)

3. Giải nén package, chạy file epskit để cài đặt

![](../gallery/2026-12-12_18-12.png)

4. Sau khi cài đặt thành công, mở app `Bitdefender Endpoint Security Tools` để mở trang quản trị

![alt text](../gallery/2026-12-12_18-15.png)

### 2.2. Môi trường Linux

1. Trên Gravity Console, tạo Installation Package. Khác với Windows, Linux chỉ được hỗ trợ một vài tính năng.

![alt text](../gallery/2026-12-12_18-16.png)

2. Tải package về ở phần Linux Installers

3. Giải nén package rồi chạy file `installer` tại thư mục giải nén.

```shell
sudo bash installer
```

4. Sau khi cài đặt, kiểm tra hoạt động bằng lệnh

```shell
sudo /opt/bitdefender-security-tools/bin/bd status
```

![alt text](../gallery/2026-12-12_18-23.png)