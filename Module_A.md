
# 📚 MODULE A: HƯỚNG DẪN TRIỂN KHAI CHI TIẾT

> **📖 Dựa trên:** De Bai.md (đề bài chính thức) + QTLinux.md (setup mạng)  
> **🎯 Mục tiêu:** Đạt điểm tuyệt đối bằng cách thực hiện 100% yêu cầu  
> **⏱️ Thời gian dự kiến:** 20-25 giờ triển khai

---

## 📋 MỤC LỤC

- [I. Tổng Quan](#i-tổng-quan-module-a)
- [II. Giai Đoạn 1: Tường Lửa](#ii-giai-đoạn-1-tường-lửa-chính--fwskill20net)
- [III. Giai Đoạn 2: File Server](#iii-giai-đoạn-2-file-server--fileskill20net)
- [IV. Giai Đoạn 3: Private Server](#iv-giai-đoạn-3-private-server--privateskill20net)
- [V. Giai Đoạn 4: Client Desktop](#v-giai-đoạn-4-client-desktop--client1skill20net)
- [VI. Giai Đoạn 5: VPN Site-to-Site](#vi-giai-đoạn-5-vpn-site-to-site)
- [VII. Validation & Testing](#vii-validation-checklist)
- [VIII. Debug Guide](#viii-debug-guide---hướng-dẫn-tìm-lỗi-chi-tiết)

---

## I. TỔNG QUAN MODULE A

### 📊 Yêu cầu chính
Module A yêu cầu triển khai **OFFICE NETWORK + PRIVATE CLOUD** với các dịch vụ:

| 🖥️ Server              | 📋 Yêu cầu                                                   |
| ----------------------- | ------------------------------------------------------------ |
| **fw.skill20.net**      | OpenVPN Site-to-Site (server), DHCP, Iptables, IP Forwarding |
| **file.skill20.net**    | LDAP, RAID5+LVM, SAMBA, NFS, DNS                             |
| **private.skill20.net** | MySQL, Apache2+LDAP auth, Icinga2, SSH Chroot (webmaster)    |
| **client1.skill20.net** | GNOME Desktop, LDAP client auth, NFS mount                   |

### 👥 Người dùng LDAP

| Username | Password | Email | Home Directory |
|----------|----------|-------|----------------|
| **adam** | `Passw0rd$` | adam@skill20.net | /data/home/adam |
| **jane** | `Passw0rd$` | jane@Vnskill.org | /data/home/jane |

### 🌐 Mạng & Subnet

| Network | CIDR | Domain | Notes |
|---------|------|--------|-------|
| OFFICE | 192.168.1.0/24 | skill20.net | Gateway: 192.168.1.1 |
| PRIVATE CLOUD | 192.168.2.0/25 | skill20.net | Gateway: 192.168.2.1 |
| PUBLIC CLOUD | 10.10.10.0/27 | vnskill.org | Ngoài module A |
| ISP | 200.220.55.0/28 | fast-provider.net | DNS: 200.220.55.3 |

---

## II. GIAI ĐOẠN 1: TƯỜNG LỬA CHÍNH - fw.skill20.net

> ⏱️ **Dự kiến:** 1-2 giờ  
> 🎯 **Mục tiêu:** Setup firewall, NAT, DHCP, DNS  
> ✅ **Validation:** Ping tất cả servers, DHCP cấp IP, DNS resolve

---

### Step 1.1: Bật IP Forwarding (Biến Linux thành Router)

```bash
sudo nano /etc/sysctl.conf
# Tìm dòng: #net.ipv4.ip_forward=1
# Xóa dấu # để bỏ comment
sudo sysctl -p
```

**Kiểm tra:**
```bash
sysctl net.ipv4.ip_forward
# Kết quả: net.ipv4.ip_forward = 1 ✓
```

### Step 1.2: Cấu hình Iptables (Tường Lửa)

**Yêu cầu từ De Bai:**
- ✓ Chặn mọi traffic đi qua theo mặc định
- ✓ Cho phép OFFICE network (192.168.1.0/24) đi ra
- ✓ NAT Outbound (SNAT) ra cổng ISP (200.220.55.1)
- ✓ Cho phép return traffic (ESTABLISHED, RELATED)
- ✓ HTTPS từ OpenVPN client → PUBLIC CLOUD **KHÔNG** đi qua VPN tunnel
- ✓ Traffics khác từ OpenVPN client → PUBLIC CLOUD đi qua VPN tunnel

**Thực hiện:**

```bash
# 1. Xóa sạch luật cũ
sudo iptables -F
sudo iptables -t nat -F
sudo iptables -t mangle -F

# 2. Set default policy: CHẶN MỌI FORWARD TRAFFIC (nhưng INPUT cho phép admin + debug)
sudo iptables -P FORWARD DROP
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT ACCEPT

# ⚠️ QUAN TRỌNG: INPUT rules phải ở đây TRƯỚC default DROP policy
# (Khi set policy DROP, tất cả INPUT traffic sẽ drop trừ những rules cho phép)

# === INPUT RULES (Cho phép vào fw.skill20.net) ===

# 3. Cho phép loopback (127.0.0.1 - cần để services hoạt động)
sudo iptables -A INPUT -i lo -j ACCEPT

# 4. ⭐ BRIDGE INTERFACE - TIN CẬY (enp0s10): Cho phép MỌI traffic vào từ bridge
#    (Admin qua host vào quản lý, full access)
sudo iptables -A INPUT -i enp0s10 -j ACCEPT

# 5. Cho phép ESTABLISHED + RELATED connections (return traffic)
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 6. SSH từ mọi nơi (để admin vào quản lý qua bridge)
#    ⚠️ IMPORTANT: Để debug từ host qua bridge enp0s10 (DHCP)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 7. ICMP (ping) - cần để debug network
sudo iptables -A INPUT -p icmp -j ACCEPT

# 8. DNS queries (port 53 UDP) - cần nếu fw cung cấp DNS
sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 53 -j ACCEPT

# 9. DHCP từ OFFICE network (port 67 UDP) - DHCP server
sudo iptables -A INPUT -i enp0s3 -p udp --dport 67 -j ACCEPT

# 10. OpenVPN server (port 1194 UDP) - từ ISP network (fw.vnskill.org)
sudo iptables -A INPUT -p udp --dport 1194 -j ACCEPT

# === FORWARD RULES (Cho phép traffic giữa các network) ===

# 11. ⭐ BRIDGE INTERFACE - TIN CẬY (enp0s10): Cho phép traffic QUA bridge
#     (Cả vào lẫn ra từ bridge)
sudo iptables -A FORWARD -i enp0s10 -j ACCEPT
sudo iptables -A FORWARD -o enp0s10 -j ACCEPT

# 12. FORWARD return traffic (bắt buộc - để thiết lập connection hai chiều)
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 13. Cho phép OFFICE network (192.168.1.0/24) đi ra mọi nơi
sudo iptables -A FORWARD -s 192.168.1.0/24 -j ACCEPT

# 14. Cho phép PRIVATE network (192.168.2.0/25) đi ra
sudo iptables -A FORWARD -s 192.168.2.0/25 -j ACCEPT

# 15. HTTPS từ OpenVPN client (10.8.0.0/24) → PUBLIC (10.10.10.0/27) đi TRỰC TIẾP
#     (bypass VPN tunnel bằng cách DNAT sang IP mặt ngoài của fw.vnskill.org)
sudo iptables -t nat -A PREROUTING -s 10.8.0.0/24 -d 10.10.10.0/27 -p tcp --dport 443 -j DNAT --to-destination 200.220.55.2:443
sudo iptables -A FORWARD -s 10.8.0.0/24 -d 200.220.55.2 -p tcp --dport 443 -j ACCEPT

# 16. Traffics khác từ OpenVPN → PUBLIC CLOUD phải qua tunnel
#     (sẽ forward qua tun0 interface, không trực tiếp)
sudo iptables -A FORWARD -s 10.8.0.0/24 -d 10.10.10.0/27 -j ACCEPT

# 16.5 Cho phép OpenVPN truy cập mạng nội bộ (OFFICE & PRIVATE)
sudo iptables -A FORWARD -s 10.8.0.0/24 -d 192.168.1.0/24 -j ACCEPT
sudo iptables -A FORWARD -s 10.8.0.0/24 -d 192.168.2.0/25 -j ACCEPT

# 16.6 ⭐ Cho phép ISP network (srvpv01) forward DNS tới file.skill20.net
#      (cần thiết để conditional forwarder skill20.net trên srvpv01 hoạt động)
sudo iptables -A FORWARD -s 200.220.55.0/28 -d 192.168.1.2 -p udp --dport 53 -j ACCEPT
sudo iptables -A FORWARD -s 200.220.55.0/28 -d 192.168.1.2 -p tcp --dport 53 -j ACCEPT
# Reply chiều ngược lại đã được xử lý bởi rule RELATED,ESTABLISHED ở trên

# === NAT RULES ===

# 17. NAT OUTBOUND: SNAT OFFICE traffic ra ISP interface (enp0s9)
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o enp0s9 -j SNAT --to-source 200.220.55.1

# 18. NAT OUTBOUND: SNAT PRIVATE traffic ra ISP interface (enp0s9)
sudo iptables -t nat -A POSTROUTING -s 192.168.2.0/25 -o enp0s9 -j SNAT --to-source 200.220.55.1

# 19. NAT OUTBOUND: Bridge interface (admin) được phép vào mọi nơi, không cần SNAT
#     (Traffic từ bridge dùng IP của bridge, không cần masquerade)

# === SAVE RULES ===

# 20. Lưu persistent (để rules tồn tại sau reboot)
sudo apt install iptables-persistent -y
# Chọn YES cho cả 2 questions: "Save IPv4 rules?" + "Save IPv6 rules?"

# 21. Save manually (nếu cần)
sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
sudo ip6tables-save | sudo tee /etc/iptables/rules.v6 > /dev/null

# ===== QUAN TRỌNG: TESTING TRƯỚC KHI DEPLOY =====
# 1. Kiểm tra rules trước khi save:
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v

# 2. Từ host → SSH vào fw.skill20.net qua bridge (để test before permanent save)
ssh root@192.168.x.x   # (IP từ enp0s10)
# Nếu SSH fail → quy tắc INPUT quá khắt, không thể fix sau khi lưu persistent

# 3. Từ fw.skill20.net test ping outbound:
ping 192.168.1.2       # Ping tới file.skill20.net
ping 8.8.8.8           # Ping tới Internet (test NAT)

# 4. Kiểm tra tun0 không bị block khi OpenVPN start
# (sẽ test ở bước OpenVPN setup)
```

---

### � IPTABLES POLICY SUMMARY

**Bridge Interface (enp0s10): TRUSTED Network**

```text
fw.skill20.net Firewall Policy:

┌────────────────────────────────────────────────────────────────┐
│ INPUT POLICY: DROP (Hạn chế vào)                              │
├────────────────────────────────────────────────────────────────┤
│ ✅ Cho phép: enp0s10 (bridge)     → MỌI traffic vào           │
│ ✅ Cho phép: lo (loopback)         → MỌI traffic              │
│ ✅ Cho phép: ESTABLISHED,RELATED   → Return traffic           │
│ ✅ Cho phép: TCP port 22 (SSH)     → từ mọi nơi             │
│ ✅ Cho phép: ICMP (ping)           → từ mọi nơi             │
│ ✅ Cho phép: UDP/TCP port 53 (DNS) → từ mọi nơi            │
│ ✅ Cho phép: UDP port 67 (DHCP)    → từ enp0s3 only        │
│ ✅ Cho phép: UDP port 1194 (VPN)   → từ mọi nơi            │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ FORWARD POLICY: DROP (Hạn chế routing)                         │
├────────────────────────────────────────────────────────────────┤
│ ✅ Cho phép: enp0s10 (bridge)       → MỌI traffic QUA        │
│ ✅ Cho phép: ESTABLISHED,RELATED    → Return traffic         │
│ ✅ Cho phép: src 192.168.1.0/24     → OFFICE network out    │
│ ✅ Cho phép: src 192.168.2.0/25     → PRIVATE network out   │
│ ✅ Cho phép: VPN 10.8.0.0/24 HTTPS  → PUBLIC 10.10.10.0/27 │
│ ✅ Cho phép: VPN 10.8.0.0/24 other  → PUBLIC 10.10.10.0/27 │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ OUTPUT POLICY: ACCEPT (Cho phép mọi outbound)                  │
├────────────────────────────────────────────────────────────────┤
│ ✅ fw khởi tạo traffic ra ngoài → được phép                   │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ NAT POLICY:                                                     │
├────────────────────────────────────────────────────────────────┤
│ ✅ OFFICE (192.168.1.0/24) → ISP (enp0s9)  SNAT to 200.220.55.1│
│ ✅ PRIVATE (192.168.2.0/25) → ISP (enp0s9) SNAT to 200.220.55.1│
│ ✅ Bridge (enp0s10) → Internet không SNAT (dùng IP bridge)    │
└────────────────────────────────────────────────────────────────┘
```

**Traffic Flow Examples:**

```text
1️⃣ ADMIN từ Host qua Bridge → fw (SSH)
   Host:enp0s10:22 → fw.skill20.net:22
   Firewall check:
     INPUT chain: -i enp0s10 -j ACCEPT ✓
   Result: SSH successful ✓

2️⃣ OFFICE Client → Internet qua fw
   Client:192.168.1.50 → 8.8.8.8:53 (DNS)
   Firewall check:
     FORWARD chain: -s 192.168.1.0/24 -j ACCEPT ✓
     NAT: -s 192.168.1.0/24 -o enp0s9 SNAT to 200.220.55.1 ✓
   Result: Query sent from 200.220.55.1 ✓

3️⃣ OFFICE Client → PRIVATE Server
   Client:192.168.1.50 → Private:192.168.2.2:3306
   Firewall check:
     FORWARD: -s 192.168.1.0/24 -j ACCEPT ✓
   Result: Traffic flows through fw ✓
   Note: No SNAT (same internal network)

4️⃣ VPN Client → PUBLIC HTTPS (bypass tunnel)
   VPN:10.8.0.5 → Public:10.10.10.1:443
   Firewall check:
     FORWARD: -s 10.8.0.0/24 -d 10.10.10.0/27 -p tcp --dport 443 -j ACCEPT ✓
   Result: Direct connection without VPN tunnel ✓

5️⃣ VPN Client → PUBLIC HTTP (through tunnel)
   VPN:10.8.0.5 → Public:10.10.10.1:80
   Firewall check:
     FORWARD: -s 10.8.0.0/24 -d 10.10.10.0/27 -j ACCEPT ✓
   OpenVPN config: route through tun0 ✓
   Result: Traffic goes through VPN tunnel ✓
```

**Key Differences:**

| Traffic Type | Policy | Protection Level |
|--------------|--------|-------------------|
| Bridge (admin) | ✅ ALLOW ALL | None (trusted) |
| OFFICE internal | ✅ ALLOW OUTBOUND | Stateful (return only) |
| PRIVATE internal | ✅ ALLOW OUTBOUND | Stateful (return only) |
| VPN to PUBLIC | ✅ ALLOW SPECIFIC | Based on port/protocol |
| Default | ❌ DROP | Strict (deny all) |

---

**Vì sao cần `INPUT DROP` nhưng vẫn SSH được?**

```
┌──────────────────────────────────────────────────────────────┐
│ Firewall (fw.skill20.net) - 4 Network Interfaces             │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  enp0s3 (OFFICE)    ──┐                                       │
│  enp0s8 (PRIVATE)   ──┼──→ Kernel IP Stack ──→ Local Process │
│  enp0s9 (ISP)       ──┤                     (SSH daemon)      │
│  enp0s10 (Bridge)   ──┘                                       │
│                                                               │
│  Traffic Types:                                              │
│  ├─ INPUT: Network → Local processes (SSH, DNS, etc.)       │
│  ├─ FORWARD: Network A → Network B (routing)                │
│  └─ OUTPUT: Local processes → Network                        │
│                                                               │
│  Policy: INPUT DROP = Hạn chế các traffic vào               │
│          FORWARD DROP = Hạn chế các traffic qua (routing)   │
└──────────────────────────────────────────────────────────────┘
```

**Vì sao SSH vẫn hoạt động?**

```
Incoming SSH packet từ host:
  Host (enp0s10-DHCP) → fw.skill20.net:22

Iptables xử lý:
  1. Kiểm tra policy INPUT: DROP (default chặn)
  2. Nhưng trước đó, kiểm tra rules:
     ✓ Rule: -A INPUT -p tcp --dport 22 -j ACCEPT
     ✓ Kết quả: ACCEPT (cho phép)
  3. SSH đi vào thành công

⚠️ Thứ tự quan trọng:
   Rules được check từ đầu → cuối
   Nếu tìm rule match → execute (ACCEPT/DROP/...)
   Nếu không match quy tắc nào → áp dụng policy mặc định (DROP)
```

**Outgoing SSH reply từ fw:

```
fw.skill20.net → Host

Iptables xử lý:
  1. Kiểm tra policy OUTPUT: ACCEPT (accept all outgoing)
  2. SSH reply được gửi thành công

Hoặc qua rule ESTABLISHED:
  1. Kiểm tra rule: -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED
  2. Packet return → ESTABLISHED state
  3. Kết quả: ACCEPT (cho phép)
```

**FORWARD vs INPUT - Khác nhau?**

```
┌─────────────────────────────────────────────────┐
│ SCENARIO 1: SSH từ Host → fw.skill20.net        │
├─────────────────────────────────────────────────┤
│ Path: Host ────enp0s10───→ SSH Daemon (local)   │
│ Chain: INPUT (vào local process)                │
│ Policy: INPUT DROP → cần rule -dport 22 ACCEPT  │
└─────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ SCENARIO 2: Client1 → Server via fw (routing)            │
├──────────────────────────────────────────────────────────┤
│ Path: Client1 ──enp0s3─→ fw (FORWARD) ──enp0s8→ Server   │
│ Chain: FORWARD (giữa 2 interfaces)                       │
│ Policy: FORWARD DROP → cần rule -s 192.168.1.0/24 ACCEPT │
└──────────────────────────────────────────────────────────┘
```

**Tóm tắt:**
- ✅ `INPUT DROP` chỉ block traffic **vào fw chính nó** (SSH, DNS server, etc.)
- ✅ `FORWARD DROP` chỉ block traffic **qua fw** (routing từ network A → B)
- ✅ **Bridge adapter (enp0s10)** là 1 physical interface → SSH từ host đi qua INPUT chain
- ✅ **Cần rule SSH** (`-p tcp --dport 22 -j ACCEPT`) để vào quản lý

**IMPORTANT: Thứ tự setup iptables**

```bash
# ❌ WRONG ORDER - SSH sẽ fail sau khi set INPUT DROP!
sudo iptables -P INPUT DROP      # Set policy DROP
# Bây giờ SSH sẽ DROP trước khi rules execute
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT  # Thêm rule (quá muộn!)

# ✅ RIGHT ORDER - Thêm rules trước, sau đó mới set policy
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # Thêm SSH rule
sudo iptables -P INPUT DROP                          # Sau đó set policy

# Hoặc từ đầu không set INPUT DROP, chỉ set FORWARD DROP
sudo iptables -P INPUT ACCEPT    # Cho phép INPUT (safer)
sudo iptables -P FORWARD DROP    # Chỉ chặn FORWARD
```

---

### **Kiểm tra:**
```bash
sudo iptables -L -n
sudo iptables -t nat -L -n
# Phải thấy tất cả rules đã cấu hình
```

### Step 1.3: Cấu hình DHCP Server (cho mạng OFFICE)

**Yêu cầu từ De Bai:**
- ✓ DHCP server cấp IP động cho mạng OFFICE (192.168.1.50 - 192.168.1.150)
- ✓ File server luôn nhận IP tĩnh (192.168.1.2) qua DHCP reservation
- ✓ Tự động cập nhật DNS records khi client lấy IP (Dynamic DNS)

---

#### **1️⃣ STEP 1.3.1: Cài đặt ISC DHCP Server**

```bash
sudo apt install isc-dhcp-server -y
```

---

#### **2️⃣ STEP 1.3.2: Cấu hình interface cho DHCP**

File: `/etc/default/isc-dhcp-server`  
Mục đích: Chỉ định DHCP chỉ lắng nghe trên interface OFFICE (enp0s3)

```bash
sudo nano /etc/default/isc-dhcp-server
```

**Thay toàn bộ nội dung bằng:**
```bash
INTERFACESv4="enp0s3"
INTERFACESv6=""
```

✅ **Lưu (Ctrl+O → Enter → Ctrl+X)**

---

#### **3️⃣ STEP 1.3.3: Cấu hình DHCP + Dynamic DNS**

File: `/etc/dhcp/dhcpd.conf`  
Mục đích: Định nghĩa:
- Subnet OFFICE (192.168.1.0/24)
- Range cấp IP: 192.168.1.50 - 192.168.1.150
- Reserved IP cho file.skill20.net: 192.168.1.2
- Dynamic DNS zones (tự update A + PTR records)

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

**Xóa tất cả content cũ, thay bằng:**
```conf
# ============================================
# DHCP Configuration - OFFICE Network
# ============================================

# Bật Dynamic DNS (tự update DNS records)
ddns-update-style interim;
ignore client-updates;
update-static-leases on;

# ============================================
# DNS Zones (file.skill20.net sẽ tự update)
# ============================================

zone skill20.net. {
    primary 192.168.1.2;
}

zone 1.168.192.in-addr.arpa. {
    primary 192.168.1.2;
}

# ============================================
# SUBNET: OFFICE Network (192.168.1.0/24)
# ============================================

subnet 192.168.1.0 netmask 255.255.255.0 {
    # DHCP sẽ cấp IP từ .50 → .150
    range 192.168.1.50 192.168.1.150;
    
    # Gateway = fw.skill20.net
    option routers 192.168.1.1;
    
    # DNS server = file.skill20.net (sẽ chạy BIND9)
    option domain-name-servers 192.168.1.2;
    
    # Domain name
    option domain-name "skill20.net";
    option domain-search "skill20.net";
    
    # Dynamic DNS zones
    zone skill20.net. {
        primary 192.168.1.2;
    }
    
    zone 1.168.192.in-addr.arpa. {
        primary 192.168.1.2;
    }
    
    # Lease time: 10 phút
    default-lease-time 600;
    max-lease-time 7200;
}

# ============================================
# RESERVATION: file.skill20.net = 192.168.1.2
# ============================================
# ⚠️ BƯỚC QUAN TRỌNG: Thay MAC address thực!
# Cách tìm MAC address:
#   SSH → file.skill20.net
#   Chạy: ip a
#   Tìm dòng "link/ether" của enp0s3
#   Ví dụ output: link/ether 08:00:27:a1:b2:c3

host file-server {
    hardware ethernet 08:00:27:dd:8d:1c;  # ← MAC address thực của file.skill20.net
    fixed-address 192.168.1.2;
}
```

✅ **Lưu (Ctrl+O → Enter → Ctrl+X)**

---

#### **4️⃣ STEP 1.3.4: Khởi động DHCP Service**

```bash
# Restart DHCP server
sudo systemctl restart isc-dhcp-server

# Bật tự động khi boot
sudo systemctl enable isc-dhcp-server

# Kiểm tra status
sudo systemctl status isc-dhcp-server
```

**Kết quả mong đợi:**
```
● isc-dhcp-server.service - ISC DHCP IPv4 server
     Loaded: loaded (/lib/systemd/system/isc-dhcp-server.service; enabled)
     Active: active (running) since ...
```

✅ Nếu `active (running)` → **THÀNH CÔNG!**

❌ Nếu `failed` → Kiểm tra [DEBUG GUIDE](#layer-2-service-startup)

---

#### **5️⃣ STEP 1.3.5: Kiểm tra DHCP hoạt động**

```bash
# Xem DHCP logs
sudo tail -f /var/log/syslog | grep dhcp
```

**Output ví dụ:**
```
May 4 14:30:22 fw dhcpd[1234]: DHCPDISCOVER from 08:00:27:xx:xx:xx
May 4 14:30:22 fw dhcpd[1234]: DHCPOFFER on 192.168.1.50 to 08:00:27:xx:xx:xx
May 4 14:30:22 fw dhcpd[1234]: DHCPREQUEST for 192.168.1.50 ...
May 4 14:30:22 fw dhcpd[1234]: DHCPACK on 192.168.1.50 to 08:00:27:xx:xx:xx
```

---

#### **6️⃣ STEP 1.3.6: Test DHCP từ client1**

**Trên fw.skill20.net:**
```bash
# Xem leases đã cấp
sudo cat /var/lib/dhcp/dhcpd.leases | tail -20
```

**Kết quả ví dụ:**
```
lease 192.168.1.50 {
  starts 5 2026/05/04 14:30:22;
  ends 5 2026/05/04 14:40:22;
  hardware ethernet 08:00:27:bb:cc:dd;
  uid "...";
  set vendor-string "...";
  client-hostname "client1";
}

lease 192.168.1.2 {
  starts 5 2026/05/04 14:25:00;
  ends never;
  hardware ethernet 08:00:27:aa:bb:cc;
  uid "...";
  client-hostname "file";
}
```

✅ Thấy 2 leases = DHCP hoạt động!

---

## 🎯 DHCP CONFIGURATION SUMMARY

| Thành phần      | Giá trị          | Ghi chú                   |
| --------------- | ---------------- | ------------------------- |
| **Interface**   | enp0s3           | OFFICE network card       |
| **Subnet**      | 192.168.1.0/24   | Range: .50 - .150         |
| **Gateway**     | 192.168.1.1      | fw.skill20.net            |
| **DNS Server**  | 192.168.1.2      | file.skill20.net (BIND9)  |
| **Domain**      | skill20.net      | DNS domain                |
| **Lease Time**  | 600 sec (10 min) | Short for lab             |
| **Reservation** | 192.168.1.2      | file.skill20.net fixed IP |
| **Dynamic DNS** | ✅ Bật            | Tự update DNS records     |

---

**✅ Step 1.3 hoàn thành!** Bước tiếp theo → **Step 1.4 (Test Connectivity)**

---

## III. GIAI ĐOẠN 2: FILE SERVER - file.skill20.net

> ⏱️ **Dự kiến:** 4-5 giờ  
> 🎯 **Mục tiêu:** RAID5+LVM, LDAP, NFS, SAMBA, BIND9 DNS  
> ✅ **Validation:** ldapsearch, showmount, smbclient, nslookup

### Step 2.1: RAID 5 + LVM Storage

**Yêu cầu từ De Bai:**
- ✓ 3 disk 1GB → RAID5 (/dev/md0)
- ✓ RAID5 → PV (Physical Volume)
- ✓ PV → VG "file" → LV "data"
- ✓ Mount /data

---

#### Attach 3 SATA disks 1GB to file.skill20.net

#### VBoxManage CLI (từ host machine)

```bash
VBoxManage createhd --filename ~/VirtualBox\ VMs/file.skill20.net/file-disk1.vdi --size 1024
VBoxManage createhd --filename ~/VirtualBox\ VMs/file.skill20.net/file-disk2.vdi --size 1024
VBoxManage createhd --filename ~/VirtualBox\ VMs/file.skill20.net/file-disk3.vdi --size 1024

```


#### **Verify Disks (sau khi attach & boot):**

```bash
lsblk
# Output phải có:
# sdb      8:16   0  1G  0 disk
# sdc      8:32   0  1G  0 disk
# sdd      8:48   0  1G  0 disk
```

✅ Nếu thấy cả 3 disks → **Ready for RAID5!**
#### **Tạo RAID5**

**Thực hiện:**

```bash
Tạo RAID 5
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
# Khi được hỏi "Continue creating array?" → Nhập: y
```

**Kiểm tra:**
```bash
cat /proc/mdstat
# Kết quả ví dụ:
# md0 : active raid5 sdd[2] sdc[1] sdb[0]
#       [UUU] 2048 blocks super 1.2, 512k chunks, algorithm 2
```

✅ Nếu thấy `[UUU]` → RAID5 hoạt động!

```bash
# 3. Cấu hình LVM
sudo pvcreate /dev/md0     # Tạo Physical Volume từ RAID

sudo vgcreate file /dev/md0     # Tạo Volume Group tên "file"

sudo lvcreate -l 100%FREE -n data file     # Tạo Logical Volume "data" dùng hết 100% VG

# 4. Format ext4
sudo mkfs.ext4 /dev/file/data

# 5. Mount /data
sudo mkdir -p /data
echo "/dev/file/data /data ext4 defaults 0 0" | sudo tee -a /etc/fstab
sudo mount -a

# 6. Tạo thư mục con
sudo mkdir -p /data/{public-files,documents,home/adam,home/jane}
sudo chmod 777 /data/documents
sudo chmod 700 /data/home/adam
sudo chmod 700 /data/home/jane
```

**Kiểm tra:**
```bash
sudo lvs
# LV=data, VG=file, Size~2GB ✓

df -h | grep /data
# Phải hiển thị /data mount point ✓

ls -ld /data/*
# Tất cả thư mục con đã tạo ✓
```

### Step 2.2: LDAP Server (Xác Thực)

**Yêu cầu từ De Bai:**
- ✓ Cài OpenLDAP
- ✓ Thêm users: adam (uidNumber 10001), jane (uidNumber 10002)
- ✓ Cấu hình LDAP để clients kết nối

**Thực hiện:**

```bash
# 1. Cài đặt OpenLDAP
sudo apt install slapd ldap-utils -y
# Khi được hỏi, nhập: admin (password)

# 2. Cấu hình lại LDAP domain thành skill20.net
sudo dpkg-reconfigure slapd
# Chọn lần lượt:
#   No → (không bỏ qua cấu hình)
#   skill20.net → (DNS domain)
#   skill20 → (Organization name)
#   admin → (Admin password)
#   MDB → (Database backend)
#   No → (Không xóa database cũ)
#   Yes → (Di chuyển database cũ)
```

**Tạo users:**

```bash
sudo nano /root/add_users.ldif
```

**Nội dung `/root/add_users.ldif`:**
```ldif
dn: ou=People,dc=skill20,dc=net
objectClass: organizationalUnit
ou: People

dn: ou=Group,dc=skill20,dc=net
objectClass: organizationalUnit
ou: Group

# ===== USER ADAM =====
dn: uid=adam,ou=People,dc=skill20,dc=net
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: adam
sn: adam
givenName: adam
cn: adam
displayName: adam
uidNumber: 10001
gidNumber: 10001
userPassword: Passw0rd$
loginShell: /bin/bash
homeDirectory: /data/home/adam
mail: adam@skill20.net

dn: cn=adam,ou=Group,dc=skill20,dc=net
objectClass: posixGroup
cn: adam
gidNumber: 10001

# ===== USER JANE =====
dn: uid=jane,ou=People,dc=skill20,dc=net
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: jane
sn: jane
givenName: jane
cn: jane
displayName: jane
uidNumber: 10002
gidNumber: 10002
userPassword: Passw0rd$
loginShell: /bin/bash
homeDirectory: /data/home/jane
mail: jane@Vnskill.org

dn: cn=jane,ou=Group,dc=skill20,dc=net
objectClass: posixGroup
cn: jane
gidNumber: 10002
```

```bash
# 3. Import users vào LDAP database
sudo ldapadd -x -D cn=admin,dc=skill20,dc=net -W -f /root/add_users.ldif
# Nhập password: admin
```

**Kiểm tra:**
```bash
ldapsearch -x -LLL -b "dc=skill20,dc=net" uid=adam
# Phải hiển thị thông tin đầy đủ của adam

ldapsearch -x -LLL -b "dc=skill20,dc=net" uid=jane
# Phải hiển thị thông tin đầy đủ của jane

sudo systemctl status slapd
# active (running) ✓
```

### Step 2.3: NFS - Chia Sẻ File Nội Bộ

**Yêu cầu từ De Bai:**
- ✓ /data/documents: rw cho tất cả users xác thực
- ✓ /data/home/adam: chỉ adam access
- ✓ /data/home/jane: chỉ jane access

```bash
# 1. Cài NFS
sudo apt install nfs-kernel-server -y

# 2. Cấu hình phân quyền
sudo chown 10001:10001 /data/home/adam
sudo chmod 700 /data/home/adam

sudo chown 10002:10002 /data/home/jane
sudo chmod 700 /data/home/jane

sudo chmod 777 /data/documents

# 3. Cấu hình NFS exports
sudo nano /etc/exports
```

**Nội dung `/etc/exports`:**
```bash
/data/documents 192.168.1.0/24(rw,sync,no_subtree_check) 10.8.0.0/24(rw,sync,no_subtree_check)
/data/home 192.168.1.0/24(rw,sync,no_root_squash,no_subtree_check) 10.8.0.0/24(rw,sync,no_root_squash,no_subtree_check)
```

```bash
# 4. Áp dụng cấu hình
sudo exportfs -a
sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```

**Kiểm tra:**
```bash
showmount -e 127.0.0.1
# Phải hiển thị 2 exports trên
```

### Step 2.4: SAMBA - Chia Sẻ File cho Public Cloud

**Yêu cầu từ De Bai:**
- ✓ Chia sẻ /data/public-files cho public.vnskill.org (10.10.10.1)
- ✓ Read-only
- ✓ Chặn máy khác truy cập

```bash
# 1. Cài Samba
sudo apt install samba -y

# 2. Cấu hình
sudo nano /etc/samba/smb.conf
```

**Tìm section `[global]` và thêm dòng `map to guest`:**
```ini
[global]
   workgroup = WORKGROUP
   ...
   map to guest = Bad User    # ← thêm dòng này để cho phép guest access
```

**Thêm vào cuối `/etc/samba/smb.conf`:**
```ini
[public-files]
    path = /data/public-files
    read only = yes
    hosts allow = 10.10.10.1
    hosts deny = ALL
    comment = Public Files Share for public.vnskill.org
```

> ⚠️ **Lỗi hay gặp: `mount error(13): Permission denied`**
>
> Có 2 nguyên nhân:
> 1. **Thiếu `guest ok = yes`** → Server không cho phép anonymous access dù client dùng option `guest`
> 2. **`hosts allow = 10.10.10.1` quá hẹp** → Traffic từ public.vnskill.org đi qua VPN tunnel, fw.vnskill.org có thể MASQUERADE IP thành VPN subnet (10.8.0.x). Server thấy IP sai → block.
>
> Fix: thêm `guest ok = yes` + `map to guest = Bad User` + thêm `10.8.0.` vào `hosts allow`.

> ℹ️ **Kiểm tra IP thực sự đến từ public.vnskill.org:**
> ```bash
> sudo tail -f /var/log/samba/log.smbd
> # Xem log đang thấy IP nào → điều chỉnh hosts allow cho đúng
> ```

```bash
# 3. Kiểm tra cú pháp
testparm -s
# Phải báo: Loaded services file OK. ✓

# 4. Khởi động
sudo systemctl restart smbd nmbd
sudo systemctl enable smbd nmbd
```

**Kiểm tra:**
```bash
sudo systemctl status smbd nmbd
# active (running) ✓

smbclient -L localhost -U%
# Phải thấy [public-files] trong danh sách

# Test anonymous access (từ file.skill20.net)
smbclient //192.168.1.2/public-files -N -c "ls"
# Phải thấy danh sách file ✓

# Test từ public.vnskill.org (sau khi VPN + MASQUERADE đã cấu hình)
smbclient //192.168.1.2/public-files -N -c "ls"
# Phải thấy danh sách file ✓
```

### Step 2.5: DNS Server (BIND9)

**Yêu cầu từ De Bai:**
- ✓ Zone skill20.net với A records cho các servers
- ✓ Reverse zones (forward + reverse lookup)
- ✓ Forward requests cho domains khác tới srvpv01 (200.220.55.3)

```bash
# 1. Cài BIND9
sudo apt install bind9 bind9utils bind9-doc dnsutils -y

# 2. Cấu hình named.conf.options
sudo nano /etc/bind/named.conf.options
```

**Thay thế toàn bộ nội dung:**
```conf
options {
    directory "/var/cache/bind";

    // Forward các query không thuộc zone nội bộ ra ISP DNS (srvpv01)
    forwarders {
        200.220.55.3;
    };
    forward only;

    // ⭐ Cho phép recursion từ mạng nội bộ + ISP network
    // (cần thiết để srvpv01 dùng file.skill20.net làm conditional forwarder)
    allow-recursion {
        192.168.1.0/24;
        192.168.2.0/25;
        10.8.0.0/24;
        200.220.55.0/28;    // ISP network - srvpv01 cần recursion để forward skill20.net
    };

    // Tắt DNSSEC (môi trường lab)
    dnssec-validation no;
    listen-on-v6 { none; };
};
```

> ⚠️ **QUAN TRỌNG:** Phần `allow-recursion { 200.220.55.0/28; }` là **bắt buộc**. Nếu thiếu, khi `srvpv01` (200.220.55.3) forward query `skill20.net` tới `file.skill20.net`, BIND sẽ trả về response không có `ra` flag (recursion available). BIND9 trên srvpv01 sẽ coi đây là lỗi và trả về **SERVFAIL**.
> 
> 🚨 **TROUBLESHOOTING (Lỗi SERVFAIL khi nslookup `public.vnskill.org`):** 
> Lỗi này thường do bạn **quên** thay thế nội dung file `named.conf.options` bằng đoạn code ở trên, dẫn đến việc dùng config mặc định:
> 1. `forwarders` bị comment (có dấu `//` ở đầu).
> 2. `dnssec-validation auto;` làm BIND từ chối domain ảo (không có DNSSEC).
> **Giải pháp:** Xóa sạch file và paste lại đúng khối `options { ... }` có chứa `dnssec-validation no;` như trên.

```bash
# 3. Khai báo zones
sudo nano /etc/bind/named.conf.local
```

**Nội dung `/etc/bind/named.conf.local`:**
```conf
zone "skill20.net" {
    type master;
    file "/var/lib/bind/db.skill20.net";
    allow-update { 192.168.1.1; };
};

zone "1.168.192.in-addr.arpa" {
    type master;
    file "/var/lib/bind/db.192.168.1";
    allow-update { 192.168.1.1; };
};

zone "2.168.192.in-addr.arpa" {
    type master;
    file "/var/lib/bind/db.192.168.2";
    allow-update { 192.168.1.1; };
};
```

```bash
# 4. Tạo zone files từ template vào /var/lib/bind
sudo cp /etc/bind/db.local /var/lib/bind/db.skill20.net
sudo cp /etc/bind/db.127 /var/lib/bind/db.192.168.1
sudo cp /etc/bind/db.127 /var/lib/bind/db.192.168.2

# Cấp quyền sở hữu cho bind để có thể tự động ghi đè (DDNS)
sudo chown bind:bind /var/lib/bind/db.*

# 5. Edit zone file chính (skill20.net)
sudo nano /var/lib/bind/db.skill20.net
```

**Nội dung `/var/lib/bind/db.skill20.net` (thay đổi SOA + thêm A records):**
```dns
$TTL 604800
@       IN      SOA     file.skill20.net. admin.skill20.net. (
                        2025010101 ; Serial
                        604800     ; Refresh
                        86400      ; Retry
                        2419200    ; Expire
                        604800 )   ; Minimum TTL

        IN      NS      file.skill20.net.

file    IN      A       192.168.1.2
fw      IN      A       192.168.1.1
private IN      A       192.168.2.2
intranet IN     A       192.168.2.2
client1 IN      A       192.168.1.50
```

```bash
# 6. Edit reverse zone cho OFFICE (192.168.1.0/24)
sudo nano /var/lib/bind/db.192.168.1
```

**Nội dung (SOA + PTR records):**
```dns
$TTL 604800
@       IN      SOA     file.skill20.net. admin.skill20.net. (
                        2025010101
                        604800
                        86400
                        2419200
                        604800 )
        IN      NS      file.skill20.net.

1       IN      PTR     fw.skill20.net.
2       IN      PTR     file.skill20.net.
50      IN      PTR     client1.skill20.net.
```

```bash
# 7. Edit reverse zone cho PRIVATE (192.168.2.0/25)
sudo nano /var/lib/bind/db.192.168.2
```

**Nội dung:**
```dns
$TTL 604800
@       IN      SOA     file.skill20.net. admin.skill20.net. (
                        2025010101
                        604800
                        86400
                        2419200
                        604800 )
        IN      NS      file.skill20.net.

1       IN      PTR     fw.skill20.net.
2       IN      PTR     private.skill20.net.
```

```bash
# 8. Kiểm tra cú pháp
sudo named-checkconf
sudo named-checkzone skill20.net /etc/bind/db.skill20.net
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.192.168.1
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/db.192.168.2
# Tất cả phải báo OK ✓

# 9. Khởi động DNS (dùng 'named' chứ không phải 'bind9')
sudo systemctl restart named
sudo systemctl enable named
sudo systemctl status named
```

**Kiểm tra Forward Lookups:**
```bash
dig @127.0.0.1 fw.skill20.net
# Phải trả về: 192.168.1.1 ✓

dig @127.0.0.1 file.skill20.net
# Phải trả về: 192.168.1.2 ✓

dig @127.0.0.1 private.skill20.net
# Phải trả về: 192.168.2.2 ✓

dig @127.0.0.1 client1.skill20.net
# Phải trả về: 192.168.1.50 ✓
```

**Kiểm tra Reverse Lookups (PTR):**
```bash
# Dùng dig -x để test reverse lookup (tốt hơn nslookup)
dig @127.0.0.1 -x 192.168.1.1
# Phải trả về PTR: fw.skill20.net ✓

dig @127.0.0.1 -x 192.168.1.2
# Phải trả về PTR: file.skill20.net ✓

dig @127.0.0.1 -x 192.168.2.2
# Phải trả về PTR: private.skill20.net ✓

dig @127.0.0.1 -x 192.168.1.50
# Phải trả về PTR: client1.skill20.net ✓
```

✅ **Nếu tất cả queries trả về kết quả chính xác → Phase 2 HOÀN THÀNH!**

---

## IV. GIAI ĐOẠN 3: PRIVATE SERVER - private.skill20.net

> ⏱️ **Dự kiến:** 3-4 giờ  
> 🎯 **Mục tiêu:** MySQL, Apache2+LDAP, Icinga2, SSH Chroot  
> ✅ **Validation:** curl LDAP, Icinga2 web, ssh chroot test

### Step 3.1: MySQL Database

**Yêu cầu từ De Bai:**
- ✓ Root password: Passw0rd$
- ✓ (Sẽ import database skill20-backup.sql ở Module B, bây giờ chỉ cài)

```bash
sudo apt install default-mysql-server -y
sudo mysqladmin -u root password 'Passw0rd$'

# Kiểm tra
sudo mysql -u root -p'Passw0rd$' -e "SHOW DATABASES;"
```

#### Step 3.4: Icinga2 Monitoring

**Yêu cầu từ De Bai:**
- ✓ Web interface port 8080
- ✓ Username: icingaadmin, Password: Passw0rd$
- ✓ Monitor: fw.skill20.net (ICMP ping)
- ✓ Monitor: intranet.skill20.net (HTTP status)

```bash
# 1. Cài Icinga2 + IDO MySQL + IcingaWeb2
sudo apt install icinga2 icinga2-ido-mysql icingaweb2 monitoring-plugins -y
# Khi wizard hỏi:
# "Configure database for icinga2-ido-mysql with dbconfig-common?" → Yes
# "MySQL root password" → Passw0rd$
# "Password for icinga2-ido-mysql" → Passw0rd$
```

```bash
# 2. Fix Apache ports.conf — chỉ giữ Listen 8080
# ⚠️ KHÔNG để "Listen 808080" (port không hợp lệ → Apache crash)
sudo nano /etc/apache2/ports.conf
```

**Nội dung đúng `/etc/apache2/ports.conf`:**
```
Listen 8080

<IfModule ssl_module>
    Listen 443
</IfModule>

<IfModule mod_gnutls.c>
    Listen 443
</IfModule>
```

```bash
# Thêm ServerName để bỏ warning
echo "ServerName private.skill20.net" | sudo tee -a /etc/apache2/apache2.conf

# Test config
sudo apache2ctl configtest
# Phải thấy: Syntax OK ✓
```

```bash
# 3. Fix PHP Deprecated warnings (IcingaWeb2 2.9.5 không tương thích PHP 8.1)
# Warnings này gây ra lỗi "headers already sent" → IcingaWeb2 crash
# Dùng php_admin_flag trong Apache config để PHP code không override được
sudo sed -i 's|    EnableSendfile Off|    EnableSendfile Off\n\n    php_admin_flag display_errors Off\n    php_admin_value error_reporting 22519|' /etc/apache2/conf-available/icingaweb2.conf
```

```bash
# 4. Fix MySQL root authentication (Ubuntu dùng unix_socket → từ chối password login)
sudo mysql
```
```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Passw0rd$';
FLUSH PRIVILEGES;
EXIT;
```

```bash
# 5. Tạo thư mục icingaweb2 config
sudo mkdir -p /etc/icingaweb2
sudo groupadd -f icingaweb2
sudo chown www-data:icingaweb2 /etc/icingaweb2
sudo chmod 2770 /etc/icingaweb2
sudo usermod -aG icingaweb2 www-data

# 6. Enable IDO feature
sudo icinga2 feature enable ido-mysql

# 7. Enable Icinga2 API (cần cho Command Transport trong wizard)
sudo icinga2 api setup
# Tự tạo certificates + root API user

# Lấy API password
sudo grep -A2 'object ApiUser "root"' /etc/icinga2/conf.d/api-users.conf
# password = "xxxxx" ← copy lại

# 8. Khởi động tất cả services
sudo systemctl restart icinga2 apache2
sudo systemctl enable icinga2 apache2 mysql ssh

# 9. Lấy Setup Token cho IcingaWeb2 wizard
sudo icingacli setup token create 2>/dev/null
# Copy token hiển thị
```

**Setup Wizard tại `http://192.168.2.2:8080/icingaweb2/setup`:**

| Bước | Nội dung |
|---|---|
| Token | Paste token từ lệnh trên |
| Modules | Giữ mặc định (Monitoring) → Next |
| Authentication Type | Database → Next |
| Database Resource | Name: `icingaweb_db`, DB: `icingaweb2`, User: `root`, Pass: `Passw0rd$` |
| Database Setup | User: `root`, Pass: `Passw0rd$` (để wizard tạo DB) |
| Administration | Username: `icingaadmin`, Password: `Passw0rd$` |
| Monitoring IDO | DB: `icinga2`, User: `icinga2`, Pass: `Passw0rd$` |
| Command Transport | Host: `localhost`, Port: `5665`, Type: `Icinga 2 API`, User: `root`, Pass: *(từ api-users.conf)* |
| Monitoring Security | Giữ mặc định → Next |

> 💡 **Đăng nhập sau khi setup xong:**
> ```
> http://192.168.2.2:8080/icingaweb2
> Username: icingaadmin
> Password: Passw0rd$
> ```

```bash
# 9. Cấu hình host checks
sudo nano /etc/icinga2/conf.d/hosts.conf
```

**Thêm vào cuối `/etc/icinga2/conf.d/hosts.conf`:**
```icinga2
object Host "fw.skill20.net" {
  import "generic-host"
  address = "192.168.1.1"
  check_command = "ping"
}

object Host "intranet.skill20.net" {
  import "generic-host"
  address = "127.0.0.1"
  check_command = "http"
  vars.http_vhost = "intranet.skill20.net"
}
```

```bash
# 10. Validate và restart
sudo icinga2 daemon -C
# Phải thấy: Finished validating ✓

sudo systemctl restart icinga2
```

**Kiểm tra:**
```bash
sudo systemctl status icinga2 apache2 | grep Active
# active (running) ✓

# Test web
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/icingaweb2/
# 301 ✓

# Truy cập từ janes-pc:
# http://192.168.2.2:8080/icingaweb2
# Username: icingaadmin / Password: Passw0rd$
```

> ⚠️ **Lưu ý routing:** Nếu `private.skill20.net` có 2 interface (enp0s3 internal + enp0s8 WiFi/DHCP),
> phải xóa static default route qua enp0s3 để dùng được internet:
> ```bash
> sudo ip route del default via 192.168.2.1 dev enp0s3
> ping -c 2 8.8.8.8  # Verify internet ✓
> ```

---

---

### Step 3.1.5: SSH Public-Key Authentication cho adam

**Yêu Cầu từ De Bai:** User adam có thể SSH tới private.skill20.net (root account) từ client1.skill20.net bằng private-key (không cần password)

```bash
# ===== Trên client1.skill20.net (as user adam) =====

# 1. Generate SSH key pair (KHÔNG DÙNG SUDO!)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# 2. Display public key (copy nội dung này)
cat ~/.ssh/id_rsa.pub

# ===== Trên private.skill20.net (login trực tiếp qua console bằng tài khoản root) =====

# 3. Setup authorized_keys
mkdir -p /root/.ssh
sudo chmod 700 /root/.ssh

# 5. Paste adam's public key
sudo nano /root/.ssh/authorized_keys
# (Paste nội dung từ bước 2 vào đây, save Ctrl+O → Ctrl+X)

sudo chmod 600 /root/.ssh/authorized_keys
exit

# ===== Back to client1 (as adam) =====

# 6. Test SSH với private-key (NO PASSWORD needed!)
ssh -i ~/.ssh/id_rsa root@192.168.2.2

# 7. Verify
whoami
# Output: root ✓

# 8. Exit
exit
```

**Verify từ client1:**
```bash
# Private-key auth phải hoạt động
ssh -i ~/.ssh/id_rsa root@192.168.2.2 "echo 'Login successful!'"
# Output: Login successful! ✓
```

---

### Step 3.2: Apache2 + LDAP Authentication

**Yêu cầu từ De Bai:**
- ✓ Virtual host: intranet.skill20.net
- ✓ Document root: /www/intranet
- ✓ LDAP auth (từ file.skill20.net)

```bash
# 1. Cài Apache2

```bash
# 1. Cài Apache2
sudo apt install apache2 libapache2-mod-authnz-pam -y

# 2. Bật module LDAP
sudo a2enmod ldap authnz_ldap

# 3. Tạo thư mục intranet
sudo mkdir -p /www/intranet
echo "<h1>Welcome to Intranet - skill20.net</h1>" | sudo tee /www/intranet/index.html

# 4. Cấu hình VirtualHost
sudo nano /etc/apache2/sites-available/intranet.conf
```

**Nội dung `/etc/apache2/sites-available/intranet.conf`:**
```apache
<VirtualHost *:80>
    ServerName intranet.skill20.net
    DocumentRoot /www/intranet

    <Directory /www/intranet>
        AuthType Basic
        AuthName "LDAP Authentication Required"
        AuthBasicProvider ldap
        AuthLDAPURL "ldap://192.168.1.2/dc=skill20,dc=net?uid"
        Require valid-user
    </Directory>
</VirtualHost>
```

```bash
# 5. Bật VirtualHost
sudo a2ensite intranet.conf

# 6. Kiểm tra cú pháp
sudo apache2ctl configtest
# Phải báo: Syntax OK ✓

# 7. Khởi động
sudo systemctl restart apache2
sudo systemctl enable apache2
```

**Kiểm tra:**
```bash
# Test authentication (phải nhập username/password)
curl -u adam:Passw0rd$ -H "Host: intranet.skill20.net" http://127.0.0.1
# Phải trả về HTML "Welcome to Intranet" ✓
```

### Step 3.3: SSH Chroot Jail cho webmaster

**Yêu cầu từ De Bai:**
- ✓ User: webmaster, Password: Passw0rd$
- ✓ Home = /www/intranet
- ✓ Chroot jail (không thoát khỏi /www/intranet)
- ✓ Chỉ được dùng lệnh ping

```bash
# 1. Tạo user
sudo useradd -d /www/intranet -s /bin/bash webmaster
echo "webmaster:Passw0rd$" | sudo chpasswd

# 2. Chuẩn bị môi trường chroot
sudo chown root:root /www/intranet
sudo chmod 755 /www/intranet

# 3. Copy binaries cần thiết
sudo mkdir -p /www/intranet/{bin,lib,lib64}
sudo cp /bin/bash /www/intranet/bin/
sudo cp /bin/ping /www/intranet/bin/

# 4. Copy libraries
list="$(ldd /bin/bash /bin/ping | egrep -o '/lib.*\.[0-9]')"
for lib in $list; do
    sudo cp --parents "$lib" /www/intranet
done

# 5. Cấu hình SSH chroot
sudo nano /etc/ssh/sshd_config
```

**Thêm vào cuối `/etc/ssh/sshd_config`:**
```bash
Match User webmaster
    ChrootDirectory /www/intranet
    AllowTcpForwarding no
    X11Forwarding no
```

```bash
# 6. Khởi động lại SSH
sudo systemctl restart ssh
```

**Kiểm tra:**
```bash
ssh webmaster@127.0.0.1
# Password: Passw0rd$
$ pwd
# Phải trả về: / (root ảo) ✓

$ ping 127.0.0.1
# Phải hoạt động ✓

$ ls
# Phải báo: command not found ✓ (điều này là ĐÚNG)

$ exit
```

### Step 3.4: Icinga2 Monitoring

> Xem hướng dẫn chi tiết đầy đủ (bao gồm fix lỗi thực tế) tại phần bên dưới ↓

---

## V. GIAI ĐOẠN 4: CLIENT DESKTOP - client1.skill20.net

> ⏱️ **Dự kiến:** 1-2 giờ  
> 🎯 **Mục tiêu:** GNOME Desktop, LDAP auth, NFS mount  
> ✅ **Validation:** GUI login với adam/jane, df -h thấy NFS mounts

### Step 4.1: XFCE4 GUI (thay GNOME vì nhẹ)

```bash
sudo apt install -y xfce4
sudo systemctl set-default graphical.target
sudo reboot
```

> ⚠️ **Lưu ý:** De Bai đề cập GNOME, nhưng QTLinux.md mình đã optimize dùng XFCE4. Nếu cần GNOME, chạy:
> ```bash
> sudo apt install --no-install-recommends ubuntu-gnome-desktop -y
> ```

### Step 4.2: LDAP Client Authentication

```bash
# 1. Cài NFS
sudo apt install nfs-common -y

# 2. Mount NFS shares
sudo mkdir -p /mnt/documents /data/home
echo "192.168.1.2:/data/documents /mnt/documents nfs _netdev,auto 0 0" | sudo tee -a /etc/fstab
echo "192.168.1.2:/data/home /data/home nfs _netdev,auto 0 0" | sudo tee -a /etc/fstab
sudo mount -a

# 3. Cài LDAP client
sudo apt install libnss-ldapd libpam-ldapd ldap-utils -y

# 4. Cấu hình LDAP
sudo nano /etc/nslcd.conf
```

**Sửa:**
```
uri ldap://192.168.1.2/
base dc=skill20,dc=net
```

```bash
# 5. Bật LDAP trong nsswitch
sudo nano /etc/nsswitch.conf
```

**Sửa 3 dòng đầu:**
```
passwd:         compat systemd ldap
group:          compat systemd ldap
shadow:         compat systemd ldap
```

```bash
# 6. Ngăn local users đăng nhập (chỉ cho phép root và LDAP users có UID >= 10000)
sudo nano /etc/security/access.conf
# Thêm vào cuối file:
# + : root : ALL
# + : adam jane : ALL
# - : ALL : ALL

sudo nano /etc/pam.d/common-account
# Thêm dòng sau vào cuối file:
# account required pam_access.so

# 7. Khởi động LDAP client
sudo systemctl restart nslcd
```

**Kiểm tra:**
```bash
id adam
# Phải trả về: uid=10001(adam) gidNumber=10001(adam) ✓
```

**Đăng nhập với adam:**
- Tại XFCE4 login screen, chọn user "adam", password "Passw0rd$"
- adam sẽ mount /data/home/adam tự động qua NFS

---

## VI. GIAI ĐOẠN 5: VPN SITE-TO-SITE

> ⏱️ **Dự kiến:** 2-3 giờ  
> 🎯 **Mục tiêu:** OpenVPN S2S server (fw.skill20.net) + client (fw.vnskill.org)  
> ✅ **Validation:** tun0 interface up, ping across VPN tunnel

### Step 5.1: OpenVPN Server trên fw.skill20.net

**Yêu cầu từ De Bai:**
- ✓ Tunnel tun device
- ✓ UDP protocol
- ✓ Route OFFICE (192.168.1.0/24) & PRIVATE (192.168.2.0/25) → fw.vnskill.org

```bash
# 1. Cài OpenVPN
sudo apt install openvpn easy-rsa -y
sudo make-cadir /etc/openvpn/easy-rsa

# ⚠️ LƯU Ý: Để vào directory easy-rsa với quyền root, dùng một trong những cách này:

# Dùng sudo -s để mở root shell
sudo -s
cd /etc/openvpn/easy-rsa
# (Sau đó chạy các lệnh easyrsa)

# 2. Tạo PKI (TRONG /etc/openvpn/easy-rsa)
sudo ./easyrsa init-pki
sudo ./easyrsa build-ca nopass
# CN: skill20-ca

sudo ./easyrsa gen-dh
sudo ./easyrsa build-server-full server nopass
sudo ./easyrsa build-client-full fw-vnskill nopass

# 3. Copy certificates
sudo cp /etc/openvpn/easy-rsa/pki/ca.crt /etc/openvpn/
sudo cp /etc/openvpn/easy-rsa/pki/dh.pem /etc/openvpn/
sudo cp /etc/openvpn/easy-rsa/pki/issued/server.crt /etc/openvpn/
sudo cp /etc/openvpn/easy-rsa/pki/private/server.key /etc/openvpn/
```

**⚠️ QUAN TRỌNG: Copy client certs sang fw.vnskill.org**

Copy nội dung thủ công

**File 1: ca.crt**
```
-----BEGIN CERTIFICATE-----
MIIDSDCCAjCgAwIBAgIUbKVLo1JyPvqpl2xOPELfEtO2X1swDQYJKoZIhvcNAQEL
BQAwFTETMBEGA1UEAwwKc2tpbGwyMC1jYTAeFw0yNjA1MDUwODEyMDdaFw0zNjA1
MDIwODEyMDdaMBUxEzARBgNVBAMMCnNraWxsMjAtY2EwggEiMA0GCSqGSIb3DQEB
AQUAA4IBDwAwggEKAoIBAQDTYjG84aU83QljT53R/ssapnxAQ4kzg7SDAdTrYOne
XGwhdj2jC15QxQVHz7nr7hqRjHM/Spct43GHxevTV0d6r0gRC2zLszEMXiU1eHbP
d2EbrwzzUFUsGf0MVcaJIHuRQeE6X7ncu0/HmouZ4jRQHwZSC/EWfbh5nuQpUvAC
EwsPom+pDjtYoQmyua5b5mgsb0lGaa0e+g/yjQzRWsIR7w/48fYNaj2dAEx3zZ1b
+faEPZoJG1wyEYwZmp1SMTEWOhfvEmSywrwjay7NCtAYu5psJtQjlfws/cJCVbkL
/Y+AdsBH98/CVXoxbrNUmYyCoXkP5BefzPk+PjR7fsgBAgMBAAGjgY8wgYwwHQYD
VR0OBBYEFJgqyREY08mOH6WJbSmcoIdbuLZhMFAGA1UdIwRJMEeAFJgqyREY08mO
H6WJbSmcoIdbuLZhoRmkFzAVMRMwEQYDVQQDDApza2lsbDIwLWNhghRspUujUnI+
+qmXbE48Qt8S07ZfWzAMBgNVHRMEBTADAQH/MAsGA1UdDwQEAwIBBjANBgkqhkiG
9w0BAQsFAAOCAQEApVahmfc6DvekznteqPwLtVC+vfflAU8lpgCYuZRf0gnlrVbt
SflXVYtGyvGWiJIoq81vUKRKEp+I9ON8cxIHzCSog0Gegsu46ti6V0Q3xb70T0yk
byg0dukQuxbDN2q/lr62T/nDhQ/C4Fl7xQScKFXMvIh0H+sZfbLHaJnAommENzDQ
gkIrZ6Bk4aldORzvK2CmWtJzUZkxufEg9LP+X1yK7BgAOt1Luhiza4YETjLAljzq
13xb5+3mzxDnUsYBBAo3uLgYk8slmVqewEhjuEPcs/9u+MDu7WRZmgFQckma72Dt
DmBW3zOBGvrRkZ0a/hBh95XVa5Lmok4M0xIrUA==
-----END CERTIFICATE-----
```

**File 2: fw-vnskill.crt** (lấy từ phần "-----BEGIN CERTIFICATE-----" đến "-----END CERTIFICATE-----" thứ 2)
```
-----BEGIN CERTIFICATE-----
MIIDVzCCAj+gAwIBAgIRAJ5CcZ7GN83RgZkihctU5rswDQYJKoZIhvcNAQELBQAw
FTETMBEGA1UEAwwKc2tpbGwyMC1jYTAeFw0yNjA1MDUwODEyNDJaFw0yODA4MDcw
ODEyNDJaMBUxEzARBgNVBAMMCmZ3LXZuc2tpbGwwggEiMA0GCSqGSIb3DQEBAQUA
A4IBDwAwggEKAoIBAQCK8xBsC3HlwXLKKNpD3NU5tuviX6ga7u7/nf2/ByVGZtU+
p3ogLSZD1xCZaLQ0voVzqsfvJ399hxbkSPIOBMjLQ7PBD38KmGWVhPWX2HpMBrkx
FpZ1t4iatF8IDl69B7aQqoIzQPFmqh1Dq9Q6r/MkbXwI52lOhw11JFrArL09/Zus
5eX1gposcCKupi4efdRBQI8Y0fiJ8qCQxf4tXhCNqjBVNQGEiH7vGbxasix4o4Ki
a6xBwvLscHJfUMTsgOIHxV6VaSo6fFojo4BQ5NVnr3JdTTAuE70mm8QO4QTizlbU
bIZTGz0vNCenJ2wysar08x2cxMnnivvzOjtphD1PAgMBAAGjgaEwgZ4wCQYDVR0T
BAIwADAdBgNVHQ4EFgQUQV7f95vmO0siAevBxUSNrI6I4aEwUAYDVR0jBEkwR4AU
mCrJERjTyY4fpYltKZygh1u4tmGhGaQXMBUxEzARBgNVBAMMCnNraWxsMjAtY2GC
FGylS6NScj76qZdsTjxC3xLTtl9bMBMGA1UdJQQMMAoGCCsGAQUFBwMCMAsGA1Ud
DwQEAwIHgDANBgkqhkiG9w0BAQsFAAOCAQEAcgoExVLOxjRf8wWSFjyOlr/027qN
NrAju5IK7DjEQvZDg8cldgSiXeWvaRoraDf0OkAjriDXpqatQEGcV6578mjVzSYj
iZuQ/8dy63xn+xZEMfWjrOHmd1kC2+dJ6DKv93ldDqq7EcGZO9JKLkckIwi/49Rt
F2JeDaXH0A0yH+bhR4NcrFJ2rXSNKwUx1FN5ZNtEYx8rjTw3N/QcpMRCEtxSYw3y
OTuULCwB0gAbE6HtdB7sgze0VOjTbDZOGbgeML546GjRHBgRcJ4NZt/qRXhJSB/K
oHLViNe/k0m67T/PZZDeetKUwW4damYkOnrhx4km3w3mQM9uW2onm2HusA==
-----END CERTIFICATE-----
```

**File 3: fw-vnskill.key** (phần -----BEGIN PRIVATE KEY----- đến -----END PRIVATE KEY-----)
```
-----BEGIN PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQCK8xBsC3HlwXLK
KNpD3NU5tuviX6ga7u7/nf2/ByVGZtU+p3ogLSZD1xCZaLQ0voVzqsfvJ399hxbk
SPIOBMjLQ7PBD38KmGWVhPWX2HpMBrkxFpZ1t4iatF8IDl69B7aQqoIzQPFmqh1D
q9Q6r/MkbXwI52lOhw11JFrArL09/Zus5eX1gposcCKupi4efdRBQI8Y0fiJ8qCQ
xf4tXhCNqjBVNQGEiH7vGbxasix4o4Kia6xBwvLscHJfUMTsgOIHxV6VaSo6fFoj
o4BQ5NVnr3JdTTAuE70mm8QO4QTizlbUbIZTGz0vNCenJ2wysar08x2cxMnnivvz
OjtphD1PAgMBAAECggEAENs85kabKirGMLU1CV+MdIR26E7/d0j+MH9rrZWB1aEb
BI9PtwCTME6yYlH77pwgV3Bj8eTiSAmv4sDgsIevDk2nzGeDW3cyd6maG7I03+0+
4TAiz6QUy+PO1YzcvGTnpnQw+GPMBU7k3vVE+VuoDQbFMdVVBqRGoyvmYJJ0IMVq
KrPC17LRZOL4rSNG4fy6N2rurdAHQYZNteS2biukxifzC4fSisDbq02xgVxAG/nq
jbDUrJ9O8a1LHdXeSdxtdq5ODEYaXd5PNFUE2XgZNOUv9rKluiaCzqSVGbWIJoKf
rO+m819xMOEXKpQ+uzYjwr1KSzM55qskhHIOulbnHQKBgQC3gmIVV78ZL5I+d+7/
AGsDd2lm3ETOIeKy5thr8IlQ24wUrDgTrNeeeE5gUDQS3aeS5YAU7H9LB7e568vu
Eqm/A4m4lB8UYGiq8Jd0IIYqhSgeZ0D9xVT69M2Pqz/XQpkV1d5D7dOP/kVHn50w
mD3njMIBrWiDk5lfmJFIvkSfvQKBgQDB1oJprTbSirVuXGwggbHCslSJshqpuHY3
v3SnFyOz/2/W3fniR9P12vA72yrl7zdscTEAPVteUZRbrl0NmS1nd/bpbX10Z+SK
14eXGMkYrzj5xldFlx7Xqp7dKw0hdAF4tpRx/DvCwRialhrcnfMxUq5c8hCF1APM
Hm3K14CL+wKBgGqIOKSnQfs/EKlPOuGyvm1Ov1PFf/Qi29Z8CRvwkebs7Y96wzs4
1hvbP7TOGszw/L1cmlSLTwKhwlkeuE7Hat/HEAalhr1vkpPaBDKYRwscLkQoMSSh
kEn4H/XNtswij3iLpfLNeEpZlKKV2M1DNHzdzCrpHol0AE/s5DrUqkYJAoGAQnBC
7PPI6atPeo9FJHMvuZskLLoWN3wZUQxXcHoW67gu3kfhQXT7KrarRujdMEipB4tY
j0t4iMCPiEkgbevFy0QsJmA38vE1PX2YZOrC6qoMblhUS277zFIX95is/H1lj7mM
8fDRjvReeYXfmSSuWYaMayExFp3P22PGoBLzZYcCgYA0ucfQxrN4888f9LdEHBy8
R+zIC5CrY0PgTBL/mD9XGQUNNqc+mVOiFoiPf6MS0ejMZvYw4VanjZG22fggVjdv
lkgNYhvknXnXgODD7unuzuvWx8/9R1AjL2aRRoeoTX2mJnFrGsmcbDJfqQ835U0a
t86Ap0QUYAkuxFEDNdEKsg==
-----END PRIVATE KEY-----
```

**Trên fw.vnskill.org, tạo files:**
```bash
sudo mkdir -p /etc/openvpn/certs

# Dán ca.crt
sudo nano /etc/openvpn/certs/ca.crt
# → Paste content ca.crt → Ctrl+X → Y → Enter

# Dán fw-vnskill.crt
sudo nano /etc/openvpn/certs/fw-vnskill.crt
# → Paste content fw-vnskill.crt → Ctrl+X → Y → Enter

# Dán fw-vnskill.key
sudo nano /etc/openvpn/certs/fw-vnskill.key
# → Paste content fw-vnskill.key → Ctrl+X → Y → Enter

# Set permissions
sudo chmod 600 /etc/openvpn/certs/*.key
sudo chmod 644 /etc/openvpn/certs/*.crt

# Verify
ls -la /etc/openvpn/certs/
```
---

```bash
# 4. Cấu hình OpenVPN server
sudo nano /etc/openvpn/site-to-site.conf
```

**Nội dung `/etc/openvpn/site-to-site.conf`:**
```conf
mode server
tls-server

dev tun0
proto udp
port 1194

ca   /etc/openvpn/ca.crt
cert /etc/openvpn/server.crt
key  /etc/openvpn/server.key
dh   /etc/openvpn/dh.pem

server 10.8.0.0 255.255.255.0

# Client Config Dir — báo VPN server biết fw-vnskill "sở hữu" 10.10.10.0/27
client-config-dir /etc/openvpn/ccd

# Route mạng PUBLIC CLOUD qua tunnel (server-side)
route 10.10.10.0 255.255.255.224

# Push routes về tất cả clients (đặc biệt janes-pc)
push "route 192.168.1.0 255.255.255.0"
push "route 192.168.2.0 255.255.255.128"

# ⚠️ QUAN TRỌNG: Chỉ định next hop 10.8.0.2 (fw.vnskill.org VPN IP)
# Nếu không có next hop → janes-pc gửi lên 10.8.0.1 → ICMP Redirect lỗi "Redirect Host"
push "route 10.10.10.0 255.255.255.224 10.8.0.2"

# Push DNS tự động → janes-pc không cần set thủ công
push "dhcp-option DNS 200.220.55.3"
push "dhcp-option DOMAIN skill20.net fast-provider.net vnskill.org"

keepalive 10 120
persist-key
persist-tun

verb 3
log /var/log/openvpn-s2s.log
status /var/log/openvpn-s2s-status.log
```

```bash
# 4.5 Cấu hình Client-Config-Dir (CCD) cho fw-vnskill
# Tên file = Common Name (CN) trong certificate của fw.vnskill.org
sudo mkdir -p /etc/openvpn/ccd
echo "iroute 10.10.10.0 255.255.255.224" | sudo tee /etc/openvpn/ccd/fw-vnskill
# iroute: báo OpenVPN khi có gói tới 10.10.10.0/27 → forward về client fw-vnskill

# 5. Khởi động
sudo systemctl enable openvpn@site-to-site
sudo systemctl start openvpn@site-to-site
sudo systemctl status openvpn@site-to-site

# Nếu đã chạy trước đó → restart để apply config mới
sudo systemctl restart openvpn@site-to-site
```

**Kiểm tra:**
```bash
ip a | grep tun0
# Phải thấy: tun0: ... inet 10.8.0.1 ✓
```

✅ **OpenVPN Server (fw.skill20.net) hoàn thành!**

---

### 📖 Giải thích: OpenVPN Topology — Net30 vs Subnet

> **Lý do quan trọng:** Topology ảnh hưởng trực tiếp đến việc janes-pc có thể ping thẳng `10.10.10.1` hay không.

**Net30 (mặc định — đang dùng):**
```
VPN Server (fw.skill20.net) 10.8.0.1
    │
    ├── fw.vnskill.org  ←→  10.8.0.1 - 10.8.0.2  (/30 riêng)
    │                        Chỉ 2 máy này nói chuyện trực tiếp
    │
    └── janes-pc        ←→  10.8.0.5 - 10.8.0.6  (/30 riêng khác)
                             Chỉ 2 máy này nói chuyện trực tiếp
```
→ janes-pc → `10.10.10.1` phải qua VPN server → server gửi ICMP Redirect sang fw.vnskill.org
→ **Triệu chứng:** `From 10.8.0.1 Redirect Host (New nexthop: 10.8.0.2)`
→ **Ping vẫn hoạt động** (0% packet loss) — chỉ là thông báo thừa

**Subnet topology (fix đúng chuẩn):**
```
VPN Server (fw.skill20.net) 10.8.0.1
    │
    ├── fw.vnskill.org  10.8.0.2  ┐
    │                              ├── Tất cả trong cùng 10.8.0.0/24
    └── janes-pc        10.8.0.6  ┘   Nói chuyện trực tiếp, không qua server
```
→ janes-pc gửi thẳng tới `10.8.0.2` → **Không có ICMP Redirect**

**Bật subnet topology** (thêm vào `site-to-site.conf`):
```conf
topology subnet        # ← thêm trước dòng server
server 10.8.0.0 255.255.255.0
```
```bash
sudo systemctl restart openvpn@site-to-site
# janes-pc reconnect VPN → nhận route mới → ping sạch ✓
```

> **Với bài lab:** Cả 2 topology đều chấp nhận được. Net30 ping vẫn OK (0% packet loss). Subnet topology là best practice cho production.

---

## ⚠️ **CHUYỂN SANG fw.vnskill.org ĐỂ CẤU HÌNH CLIENT**

### Step 5.2: OpenVPN Client trên fw.vnskill.org

```bash
# 1. Cài OpenVPN
sudo apt install openvpn -y

# 2. Copy certificates từ /etc/openvpn/certs (hoặc tạo mới từ fw.skill20.net)
# Nếu đã tạo certs trong /etc/openvpn/certs/ (như hướng dẫn trước):
sudo mkdir -p /etc/openvpn/client
sudo cp /etc/openvpn/certs/* /etc/openvpn/client/
sudo chmod 600 /etc/openvpn/client/*.key
sudo chmod 644 /etc/openvpn/client/*.crt

# Hoặc copy thủ công từ fw.skill20.net:
sudo nano /etc/openvpn/client/ca.crt           # Paste ca.crt
sudo nano /etc/openvpn/client/fw-vnskill.crt   # Paste fw-vnskill.crt
sudo nano /etc/openvpn/client/fw-vnskill.key   # Paste fw-vnskill.key

# 3. Cấu hình client
sudo nano /etc/openvpn/client.conf
```

**Nội dung `/etc/openvpn/client.conf`:**
```conf
mode p2p
tls-client

dev tun0
proto udp
remote 200.220.55.1 1194

ca   /etc/openvpn/client/ca.crt
cert /etc/openvpn/client/fw-vnskill.crt
key  /etc/openvpn/client/fw-vnskill.key

route 192.168.1.0 255.255.255.0 10.8.0.1
route 192.168.2.0 255.255.255.128 10.8.0.1

keepalive 10 120
persist-key
persist-tun

verb 3
log /var/log/openvpn-client.log
```

```bash
# 4. Khởi động
sudo systemctl enable openvpn@client
sudo systemctl start openvpn@client
sudo systemctl status openvpn@client

# Kiểm tra
ip a | grep tun0
# Phải thấy: tun0 inet 10.8.x.x ✓
```

---

## VII. VALIDATION CHECKLIST

### ✅ OFFICE NETWORK - fw.skill20.net
- [ ] IP Forwarding: `sysctl net.ipv4.ip_forward` → 1
- [ ] Iptables rules: `sudo iptables -L -v -n` → 10+ rules
- [ ] DHCP status: `sudo systemctl status isc-dhcp-server` → active

### ✅ OFFICE NETWORK - file.skill20.net & Clients
- [ ] DHCP working: `ip a` → 192.168.1.2 (file), 192.168.1.50-150 (clients)
- [ ] DNS resolve: `nslookup fw.skill20.net 192.168.1.2` → 192.168.1.1
- [ ] Network ping: `ping 192.168.1.2` → OK ✓

### ✅ FILE SERVER - file.skill20.net
- [ ] RAID5: `/proc/mdstat` → [UUU] (3 disks)
- [ ] LVM: `sudo lvs` → file|data|~2G
- [ ] /data mount: `df -h | grep /data` → mounted
- [ ] LDAP: `ldapsearch -x -b dc=skill20,dc=net uid=adam` → found
- [ ] NFS: `showmount -e 127.0.0.1` → 2 exports
- [ ] SAMBA: `smbclient -L localhost -U%` → [public-files]
- [ ] DNS: `nslookup private.skill20.net 127.0.0.1` → 192.168.2.2

### ✅ PRIVATE SERVER - private.skill20.net
- [ ] MySQL: `sudo systemctl status mysql` → active
- [ ] Apache2: `sudo systemctl status apache2` → active
- [ ] LDAP auth: `curl -u adam:Passw0rd$ http://127.0.0.1` → 200 OK
- [ ] Icinga2: `sudo systemctl status icinga2` → active
- [ ] SSH chroot: `ssh webmaster@localhost` → pwd = /

### ✅ CLIENT - client1.skill20.net
- [ ] GNOME GUI: `systemctl status display-manager` → active
- [ ] LDAP login: Đăng nhập với adam/Passw0rd$ → OK
- [ ] NFS mounts: `mount | grep nfs` → 2 mounts
- [ ] Home directory: `ls -ld /data/home/adam` → owned by adam

### ✅ VPN - Site-to-Site
- [ ] fw.skill20.net tun0: `ip a | grep tun0` → inet 10.8.0.1
- [ ] fw.vnskill.org tun0: `ip a | grep tun0` → inet 10.8.x.x
- [ ] Ping through VPN: `ping 10.8.0.x` → OK ✓

---

## VIII. DEBUG GUIDE - HƯỚNG DẪN TÌM LỖI CHI TIẾT

### Debug Approach: Test từng Layer riêng

Mỗi lần chạy 1 bước, kiểm tra **ngay** các dấu hiệu này:

---

### 🔍 LAYER 1: NETWORK CONNECTIVITY (ping, route, ARP)

**Mục tiêu:** Xác nhận các VMs có thể giao tiếp cơ bản

```bash
# Từ fw.skill20.net
ping 192.168.1.2           # fw → file
ping 192.168.2.2           # fw → private
ping 200.220.55.3          # fw → ISP DNS

# Từ file.skill20.net
ping 192.168.1.1           # file → fw (gateway)
ping 192.168.2.2           # file → private (qua fw)
ping 8.8.8.8               # file → Internet

# Từ private.skill20.net
ping 192.168.1.2           # private → file
ping 192.168.2.1           # private → fw (gateway)
ping 8.8.8.8               # private → Internet

# Check routing
ip route
# Phải thấy:
#   192.168.1.0/24 via 192.168.2.1  (từ private)
#   default via 192.168.2.1          (từ private)
```

**Nếu ping fail:**
```bash
# 1. Kiểm tra interface
ip a
# Phải thấy tất cả interfaces UP (state UP)

# 2. Kiểm tra netplan syntax
sudo netplan validate
# Phải báo: ✓ netplan validate
# Hoặc: ✗ invalid ... → sửa lại file

# 3. Kiểm tra ARP cache
arp -a
# Phải thấy ARP entries cho các máy khác

# 4. Kiểm tra firewall/iptables
sudo iptables -L -n | head -20
# Nếu policy quá khắt → ping sẽ fail

# 5. Test từng bước:
ip route add 192.168.1.0/24 via 192.168.1.1
ping 192.168.1.2
```

---

### 🔍 LAYER 2: SERVICE STARTUP (systemctl)

**Mục tiêu:** Xác nhận services khởi động đúng & lắng nghe trên port

```bash
# Kiểm tra service status
sudo systemctl status isc-dhcp-server        # DHCP
sudo systemctl status bind9                  # DNS
sudo systemctl status slapd                  # LDAP
sudo systemctl status nfs-kernel-server      # NFS
sudo systemctl status smbd                   # Samba
sudo systemctl status mysql                  # MySQL
sudo systemctl status apache2                # Apache

# Nếu service fail:
sudo systemctl restart SERVICE_NAME
sudo systemctl status SERVICE_NAME

# Log details
sudo journalctl -u SERVICE_NAME -n 50
# Hoặc
sudo tail -f /var/log/SERVICE_NAME.log       # Check logs real-time
```

**Cụ thể từng service:**

```bash
# 1. DHCP Server
sudo systemctl status isc-dhcp-server
# Nếu báo: failed
#   → sudo systemctl restart isc-dhcp-server
#   → sudo journalctl -u isc-dhcp-server -n 50
#   → Tìm dòng "ERROR" hoặc "cannot bind"
#   → Kiểm tra INTERFACESv4 trong /etc/default/isc-dhcp-server

# 2. LDAP Server
sudo systemctl status slapd
# Nếu fail:
#   → sudo slapd -d config -h ldapi:// (test mode)
#   → Kiểm tra /etc/ldap/slapd.d/cn=config

# 3. DNS Server (BIND9)
sudo systemctl status bind9
# Nếu fail:
#   → sudo named-checkconf              (kiểm tra syntax)
#   → sudo named-checkzone skill20.net /etc/bind/db.skill20.net
#   → sudo tail -f /var/log/syslog | grep named

# 4. NFS Server
sudo systemctl status nfs-kernel-server
# Nếu fail:
#   → sudo service nfs-server restart
#   → sudo exportfs -a                  (reload exports)
#   → sudo showmount -e 127.0.0.1       (kiểm tra)

# 5. Samba
sudo systemctl status smbd nmbd
# Nếu fail:
#   → sudo testparm                     (kiểm tra cú pháp)
#   → sudo tail -f /var/log/samba/log.smbd
```

---

### 🔍 LAYER 3: PORT LISTENING (netstat/ss)

**Mục tiêu:** Kiểm tra service có lắng nghe trên port đúng

```bash
# Xem tất cả listening ports
sudo ss -tlnp | grep LISTEN

# Kiểm tra cụ thể:
sudo ss -tlnp | grep :53         # DNS (port 53)
sudo ss -tlnp | grep :389        # LDAP (port 389)
sudo ss -tlnp | grep :111        # NFS portmapper (port 111)
sudo ss -tlnp | grep :445        # Samba (port 445)
sudo ss -tlnp | grep :3306       # MySQL (port 3306)
sudo ss -tlnp | grep :80         # Apache (port 80)
sudo ss -tlnp | grep :1194       # OpenVPN (port 1194)

# Nếu port không lắng nghe:
# → Service không khởi động thành công
# → Xem logs: sudo journalctl -u SERVICE_NAME

# Kiểm tra specific port:
sudo lsof -i :389
# Nếu không trả về gì → LDAP không chạy

# Test connection tới port
nc -zv 127.0.0.1 389            # LDAP
nc -zv 127.0.0.1 53             # DNS
nc -zv 127.0.0.1 2049           # NFS
```

---

### 🔍 LAYER 4: SERVICE PROTOCOL TEST (ldapsearch, nslookup, curl, etc.)

**Mục tiêu:** Kiểm tra service respond đúng protocol

```bash
# DNS Test
nslookup fw.skill20.net 127.0.0.1
# Phải trả về: Address: 192.168.1.1

dig fw.skill20.net @127.0.0.1 +short
# Phải trả về: 192.168.1.1

# LDAP Test
ldapsearch -x -h 127.0.0.1 -b "dc=skill20,dc=net" uid=adam
# Phải trả về:
#   dn: uid=adam,ou=People,dc=skill20,dc=net
#   cn: adam
#   uid: adam

# NFS Test
showmount -e 192.168.1.2
# Phải trả về:
#   /data/documents  192.168.1.0/24
#   /data/home       192.168.1.0/24

# Samba Test
smbclient -L 192.168.1.2 -U%
# Phải thấy: [public-files]

# MySQL Test
mysql -u root -p'Passw0rd$' -h 127.0.0.1 -e "SHOW DATABASES;"
# Phải trả về: mysql, information_schema, etc.

# Apache Test
curl -H "Host: intranet.skill20.net" http://127.0.0.1 2>/dev/null | head
# Nếu cần auth: curl -u adam:Passw0rd$ ...
# Phải trả về: <h1> ... </h1> hoặc 401 Unauthorized

# Icinga2 Test
sudo icinga2 daemon -C
# Phải báo: ✓ validation successful
```

---

### 🔍 LAYER 5: FILE SYSTEM & PERMISSIONS

**Mục tiêu:** Kiểm tra thư mục, permissions, mount points

```bash
# RAID & LVM
sudo lvs
# Phải thấy: file|data|2G ✓

df -h
# Phải thấy: /data mounted với ~2GB ✓

sudo mdstat
# Phải thấy: md0 [UUU] (3 disks active)

# Directory structure
ls -ld /data/documents /data/home/adam /data/home/jane /www/intranet
# Phải thấy tất cả thư mục

# Permissions (chỉnh sửa theo yêu cầu)
ls -ld /data/documents
# Phải: drwxrwxrwx (777)

ls -ld /data/home/adam
# Phải: drwx------ (700) owner=adam

# NFS Mount (từ client)
mount | grep nfs
# Phải thấy: /mnt/documents on ... (nfs), /data/home on ... (nfs)

# Check mount point accessible
ls /mnt/documents
# Phải liệt kê files
```

---

### 🔍 LAYER 6: CONFIG FILE SYNTAX

**Mục tiêu:** Xác nhận cấu hình không có lỗi

```bash
# DNS Config
sudo named-checkconf
# Phải chạy không báo lỗi

sudo named-checkzone skill20.net /etc/bind/db.skill20.net
# Phải báo: zone skill20.net loaded

# DHCP Config
sudo dhcpd -t
# Phải báo: syntax OK

# Apache Config
sudo apache2ctl configtest
# Phải báo: Syntax OK

# Samba Config
sudo testparm -s
# Phải báo: Loaded services file OK

# Icinga2 Config
sudo icinga2 daemon -C
# Phải báo: ✓ validation successful

# OpenVPN Config
sudo openvpn --config /path/to/config.conf --verb 3
# (chạy 5 giây rồi dừng Ctrl+C)
# Phải thấy: "Initialization Sequence Completed"
```

---

### 🔍 DEBUG WORKFLOW CHECKLIST

**Khi setup fail, làm theo order này:**

1. **Kiểm tra Network Layer (LAYER 1)**
   ```bash
   ping 192.168.1.1
   ip route
   ip a
   ```

2. **Kiểm tra Service Started (LAYER 2)**
   ```bash
   sudo systemctl status SERVICE_NAME
   sudo journalctl -u SERVICE_NAME -n 20
   ```

3. **Kiểm tra Port Listening (LAYER 3)**
   ```bash
   sudo ss -tlnp | grep SERVICE_PORT
   ```

4. **Kiểm tra Protocol Response (LAYER 4)**
   ```bash
   nslookup / ldapsearch / curl / mysql
   ```

5. **Kiểm tra Files & Perms (LAYER 5)**
   ```bash
   ls -la /path/to/files
   mount | grep nfs
   ```

6. **Kiểm tra Config Syntax (LAYER 6)**
   ```bash
   sudo named-checkconf
   sudo testparm -s
   ```

---

### 📝 EXAMPLE: "LDAP Auth Fail" - Debug Steps

**Tình huống:** Apache LDAP authentication không hoạt động

```bash
# LAYER 2: Is LDAP service running?
sudo systemctl status slapd
# Nếu inactive → sudo systemctl start slapd

# LAYER 3: Is port 389 listening?
sudo ss -tlnp | grep 389
# tcp LISTEN slapd (dùng port 389)

# LAYER 4: Can we query LDAP?
ldapsearch -x -h 192.168.1.2 -b "dc=skill20,dc=net" uid=adam
# Nếu fail → kiểm tra LDAP database có users không

# LAYER 6: Apache config syntax
sudo apache2ctl configtest
# Nếu lỗi → fix AuthLDAPURL

# Test curl với auth
curl -u adam:Passw0rd$ -H "Host: intranet.skill20.net" http://192.168.1.x
# Nếu 401 → password sai
# Nếu 200 → hoạt động ✓

# Kiểm tra Apache logs
sudo tail -f /var/log/apache2/error.log
# Tìm dòng "ldap" để thấy lỗi cụ thể
```

---

### 📝 EXAMPLE: "NFS Mount Fail" - Debug Steps

**Tình huống:** Client mount NFS thất bại

```bash
# LAYER 1: Network connectivity
ping 192.168.1.2
# Nếu fail → setup mạng có vấn đề

# LAYER 2: NFS Server running?
ssh 192.168.1.2
sudo systemctl status nfs-kernel-server
# Nếu inactive → service không start

# LAYER 3: Port 2049 listening?
sudo ss -tlnp | grep 2049
# Hoặc rpcinfo
sudo rpcinfo -p 192.168.1.2 | grep nfs

# LAYER 4: Can we see exports?
showmount -e 192.168.1.2
# Phải thấy: /data/documents, /data/home

# LAYER 5: Client side mount
sudo mount -t nfs 192.168.1.2:/data/documents /mnt/test
# Nếu fail → kiểm tra /etc/fstab syntax
# Nếu success → mount -a thành công ✓

# Kiểm tra mount points
mount | grep nfs
df -h /mnt/documents
```

---

### 🛠️ COMMON FIXES

| Lỗi | Fix |
|-----|-----|
| "Cannot bind to port" | Port đã được dùng: `sudo lsof -i :PORT \| grep LISTEN` → kill process |
| "Connection refused" | Service not running: `sudo systemctl start SERVICE` |
| "Permission denied" | Check perms: `ls -la /file/path` → chown/chmod |
| "Name or service not known" | DNS không resolve: `nslookup DOMAIN 192.168.1.2` → fix DNS |
| "Authentication failed" | Check user/password: `ldapsearch -x -W -h SERVER` |
| "Device or resource busy" | Mount point occupied: `sudo umount /mount/point` → retry |
| "File exists" | Already mounted: `mount \| grep /mount/point` → skip |

---

**Document Version:** 3.0 (Tiếng Việt - Định Dạng Tối Ưu)  
**Last Updated:** 2026-05-04  
**Basis:** De Bai.md + QTLinux.md  
**Target:** 100% Điểm Số Tuyệt Đối

---

## 🚀 QUICK START

**Thứ tự triển khai:**
```
1. fw.skill20.net: IP Forwarding + Iptables + DHCP + DNS (2h)
2. file.skill20.net: RAID5 + LVM + LDAP + NFS + SAMBA + BIND9 (4-5h)
3. private.skill20.net: MySQL + Apache+LDAP + Icinga2 + SSH Chroot (3-4h)
4. client1.skill20.net: GNOME + LDAP + NFS (1-2h)
5. VPN: OpenVPN S2S server + client (2-3h)
6. Validation + Troubleshooting (2h)

Total: 14-19 hours (cộng waiting for services, reboots)
```

**Các lệnh test nhanh:**
```bash
# Network OK?
ping 192.168.1.1 && ping 192.168.2.2 && ping 200.220.55.3

# Services up?
sudo systemctl status isc-dhcp-server bind9 slapd nfs-kernel-server smbd mysql apache2

# Firewall OK?
sudo iptables -L -n | grep -c ACCEPT

# VPN tunnel up?
ip a | grep tun0
```
