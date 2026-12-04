# Giả lập mạng với Packet Tracer, GNS3, EVE-NG

## Mục lục

- [1. Tổng quan](#1-tổng-quan)
  - [1.1 Giả lập mạng là gì](#11-giả-lập-mạng-là-gì)
  - [1.2 Mô phỏng (simulate) và giả lập (emulate)](#12-mô-phỏng-simulate-và-giả-lập-emulate)
  - [1.3 So sánh Packet Tracer, GNS3, EVE-NG](#13-so-sánh-packet-tracer-gns3-eve-ng)
- [2. Cisco Packet Tracer](#2-cisco-packet-tracer)
  - [2.1 Cài đặt](#21-cài-đặt)
  - [2.2 Lab 1: LAN cơ bản (2 PC – Switch – Router)](#22-lab-1-lan-cơ-bản-2-pc--switch--router)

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

