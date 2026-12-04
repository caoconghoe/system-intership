# Giả lập mạng với Packet Tracer, GNS3, EVE-NG

## Mục lục

- [1. Tổng quan](#1-tổng-quan)
  - [1.1 Giả lập mạng là gì](#11-giả-lập-mạng-là-gì)
  - [1.2 Mô phỏng (simulate) và giả lập (emulate)](#12-mô-phỏng-simulate-và-giả-lập-emulate)
  - [1.3 So sánh Packet Tracer, GNS3, EVE-NG](#13-so-sánh-packet-tracer-gns3-eve-ng)
- [2. Cisco Packet Tracer](#2-cisco-packet-tracer)
  - [2.1 Cài đặt](#21-cài-đặt)
  - [2.2 Lab 1: LAN cơ bản (2 PC – Switch – Router)](#22-lab-1-lan-cơ-bản-2-pc--switch--router)
  - [2.3 Lab 2: Định tuyến tĩnh (static route) giữa 2 mạng LAN](#23-lab-2-định-tuyến-tĩnh-static-route-giữa-2-mạng-lan)
---

## 1. Tổng quan

### 1.1 Giả lập mạng là gì

Giả lập mạng là việc dựng một hệ thống mạng **ảo** trên máy tính, gồm router, switch, PC, server và dây nối giữa chúng, rồi cấu hình và vận hành nó như một mạng thật.

Giả lập mạng được dùng để:

- **Học và thực hành** cấu hình thiết bị mạng mà không cần mua thiết bị thật (một router hoặc switch Cisco thật có giá từ vài triệu đến vài chục triệu đồng).
- **Thử nghiệm trước khi triển khai**: kiểm tra một thay đổi cấu hình (thêm VLAN, đổi định tuyến, thêm ACL…) trên mô hình ảo trước khi áp dụng vào hệ thống đang chạy, tránh gây gián đoạn dịch vụ.
- **Tái hiện và xử lý sự cố**: dựng lại mô hình giống hệ thống thật để tìm nguyên nhân lỗi.
- **Thiết kế mạng**: vẽ và kiểm chứng sơ đồ mạng trước khi mua thiết bị.

### 1.2 Mô phỏng (simulate) và giả lập (emulate)

Các công cụ giả lập mạng chia làm 2 loại:

| | Mô phỏng (Simulator) | Giả lập (Emulator) |
|---|---|---|
| Cách hoạt động | Phần mềm **bắt chước hành vi** của thiết bị. Lệnh gõ vào được chương trình "diễn lại" kết quả. | Chạy **hệ điều hành thật** của thiết bị (Cisco IOS, Juniper, MikroTik, Linux…) trong máy ảo. |
| Độ giống thật | Chỉ hỗ trợ một phần lệnh và tính năng | Gần như giống thiết bị thật 100% |
| Tài nguyên | Nhẹ | Nặng, cần nhiều RAM/CPU |
| Ví dụ | Cisco Packet Tracer | GNS3, EVE-NG |

### 1.3 So sánh Packet Tracer, GNS3, EVE-NG

| Tiêu chí | Cisco Packet Tracer | GNS3 | EVE-NG |
|---|---|---|---|
| Loại | Mô phỏng | Giả lập | Giả lập |
| Nhà phát triển | Cisco | Cộng đồng mã nguồn mở | EVE-NG Ltd |
| Chi phí | Miễn phí (cần tài khoản Cisco Networking Academy) | Miễn phí, mã nguồn mở | Bản Community miễn phí, bản Pro trả phí |
| Giao diện | Ứng dụng desktop | Ứng dụng desktop + GNS3 VM chạy thiết bị | Giao diện web, cài như một máy chủ (máy ảo) |
| Thiết bị hỗ trợ | Chỉ thiết bị Cisco (và một số thiết bị IoT) | Nhiều hãng: Cisco, Juniper, MikroTik, VyOS, Linux… | Nhiều hãng: Cisco, Juniper, Fortinet, Palo Alto, Linux… |
| Image thiết bị | Có sẵn | Phải tự chuẩn bị (trừ các appliance miễn phí) | Phải tự chuẩn bị |
| Yêu cầu phần cứng | Thấp (4 GB RAM trống) | Trung bình – cao | Cao, cần bật ảo hóa lồng (nested virtualization) |
| Bắt gói tin | Chế độ Simulation, xem gói tin đi từng bước | Wireshark bắt trực tiếp trên dây nối | Wireshark bắt trực tiếp trên dây nối |
| Kết nối mạng thật | Hạn chế | Có (qua Cloud/NAT) | Có |
| Phù hợp | Người mới học, ôn thi CCNA | Lab sát thực tế, kết hợp máy ảo Linux | Lab lớn, nhiều hãng, nhiều người dùng chung |

**Thứ tự sử dụng hợp lý:** học khái niệm và cấu hình cơ bản trên Packet Tracer → làm lại bài lab với thiết bị thật trên GNS3 → dựng lab lớn, nhiều hãng trên EVE-NG.

---

## 2. Cisco Packet Tracer

### 2.1 Cài đặt

**Yêu cầu hệ thống** (theo trang tải của Cisco):

- Hệ điều hành: Windows 11, macOS 12 trở lên, hoặc Ubuntu 22.04 / 24.04 LTS
- CPU amd64 (x86-64), 4 GB RAM trống, 1,4 GB dung lượng ổ đĩa

**Các bước cài đặt:**

1. Tạo tài khoản tại [netacad.com](https://www.netacad.com) (Cisco Networking Academy), miễn phí.
2. Đăng nhập, vào trang [Resource Hub – Lab Downloads](https://www.netacad.com/resources/lab-downloads).
3. Tải bản **Packet Tracer 9.0.1 Windows 64bit**.

   ![Trang tải Packet Tracer](images/pt-download.png)

4. Chạy file cài đặt, chấp nhận điều khoản (*I accept the agreement*) và cài theo mặc định.
5. Mở Packet Tracer, khi được yêu cầu đăng nhập thì bấm nút **Skills For All**, đăng nhập bằng tài khoản NetAcad.
6. Sau khi đăng nhập, giao diện làm việc hiện ra.


**Các thành phần chính của giao diện:**

| Thành phần | Vị trí | Chức năng |
|---|---|---|
| Workspace | Giữa màn hình | Nơi đặt thiết bị và nối dây |
| Logical / Physical | Góc trên bên trái | Chuyển giữa sơ đồ logic và sơ đồ vật lý (tòa nhà, tủ rack) |
| Kho thiết bị | Góc dưới bên trái | Chọn router, switch, PC, server, dây cáp… |
| Realtime / Simulation | Góc dưới bên phải | Realtime: mạng chạy như thật. Simulation: xem từng gói tin di chuyển, giống Wireshark |

### 2.2 Lab 1: LAN cơ bản (2 PC – Switch – Router)

#### Mục tiêu

- Làm quen thao tác đặt thiết bị, nối dây, cấu hình trong Packet Tracer.
- Cấu hình cơ bản cho router: đặt tên, gán IP cho cổng, đặt mật khẩu, lưu cấu hình.
- Cấu hình IP tĩnh cho PC và kiểm tra kết nối bằng `ping`.
- Hiểu vai trò của switch (chuyển mạch lớp 2) và router (gateway lớp 3) trong một mạng LAN.

#### Sơ đồ mạng

![Sơ đồ mạng Lab 1](images/lab1-topology.png)

```
 PC0 (192.168.1.10) ──Fa0 ↔ Fa0/1──┐
                                   Switch0 ──Gig0/1 ↔ G0/0/0── Router0 / R1 (192.168.1.1)
 PC1 (192.168.1.11) ──Fa0 ↔ Fa0/2──┘
```

**Thiết bị sử dụng:**

| Thiết bị | Model | Số lượng |
|---|---|---|
| Router | PT8200 | 1 |
| Switch | Cisco 2960-24TT | 1 |
| PC | PC-PT | 2 |
| Dây cáp | Copper Straight-Through | 3 |

**Kết nối:**

| Thiết bị A | Cổng A | Thiết bị B | Cổng B |
|---|---|---|---|
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 |
| Router0 | GigabitEthernet0/0/0 | Switch0 | GigabitEthernet0/1 |

Dùng cáp **thẳng (Straight-Through)** vì đây là kết nối giữa hai loại thiết bị khác nhau (PC – switch, router – switch).

#### Bảng địa chỉ IP

Mạng sử dụng: `192.168.1.0/24`

| Thiết bị | Cổng | Địa chỉ IP | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | GigabitEthernet0/0/0 | 192.168.1.1 | 255.255.255.0 | — |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |

#### Bước 1: Đặt thiết bị và nối dây

1. Kéo 2 PC (**End Devices**), 1 switch **2960** (**Network Devices → Switches**) và 1 router **PT8200** (**Network Devices → Routers**) vào workspace.
2. Chọn **Connections → Copper Straight-Through**, nối các cổng theo bảng kết nối ở trên. Mỗi lần nối, chọn đúng cổng trong menu hiện ra trên từng thiết bị.
3. Sau khi nối:
   - Dây giữa PC và switch: đèn cam, sau khoảng 30 giây chuyển sang **xanh lá** (switch chạy xong giao thức STP).
   - Dây phía router: đèn **đỏ**, vì cổng router mặc định ở trạng thái tắt (`shutdown`).

#### Bước 2: Cấu hình router

Mở **Router0 → tab CLI**. Router đã khởi động xong khi hiện dòng `Press RETURN to get started!`. Nhấn Enter để vào dấu nhắc `Router>`.

Các lệnh cấu hình:

```
Router> enable
Router# configure terminal
Router(config)# hostname R1

R1(config)# interface GigabitEthernet0/0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# enable secret cisco123
R1(config)# line console 0
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# exit

R1(config)# end
R1# write memory
```

**Giải thích:**

| Lệnh | Ý nghĩa |
|---|---|
| `enable` | Chuyển từ chế độ người dùng (`Router>`) sang chế độ quản trị (`Router#`) |
| `configure terminal` | Vào chế độ cấu hình toàn cục (`(config)#`) |
| `hostname R1` | Đặt tên router là R1, giúp phân biệt thiết bị khi mạng có nhiều router |
| `interface GigabitEthernet0/0/0` | Chọn cổng nối với switch để cấu hình (`(config-if)#`) |
| `ip address 192.168.1.1 255.255.255.0` | Gán IP cho cổng. Đây là địa chỉ **gateway** của mạng LAN `192.168.1.0/24` |
| `no shutdown` | Bật cổng. Cổng router mặc định tắt, thiếu lệnh này thì cổng ở trạng thái `administratively down` |
| `enable secret cisco123` | Đặt mật khẩu khi vào chế độ quản trị. Từ khóa `secret` giúp mật khẩu được **mã hóa** trong file cấu hình |
| `line console 0` | Chọn cổng console (cổng cấu hình trực tiếp bằng cáp console) |
| `password cisco` | Đặt mật khẩu cho cổng console |
| `login` | Bắt buộc nhập mật khẩu khi đăng nhập qua console. Thiếu lệnh này thì mật khẩu không có tác dụng |
| `end` | Thoát về chế độ quản trị (`R1#`) |
| `write memory` | Lưu cấu hình đang chạy vào bộ nhớ, tương đương `copy running-config startup-config` |

**Về việc lưu cấu hình:** router có 2 bản cấu hình:

- **running-config**: cấu hình đang chạy, nằm trong RAM, **mất khi tắt nguồn**.
- **startup-config**: cấu hình lưu trong NVRAM, được nạp lại mỗi lần khởi động.

Nếu không chạy `write memory`, toàn bộ cấu hình sẽ mất khi router khởi động lại.

**Lưu ý:** mật khẩu đặt bằng `password` được lưu dạng văn bản thường (type 0), vì vậy khi khởi động router hiện cảnh báo *"Command has been added to the configuration using a type 0 password"*. Trong môi trường thật nên dùng `service password-encryption` hoặc kiểu mã hóa mạnh hơn.

#### Bước 3: Cấu hình IP cho PC

Trên mỗi PC: **Desktop → IP Configuration → Static**, nhập thông số theo bảng địa chỉ IP.

![Cấu hình IP cho PC0](images/lab1-pc0-ip.png)

![Cấu hình IP cho PC1](images/lab1-pc1-ip.png)

**Default gateway** là địa chỉ mà PC gửi gói tin tới khi đích **nằm ngoài mạng của nó**. Ở đây gateway là cổng G0/0/0 của router (`192.168.1.1`).

#### Bước 4: Cấu hình switch

Switch 2960 **không cần cấu hình** để hoạt động trong bài này:

- Tất cả các cổng mặc định đã bật và cùng thuộc **VLAN 1**.
- Switch tự học bảng địa chỉ MAC khi có lưu lượng đi qua.

(Trong thực tế switch vẫn nên được cấu hình hostname, mật khẩu và IP quản lý trên interface VLAN 1. Phần này sẽ thực hiện ở các bài lab sau.)

#### Bước 5: Kiểm tra

**Kiểm tra trạng thái cổng trên router:**

```
R1# show ip interface brief
```

Kết quả:

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.1.1     YES manual up                    up
GigabitEthernet0/0/1   unassigned      YES unset  down                  down
GigabitEthernet0/0/2   unassigned      YES unset  down                  down
GigabitEthernet0/0/3   unassigned      YES unset  down                  down
```

![show ip interface brief trên R1](images/lab1-show-ip-int-brief.png)

- **Status `up`**: cổng đã bật và có kết nối vật lý (lớp 1).
- **Protocol `up`**: giao thức lớp 2 trên cổng hoạt động bình thường.
- Cổng **G0/0/0** đã có IP `192.168.1.1` và ở trạng thái `up/up`. Các cổng còn lại chưa dùng nên ở trạng thái `down`.

**Kiểm tra kết nối từ PC0:** **Desktop → Command Prompt**

```
C:\> ping 192.168.1.11
C:\> ping 192.168.1.1
```

![Ping từ PC0 tới PC1](images/lab1-ping-pc1.png)

![Ping từ PC0 tới router](images/lab1-ping-pc1.png)

| Lệnh | Mục đích | Kết quả |
|---|---|---|
| `ping 192.168.1.11` | PC0 → PC1, kiểm tra kết nối trong LAN qua switch | Thành công |
| `ping 192.168.1.1` | PC0 → R1, kiểm tra PC tới được gateway | Thành công |

Gói đầu tiên có thể bị `Request timed out` vì PC phải gửi ARP để tìm địa chỉ MAC của đích trước. Đây là hiện tượng bình thường.

**Kiểm tra bảng MAC trên switch:**

```
Switch> enable
Switch# show mac address-table
```

![Bảng MAC của Switch0](images/lab1-mac-table.png)

Bảng MAC cho thấy switch đã học được địa chỉ MAC của PC0 (cổng Fa0/1), PC1 (cổng Fa0/2) và R1 (cổng Gig0/1).

### 2.3 Lab 2: Định tuyến tĩnh (static route) giữa 2 mạng LAN

#### Mục tiêu

- Mở rộng mô hình Lab 1 thành 2 mạng LAN nối với nhau qua 2 router.
- Hiểu bảng định tuyến (routing table) của router: router tự biết những mạng nào, không biết những mạng nào.
- Cấu hình **static route** để 2 mạng LAN liên lạc được với nhau.
- Hiểu vì sao định tuyến phải được cấu hình **cả 2 chiều**.
- Sử dụng `ping`, `tracert` và trường **TTL** để kiểm tra đường đi của gói tin.

#### Sơ đồ mạng

![Sơ đồ mạng Lab 2](images/lab2-topology.png)

```
 LAN 1: 192.168.1.0/24                 10.0.0.0/30                  LAN 2: 192.168.2.0/24

 PC0 ─┐                        G0/0/1          G0/0/1                         ┌─ PC2
      Switch0 ── G0/0/0 [R1] ─────────────────────────── [R2] G0/0/0 ── Switch1
 PC1 ─┘                    .1                          .2                     └─ PC3
```

**Thiết bị sử dụng:**

| Thiết bị | Model | Số lượng |
|---|---|---|
| Router | PT8200 | 2 (R1, R2) |
| Switch | Cisco 2960-24TT | 2 (Switch0, Switch1) |
| PC | PC-PT | 4 (PC0 – PC3) |

**Kết nối:**

| Thiết bị A | Cổng A | Thiết bị B | Cổng B | Loại cáp |
|---|---|---|---|---|
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 | Straight-Through |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 | Straight-Through |
| R1 | GigabitEthernet0/0/0 | Switch0 | GigabitEthernet0/1 | Straight-Through |
| R1 | GigabitEthernet0/0/1 | R2 | GigabitEthernet0/0/1 | **Cross-Over** |
| R2 | GigabitEthernet0/0/0 | Switch1 | GigabitEthernet0/1 | Straight-Through |
| PC2 | FastEthernet0 | Switch1 | FastEthernet0/1 | Straight-Through |
| PC3 | FastEthernet0 | Switch1 | FastEthernet0/2 | Straight-Through |

Kết nối giữa 2 router (hai thiết bị cùng loại) dùng cáp **chéo (Cross-Over)**.

#### Bảng địa chỉ IP

| Thiết bị | Cổng | Địa chỉ IP | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | G0/0/0 | 192.168.1.1 | 255.255.255.0 | — |
| R1 | G0/0/1 | 10.0.0.1 | 255.255.255.252 | — |
| R2 | G0/0/0 | 192.168.2.1 | 255.255.255.0 | — |
| R2 | G0/0/1 | 10.0.0.2 | 255.255.255.252 | — |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | Fa0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

Mạng nối giữa 2 router dùng prefix **/30** (mask `255.255.255.252`): mạng `10.0.0.0/30` chỉ có 2 địa chỉ dùng được là `10.0.0.1` và `10.0.0.2`, vừa đủ cho 2 đầu của một đường nối điểm – điểm, không lãng phí địa chỉ.

#### Bước 1: Dựng mô hình

Mở file Lab 1, chọn **File → Save As** và lưu thành `lab2-static-route.pkt` để giữ nguyên phần LAN 1 đã cấu hình. Thêm R2, Switch1, PC2, PC3 và nối dây theo bảng kết nối.

#### Bước 2: Cấu hình R2

```
Router> enable
Router# configure terminal
Router(config)# hostname R2

R2(config)# interface GigabitEthernet0/0/0
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface GigabitEthernet0/0/1
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# enable secret cisco123
R2(config)# line console 0
R2(config-line)# password cisco
R2(config-line)# login
R2(config-line)# exit
R2(config)# end
R2# write memory
```

#### Bước 3: Thêm cổng nối sang R2 trên R1

```
R1# configure terminal
R1(config)# interface GigabitEthernet0/0/1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# end
R1# write memory
```

#### Bước 4: Cấu hình IP cho PC2, PC3

Cấu hình tĩnh theo bảng địa chỉ IP, default gateway là `192.168.2.1` (cổng G0/0/0 của R2).

#### Bước 5: Kiểm tra khi chưa có static route

**Ping từ PC0 tới PC2:**

```
C:\> ping 192.168.2.10

Reply from 192.168.1.1: Destination host unreachable.
Reply from 192.168.1.1: Destination host unreachable.
Reply from 192.168.1.1: Destination host unreachable.
Reply from 192.168.1.1: Destination host unreachable.

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![Ping thất bại khi chưa có static route](images/lab2-ping-fail.png)

Thông báo lỗi được gửi về từ **192.168.1.1**, tức là từ R1, không phải từ PC2. Điều này cho thấy gói tin đã tới được gateway R1 nhưng **R1 không biết đường tới mạng 192.168.2.0** nên bỏ gói và gửi thông báo ICMP *Destination unreachable* về cho PC0.

**Bảng định tuyến của R1:**

```
R1# show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       ...

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/0/1
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0/0
```

![Bảng định tuyến R1 trước khi có static route](images/lab2-r1-route-before.png)

**Cách đọc bảng định tuyến:**

| Thành phần | Ý nghĩa |
|---|---|
| `Codes: ...` | Bảng chú thích ký hiệu. Chữ cái đầu mỗi route cho biết router học được route đó bằng cách nào |
| `C` (connected) | Mạng **nối trực tiếp** với một cổng của router. Router tự biết khi cổng có IP và ở trạng thái up |
| `L` (local) | Chính **địa chỉ IP của cổng** router (prefix /32) |
| `S` (static) | Route do người quản trị **cấu hình thủ công** |
| `Gateway of last resort is not set` | Chưa có default route. Gói tin tới mạng không có trong bảng sẽ bị bỏ |
| `... is variably subnetted, 2 subnets, 2 masks` | Dòng tiêu đề nhóm: trong mạng lớn này có 2 route với 2 subnet mask khác nhau (/30 và /32) |

Mỗi cổng đang hoạt động tạo ra một cặp route `C` + `L`. R1 có 2 cổng hoạt động nên có 2 cặp.

**Nhận xét:** bảng định tuyến của R1 chỉ có các mạng nối trực tiếp (`10.0.0.0/30`, `192.168.1.0/24`), **không có `192.168.2.0/24`**. Router chỉ tự biết các mạng nối trực tiếp với nó. Mạng LAN 2 nằm sau R2 nên R1 không thể tự biết, cần được chỉ đường bằng static route (hoặc học qua giao thức định tuyến động).

#### Bước 6: Cấu hình static route trên R1

```
R1# configure terminal
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
R1(config)# end
R1# write memory
```

Cú pháp: `ip route <mạng đích> <subnet mask> <next-hop>`

Lệnh trên nghĩa là: *muốn tới mạng 192.168.2.0/24 thì gửi gói tin cho 10.0.0.2 (R2)*.

**Bảng định tuyến của R1 sau khi thêm static route:**

```
R1# show ip route
...
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/0/1
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0/0
S    192.168.2.0/24 [1/0] via 10.0.0.2
```

![Bảng định tuyến R1 sau khi có static route](images/lab2-r1-route-after.png)

Dòng mới `S 192.168.2.0/24 [1/0] via 10.0.0.2`:

| Thành phần | Ý nghĩa |
|---|---|
| `S` | Route tĩnh |
| `192.168.2.0/24` | Mạng đích (LAN 2) |
| `[1/0]` | [Administrative Distance / Metric]. **AD** là độ tin cậy của nguồn route, càng nhỏ càng được ưu tiên (connected = 0, static = 1, OSPF = 110, RIP = 120). **Metric** là chi phí đường đi |
| `via 10.0.0.2` | **Next-hop**: địa chỉ router kế tiếp sẽ nhận gói tin |

Router tự xác định cổng ra: next-hop `10.0.0.2` thuộc mạng `10.0.0.0/30` nối trực tiếp với cổng G0/0/1, nên gói tin tới LAN 2 sẽ đi ra cổng G0/0/1.

#### Bước 7: Kiểm tra khi mới có route một chiều

Ping lại từ PC0 khi **chỉ R1** có static route:

```
C:\> ping 192.168.2.10

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![Ping khi mới có route một chiều](images/lab2-ping-truoc-sau.png)

Kết quả vẫn thất bại nhưng **thông báo lỗi đã khác**:

- **Chiều đi** đã thông: R1 có route nên chuyển gói tin sang R2, R2 chuyển tới PC2 (LAN 2 nối trực tiếp với R2). PC2 nhận được gói ICMP Echo Request.
- **Chiều về** chưa thông: PC2 gửi Echo Reply về `192.168.1.10`, gói tới R2 nhưng **R2 chưa có route tới 192.168.1.0/24** nên bị bỏ. PC0 không nhận được phản hồi nào nên báo *Request timed out*.

**So sánh hai kiểu lỗi:**

| Thông báo | Gói tin dừng ở đâu | Nguyên nhân thường gặp |
|---|---|---|
| `Reply from <IP router>: Destination host unreachable` | Tại router có IP được ghi trong thông báo | Router đó không có route tới đích |
| `Request timed out` | Không xác định, không có phản hồi nào quay về | Chiều về không có route, bị firewall chặn, hoặc máy đích tắt |

**Kết luận:** định tuyến phải được cấu hình **cả hai chiều**, vì gói tin trả lời cũng cần được định tuyến như gói tin đi.

#### Bước 8: Cấu hình static route trên R2

```
R2# configure terminal
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1
R2(config)# end
R2# write memory
```

**Bảng định tuyến của R2:**

```
R2# show ip route
...
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/0/1
L       10.0.0.2/32 is directly connected, GigabitEthernet0/0/1
S    192.168.1.0/24 [1/0] via 10.0.0.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0/0
L       192.168.2.1/32 is directly connected, GigabitEthernet0/0/0
```



R2 đã có route `S 192.168.1.0/24 via 10.0.0.1` để gửi gói tin về LAN 1 qua R1.

#### Bước 9: Kiểm tra kết quả

**Ping từ PC0 tới PC2:**

```
C:\> ping 192.168.2.10

Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

**Xem đường đi của gói tin:**

```
C:\> tracert 192.168.2.10

Tracing route to 192.168.2.10 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      192.168.1.1
  2   0 ms      0 ms      0 ms      10.0.0.2
  3   0 ms      0 ms      0 ms      192.168.2.10

Trace complete.
```

![Ping và tracert thành công](images/lab2-ping-tracert.png)

Ping thành công 4/4 gói. Tracert cho thấy gói tin đi qua 3 chặng: **R1 (192.168.1.1) → R2 (10.0.0.2) → PC2 (192.168.2.10)**, đúng với thiết kế.

#### Phân tích: TTL và tracert

**TTL (Time To Live)** là một trường trong header của gói IP, giới hạn số lần gói tin được đi qua router:

- Máy gửi đặt giá trị TTL ban đầu: PC (Windows) đặt **128**, router Cisco đặt **255**, Linux thường đặt **64**.
- Mỗi router chuyển tiếp gói tin sẽ **giảm TTL đi 1**. Switch hoạt động ở lớp 2 nên không thay đổi TTL.
- Khi TTL về **0**, router bỏ gói tin và gửi về thông báo ICMP **Time Exceeded**.
- Mục đích: **chống vòng lặp định tuyến**. Nếu cấu hình sai khiến gói tin chạy vòng giữa các router, gói tin sẽ tự bị hủy sau một số bước nhất định thay vì làm nghẽn mạng.

**TTL trong các lần ping của bài lab:**

| Ping từ PC0 tới | TTL nhận được | Giải thích |
|---|---|---|
| PC1 (192.168.1.11) | 128 | Cùng LAN, gói trả lời chỉ đi qua switch, không qua router nào |
| R1 (192.168.1.1) | 255 | Router trả lời với TTL ban đầu 255 |
| PC2 (192.168.2.10) | 126 | PC2 gửi với TTL 128, đi qua R2 (−1) và R1 (−1) nên còn 126 |

Từ TTL nhận được có thể suy ra số router gói tin đã đi qua: 128 − 126 = **2 router**.

**Tracert** hoạt động dựa trên TTL:

1. Gửi gói với **TTL = 1**: tới R1 thì TTL về 0, R1 gửi lại *Time Exceeded*, nên biết chặng 1 là `192.168.1.1`.
2. Gửi gói với **TTL = 2**: qua R1, tới R2 thì TTL về 0, R2 gửi lại *Time Exceeded*, nên biết chặng 2 là `10.0.0.2`.
3. Gửi gói với **TTL = 3**: gói tới được PC2 và PC2 trả lời, nên chặng 3 là đích `192.168.2.10`.
#### Kết luận Lab 2

- Router chỉ tự biết các mạng **nối trực tiếp** (route `C`). Muốn tới mạng nằm sau router khác thì phải có route chỉ đường.
- Static route được cấu hình bằng lệnh `ip route <mạng đích> <mask> <next-hop>`, xuất hiện trong bảng định tuyến với ký hiệu `S` và AD = 1.
- Định tuyến phải được cấu hình **hai chiều**. Thiếu chiều về thì gói tin vẫn tới đích nhưng phản hồi không quay lại được.
- Thông báo lỗi của `ping` cho biết gói tin dừng ở đâu: *Destination host unreachable* (router không có route) khác với *Request timed out* (không có phản hồi).
- `tracert` và TTL giúp xác định đường đi và số router mà gói tin đi qua.

**Ưu và nhược điểm của static route:**

| Ưu điểm | Nhược điểm |
|---|---|
| Đơn giản, dễ cấu hình với mạng nhỏ | Phải cấu hình tay trên từng router, mạng lớn rất tốn công |
| Không tốn tài nguyên CPU, băng thông để trao đổi thông tin định tuyến | Không tự thích nghi: khi một đường bị đứt, route không tự chuyển sang đường khác |
| Bảo mật hơn, không quảng bá thông tin mạng ra ngoài | Dễ sai sót khi mạng thay đổi |

Với mạng lớn, người ta dùng **định tuyến động** (OSPF, EIGRP, BGP…) để router tự trao đổi và cập nhật bảng định tuyến.