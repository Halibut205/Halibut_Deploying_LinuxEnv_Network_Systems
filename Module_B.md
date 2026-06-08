# 📚 MODULE B: HƯỚNG DẪN TRIỂN KHAI CHI TIẾT

> 🎯 **Mục tiêu:** Public Cloud + Home Network Setup (fw.vnskill.org, public.vnskill.org, janes-pc)  
> ⏱️ **Dự kiến:** 6-8 giờ  
> 📋 **Kiến thức cần:** Nxginx, FTP, SSL/TLS, SAMBA, Firewall advanced  

---

## 📖 MỤC LỤC

1. [Tổng Quan Hệ Thống](#tổng-quan)
2. [Giai Đoạn 1: Home Network (janes-pc)](#giai-đoạn-1)
3. [Giai Đoạn 2: Public Cloud Firewall (fw.vnskill.org)](#giai-đoạn-2)
4. [Giai Đoạn 3: ISP DNS Servers (srvpv01 & srvpv02)](#giai-đoạn-3)
5. [Giai Đoạn 4: Public Web Server (public.vnskill.org)](#giai-đoạn-4)
6. [Testing & Validation](#testing)

---

## 🏗️ TỔNG QUAN

### Servers & IPs

| Hostname | IP Address | Network | Services |
|----------|-----------|---------|----------|
| **janes-pc** | 200.220.55.5 | ISP | GNOME Desktop, OpenVPN Client |
| **fw.vnskill.org** | 10.10.10.30, 200.220.55.2 | PUBLIC + ISP | Firewall, Nginx Reverse-Proxy, VPN Client |
| **public.vnskill.org** | 10.10.10.1 | PUBLIC | Apache2, SAMBA mount, FTP, www-data |
| **srvpv01.fast-provider.net** | 200.220.55.3 | ISP | Primary DNS (vnskill.org + fast-provider.net) |
| **srvpv02.fast-provider.net** | 200.220.55.4 | ISP | Secondary DNS (slave zones) |
| **fw.skill20.net** | 200.220.55.1 | ISP | VPN Server (Module A) |
| **file.skill20.net** | 192.168.1.2 | OFFICE | SAMBA share /data/public-files (Module A) |

### Network Topology

```
┌─────────────────────────────────────────────────────────────┐
│                    ISP Network                              │
│              (200.220.55.0/28)                              │
│                                                              │
│  janes-pc           fw.vnskill.org      fw.skill20.net     │
│  200.220.55.5   ────  200.220.55.2  ←VPN→ 200.220.55.1     │
│  (Home)              (Public FW)         (Office FW)        │
│                           │                                 │
│                    (Reverse-Proxy)                          │
│                           │                                 │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
                    ▼               ▼
            ┌──────────────┐  ┌──────────────┐
            │  PUBLIC NET  │  │  Via VPN     │
            │ 10.10.10.0/27│  │  Tunnel      │
            │              │  │              │
            │public.vnskill│  │OFFICE.skill20│
            │.org (10.10.1)│  │.net (192.168)│
            └──────────────┘  └──────────────┘
```

### Yêu Cầu Chính

✅ **janes-pc (200.220.55.5)**
- GNOME Desktop với user jane
- Startup script `/usr/local/bin/startup.sh` (via systemd)
- OpenVPN client kết nối tới fw.skill20.net

✅ **fw.vnskill.org (10.10.10.30, 200.220.55.2)**
- Firewall với iptables (mặc định DROP)
- Nginx reverse-proxy cho public.vnskill.org
- Site-to-site VPN tới fw.skill20.net

✅ **public.vnskill.org (10.10.10.1)**
- Apache2 web server (public.vnskill.org + www.vnskill.org)
- SAMBA mount từ file.skill20.net (/data/public-files)
- ProFTPD server với SSL/TLS + Fail2Ban
- www-data user ownership trên uploaded files

---

## I. GIAI ĐOẠN 1: HOME NETWORK - janes-pc

> ⏱️ **Dự kiến:** 1-1.5 giờ  
> 🎯 **Mục tiêu:** GNOME Desktop, Systemd service, OpenVPN client  
> ✅ **Validation:** GUI login, startup script running, VPN connected

### Step 1.0: Cấu hình Mạng cho GNOME Network Manager

**Thực hiện trên janes-pc:**
Để GNOME Network Manager có thể nhận diện và quản lý card mạng (phục vụ cho việc cấu hình VPN trên GUI), ta cần đổi `renderer` của Netplan.

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Sửa dòng `renderer: networkd` thành `renderer: NetworkManager`:
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      dhcp4: yes
    enp0s8:
      dhcp4: yes
```
*(Nếu bạn đã đặt IP tĩnh, giữ nguyên dải IP tĩnh, chỉ đổi dòng renderer).*

Lưu file và áp dụng:
```bash
sudo netplan apply
sudo systemctl restart NetworkManager
```

---

### Step 1.1: Cài Đặt GNOME Desktop

**Thực hiện trên janes-pc:**

```bash
# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Cài GNOME Desktop
sudo apt install -y ubuntu-gnome-desktop

# 3. Đặt GNOME làm default
sudo systemctl set-default graphical.target

# 4. Reboot
sudo reboot
```

---

### Step 1.2: Tạo Local User `jane` và GNOME Desktop

**⭐ YÊU CẦU:** Create a local user jane and login. Use GNOME as the desktop environment.

```bash
# Đăng nhập vào root và tạo local user jane
sudo useradd -m -u 10002 -s /bin/bash jane
echo "jane:Passw0rd$" | sudo chpasswd

# Cấp quyền sudo để thuận tiện làm lab (tuỳ chọn)
sudo usermod -aG sudo jane 
```

---

### Step 1.3: Tạo Startup Script + Systemd Service

**⭐ YÊU CẦU:** Create a script /usr/local/bin/startup.sh that is automatically run through systemd at startup. Name the service loglastboot. The script should touch /last-boot.

**Đăng nhập vào janes-pc bằng user root:**

#### **Bước 1: Tạo Script**

```bash
sudo nano /usr/local/bin/startup.sh
```

**Nội dung `/usr/local/bin/startup.sh`:**
```bash
#!/bin/bash
# Startup script để touch /last-boot khi boot lên

touch /last-boot
echo "System booted at $(date)" >> /var/log/startup.log[[]]
```

```bash
# Cho phép execute
sudo chmod +x /usr/local/bin/startup.sh

# Test chạy
sudo /usr/local/bin/startup.sh
ls -la /last-boot
# Phải hiển thị file vừa tạo ✓
```

#### **Bước 2: Tạo Systemd Service**

```bash
sudo nano /etc/systemd/system/loglastboot.service
```

**Nội dung `/etc/systemd/system/loglastboot.service`:**
```ini
[Unit]
Description=Log Last Boot Time
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/startup.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service
sudo systemctl enable loglastboot.service

# Start service
sudo systemctl start loglastboot.service

# Check status
sudo systemctl status loglastboot.service
# active (exited) ✓

# Verify file được tạo
ls -la /last-boot
# Phải tồn tại ✓
```

---

### Step 1.4: OpenVPN Client Connection (Via GNOME)

**⭐ YÊU CẦU:** Setup an OpenVPN connection to fw.skill20.net, that jane can open after logging into GNOME. Use the GNOME network-manager.

#### **Bước 1: Cài OpenVPN cho GNOME**

```bash
sudo apt install -y openvpn network-manager-openvpn network-manager-openvpn-gnome
```

#### **Bước 2: Copy Client Certificates từ fw.skill20.net**

**Trên fw.skill20.net, generate certificates (nếu chưa có):**

```bash
# 1. SSH tới fw.skill20.net (với user ad) qua IP WAN
ssh ad@200.220.55.1
# Password: ad

# 2. Chuyển sang quyền root để có thể truy cập thư mục easy-rsa
sudo su -

# 3. Chuyển tới easy-rsa directory
cd /etc/openvpn/easy-rsa
./easyrsa gen-req client nopass
./easyrsa sign-req client client

# 4. Copy files ra /tmp để download
cp pki/issued/client.crt /tmp/
cp pki/private/client.key /tmp/
cp pki/ca.crt /tmp/
chmod 644 /tmp/client.* /tmp/ca.crt
exit
# Quay lại user ad, exit lần nữa để về janes-pc
exit
```

**Trên janes-pc (bằng user jane), download certificates:**

```bash
# Đăng nhập GNOME bằng user jane, mở terminal:
mkdir -p ~/.openvpn/certs
scp ad@200.220.55.1:/tmp/ca.crt ~/.openvpn/certs/
scp ad@200.220.55.1:/tmp/client.crt ~/.openvpn/certs/
scp ad@200.220.55.1:/tmp/client.key ~/.openvpn/certs/
chmod 600 ~/.openvpn/certs/*
```

#### **Bước 3: Thêm VPN vào GNOME Network Manager**

**Via GUI (GNOME - Đăng nhập bằng user jane):**

1. Click vào Network icon (top-right góc phải màn hình)
2. Chọn **"Network Settings"** (hoặc **Settings** -> **Network**)
3. Ở mục **VPN**, click **"+"** button để add VPN
4. Chọn **"OpenVPN"**
5. Cấu hình thông số:
   - **Name:** `fw.skill20.net-vpn`
   - **Gateway:** `200.220.55.1` (IP mặt ngoài của fw.skill20.net) hoặc `fw.skill20.net`
   - **Type:** Certificates (TLS)
   - **User Certificate:** browse to `~/.openvpn/certs/client.crt`
   - **CA Certificate:** browse to `~/.openvpn/certs/ca.crt`
   - **Private Key:** browse to `~/.openvpn/certs/client.key`
   - Bấm **"Advanced"** -> Check **"Use custom gateway port: 1194"** (nếu UDP port)
6. Click **"Add"** (hoặc Save)

**Kết nối VPN:**
- Click lại vào Network icon
- Bấm vào VPN `fw.skill20.net-vpn` và chọn **Connect**

✅ Khi có icon ổ khóa hiện lên góc phải → **VPN Connected!**

**Test kết nối:**
```bash
# Mở terminal trên janes-pc
ifconfig tun0
# Phải thấy IP 10.8.0.x (VPN tunnel)

ping 192.168.1.1
# Phải ping được fw.skill20.net qua tunnel ✓
```

---

### Step 1.5: Mount dữ liệu NFS từ mạng nội bộ

**⭐ YÊU CẦU:** Ensure janes-pc has access to her home directory and documents from the file server.

**Trên janes-pc (bằng user jane):**

```bash
# 1. Cài đặt nfs-common
sudo apt install -y nfs-common

# 2. Tạo thư mục mount
sudo mkdir -p /mnt/documents
sudo mkdir -p /data/home/jane

# 3. Mount thủ công qua IP của File Server (192.168.1.2)
sudo mount 192.168.1.2:/data/documents /mnt/documents
sudo mount 192.168.1.2:/data/home/jane /data/home/jane

# 4. Kiểm tra
df -h | grep 192.168.1.2
ls -la /mnt/documents
```
*(Lưu ý: Vì janes-pc kết nối qua VPN, việc tự động mount bằng `/etc/fstab` có thể gây treo máy lúc boot nếu chưa bật VPN. Do đó, hãy viết một script nhỏ hoặc chạy lệnh mount thủ công sau khi biểu tượng VPN đã hiện lên).*

---

### Step 1.6: Cài đặt Chứng chỉ CA cho Firefox

**⭐ YÊU CẦU:** Make sure that no certificate warnings are shown when browsing from janes-pc using Firefox when not connected to the VPN.

**Trên janes-pc (Giao diện GNOME):**

1. Mở trình duyệt **Firefox**.
2. Vào phần **Settings** (Cài đặt) -> Chọn tab **Privacy & Security** bên trái.
3. Kéo xuống dưới cùng tìm phần **Certificates** -> Bấm nút **View Certificates...**
4. Chuyển sang tab **Authorities**, bấm nút **Import...**
5. Tìm chọn file CA (nằm ở `~/.openvpn/certs/ca.crt`). Nếu bị ẩn, bạn gõ đường dẫn tuyệt đối `/home/jane/.openvpn/certs/ca.crt`.
6. Tích chọn ô **"Trust this CA to identify websites."** -> Bấm **OK**.

✅ Lần tới khi bạn vào `https://www.vnskill.org` (Website Public), trình duyệt sẽ hiện ổ khóa xanh an toàn thay vì báo lỗi Not Secure!

---

## II. GIAI ĐOẠN 2: PUBLIC CLOUD FIREWALL - fw.vnskill.org

> ⏱️ **Dự kiến:** 2-3 giờ  
> 🎯 **Mục tiêu:** Firewall + Nginx Reverse-Proxy + VPN Client  
> ✅ **Validation:** HTTPS reverse-proxy working, VPN tunnel up

### Step 2.1: Cài Đặt Base Services

**Trên fw.vnskill.org:**

```bash
# 1. Update
sudo apt update && sudo apt upgrade -y

# 2. Cài OpenVPN client + Nginx
sudo apt install -y openvpn nginx

# 3. Enable services
sudo systemctl enable openvpn nginx
```

---

### Step 2.2: Cấu Hình Firewall (iptables)

**Yêu Cầu:**
- ✓ Mặc định DROP tất cả traffic
- ✓ Allow public.vnskill.org traffic (10.10.10.1)
- ✓ NAT traffic từ public.vnskill.org ra ISP (200.220.55.2)

```bash
# 1. Enable IP forwarding
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# 2. Allow lo interface
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A FORWARD -i lo -j ACCEPT

# 3. Allow established connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 4. Allow SSH (admin)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Thêm rule cho phép ICMP (ping)
sudo iptables -I INPUT -p icmp -j ACCEPT

# 5. Allow HTTP/HTTPS (nginx reverse-proxy)
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# 6. Allow VPN (OpenVPN client connect tới fw.skill20.net)
sudo iptables -A INPUT -p udp --dport 1194 -j ACCEPT

# 7. Forward traffic từ public.vnskill.org (10.10.10.0/27) ra ISP
sudo iptables -A FORWARD -s 10.10.10.0/27 -o enp0s3 -j ACCEPT
sudo iptables -A FORWARD -d 10.10.10.0/27 -i enp0s3 -j ACCEPT

# 8. NAT: Masquerade traffic từ public network
sudo iptables -t nat -A POSTROUTING -s 10.10.10.0/27 -o enp0s3 -j MASQUERADE

# 9. Allow VPN tunnel traffic
sudo iptables -A FORWARD -i tun0 -j ACCEPT
sudo iptables -A FORWARD -o tun0 -j ACCEPT

# 10. Set default policies (LƯU Ý: Set policy DROP SAU CÙNG để không rớt SSH)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# 11. Save persistent
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

**Verify rules:**
```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

---

### Step 2.3: OpenVPN Client Setup (Site-to-Site tới fw.skill20.net)

> 💡 **Giải thích:** Ở Module A, bạn mới chỉ cấu hình đầu **Server** trên `fw.skill20.net`. Để một kết nối VPN được thiết lập, bắt buộc phải có đầu **Client** kết nối tới. Vì vậy, ở bước này chúng ta phải cấu hình OpenVPN Client trên `fw.vnskill.org` để nó "gọi" về Server.

**LƯU Ý:** Bạn phải sử dụng đúng chứng chỉ `fw-vnskill` đã được tạo riêng ở Module A. Nếu dùng chung `client.crt` với máy janes-pc, hệ thống sẽ không định tuyến được mạng.

```bash
# 1. Cấu hình OpenVPN client
sudo nano /etc/openvpn/client.conf
```

**Nội dung:**
```conf
client
dev tun0
proto udp
remote 200.220.55.1 1194

ca   /etc/openvpn/client/ca.crt
cert /etc/openvpn/client/fw-vnskill.crt
key  /etc/openvpn/client/fw-vnskill.key

route 192.168.1.0 255.255.255.0 10.8.0.1
route 192.168.2.0 255.255.255.128 10.8.0.1

# Fix lỗi "cipher negotiation failed" giữa các phiên bản OpenVPN
data-ciphers AES-256-GCM:AES-128-GCM:AES-256-CBC:BF-CBC
data-ciphers-fallback BF-CBC

keepalive 10 120
persist-key
persist-tun

verb 3
log /var/log/openvpn-client.log
```

```bash
# 2. Copy certificates
sudo mkdir -p /etc/openvpn/client
# (Copy 3 file ca.crt, fw-vnskill.crt, fw-vnskill.key từ fw.skill20.net sang thư mục này)

# 3. Start OpenVPN
sudo systemctl restart openvpn@client
sudo systemctl status openvpn@client
```

**Verify VPN tunnel:**
```bash
# Kiểm tra tun0 đã UP
ip addr show tun0
# Phải thấy "inet 10.8.0.x peer 10.8.0.y" ✓

sudo iptables -L FORWARD -n -v | grep tun
# Phải thấy tun0 rules ✓
```

---

### Step 2.4: Nginx Reverse-Proxy + HTTPS

**Yêu Cầu:**
- ✓ HTTPS reverse-proxy cho public.vnskill.org
- ✓ HTTP forward tới http://public.vnskill.org:80
- ✓ Self-signed certificate (no warnings)
- ✓ Accessible từ janes-pc via Firefox

#### **Bước 1: Tạo Self-Signed Certificate**

```bash
# 1. Tạo private key + certificate (valid 365 days)
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/vnskill.key \
  -out /etc/ssl/certs/vnskill.crt \
  -subj "/C=VN/ST=Hanoi/L=Hanoi/O=Vnskill/CN=*.vnskill.org"

# 2. Verify
sudo ls -la /etc/ssl/private/vnskill.key
sudo ls -la /etc/ssl/certs/vnskill.crt
```

#### **Bước 2: Cấu Hình Nginx**

```bash
sudo nano /etc/nginx/sites-available/default
```

**Thay toàn bộ nội dung:**
```nginx
# ============================================
# HTTPS Reverse-Proxy cho public.vnskill.org
# ============================================

server {
    listen 443 ssl http2;
    server_name public.vnskill.org www.vnskill.org;
    
    # SSL certificates
    ssl_certificate /etc/ssl/certs/vnskill.crt;
    ssl_certificate_key /etc/ssl/private/vnskill.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # Reverse proxy
    location / {
        proxy_pass http://10.10.10.1/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# HTTP redirect to HTTPS
server {
    listen 80;
    server_name public.vnskill.org www.vnskill.org;
    return 301 https://$server_name$request_uri;
}
```

```bash
# 3. Test nginx config
sudo nginx -t
# Phải báo: syntax is ok ✓

# 4. ⚠️ Tắt Apache2 nếu đang chiếm port 80 (Apache2 không nên chạy trên fw.vnskill.org)
sudo ss -tlnp | grep ':80'
# Nếu thấy apache2 đang chiếm port 80, chạy:
sudo systemctl stop apache2
sudo systemctl disable apache2

# 5. Restart nginx
sudo systemctl restart nginx
sudo systemctl status nginx
# active (running) ✓
```

**Test Reverse-Proxy:**
```bash
# Từ fw.vnskill.org
curl -k -H "Host: public.vnskill.org" https://127.0.0.1
# Phải trả về HTML từ public.vnskill.org ✓
```

---

### Step 2.4.1: Import Self-Signed Certificate vào Firefox (jane's PC)

**⭐ YÊU CẦU:** De Bai.md dòng 166 yêu cầu:
> *"make sure that **no certificate warnings are shown** when browsing from janes-pc using Firefox when **not connected to VPN**"*

Vì dùng self-signed certificate, Firefox sẽ warning. Cần import certificate vào Firefox Trust Store trên janes-pc.

#### **Bước 1: Copy Certificate từ fw.vnskill.org tới janes-pc**

> ⚠️ **Lưu ý:** Lệnh `scp` này phải chạy **TỪ MÁY `janes-pc`** (kéo file về), không phải từ `fw.vnskill.org`!

**Cách 1: Chạy từ janes-pc (kéo file về)**
```bash
# Chạy lệnh này trên Terminal của janes-pc (đăng nhập với jane)
# Dùng IP thay vì hostname để tránh lỗi DNS
scp root@200.220.55.2:/etc/ssl/certs/vnskill.crt ~/vnskill.crt
# Password: Passw0rd$
```

**Cách 2: Chạy từ Console fw.vnskill.org (đẩy file sang janes-pc)**
```bash
# Chạy lệnh này trên Console của fw.vnskill.org
# Đẩy file sang janes-pc (200.220.55.5)
scp /etc/ssl/certs/vnskill.crt jane@200.220.55.5:~/vnskill.crt
# Password: Passw0rd$
```

```bash
# Verify file trên janes-pc
ls -la ~/vnskill.crt
```

#### **Bước 2: Import Certificate vào Firefox**

**Via Firefox GUI (GNOME):**

1. Mở Firefox
2. Vào **Edit → Preferences (hoặc Settings)**
3. Tìm mục **"Privacy & Security"** (bên trái)
4. Scroll down tìm **"Certificates"** section
5. Click **"View Certificates"** button
6. Chọn tab **"Authorities"** (Cơ quan cấp chứng chỉ)
7. Click **"Import"** button
8. Browse tới file `~/vnskill.crt`
9. Chọn **"Trust this CA to identify websites"** ✓
10. Click **"OK"** để import

**Hoặc via Command Line:**

```bash
# Tìm Firefox profile directory
ls -la ~/.mozilla/firefox/

# Tìm profile tên (ví dụ: abc123.default-release)
PROFILE=$(ls ~/.mozilla/firefox | grep default)

# Import certificate sử dụng certutil
certutil -A -n "vnskill.org Self-Signed" -t "C,C,C" \
  -i ~/vnskill.crt \
  -d ~/.mozilla/firefox/$PROFILE/
```

#### **Bước 3: Test Certificate Import**

```bash
# 1. Mở Firefox
# 2. Truy cập https://public.vnskill.org
# 3. Không được phép warning ✓

# Hoặc test via curl
curl -v --cacert ~/vnskill.crt https://public.vnskill.org
# Output phải show: "certificate verify ok" ✓
```

✅ **Certificate Import Hoàn Thành! Jane có thể browse HTTPS mà không warning!**

---

## III. GIAI ĐOẠN 3: DNS SERVERS (ISP) - srvpv01 & srvpv02

> ⏱️ **Dự kiến:** 1-1.5 giờ  
> 🎯 **Mục tiêu:** Primary + Secondary DNS for vnskill.org  
> ✅ **Validation:** Zone transfers, DNS queries

### Step 3.1: Primary DNS Server (srvpv01.fast-provider.net - 200.220.55.3)

**Yêu Cầu:**
- ✓ Primary DNS cho vnskill.org + fast-provider.net
- ✓ Forward skill20.net requests tới file.skill20.net (192.168.1.2)
- ✓ Zone transfers tới srvpv02 (secondary)

#### **Bước 1: Cài BIND9**

```bash
sudo apt install -y bind9 bind9utils bind9-doc dnsutils

# Enable service
sudo systemctl enable named
```

#### **Bước 2: Cấu hình Forwarders (Bỏ qua - không cấu hình global forwarders)**

> ⚠️ **Quan trọng:** Không cấu hình `forwarders` trong `named.conf.options` vì nếu làm vậy ISP DNS sẽ không thể phân giải Internet. Chúng ta sẽ dùng Conditional Forwarder ở Bước 3.
> 
> **Lưu ý về Conditional Forwarder `skill20.net`:** Forwarder trỏ tới `192.168.1.2` (file.skill20.net) **chỉ hoạt động sau khi VPN Site-to-Site giữa `fw.vnskill.org` ↔ `fw.skill20.net` được thiết lập thành công**. Lúc đó traffic qua tunnel sẽ reach được dải `192.168.1.0/24`. Nếu chưa có VPN, kết quả dig sẽ là SERVFAIL – đây là hành vi bình thường.

#### **Bước 3: Khai Báo Zones**

```bash
sudo nano /etc/bind/named.conf.local
```

**Nội dung:**
```conf
# ============================================
# Conditional Forwarder for skill20.net
# ============================================
zone "skill20.net" {
    type forward;
    forwarders { 192.168.1.2; };
    forward only;
};

# ============================================
# Primary Zone for vnskill.org
# ============================================
zone "vnskill.org" {
    type master;
    file "/etc/bind/db.vnskill.org";
    allow-transfer { 200.220.55.4; };  // Allow transfer to srvpv02
};

# ============================================
# Primary Zone for fast-provider.net
# ============================================
zone "fast-provider.net" {
    type master;
    file "/etc/bind/db.fast-provider.net";
    allow-transfer { 200.220.55.4; };
};

# ============================================
# Reverse Zone for ISP (200.220.55.0/28)
# ============================================
zone "55.220.200.in-addr.arpa" {
    type master;
    file "/etc/bind/db.200.220.55";
    allow-transfer { 200.220.55.4; };
};

# ============================================
# Reverse Zone for PUBLIC CLOUD (10.10.10.0/27)
# ============================================
zone "10.10.10.in-addr.arpa" {
    type master;
    file "/etc/bind/db.10.10.10";
    allow-transfer { 200.220.55.4; };
};
```

#### **Bước 4: Tạo Zone Files**

```bash
# Copy template
sudo cp /etc/bind/db.local /etc/bind/db.vnskill.org
sudo cp /etc/bind/db.local /etc/bind/db.fast-provider.net
sudo cp /etc/bind/db.127 /etc/bind/db.200.220.55
sudo cp /etc/bind/db.127 /etc/bind/db.10.10.10

# Edit vnskill.org zone
sudo nano /etc/bind/db.vnskill.org
```

**Nội dung `/etc/bind/db.vnskill.org`:**
```dns
$TTL 604800
@       IN      SOA     srvpv01.fast-provider.net. admin.fast-provider.net. (
                        2026050601 ; Serial
                        604800     ; Refresh (10 days)
                        86400      ; Retry (1 day)
                        2419200    ; Expire (4 weeks)
                        604800 )   ; Minimum TTL

        IN      NS      srvpv01.fast-provider.net.
        IN      NS      srvpv02.fast-provider.net.

; A Records
; ⚠️ QUAN TRỌNG: Phải trỏ về 200.220.55.2 (Nginx/fw.vnskill.org)
; KHÔNG trỏ về 10.10.10.1 (IP internal) → sẽ bypass Nginx!
fw      IN      A       200.220.55.2
public  IN      A       200.220.55.2
www     IN      A       200.220.55.2

; Aliases
@       IN      A       200.220.55.2
```

```bash
# Edit fast-provider.net zone
sudo nano /etc/bind/db.fast-provider.net
```

**Nội dung `/etc/bind/db.fast-provider.net`:**
```dns
$TTL 604800
@       IN      SOA     srvpv01.fast-provider.net. admin.fast-provider.net. (
                        2026050601 ; Serial
                        604800
                        86400
                        2419200
                        604800 )

        IN      NS      srvpv01.fast-provider.net.
        IN      NS      srvpv02.fast-provider.net.

; A Records for ISP servers
srvpv01 IN      A       200.220.55.3
srvpv02 IN      A       200.220.55.4
janes-pc IN     A       200.220.55.5
fw      IN      A       200.220.55.2
```

```bash
# Edit reverse zone ISP
sudo nano /etc/bind/db.200.220.55
```

**Nội dung `/etc/bind/db.200.220.55` (Reverse 200.220.55.0/28):**
```dns
$TTL 604800
@       IN      SOA     srvpv01.fast-provider.net. admin.fast-provider.net. (
                        2026050601
                        604800
                        86400
                        2419200
                        604800 )

        IN      NS      srvpv01.fast-provider.net.
        IN      NS      srvpv02.fast-provider.net.

; PTR Records (octet cuối của 200.220.55.x)
1       IN      PTR     fw.skill20.net.
2       IN      PTR     fw.vnskill.org.
3       IN      PTR     srvpv01.fast-provider.net.
4       IN      PTR     srvpv02.fast-provider.net.
5       IN      PTR     janes-pc.fast-provider.net.
```

```bash
# Edit reverse zone PUBLIC CLOUD
sudo nano /etc/bind/db.10.10.10
```

**Nội dung `/etc/bind/db.10.10.10` (Reverse 10.10.10.0/27):**
```dns
$TTL 604800
@       IN      SOA     srvpv01.fast-provider.net. admin.fast-provider.net. (
                        2026050601
                        604800
                        86400
                        2419200
                        604800 )

        IN      NS      srvpv01.fast-provider.net.
        IN      NS      srvpv02.fast-provider.net.

; PTR Records (octet cuối của 10.10.10.x)
1       IN      PTR     public.vnskill.org.
30      IN      PTR     fw.vnskill.org.
```

#### **Bước 5: Verify & Start Service**

```bash
# Check syntax
sudo named-checkconf
sudo named-checkzone vnskill.org /etc/bind/db.vnskill.org
sudo named-checkzone fast-provider.net /etc/bind/db.fast-provider.net
sudo named-checkzone 55.220.200.in-addr.arpa /etc/bind/db.200.220.55
sudo named-checkzone 10.10.10.in-addr.arpa /etc/bind/db.10.10.10
# Tất cả phải báo OK ✓

# Start BIND9
sudo systemctl restart named
sudo systemctl status named
# active (running) ✓
```

**Test queries:**
```bash
# Forward lookup
dig @127.0.0.1 public.vnskill.org
# Phải trả về 10.10.10.1 ✓

dig @127.0.0.1 srvpv01.fast-provider.net
# Phải trả về 200.220.55.3 ✓

# Reverse lookup ISP
dig @127.0.0.1 -x 200.220.55.3
# Phải trả về srvpv01.fast-provider.net ✓

# Reverse lookup PUBLIC CLOUD
dig @127.0.0.1 -x 10.10.10.30
# Phải trả về fw.vnskill.org ✓

dig @127.0.0.1 -x 10.10.10.1
# Phải trả về public.vnskill.org ✓

# Forwarding test (chỉ hoạt động sau khi VPN Site-to-Site up)
dig @127.0.0.1 file.skill20.net
# Phải trả về 192.168.1.2 ✓ (cần VPN tunnel active)
```

---

### Step 3.2: Secondary DNS Server (srvpv02.fast-provider.net - 200.220.55.4)

**Yêu Cầu:**
- ✓ Secondary DNS cho vnskill.org + fast-provider.net
- ✓ Auto-sync zone transfers từ srvpv01

#### **Bước 1: Cài BIND9**

```bash
sudo apt install -y bind9 bind9utils bind9-doc dnsutils
sudo systemctl enable named
```

#### **Bước 2: Cấu hình `named.conf.options`**

```bash
sudo tee /etc/bind/named.conf.options << 'EOF'
options {
    directory "/var/cache/bind";

    // KHÔNG đặt global forwarders - skill20.net đã có zone-level forwarder riêng
    dnssec-validation no;
    listen-on-v6 { none; };
};
EOF
```

> ⚠️ **Bắt buộc phải gõ rõ `dnssec-validation no;`** (không comment out). Nếu thiếu, BIND dùng compiled default = `auto` → `broken trust chain` → **SERVFAIL cho mọi query forward**.

#### **Bước 3: Khai Báo Zones (Secondary)**

```bash
sudo nano /etc/bind/named.conf.local
```

**Nội dung:**
```conf
# ============================================
# Conditional Forwarder for skill20.net
# ============================================
zone "skill20.net" {
    type forward;
    forwarders { 192.168.1.2; };
    forward only;
};

# ============================================
# Secondary Zone for vnskill.org
# ============================================
zone "vnskill.org" {
    type slave;
    file "/var/cache/bind/db.vnskill.org";
    masters { 200.220.55.3; };  // Transfer from srvpv01
};

# ============================================
# Secondary Zone for fast-provider.net
# ============================================
zone "fast-provider.net" {
    type slave;
    file "/var/cache/bind/db.fast-provider.net";
    masters { 200.220.55.3; };
};

# ============================================
# Secondary Reverse Zone
# ============================================
zone "55.220.200.in-addr.arpa" {
    type slave;
    file "/var/cache/bind/db.200.220.55";
    masters { 200.220.55.3; };
};

# ============================================
# Secondary Reverse Zone for PUBLIC CLOUD (10.10.10.0/27)
# ============================================
zone "10.10.10.in-addr.arpa" {
    type slave;
    file "/var/cache/bind/db.10.10.10";
    masters { 200.220.55.3; };
};
```

#### **Bước 4: Verify & Start Service**

```bash
# Check syntax
sudo named-checkconf

# Create cache directory
sudo mkdir -p /var/cache/bind
sudo chown bind:bind /var/cache/bind

# Start BIND9
sudo systemctl restart named
sudo systemctl status named
# active (running) ✓

# Wait for zone transfer (30 seconds)
sleep 30

# Verify zone files were transferred
ls -la /var/cache/bind/
# Phải thấy: db.vnskill.org, db.fast-provider.net, db.200.220.55, db.10.10.10 ✓
```

**Test queries:**
```bash
# Query secondary DNS
dig @200.220.55.4 public.vnskill.org
# Phải trả về 10.10.10.1 ✓

dig @200.220.55.4 srvpv02.fast-provider.net
# Phải trả về 200.220.55.4 ✓

dig @200.220.55.4 -x 10.10.10.30
# Phải trả về fw.vnskill.org ✓

dig @200.220.55.4 -x 10.10.10.1
# Phải trả về public.vnskill.org ✓

# Check zone transfer status
sudo journalctl -u named -n 20 --no-pager | grep -i "transfer\|success"
# Phải thấy Transfer status: success cho mỗi zone ✓
```

**Test Zone Transfer từ Primary:**

```bash
# Trên srvpv01
sudo rndc reload

# Trên srvpv02, check receive
sudo journalctl -u named -n 5
# Phải thấy zone transfer success ✓
```

---

### Step 3.3: End-to-End DNS Test (từ janes-pc)

> 🎯 **Mục tiêu:** Verify toàn bộ hệ thống DNS từ góc nhìn người dùng cuối

#### **Điều kiện trước khi test:**
- janes-pc phải được set DNS = `200.220.55.3` (srvpv01)
- OpenVPN server trên `fw.skill20.net` nên có dòng `push "dhcp-option DNS 200.220.55.3"` để tự động set DNS khi VPN kết nối

#### **Test 1: Khi CHƯA kết nối VPN**
```bash
# Trên janes-pc - test DNS cơ bản từ "internet"
nslookup public.vnskill.org 200.220.55.3       # → 10.10.10.1 ✓
nslookup fw.vnskill.org 200.220.55.3           # → 10.10.10.30 ✓
nslookup srvpv01.fast-provider.net 200.220.55.3 # → 200.220.55.3 ✓

# Hoặc dùng dig
dig @200.220.55.3 public.vnskill.org +short    # → 10.10.10.1 ✓
```

#### **Test 2: Khi ĐÃ kết nối VPN**
```bash
# DNS nội bộ qua conditional forwarder
nslookup file.skill20.net 200.220.55.3   # → 192.168.1.2 ✓
nslookup fw.skill20.net 200.220.55.3     # → 192.168.1.1 ✓

# Test resolve + reachability
ping -c 3 public.vnskill.org             # → resolve + ping ✓

# Test HTTPS (yêu cầu đề bài)
curl -sk https://public.vnskill.org | head -5
# Hoặc mở Firefox: https://public.vnskill.org (không warning certificate ✓)
```

#### **Full System DNS Test Script** (chạy từ bất kỳ máy nào trong dải 200.220.55.x):
```bash
echo "=== PRIMARY DNS (srvpv01) ==="
dig @200.220.55.3 public.vnskill.org        +short  # → 10.10.10.1
dig @200.220.55.3 fw.vnskill.org            +short  # → 10.10.10.30
dig @200.220.55.3 srvpv01.fast-provider.net +short  # → 200.220.55.3
dig @200.220.55.3 srvpv02.fast-provider.net +short  # → 200.220.55.4
dig @200.220.55.3 -x 10.10.10.1   +short           # → public.vnskill.org.
dig @200.220.55.3 -x 10.10.10.30  +short           # → fw.vnskill.org.
dig @200.220.55.3 -x 200.220.55.3 +short           # → srvpv01.fast-provider.net.
dig @200.220.55.3 file.skill20.net +short           # → 192.168.1.2 (forwarder)
dig @200.220.55.3 fw.skill20.net   +short           # → 192.168.1.1 (forwarder)

echo "=== SECONDARY DNS (srvpv02) ==="
dig @200.220.55.4 public.vnskill.org        +short  # → 10.10.10.1
dig @200.220.55.4 srvpv02.fast-provider.net +short  # → 200.220.55.4
dig @200.220.55.4 -x 10.10.10.30  +short           # → fw.vnskill.org.
dig @200.220.55.4 -x 200.220.55.4 +short           # → srvpv02.fast-provider.net.
dig @200.220.55.4 file.skill20.net +short           # → 192.168.1.2 (forwarder)
```

---


## IV. GIAI ĐOẠN 4: PRIVATE SERVER - DATABASE IMPORT - private.skill20.net

> ⏱️ **Dự kiến:** 30 phút  
> 🎯 **Mục tiêu:** Import MySQL database skill20 từ backup  
> ✅ **Validation:** Database imported, tables verified

### Step 4.1: MySQL Database Import (skill20-backup.sql)

> 💡 **Database `skill20` được dùng để làm gì?**
> - Lưu **nội dung trang web** cho `intranet.skill20.net` (Apache2 web server trên private.skill20.net)
> - Lưu **thông tin user** văn phòng (profile, email, role...)
> - **Authentication** vẫn qua LDAP (file.skill20.net), còn MySQL lưu data của ứng dụng intranet

**Yêu Cầu từ De Bai:**
- ✓ Import database `skill20` từ `/root/skill20-backup.sql`
- ✓ Verify data imported successfully

#### **Bước 1: Tạo file backup trên private.skill20.net**

> ℹ️ Trong thi thật, file này được ban tổ chức cung cấp sẵn trên máy host. Trong lab tự dựng, tạo thủ công:

```bash
sudo tee /root/skill20-backup.sql << 'EOF'
-- ============================================
-- skill20 database backup
-- Dùng cho: intranet.skill20.net (Apache2)
-- ============================================
CREATE DATABASE IF NOT EXISTS skill20;
USE skill20;

-- Bảng users: thông tin nhân viên văn phòng
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100),
    role VARCHAR(20) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (username, email, role) VALUES
    ('adam',      'adam@skill20.net',      'admin'),
    ('jane',      'jane@skill20.net',      'user'),
    ('webmaster', 'webmaster@skill20.net', 'webmaster'),
    ('client1',   'client1@skill20.net',   'user'),
    ('alice',     'alice@skill20.net',     'user'),
    ('bob',       'bob@skill20.net',       'user');

-- Bảng pages: nội dung trang intranet
CREATE TABLE IF NOT EXISTS pages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200),
    content TEXT,
    author VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO pages (title, content, author) VALUES
    ('Home',      'Welcome to intranet.skill20.net - Internal Portal', 'admin'),
    ('About',     'Internal company portal for skill20 employees',     'admin'),
    ('News',      'Company news and announcements',                    'webmaster'),
    ('Resources', 'Internal resources and documents',                  'webmaster');
EOF
```

#### **Bước 2: Import Database**

```bash
# 1. Verify MySQL running
sudo systemctl status mysql | grep Active
# active (running) ✓

# 2. Import (PHẢI dùng sudo sh -c - shell redirect chạy trước sudo)
sudo sh -c "mysql -u root -p'Passw0rd\$' < /root/skill20-backup.sql"

# 3. Verify import
sudo mysql -u root -p'Passw0rd$' -e "SHOW DATABASES;"
# Phải thấy "skill20" ✓

# 4. Check tables và data
sudo mysql -u root -p'Passw0rd$' -e "USE skill20; SHOW TABLES; SELECT * FROM users;"
# Phải thấy: users (6 rows), pages (4 rows) ✓
```

> ⚠️ **Lỗi hay gặp 1:** `mysql < file.sql` (không có sudo) → `ERROR 1698 Access denied`
> → Trên Ubuntu, MySQL root bắt buộc phải dùng `sudo`

> ⚠️ **Lỗi hay gặp 2:** `sudo mysql < /root/skill20-backup.sql` → `Permission denied`
> → Shell mở file **trước** khi sudo có hiệu lực. Phải dùng: `sudo sh -c "mysql ... < /root/file.sql"`

> ⚠️ **Nếu chạy import 2 lần** sẽ bị duplicate. Xóa và reset:
> ```bash
> sudo mysql -u root -p'Passw0rd$' -e "DROP DATABASE skill20;"
> sudo sh -c "mysql -u root -p'Passw0rd\$' < /root/skill20-backup.sql"
> ```

**✅ Database Import Hoàn Thành!**

---


## V. GIAI ĐOẠN 5: PUBLIC WEB SERVER - public.vnskill.org

> ⏱️ **Dự kiến:** 3-4 giờ  
> 🎯 **Mục tiêu:** Apache2 + SAMBA + ProFTPD + Fail2Ban  
> ✅ **Validation:** Web access, FTP upload, SAMBA mount

### Step 5.1: Apache2 Web Server

Trên public.vnskill.org:

```bash
# 1. Cài Apache2
sudo apt install -y apache2

# 2. Enable modules
sudo a2enmod dir
sudo a2enmod autoindex
sudo a2enmod headers

# 3. Tạo thư mục
sudo mkdir -p /var/www
sudo mkdir -p /data/public-files

# 4. Chuyên quyền
sudo chown -R www-data:www-data /var/www
sudo chown -R www-data:www-data /data/public-files
sudo chmod 755 /var/www
sudo chmod 755 /data/public-files
```

#### **Cấu hình public.vnskill.org (directory listing)**

```bash
sudo nano /etc/apache2/sites-available/public-vnskill.conf
```

**Nội dung:**
```apache
<VirtualHost *:80>
    ServerName public.vnskill.org
    DocumentRoot /data/public-files

    <Directory /data/public-files>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
        
        # Directory listing
        IndexOptions Charset=UTF-8 NameWidth=* FancyIndexing
    </Directory>

    # Security: Hide server info
    Header always unset X-Powered-By
    Header always unset Server
    Header always edit Set-Cookie ^(.*)$ "$1;HttpOnly;Secure"
</VirtualHost>
```

#### **Cấu hình www.vnskill.org (document root /var/www)**

```bash
sudo nano /etc/apache2/sites-available/www-vnskill.conf
```

**Nội dung:**
```apache
<VirtualHost *:80>
    ServerName www.vnskill.org
    DocumentRoot /var/www

    <Directory /var/www>
        Options FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    # Security headers
    Header always unset X-Powered-By
    Header always unset Server
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
</VirtualHost>
```

```bash
# 5. Cấu hình bảo mật Apache toàn cục (ẩn version theo đề bài)
sudo sed -i 's/^ServerTokens OS/ServerTokens Prod/' /etc/apache2/conf-available/security.conf
sudo sed -i 's/^ServerSignature On/ServerSignature Off/' /etc/apache2/conf-available/security.conf

# 6. Enable sites
sudo a2ensite public-vnskill.conf
sudo a2ensite www-vnskill.conf

# 7. Disable default
sudo a2dissite 000-default.conf

# 8. Test config
sudo apache2ctl configtest
# Syntax OK ✓

# 9. Restart
sudo systemctl restart apache2
sudo systemctl enable apache2
```

---

### Step 5.2: SAMBA Mount từ file.skill20.net

**Yêu Cầu:** Mount `/data/public-files` từ file.skill20.net sang public.vnskill.org qua VPN tunnel

#### **Bước 0 (Tiên Quyết): Cấu hình MASQUERADE trên fw.vnskill.org**

> ⚠️ **Bắt buộc trước khi mount!** public.vnskill.org (10.10.10.1) cần đi qua fw để vào VPN tunnel. fw phải có rule MASQUERADE riêng cho tun0 — rule MASQUERADE mặc định chỉ áp dụng cho enp0s3 (ra ISP), không áp dụng cho tun0 (VPN).

Thực hiện **trên fw.vnskill.org**:
```bash
# Kiểm tra rule hiện tại (thường chỉ thấy enp0s3, thiếu tun0)
sudo iptables -t nat -L POSTROUTING -n -v

# Thêm MASQUERADE cho traffic từ NET-PUBLIC ra tun0
sudo iptables -t nat -A POSTROUTING -s 10.10.10.0/27 -o tun0 -j MASQUERADE

# Lưu vĩnh viễn
sudo netfilter-persistent save

# Verify: phải thấy 2 rules (enp0s3 VÀ tun0)
sudo iptables -t nat -L POSTROUTING -n -v
```

Sau đó **test từ public.vnskill.org** (ping phải thành công):
```bash
ping -c 3 192.168.1.2
```

---

#### **Bước 1: Cài SAMBA client (trên public.vnskill.org)**

```bash
sudo apt install -y smbclient cifs-utils
```

#### **Bước 2: Tạo mount point**

```bash
sudo mkdir -p /data/public-files
sudo chown www-data:www-data /data/public-files
sudo chmod 755 /data/public-files
```

#### **Bước 3: Cấu hình SAMBA mount trong /etc/fstab**

```bash
sudo nano /etc/fstab
```

**Thêm vào cuối (phải là 1 dòng duy nhất, không xuống dòng):**
```
//192.168.1.2/public-files /data/public-files cifs guest,uid=33,gid=33,file_mode=0755,dir_mode=0755,_netdev,nofail 0 0
```

> ⚠️ **Lỗi hay gặp:** Tài liệu gốc có backslash `\` xuống dòng — cú pháp này **không hợp lệ trong fstab**! fstab yêu cầu mỗi entry nằm trên **1 dòng duy nhất**. Nếu dùng backslash sẽ bị `mount error(22): Invalid argument`.

> ℹ️ **Giải thích options:**
> - `guest` → anonymous access (không cần password)
> - `uid=33,gid=33` → chạy dưới user www-data
> - `_netdev` → chờ network khởi động trước khi mount
> - `nofail` → không crash boot nếu VPN chưa kết nối

#### **Bước 4: Mount và Verify**

```bash
# Mount
sudo mount -a

# Verify
df -h | grep public-files
# Phải thấy SAMBA mount ✓

ls -la /data/public-files/
# Phải thấy files từ file.skill20.net ✓
```

---

### Step 5.3: ProFTPD với SSL/TLS + Fail2Ban

#### **Bước 1: Cài ProFTPD**

```bash
sudo apt install -y proftpd-basic proftpd-mod-crypto fail2ban
```

#### **Bước 2: Tạo SSL Certificate**

```bash
# Tạo self-signed cert cho FTP
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/proftpd.key \
  -out /etc/ssl/certs/proftpd.crt \
  -subj "/C=VN/ST=Hanoi/O=Vnskill/CN=public.vnskill.org"

# Set permissions
sudo chmod 600 /etc/ssl/private/proftpd.key
sudo chmod 644 /etc/ssl/certs/proftpd.crt
```

#### **Bước 3: Tạo FTP User webmaster**

```bash
# 1. Tạo user
sudo useradd -d /var/www -s /usr/sbin/nologin webmaster
echo "webmaster:Passw0rd$" | sudo chpasswd

# 2. Chỉnh quyền home
sudo chown webmaster:www-data /var/www
sudo chmod 750 /var/www
```

#### **Bước 4: Cấu hình ProFTPD**

```bash
sudo nano /etc/proftpd/proftpd.conf
```

**Thay toàn bộ hoặc thêm vào cuối:**
```conf
# ============================================
# ProFTPD Configuration for public.vnskill.org
# ============================================

ServerName          "public.vnskill.org FTP"
ServerType          standalone
Port                21
PassivePorts        30000 35000

# ============================================
# SSL/TLS Configuration (Explicit)
# ============================================

<IfModule mod_tls.c>
    TLSEngine           on
    TLSRequired         on
    TLSRSACertificateFile /etc/ssl/certs/proftpd.crt
    TLSRSACertificateKeyFile /etc/ssl/private/proftpd.key
    TLSProtocol         TLSv1.2 TLSv1.3
    TLSMode             EXPLICIT
</IfModule>

# ============================================
# User Configuration
# ============================================

# Khóa user trong thư mục home
DefaultRoot         ~ webmaster

# Cho phép user có shell nologin đăng nhập
RequireValidShell   off

# Cấp quyền ghi đè (Upload) và đổi owner sang www-data
<Directory /var/www>
    UserOwner       www-data
    GroupOwner      www-data
    Umask           022
    AllowOverwrite  on
    <Limit ALL>
        AllowAll
    </Limit>
</Directory>

# ============================================
# Logging & Security
# ============================================

TransferLog /var/log/proftpd/xferlog.legacy
ExtendedLog /var/log/proftpd/access.log ALL
SystemLog   /var/log/proftpd/proftpd.log

MaxLoginAttempts    3
```

```bash
# 5. Test config
sudo proftpd -t

# 6. Start service
sudo systemctl restart proftpd
sudo systemctl enable proftpd
sudo systemctl status proftpd
# active (running) ✓
```

#### **Bước 5: Cấu hình Fail2Ban để block FTP brute-force**

```bash
sudo nano /etc/fail2ban/jail.local
```

**Thêm:**
```ini
[proftpd-aggressive]
enabled = true
port = ftp,ftp-data
filter = proftpd
logpath = /var/log/proftpd/proftpd.log
maxretry = 3
findtime = 600
bantime = 60
action = iptables-multiport[name=ProFTPD, port="ftp,ftp-data"]
         sendmail-whois[name=ProFTPD, dest=root@localhost]
```

```bash
# Restart fail2ban
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban
sudo systemctl status fail2ban
# active (running) ✓

# Verify filter
sudo fail2ban-client status proftpd-aggressive
```

**Test Fail2Ban — Hướng dẫn đầy đủ:**

> 🎯 **Test từ máy nào?** Phải test từ máy KHÁC (fw.vnskill.org hoặc janes-pc), không test từ localhost vì fail2ban không block chính mình.

**Trên fw.vnskill.org (200.220.55.2) — đóng vai client:**
```bash
# Cài ftp client nếu chưa có
sudo apt install -y ftp

# Thử login sai 3 lần liên tiếp (dùng password sai)
ftp 10.10.10.1
# Name: webmaster
# Password: wrongpass   ← nhập sai
# Login incorrect → thử lại
# Password: wrongpass   ← nhập sai lần 2
# Login incorrect → thử lại
# Password: wrongpass   ← nhập sai lần 3
# Login failed → bị disconnect
```

**Trên public.vnskill.org — theo dõi ban:**
```bash
# Mở terminal thứ 2, xem log realtime
sudo tail -f /var/log/proftpd/proftpd.log

# Sau 3 lần fail, kiểm tra bị ban chưa
sudo fail2ban-client status proftpd-aggressive
# Phải thấy:
# |- Currently banned: 1
# `- Banned IP list: 200.220.55.2  ✓

# Kiểm tra iptables block rule
sudo iptables -L -n | grep -i "fail2ban\|DROP"
# Phải thấy rule DROP cho IP bị ban ✓
```

**Verify bị block từ fw.vnskill.org:**
```bash
# Thử connect lại (lần 4)
ftp 10.10.10.1
# Phải thấy: Connection refused HOẶC timeout ✓ (bị ban 60 giây)
```

**Unban thủ công (sau khi test xong):**
```bash
# Trên public.vnskill.org
sudo fail2ban-client set proftpd-aggressive unbanip 200.220.55.2
```

---

### Step 5.4: Test FTP Upload và Kiểm tra File Ownership

> 🎯 **Mục tiêu:** webmaster upload file qua FTP → file phải thuộc sở hữu `www-data:www-data`

**Test từ fw.vnskill.org (đóng vai client):**

```bash
# Cài lftp (FTP client hỗ trợ TLS tốt hơn ftp thông thường)
sudo apt install -y lftp

# Kết nối FTP với TLS (FTPS Explicit)
lftp -u webmaster,Passw0rd$ ftp://10.10.10.1
# Hoặc:
lftp ftp://10.10.10.1
# login webmaster Passw0rd$
```

**Trong lftp session:**
```bash
# Bật TLS
set ftp:ssl-force true
set ssl:verify-certificate false   # Self-signed cert

# Xem thư mục (phải thấy /var/www)
ls

# Upload file test
echo "Test file from webmaster" > /tmp/test_ownership.txt
put /tmp/test_ownership.txt

# Verify upload thành công
ls -la
# Phải thấy test_ownership.txt ✓

# Thoát
quit
```

**Trên public.vnskill.org — kiểm tra ownership:**
```bash
ls -la /var/www/test_ownership.txt
# Phải show: -rw-r--r-- 1 www-data www-data ... test_ownership.txt ✓
# (UserOwner www-data trong ProFTPD config tự động đổi owner)

# Cleanup
sudo rm /var/www/test_ownership.txt
```

> ⚠️ **Nếu dùng `ftp` thông thường thay vì `lftp`:** TLS required nên kết nối sẽ bị reject vì `ftp` cơ bản không hỗ trợ TLS. Phải dùng `lftp`, `FileZilla`, hoặc `curl` với flag `--ftp-ssl`.

**Hoặc test bằng curl:**
```bash
# Upload file qua FTPS
curl -v --ftp-ssl --insecure \
  -u "webmaster:Passw0rd\$" \
  -T /tmp/test_ownership.txt \
  ftp://10.10.10.1/test_ownership.txt
# Phải thấy: 226 Transfer complete ✓
```

---

## 🧪 TESTING & VALIDATION

### Test 1: GNOME Desktop + Startup Script (janes-pc)

```bash
# 1. Reboot janes-pc
sudo reboot

# 2. Sau khi boot, kiểm tra
cat /last-boot
# Phải show: System booted at <timestamp> ✓

# 3. Check service
sudo systemctl status loglastboot.service
# active (exited) ✓
```

### Test 2: OpenVPN Tunnel (janes-pc → fw.skill20.net)

```bash
# Connect VPN từ janes-pc
sudo openvpn --config ~/.openvpn/client.conf &

# Wait 5 seconds, then check
ifconfig tun0
# IP: 10.8.0.x ✓

ping 192.168.1.1
# Ping fw.skill20.net qua tunnel ✓

ping 192.168.1.50
# Ping client1.skill20.net ✓
```

### Test 3: Nginx Reverse-Proxy (fw.vnskill.org)

```bash
# Test HTTPS reverse-proxy
curl -k https://fw.vnskill.org
# Phải forward tới public.vnskill.org ✓

# Test từ janes-pc Firefox:
# https://public.vnskill.org (via reverse-proxy)
# Phải show web page + HTTPS ✓
```

### Test 4: Apache2 Directory Listing (public.vnskill.org)

```bash
# Test public.vnskill.org trên fw.vnskill.org
curl http://public.vnskill.org
# Phải show directory listing ✓

# Test www.vnskill.org
curl http://www.vnskill.org
# Phải show /var/www content ✓
```

### Test 5: ProFTPD + TLS (public.vnskill.org)

```bash
# Từ any client
ftp public.vnskill.org
# Login: webmaster
# Password: Passw0rd$

# Upload file
put /tmp/testfile.txt

# Check ownership
ls -la /var/www/testfile.txt
# Owner: www-data www-data ✓
```

### Test 6: SAMBA Mount

```bash
# Trên public.vnskill.org
ls -la /data/public-files/
# Phải thấy files từ file.skill20.net ✓

# Verify web access
curl http://public.vnskill.org/
# Directory listing phải show SAMBA files ✓
```

### Test 7: Fail2Ban Block

```bash
# Thử login FTP sai 3 lần từ another host
ftp public.vnskill.org
# Login wrong 3 times → lần 4 sẽ bị reject

# Check ban status
sudo fail2ban-client status proftpd-aggressive
# Phải show IP bị ban ✓

# Wait 60 seconds, try again
# Phải unblock ✓
```

---

## 📋 VALIDATION CHECKLIST

| Thành Phần | Status | Note |
|-----------|--------|------|
| **janes-pc** |  |  |
| - GNOME Desktop | ⏳ Test | Chạy `startx` |
| - User jane login | ⏳ Test | Password: Passw0rd$ |
| - Startup script | ⏳ Test | Check `/last-boot` |
| - OpenVPN client | ⏳ Test | `ifconfig tun0` |
| **fw.vnskill.org** |  |  |
| - Firewall rules | ⏳ Test | `sudo iptables -L` |
| - OpenVPN tunnel | ⏳ Test | Check tun0 active |
| - Nginx reverse-proxy | ⏳ Test | `curl -k https://...` |
| **public.vnskill.org** |  |  |
| - Apache2 web server | ⏳ Test | `curl http://...` |
| - SAMBA mount | ⏳ Test | `df -h` show mount |
| - ProFTPD + SSL/TLS | ⏳ Test | `ftp public.vnskill.org` |
| - Fail2Ban protection | ⏳ Test | 3 failed login = ban |
| - www-data ownership | ⏳ Test | Upload & verify owner |

---

## 🐛 DEBUG GUIDE

### Nginx không forward requests

```bash
# Check nginx logs
sudo tail -f /var/log/nginx/error.log

# Verify backend
curl http://public.vnskill.org:80
# Nếu error, check public.vnskill.org Apache running
```

### OpenVPN tunnel không up

```bash
# Check connection
sudo systemctl status openvpn@client

# View logs
sudo journalctl -u openvpn@client -n 20

# Test DNS resolution
nslookup fw.skill20.net
```

### ProFTPD file ownership sai

```bash
# Check ProFTPD config
sudo proftpd -t

# Verify user/group
id webmaster
# gid phải là www-data

# Manually fix
sudo chown www-data:www-data /var/www/*
```

### Fail2Ban không ban

```bash
# Check status
sudo fail2ban-client status proftpd-aggressive

# View logs
sudo tail -f /var/log/fail2ban.log

# Manual ban for testing
sudo fail2ban-client set proftpd-aggressive banip 10.0.0.1
```

---

**✅ Module B hoàn thành!** 🎉

Bây giờ hệ thống của bạn sẽ có:
- ✅ Public web services (Apache2 + www.vnskill.org)
- ✅ Secure FTP server (ProFTPD + SSL/TLS)
- ✅ Reverse-proxy HTTPS (Nginx)
- ✅ Remote access (OpenVPN tunnels)
- ✅ Home network (janes-pc GNOME)
- ✅ Brute-force protection (Fail2Ban)

Tất cả dữ liệu được xác thực + bảo vệ! 🔐
