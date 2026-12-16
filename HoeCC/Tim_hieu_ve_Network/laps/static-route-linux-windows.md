# Báo cáo lab cấu hình static route trên Linux và Windows

*Dec 16, 2026 · Mai Văn Luân*

## Mục lục

- [1. Mục tiêu](#1-mục-tiêu)
- [2. Cơ sở lý thuyết](#2-cơ-sở-lý-thuyết)
- [3. Mô hình lab](#3-mô-hình-lab)
  - [3.1. Thiết bị và địa chỉ](#31-thiết-bị-và-địa-chỉ)
  - [3.2. Switch ảo trong VMware](#32-switch-ảo-trong-vmware)
- [4. Cấu hình](#4-cấu-hình)
  - [4.1. Client](#41-client)
  - [4.2. Router r1](#42-router-r1)
  - [4.3. Router r2](#43-router-r2)
  - [4.4. Bật IP forwarding trên r1 và r2](#44-bật-ip-forwarding-trên-r1-và-r2)
  - [4.5. Máy Windows](#45-máy-windows)
- [5. Kiểm tra kết quả](#5-kiểm-tra-kết-quả)

---

## 1. Mục tiêu

Bài lab dựng hai mạng LAN tách biệt, nối với nhau qua hai router Linux, và cấu hình static route để máy client Ubuntu ở LAN-A liên lạc được với máy Windows ở LAN-B. Kết quả: client ping thông Windows (`192.168.20.10`) với ttl=126, traceroute hai chiều đi đúng qua r1 và r2.

Nội dung thuộc chương trình intern mảng hệ thống/hạ tầng, phần cấu hình static route trên Linux và Windows. Bài lab là nền cho các phần tiếp theo: firewall (iptables, Windows Defender Firewall) và load balancer (HAProxy).

Môi trường: VMware Workstation trên máy Windows; 3 máy ảo Ubuntu Server; máy Windows thật đóng vai host ở LAN-B.

## 2. Cơ sở lý thuyết

**Switch và router.** Switch làm việc ở lớp 2: chuyển khung (frame) giữa các máy trong cùng một mạng dựa trên địa chỉ MAC. Router làm việc ở lớp 3: nối các mạng khác nhau, chuyển gói (packet) dựa trên địa chỉ IP đích và bảng định tuyến. Mỗi cổng của router thuộc một mạng khác nhau và có IP riêng.

**Địa chỉ MAC và IP.** IP cho biết gói từ đâu và cần tới đâu, nên giữ nguyên trên suốt đường đi. MAC chỉ có ý nghĩa trong một mạng lớp 2, nên mỗi router bóc khung cũ và đóng khung mới với MAC của chặng kế tiếp. Máy dùng ARP để hỏi MAC tương ứng với một IP trong cùng mạng.

**Bảng định tuyến và static route.** Mỗi dòng trong bảng định tuyến gồm mạng đích, next-hop (router kế tiếp) và cổng đi ra. Máy tự có route tới các mạng nối trực tiếp. Mạng không nối trực tiếp thì phải được chỉ đường: bằng tay (static route) hoặc qua giao thức định tuyến động (OSPF, RIP...). Static route đơn giản, dễ đoán, không tốn tài nguyên, nhưng phải cấu hình trên từng máy và không tự chuyển đường khi có sự cố.

**Longest prefix match.** Khi nhiều route cùng khớp với địa chỉ đích, route có prefix dài nhất (cụ thể nhất) được chọn. Default route `0.0.0.0/0` khớp mọi địa chỉ nên chỉ dùng khi không có route nào cụ thể hơn.

**Next-hop phải cùng mạng.** Để gửi gói cho next-hop, máy phải ARP được MAC của next-hop, nên next-hop phải nằm trong mạng của một cổng trên máy đó.

**Route hai chiều.** Ping chỉ thành công khi cả gói đi (echo request) lẫn gói về (echo reply) đều có đường. Mỗi máy trên đường đi phải biết đường tới mạng nguồn lẫn mạng đích.

**IP forwarding.** Mặc định Linux bỏ gói không gửi cho chính nó. Muốn một máy Linux làm router phải bật `net.ipv4.ip_forward=1`.

**TTL.** Mỗi router giảm TTL của gói đi 1. Gói hết TTL bị bỏ và router gửi về ICMP Time Exceeded. Traceroute dựa vào cơ chế này để liệt kê các router trên đường đi. Giá trị TTL ban đầu mặc định của Linux là 64, của Windows là 128.

Tài liệu tham khảo: J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, 6th Edition, chương Network Layer.

## 3. Mô hình lab

Lab gồm ba mạng: LAN-A (192.168.10.0/24), Transit (10.0.0.0/30) và LAN-B (192.168.20.0/24). Client và Windows không chung switch nào, nên mọi gói giữa hai máy phải đi qua r1 và r2.

![Topology lab: 2 host, 2 router, 3 switch ảo](images/sr-topology.png)

*Hình 1. Topology lab: 2 host, 2 router, 3 switch ảo*

### 3.1. Thiết bị và địa chỉ

| Máy | Vai trò | Cổng | MAC | Mạng (switch) | IP |
|---|---|---|---|---|---|
| client (`ubuntu-lab-03`) | Host | ens33 | 00:0c:29:1e:9e:13 | NAT | 192.168.140.132/24 (DHCP) |
| client (`ubuntu-lab-03`) | Host | ens37 | 00:0c:29:37:f7:b6 | LAN-A | 192.168.10.10/24 |
| r1 (`ubuntu-lab-01`) | Router | ens33 | 00:0c:29:d2:8c:70 | LAN-A | 192.168.10.1/24 |
| r1 (`ubuntu-lab-01`) | Router | ens37 | 00:50:56:35:ca:b8 | Transit | 10.0.0.1/30 |
| r2 (`ubuntu-lab-02`) | Router | ens33 | 00:0c:29:0e:a3:3a | Transit | 10.0.0.2/30 |
| r2 (`ubuntu-lab-02`) | Router | ens37 | 00:50:56:29:f1:86 | LAN-B | 192.168.20.1/24 |
| Windows thật | Host | VMware Network Adapter VMnet4 | 00:50:56:c0:00:04 | LAN-B | 192.168.20.10/24 |

Cổng ens33 của client nối NAT chỉ để ra Internet, không thuộc đường đi của bài lab. Mỗi VM cấp 2 GB RAM.

### 3.2. Switch ảo trong VMware

Switch ảo của VMware không cần quản lý: không có IP, không có lệnh cấu hình. Việc cấu hình gồm tạo switch và chọn mạng cho từng card của VM, tương đương cắm dây từ card vào switch.

| Switch | Loại trong VMware | DHCP | Nối máy thật | Các cổng cắm vào |
|---|---|---|---|---|
| LAN-A | LAN Segment | Không có | Không | client ens37, r1 ens33 |
| Transit | VMnet3 (Custom) | Tắt | Không | r1 ens37, r2 ens33 |
| LAN-B | VMnet4 (Host-only) | Tắt | Có | r2 ens37, card VMnet4 của Windows |

VMnet3 bỏ chọn "Connect a host virtual adapter" và "Use local DHCP service", vì máy thật không cần vào mạng Transit và IP được đặt tĩnh.

![Virtual Network Editor: cấu hình VMnet3 (Transit)](images/sr-vmnet3.png)

*Hình 2. Virtual Network Editor: cấu hình VMnet3 (Transit).*

VMnet4 chọn "Connect a host virtual adapter" để máy Windows thật có cổng trong LAN-B (VMware Network Adapter VMnet4), subnet 192.168.20.0/24, tắt DHCP.

![Virtual Network Editor: cấu hình VMnet4 (LAN-B)](images/sr-vmnet4.png)

*Hình 3. Virtual Network Editor: cấu hình VMnet4 (LAN-B).*

LAN-A dùng LAN Segment, tạo trong Settings của VM (nút LAN Segments...). Mỗi VM có 2 Network Adapter; mục Advanced của mọi card để Bandwidth = Unlimited, Packet Loss = 0, Latency = 0.

![Settings của r1: Network Adapter gắn vào LAN Segment LAN-A, Network Adapter 2 gắn vào VMnet3](images/sr-r1-settings.png)

*Hình 4. Settings của r1: Network Adapter gắn vào LAN Segment LAN-A, Network Adapter 2 gắn vào VMnet3.*

## 4. Cấu hình

Thứ tự thực hiện đi từ lớp dưới lên: (1) tạo switch ảo và gắn card (mục 3.2); (2) đặt IP cho từng cổng; (3) bật IP forwarding trên router và thêm static route. Mỗi máy chỉ cần route tới những mạng không nối trực tiếp với nó:

| Máy | Mạng nối trực tiếp | Static route cần thêm |
|---|---|---|
| client | LAN-A | 192.168.20.0/24 via 192.168.10.1 (r1) |
| r1 | LAN-A, Transit | 192.168.20.0/24 via 10.0.0.2 (r2) |
| r2 | Transit, LAN-B | 192.168.10.0/24 via 10.0.0.1 (r1) |
| Windows | LAN-B | 192.168.10.0/24 via 192.168.20.1 (r2) |

Trên Ubuntu, IP và route được khai báo vĩnh viễn trong `/etc/netplan/00-installer-config.yaml`, áp dụng bằng `sudo netplan apply`. File được đặt quyền `600` (`sudo chmod 600`) theo yêu cầu của netplan, nên phải dùng `sudo cat` mới đọc được.

### 4.1. Client

Cổng ens33 nhận IP qua DHCP từ NAT; cổng ens37 có IP tĩnh trong LAN-A và một static route tới LAN-B qua r1.

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
    ens37:
      addresses: [192.168.10.10/24]
      routes:
        - to: 192.168.20.0/24
          via: 192.168.10.1
```

![Client: các cổng, MAC, IP và ping thông tới r1 (cùng switch LAN-A)](images/sr-client-ip.png)

*Hình 5. Client: các cổng, MAC, IP và ping thông tới r1 (cùng switch LAN-A).*

![Client: file netplan](images/sr-client-netplan.png)

*Hình 6. Client: file netplan.*

Bảng định tuyến của client có đủ ba loại route: `proto kernel` (mạng nối trực tiếp, tự sinh khi gán IP), `proto static` (static route đã thêm) và `proto dhcp` (default route nhận từ NAT). Gói tới 192.168.20.0/24 khớp route static `/24` nên đi ra ens37 tới r1; các đích khác đi theo default ra ens33.

![Client: bảng định tuyến](images/sr-client-route.png)

*Hình 7. Client: bảng định tuyến.*

### 4.2. Router r1

```yaml
network:
  version: 2
  ethernets:
    ens33:
      addresses: [192.168.10.1/24]
    ens37:
      addresses: [10.0.0.1/30]
      routes:
        - to: 192.168.20.0/24
          via: 10.0.0.2
```

![r1: các cổng, IP và ping thông tới r2 (cùng switch Transit)](images/sr-r1-ip.png)

*Hình 8. r1: các cổng, IP và ping thông tới r2 (cùng switch Transit).*

![r1: file netplan](images/sr-r1-netplan.png)

*Hình 9. r1: file netplan.*

![r1: bảng định tuyến, hai mạng nối trực tiếp và static route tới 192.168.20.0/24 qua 10.0.0.2](images/sr-r1-route.png)

*Hình 10. r1: bảng định tuyến, hai mạng nối trực tiếp và static route tới 192.168.20.0/24 qua 10.0.0.2.*

### 4.3. Router r2

```yaml
network:
  version: 2
  ethernets:
    ens33:
      addresses: [10.0.0.2/30]
      routes:
        - to: 192.168.10.0/24
          via: 10.0.0.1
    ens37:
      addresses: [192.168.20.1/24]
```

Các cổng và IP của r2 xem ở Hình 22 (mục 6.4).

![r2: file netplan](images/sr-r2-netplan.png)

*Hình 11. r2: file netplan.*

![r2: bảng định tuyến, có route chiều về 192.168.10.0/24 qua 10.0.0.1](images/sr-r2-route.png)

*Hình 12. r2: bảng định tuyến, có route chiều về 192.168.10.0/24 qua 10.0.0.1.*

### 4.4. Bật IP forwarding trên r1 và r2

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
```

File trong `/etc/sysctl.d/` giữ thiết lập sau khi khởi động lại. Client không bật forwarding (giá trị 0) vì nó không phải router.

![r1: net.ipv4.ip_forward = 1](images/sr-r1-ipforward.png)

![r2: net.ipv4.ip_forward = 1](images/sr-r2-ipforward.png)

![client: net.ipv4.ip_forward = 0](images/sr-client-ipforward.png)

*Hình 13. Giá trị net.ipv4.ip_forward: r1 = 1, r2 = 1, client = 0.*

### 4.5. Máy Windows

Chạy CMD với quyền Administrator:

```bat
:: đổi IP card VMnet4 (VMware mặc định gán 192.168.20.1, trùng r2)
netsh interface ipv4 set address name="VMware Network Adapter VMnet4" static 192.168.20.10 255.255.255.0

:: route tạm thời về LAN-A qua r2 (không dùng -p)
route add 192.168.10.0 mask 255.255.255.0 192.168.20.1

:: cho phép ping vào từ mạng lab
netsh advfirewall firewall add rule name="Lab ICMP" protocol=icmpv4:8,any dir=in action=allow remoteip=192.168.10.0/24
netsh advfirewall firewall set rule name="Lab ICMP" new remoteip=192.168.10.0/24,192.168.20.0/24
```

![Windows: thêm route và firewall rule](images/sr-win-route-add.png)

*Hình 14. Windows: thêm route và firewall rule.*

![Windows: card VMware Network Adapter VMnet4 có IP 192.168.20.10/24](images/sr-win-ip.png)

*Hình 15. Windows: card VMware Network Adapter VMnet4 có IP 192.168.20.10/24.*

Trong bảng route, dòng `192.168.10.0  255.255.255.0  192.168.20.1  192.168.20.10  36` nằm ở Active Routes, còn Persistent Routes là None: đây là route tạm, mất khi khởi động lại. Interface List cho biết MAC của card VMnet4 là `00-50-56-c0-00-04`.

![Windows: bảng định tuyến (route print -4)](images/sr-win-route-print.png)

*Hình 16. Windows: bảng định tuyến (route print -4).*

## 5. Kiểm tra kết quả

Kiểm tra theo thứ tự từ gần tới xa: trước hết trong từng switch (Hình 5, 8, 22), sau đó qua một router, cuối cùng qua cả hai router.

| Từ | Tới | Qua router | Kết quả | TTL nhận được | Hình |
|---|---|---|---|---|---|
| client | r1 (192.168.10.1) | Không | Thông, 0% loss | 64 | 5 |
| r1 | r2 (10.0.0.2) | Không | Thông, 0% loss | 64 | 8 |
| r2 | Windows (192.168.20.10) | Không | Thông, 0% loss | 128 | 22 |
| client | r2 (192.168.20.1) | r1 | Thông, 0% loss | 63 | 17 |
| client | Windows (192.168.20.10) | r1, r2 | Thông, 0% loss | 126 | 18 |
| Windows | client (192.168.10.10) | r2, r1 | Tracert hoàn tất, 3 hop | – | 19 |

**Giải thích TTL.** Giá trị TTL trong kết quả ping là TTL của gói reply khi về tới máy gửi. r2 là Linux, gửi reply với TTL 64; qua r1 giảm còn 63. Windows gửi reply với TTL 128; qua r2 và r1 giảm còn 126. TTL xác nhận gói đã đi qua đúng số router theo thiết kế. Ping trong cùng switch giữ nguyên TTL vì switch không giảm TTL.

![Client ping và traceroute tới r2 (192.168.20.1): ttl=63, hai hop 192.168.10.1 → 192.168.20.1](images/sr-client-ping-r2.png)

*Hình 17. Client ping và traceroute tới r2 (192.168.20.1): ttl=63, hai hop 192.168.10.1 → 192.168.20.1.*

![Client ping và traceroute tới Windows (192.168.20.10): ttl=126, ba hop 192.168.10.1 → 10.0.0.2 → 192.168.20.10](images/sr-client-ping-win.png)

*Hình 18. Client ping và traceroute tới Windows (192.168.20.10): ttl=126, ba hop 192.168.10.1 → 10.0.0.2 → 192.168.20.10.*

**Traceroute hai chiều.** Cùng một router hiện IP khác nhau tùy chiều đi, vì router trả lời bằng IP của cổng mà gói đi vào:

| Chiều | r1 hiện là | r2 hiện là |
|---|---|---|
| client → Windows | 192.168.10.1 | 10.0.0.2 |
| Windows → client | 10.0.0.1 | 192.168.20.1 |

![Windows tracert tới client: 192.168.20.1 → 10.0.0.1 → 192.168.10.10](images/sr-win-tracert.png)

*Hình 19. Windows tracert tới client: 192.168.20.1 → 10.0.0.1 → 192.168.10.10.*

Traceroute của Linux mặc định gửi gói UDP, bị Windows Firewall chặn nên hop cuối hiện `* * *`. Khi traceroute tới Windows cần dùng chế độ ICMP: `sudo traceroute -I -n 192.168.20.10` (Hình 18). Lệnh `tracert` của Windows vốn dùng ICMP nên không gặp vấn đề này.
