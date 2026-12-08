# Bắt và phân tích gói tin với Wireshark, tcpdump

## Mục lục

- [1. Tổng quan](#1-tổng-quan)
- [2. Môi trường thực hành](#2-môi-trường-thực-hành)
- [3. Wireshark trên Windows](#3-wireshark-trên-windows)
  - [3.1 Giao diện và bộ lọc](#31-giao-diện-và-bộ-lọc)
  - [3.2 Bài 1: ICMP (ping)](#32-bài-1-icmp-ping)
  - [3.3 Bài 2: DNS](#33-bài-2-dns)
  - [3.4 Bài 3: TCP bắt tay 3 bước](#34-bài-3-tcp-bắt-tay-3-bước)
  - [3.5 Bài 4: HTTP và đóng kết nối](#35-bài-4-http-và-đóng-kết-nối)
- [4. tcpdump trên Ubuntu](#4-tcpdump-trên-ubuntu)
  - [4.1 Các tùy chọn cơ bản](#41-các-tùy-chọn-cơ-bản)
  - [4.2 Bài 5: Bắt ICMP](#42-bài-5-bắt-icmp)
  - [4.3 Bài 6: DNS, TCP và HTTP](#43-bài-6-dns-tcp-và-http)
- [5. Kết hợp tcpdump và Wireshark](#5-kết-hợp-tcpdump-và-wireshark)
  - [5.1 Bài 7: Lưu file pcap và phân tích bằng Wireshark](#51-bài-7-lưu-file-pcap-và-phân-tích-bằng-wireshark)
- [6. Lỗi gặp phải và cách xử lý](#6-lỗi-gặp-phải-và-cách-xử-lý)
- [7. Kết luận](#7-kết-luận)

---

## 1. Tổng quan

### 1.1 Bắt gói tin là gì

Khi máy tính giao tiếp qua mạng (mở web, ping, tra DNS…), dữ liệu được chia thành các **gói tin (packet)**. Mỗi gói gồm phần **header** (địa chỉ nguồn, đích, port, cờ điều khiển…) và phần **dữ liệu**.

**Bắt gói tin (packet capture)** là ghi lại các gói tin đi qua một card mạng để xem và phân tích nội dung của chúng theo từng lớp của mô hình TCP/IP.

### 1.2 Mục đích

| Mục đích | Ví dụ |
|---|---|
| **Xử lý sự cố mạng** | Xác định lỗi nằm ở DNS, ở đường truyền, ở firewall hay ở ứng dụng |
| **Kiểm chứng cấu hình** | Kiểm tra static route, rule firewall, load balancer có hoạt động đúng không |
| **Học giao thức** | Quan sát thực tế TCP handshake, DNS, ARP, ICMP, HTTP theo từng lớp OSI |
| **Bảo mật** | Phát hiện dữ liệu truyền không mã hóa, kết nối bất thường |
| **Phân tích hiệu năng** | Đo độ trễ (RTT), thời gian phản hồi của server, gói bị mất và gửi lại |

**Khoanh vùng lỗi qua gói tin:**

| Quan sát được | Lỗi nằm ở |
|---|---|
| Không có DNS response, hoặc response báo *No such name* | DNS |
| Gửi `[SYN]` nhưng không có `[SYN, ACK]` | Server tắt, sai port hoặc firewall chặn |
| Nhận `[RST]` ngay sau `[SYN]` | Server không mở dịch vụ ở port đó |
| Nhiều *TCP Retransmission*, *Dup ACK* | Đường truyền mất gói |
| HTTP trả mã 5xx | Lỗi phía ứng dụng hoặc load balancer |

### 1.3 So sánh Wireshark và tcpdump

| | Wireshark | tcpdump |
|---|---|---|
| Giao diện | Đồ họa (GUI) | Dòng lệnh (CLI) |
| Môi trường | Windows, macOS, Linux có giao diện | Linux/Unix, server không có giao diện |
| Thế mạnh | Phân tích chi tiết từng lớp, lọc, thống kê, Follow Stream | Nhẹ, bắt nhanh trên server, lưu ra file |
| Định dạng file | `.pcapng`, `.pcap` | `.pcap` |

Trong thực tế hai công cụ thường được **dùng kết hợp**: tcpdump bắt gói trên server và lưu file `.pcap`, sau đó mở file bằng Wireshark trên máy cá nhân để phân tích.

---

## 2. Môi trường thực hành

| Thành phần | Thông tin |
|---|---|
| Máy thật | Windows 11, card Wi-Fi, IP `192.168.3.17`, DNS `8.8.8.8` |
| Wireshark | 4.6.9 (kèm Npcap) |
| Máy ảo | `ubuntu-lab-01` (Ubuntu 26.04 LTS) trên VMware Workstation, card `ens33` dạng NAT, IP `192.168.140.129` |
| tcpdump | 4.99.6 (có sẵn trên Ubuntu) |
| Kết nối tới máy ảo | SSH bằng MobaXterm |
| Đích kiểm tra | `8.8.8.8` (Google DNS), `example.com` (HTTP port 80) |

```
 ┌──────────────── Windows (192.168.3.17) ────────────────┐
 │  Wireshark (bắt trên card Wi-Fi)                       │
 │                                                        │
 │  VMware NAT (VMnet8: 192.168.140.0/24, gateway .2)     │
 │      └── ubuntu-lab-01 (192.168.140.129) + tcpdump     │
 └──────────────────────────┬─────────────────────────────┘
                            │ Wi-Fi
                       Router nhà ── Internet ── 8.8.8.8, example.com
```

---

## 3. Wireshark trên Windows

### 3.1 Giao diện và bộ lọc

![Giao diện Wireshark](images/ws-interface.png)

Giao diện gồm 3 khung:

| Khung | Nội dung |
|---|---|
| **Packet List** (trên) | Danh sách gói: số thứ tự, thời gian, nguồn, đích, giao thức, thông tin tóm tắt |
| **Packet Details** (giữa) | Gói được bóc theo từng lớp: `Frame` → `Ethernet II` (lớp 2) → `Internet Protocol` (lớp 3) → `TCP/UDP/ICMP` (lớp 4) → `HTTP/DNS` (lớp 7) |
| **Packet Bytes** (dưới/phải) | Dữ liệu thô dạng hex và ASCII |

**Hai loại bộ lọc:**

| | Capture filter | Display filter |
|---|---|---|
| Thời điểm | Trước khi bắt | Sau khi bắt |
| Tác dụng | Gói không khớp bị **bỏ, không lưu** | Bắt **tất cả**, chỉ **ẩn** khi hiển thị |
| Cú pháp | BPF (giống tcpdump) | Cú pháp riêng của Wireshark |
| Ví dụ | `icmp`, `port 53`, `host example.com` | `icmp`, `dns`, `udp.port == 53`, `tcp.port == 80`, `http` |

Thanh display filter hiện **màu xanh** khi cú pháp đúng, **màu đỏ** khi sai. Ví dụ gõ `port 53` vào ô display filter sẽ báo đỏ, vì cú pháp đúng phải là `udp.port == 53` hoặc `dns`.

### 3.2 Bài 1: ICMP (ping)

**Thực hiện:**

- Capture filter: `icmp`, bắt trên card Wi-Fi
- Lệnh tạo lưu lượng:
  ```
  ping -n 2 8.8.8.8
  ```

**Kết quả:** 4 gói, gồm 2 cặp *Echo request / Echo reply*.

![ICMP trong Wireshark](images/ws-icmp.png)

**Phân tích gói Echo request theo từng lớp:**

| Lớp | Trường | Giá trị | Ý nghĩa |
|---|---|---|---|
| Ethernet II | Src | `cc:47:40:c3:0d:78` (AzureWaveTec) | MAC card Wi-Fi của laptop |
| | Dst | `c4:2b:44:e6:20:a7` (HuaweiDevice) | MAC của **router Wi-Fi**, không phải của 8.8.8.8 |
| IPv4 | Source / Destination | `192.168.3.17` → `8.8.8.8` | IP nguồn và IP đích cuối cùng |
| | Time to Live | 128 | TTL mặc định của Windows |
| | Protocol | ICMP (1) | |
| ICMP | Type / Code | 8 / 0 | Echo (ping) request |
| | Checksum | `0x4d41` [correct] | Gói không bị lỗi |
| | Identifier (BE) | 1 | Nhận diện tiến trình ping |
| | Sequence Number (BE) | 26 | Số thứ tự của lần ping (Windows đếm liên tục trên toàn máy) |
| | Data | 32 bytes | Dữ liệu đệm, tương ứng `bytes=32` khi ping |

**Gói Echo reply:** IP nguồn/đích đảo ngược, **Type 0**, cùng Identifier và Sequence Number với gói request, có thêm trường *Response time*. TTL nhận được khoảng **117**.

**Nhận xét:**

- **MAC đích là router, IP đích là 8.8.8.8.** MAC chỉ có ý nghĩa trong cùng một mạng LAN. Vì 8.8.8.8 nằm ở mạng khác, máy gửi gói cho **default gateway** (router), router chuyển tiếp ra Internet. IP chỉ **đích cuối cùng**, MAC chỉ **chặng kế tiếp**.
- **TTL:** gói gửi đi có TTL = 128. Gói trả về còn khoảng 117, tức đã đi qua khoảng 11 router (mỗi router giảm TTL đi 1).
- **Identifier và Sequence Number** dùng để ghép đúng mỗi reply với request tương ứng và tính thời gian phản hồi.

**ICMP (Internet Control Message Protocol)** là giao thức báo tin và báo lỗi của IP, không dùng để chở dữ liệu ứng dụng. Các loại thường gặp:

| Type | Tên | Dùng trong |
|---|---|---|
| 8 | Echo request | `ping` |
| 0 | Echo reply | `ping` |
| 3 | Destination unreachable | Router không có đường tới đích |
| 11 | Time exceeded | TTL về 0, được `tracert` sử dụng |

### 3.3 Bài 2: DNS

**Thực hiện:**

- Capture filter: `port 53`; display filter: `udp.port == 53`
- Lệnh tạo lưu lượng:
  ```
  nslookup example.com 8.8.8.8
  ```

**Kết quả:** 6 gói, gồm 3 cặp query/response.

![DNS trong Wireshark](images/ws-dns.png)

| Gói | Transaction ID | Loại | Nội dung |
|---|---|---|---|
| 1 → 2 | `0x0001` | **PTR** | `8.8.8.8.in-addr.arpa` → `dns.google` (nslookup tra ngược tên của DNS server) |
| 3 → 4 | `0x0002` | **A** | `example.com` → `104.20.23.154`, `172.66.147.243` |
| 5 → 6 | `0x0003` | **AAAA** | `example.com` → `2606:4700:10::ac42:93f3`, `2606:4700:10::6814:179a` |

**Gói query (số 1):**

| Trường | Giá trị | Ý nghĩa |
|---|---|---|
| Transaction ID | `0x0001` | Mã câu hỏi, câu trả lời sẽ mang cùng mã |
| Flags | `0x0100` Standard query | Gói hỏi, yêu cầu tra đệ quy |
| Questions | 1 | Số câu hỏi |
| Answer RRs | 0 | Gói hỏi nên chưa có câu trả lời |
| Queries | `8.8.8.8.in-addr.arpa: type PTR, class IN` | Nội dung câu hỏi |

**Gói response (số 4):**

| Trường | Giá trị | Ý nghĩa |
|---|---|---|
| Transaction ID | `0x0002` | Trùng với gói query số 3 |
| Flags | Response, No error | Gói trả lời, không lỗi |
| Answer RRs | 2 | Có 2 bản ghi trả lời |
| Answers | `example.com: type A, addr 104.20.23.154` và `addr 172.66.147.243` | Kết quả phân giải |
| UDP | Src Port **53** → port ngẫu nhiên của máy | DNS server trả lời từ port 53 |

**Nhận xét:**

- **Transaction ID** giúp máy ghép đúng câu trả lời với câu hỏi, vì nhiều truy vấn có thể được gửi cùng lúc (PTR, A, AAAA).
- **Resource Record (RR)** là một bản ghi DNS. Các loại gặp trong bài: **A** (tên → IPv4), **AAAA** (tên → IPv6), **PTR** (IP → tên).
- **Answer RRs = 2**: một tên miền có nhiều IP, tức nhiều server cùng phục vụ để chia tải và dự phòng (DNS round-robin).
- **8.8.8.8 là DNS resolver**, không phải kết quả: máy hỏi 8.8.8.8, 8.8.8.8 tra hộ và trả về kết quả. Vì vậy nslookup báo *Non-authoritative answer*.
- **DNS dùng UDP** port 53: chỉ một gói hỏi và một gói trả lời, không bắt tay như TCP, nên nhanh. Mất gói thì máy tự hỏi lại.
- Trong mục Answers có trường **Time to live** của bản ghi DNS (thời gian được phép cache, tính bằng giây), khác với **TTL trong header IP** (số router còn được đi qua).

### 3.4 Bài 3: TCP bắt tay 3 bước

**Thực hiện:**

- Capture filter: `host example.com`
- Lệnh tạo lưu lượng (trong CMD):
  ```
  curl -4 http://example.com
  ```
- Để xem trọn một kết nối: lọc `http.host == "example.com"`, chuột phải gói `GET` → **Follow → TCP Stream**, Wireshark tự đặt bộ lọc `tcp.stream eq N`.

**Kết quả:** một kết nối gồm 11 gói.

![Một kết nối TCP hoàn chỉnh](images/ws-tcp-stream.png)

**3 gói bắt tay:**

| Gói | Hướng | Cờ | Seq / Ack | Tùy chọn |
|---|---|---|---|---|
| 1 | Máy → Server | **[SYN]** | Seq=0 | MSS=1460, WS=256, SACK_PERM |
| 2 | Server → Máy | **[SYN, ACK]** | Seq=0, Ack=1 | MSS=1400, WS=8192, SACK_PERM |
| 3 | Máy → Server | **[ACK]** | Seq=1, Ack=1 | |

- Máy dùng port ngẫu nhiên `52863`, server dùng port `80`.
- IP đích là `104.20.23.154`, IP **đầu tiên** trong kết quả DNS.
- Thời gian SYN → SYN-ACK khoảng **31 ms** (RTT).

**Giải thích:**

- TCP là giao thức **hướng kết nối và tin cậy**, hai bên phải thỏa thuận trước khi gửi dữ liệu. Kết nối là hai chiều nên mỗi bên cần gửi SYN và được ACK. Server **gộp SYN và ACK** vào một gói nên chỉ còn 3 bước.
- **Ack = Seq của bên kia + số byte đã nhận.** Cờ SYN chiếm 1 số thứ tự nên gói SYN có Seq=0 được xác nhận bằng Ack=1.
- Số 0, 1 là **số tương đối** do Wireshark tính. Số thật (raw) là số ngẫu nhiên rất lớn, chọn ngẫu nhiên để chống giả mạo kết nối.
- Các tùy chọn: **MSS** (kích thước dữ liệu tối đa trong một segment), **Window/WS** (lượng dữ liệu nhận được trước khi phải xác nhận, hệ số nhân cửa sổ), **SACK** (cho phép xác nhận chọn lọc khi mất gói).

**So sánh TCP và UDP:**

| | TCP (HTTP) | UDP (DNS) |
|---|---|---|
| Bắt tay | Có (3 gói) | Không |
| Xác nhận (ACK) | Có | Không |
| Mất gói | Tự gửi lại | Ứng dụng tự xử lý |
| Ưu điểm | Tin cậy, đúng thứ tự | Nhanh, gọn |

### 3.5 Bài 4: HTTP và đóng kết nối

**Các gói sau bắt tay:**

| Gói | Hướng | Cờ / Nội dung | Seq / Ack |
|---|---|---|---|
| 4 | Máy → Server | **GET / HTTP/1.1** (75 byte) | Seq=1 |
| 5 | Server → Máy | [ACK] | Ack=76 |
| 6 | Server → Máy | [PSH, ACK], 932 byte dữ liệu | Seq=1 |
| 7 | Server → Máy | **HTTP/1.1 200 OK (text/html)** (phần cuối) | |
| 8 | Máy → Server | [ACK] | Ack=938 |
| 9 | Máy → Server | **[FIN, ACK]** | Seq=76 |
| 10 | Server → Máy | **[FIN, ACK]** | Seq=938, Ack=77 |
| 11 | Máy → Server | [ACK] | Ack=939 |

**Yêu cầu HTTP (gói GET):**

```
GET / HTTP/1.1
Host: example.com
User-Agent: curl/8.22.0
Accept: */*
```

| Trường | Ý nghĩa |
|---|---|
| `GET / HTTP/1.1` | Phương thức GET, đường dẫn `/`, phiên bản HTTP/1.1 |
| `Host` | Tên website cần truy cập (một server có thể chứa nhiều website) |
| `User-Agent` | Chương trình gửi yêu cầu |
| `Accept` | Kiểu dữ liệu chấp nhận |

**Phản hồi HTTP:** `HTTP/1.1 200 OK`, `Content-Type: text/html`, phần thân là mã HTML của trang.

![Follow TCP Stream](images/ws-follow-stream.png)

Cửa sổ **Follow TCP Stream** ghép toàn bộ cuộc trao đổi: phần màu đỏ là máy gửi, phần màu xanh là server trả về.

**Nhận xét:**

- Server xác nhận `Ack=76` = 1 + 75 byte của yêu cầu GET, đúng quy tắc Seq/Ack.
- **HTTP không mã hóa**: toàn bộ header và nội dung đọc được trực tiếp trong Wireshark. Với HTTPS (port 443), dữ liệu được mã hóa bằng TLS nên không đọc được nội dung.
- **Đóng kết nối** dùng cờ **FIN**: mỗi bên gửi FIN và được bên kia ACK. Cờ FIN cũng chiếm 1 số thứ tự (Seq=76 → Ack=77, Seq=938 → Ack=939).

**Một số mã trạng thái HTTP:**

| Mã | Ý nghĩa |
|---|---|
| 200 | OK |
| 301 / 302 | Chuyển hướng |
| 304 | Not Modified |
| 404 | Không tìm thấy |
| 500 | Lỗi phía server |
| 502 / 503 | Server phía sau lỗi hoặc quá tải (hay gặp khi dùng load balancer) |

---

## 4. tcpdump trên Ubuntu

Kết nối tới máy ảo `ubuntu-lab-01` bằng SSH (MobaXterm), mở 2 tab: một tab chạy tcpdump, một tab tạo lưu lượng.

```
tcpdump --version
```
```
tcpdump version 4.99.6
libpcap version 1.10.6 (64-bit time_t, with TPACKET_V3)
```

### 4.1 Các tùy chọn cơ bản

| Tùy chọn | Ý nghĩa |
|---|---|
| `sudo` | Cần quyền root để bắt gói |
| `-D` | Liệt kê các card mạng bắt được |
| `-i ens33` | Bắt trên card `ens33` |
| `-n` | Không phân giải IP thành tên miền |
| `-c N` | Bắt đủ N gói thì dừng |
| `-v`, `-vv` | In chi tiết hơn (TTL, ID, flags của header IP…) |
| `-A` | In dữ liệu dạng ASCII (đọc được nội dung HTTP) |
| `-S` | In số Seq/Ack tuyệt đối thay vì tương đối |
| `-w file.pcap` | Ghi gói vào file |
| `-r file.pcap` | Đọc gói từ file |

**Bộ lọc** dùng cú pháp BPF, giống capture filter của Wireshark: `icmp`, `port 53`, `port 80`, `host example.com`, `'port 53 or port 80'`.

Khi làm việc qua SSH, card mạng luôn có lưu lượng SSH (port 22). Nếu không dùng bộ lọc, màn hình sẽ tràn ngập gói SSH, vì vậy **luôn dùng bộ lọc** khi bắt gói trên server.

### 4.2 Bài 5: Bắt ICMP

**Tab 1:**
```
sudo tcpdump -i ens33 -n icmp
```
**Tab 2:**
```
ping -c 2 8.8.8.8
```

**Kết quả:**

```
10:07:48.317832 IP 192.168.140.129 > 8.8.8.8: ICMP echo request, id 32191, seq 1, length 64
10:07:48.346555 IP 8.8.8.8 > 192.168.140.129: ICMP echo reply, id 32191, seq 1, length 64
10:07:49.333726 IP 192.168.140.129 > 8.8.8.8: ICMP echo request, id 32191, seq 2, length 64
10:07:49.362042 IP 8.8.8.8 > 192.168.140.129: ICMP echo reply, id 32191, seq 2, length 64
4 packets captured
4 packets received by filter
0 packets dropped by kernel
```

![tcpdump ICMP](images/td-icmp.png)

**Cách đọc một dòng:**

| Phần | Ý nghĩa | Tương ứng trong Wireshark |
|---|---|---|
| `10:07:48.317832` | Thời gian | Cột Time |
| `192.168.140.129 > 8.8.8.8` | Nguồn > Đích | Source / Destination |
| `ICMP echo request` | Type 8 | ICMP Type |
| `id 32191, seq 1` | Identifier, Sequence Number | Identifier, Sequence Number |
| `length 64` | Kích thước ICMP (Linux mặc định 64 byte, Windows 32 byte dữ liệu) | Data |

**Nhận xét:**

- Mỗi lần ping gồm 2 gói: **echo request** (máy ảo gửi) và **echo reply** (8.8.8.8 trả lời), giống kết quả bắt bằng Wireshark trên Windows.
- Cả 4 gói có cùng **id 32191** (cùng một lệnh ping). Reply mang cùng **seq** với request tương ứng (seq 1 ↔ seq 1, seq 2 ↔ seq 2), nhờ đó ping ghép đúng cặp và tính được thời gian phản hồi.
- Thời gian phản hồi (RTT): seq 1 khoảng **29 ms** (48.346555 − 48.317832), seq 2 khoảng **28 ms** (49.362042 − 49.333726).
- Hai lần ping cách nhau khoảng **1 giây**, đúng chu kỳ mặc định của lệnh `ping`.
- Tổng kết `4 packets captured`, `0 packets dropped by kernel`: bắt đủ gói, không bỏ sót.
- IP nguồn `192.168.140.129` là IP riêng của máy ảo. Gói đi ra Internet sẽ được NAT bởi VMware và router nhà.

**Không dùng `-n`:** tcpdump đổi IP thành tên (`ubuntu-lab-01 > dns.google`). Việc này phải gửi thêm truy vấn DNS, chậm và tạo thêm gói, nên trên server thường dùng `-n`.

**Dùng `-v`:**

```
sudo tcpdump -i ens33 -n -v icmp
```
```
10:13:17.719556 IP (tos 0x0, ttl 64, id 17130, offset 0, flags [DF], proto ICMP (1), length 84)
    192.168.140.129 > 8.8.8.8: ICMP echo request, id 32192, seq 1, length 64
10:13:17.763216 IP (tos 0x0, ttl 128, id 2563, offset 0, flags [none], proto ICMP (1), length 84)
    8.8.8.8 > 192.168.140.129: ICMP echo reply, id 32192, seq 1, length 64
10:13:18.726681 IP (tos 0x0, ttl 64, id 17667, offset 0, flags [DF], proto ICMP (1), length 84)
    192.168.140.129 > 8.8.8.8: ICMP echo request, id 32192, seq 2, length 64
10:13:18.762022 IP (tos 0x0, ttl 128, id 21004, offset 0, flags [none], proto ICMP (1), length 84)
    8.8.8.8 > 192.168.140.129: ICMP echo reply, id 32192, seq 2, length 64
4 packets captured
4 packets received by filter
0 packets dropped by kernel
```

![tcpdump ICMP với -v](images/td-icmp-v.png)

Với `-v`, mỗi gói in thêm một dòng **header IP**:

| Trường | Gói request | Gói reply | Ý nghĩa |
|---|---|---|---|
| `tos 0x0` | 0x0 | 0x0 | Type of Service, mức ưu tiên của gói (0 = bình thường) |
| `ttl` | **64** | **128** | Time to Live |
| `id` | 17130, 17667 | 2563, 21004 | Mã nhận diện gói IP, dùng khi gói bị chia nhỏ (fragment) |
| `offset 0` | 0 | 0 | Vị trí phân mảnh. 0 = gói không bị chia nhỏ |
| `flags` | **[DF]** | **[none]** | DF = Don't Fragment, yêu cầu không chia nhỏ gói |
| `proto ICMP (1)` | ICMP | ICMP | Giao thức bên trong gói IP (ICMP = 1) |
| `length 84` | 84 | 84 | Tổng độ dài gói IP: 20 byte header IP + 64 byte ICMP |

**Nhận xét:**

- **TTL của gói request là 64**, giá trị mặc định của Linux (Windows là 128).
- **TTL của gói reply là 128** thay vì khoảng 117 như khi ping 8.8.8.8 trực tiếp từ Windows. Nguyên nhân là **VMware NAT**: dịch vụ NAT của VMware chạy trên Windows nhận reply từ Internet rồi **tạo gói mới** đưa vào máy ảo, nên TTL được đặt lại theo giá trị mặc định của Windows (128). Tương tự, cờ `[DF]` và trường `id` của gói reply cũng do VMware NAT tạo, không phải giá trị gốc từ 8.8.8.8.
- **Kết luận:** TTL quan sát được có thể bị thiết bị trung gian (NAT, proxy) thay đổi, nên không phải lúc nào cũng phản ánh đúng số router mà gói đã đi qua.
- Thời gian phản hồi: seq 1 khoảng **44 ms**, seq 2 khoảng **35 ms**.

### 4.3 Bài 6: DNS, TCP và HTTP

**Tab 1:**
```
sudo tcpdump -i ens33 -n 'port 53 or port 80'
```
**Tab 2:**
```
curl -4 -s http://example.com > /dev/null
```

**Kết quả (13 gói):**

```
07:29:35.275412 IP 192.168.140.129.42916 > 192.168.140.2.53: 17004+ [1au] A? example.com. (40)
07:29:35.319547 IP 192.168.140.2.53 > 192.168.140.129.42916: 17004 2/0/1 A 104.20.23.154, A 172.66.147.243 (72)
07:29:35.322886 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [S], seq 4230435935, win 64240, options [mss 1460,sackOK,TS val 1583359120 ecr 0,nop,wscale 9], length 0
07:29:35.366493 IP 104.20.23.154.80 > 192.168.140.129.34260: Flags [S.], seq 180752817, ack 4230435936, win 64240, options [mss 1460], length 0
07:29:35.366558 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [.], ack 1, win 64240, length 0
07:29:35.366720 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [P.], seq 1:76, ack 1, win 64240, length 75: HTTP: GET / HTTP/1.1
07:29:35.366854 IP 104.20.23.154.80 > 192.168.140.129.34260: Flags [.], ack 76, win 64240, length 0
07:29:35.418306 IP 104.20.23.154.80 > 192.168.140.129.34260: Flags [P.], seq 1:934, ack 76, win 64240, length 933: HTTP: HTTP/1.1 200 OK
07:29:35.418330 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [.], ack 934, win 63307, length 0
07:29:35.418478 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [F.], seq 76, ack 934, win 63307, length 0
07:29:35.418608 IP 104.20.23.154.80 > 192.168.140.129.34260: Flags [.], ack 77, win 64239, length 0
07:29:35.464517 IP 104.20.23.154.80 > 192.168.140.129.34260: Flags [FP.], seq 934, ack 77, win 64239, length 0
07:29:35.464537 IP 192.168.140.129.34260 > 104.20.23.154.80: Flags [.], ack 935, win 63307, length 0
13 packets captured
```


**Ký hiệu cờ TCP trong tcpdump:**

| tcpdump | Wireshark | Ý nghĩa |
|---|---|---|
| `[S]` | [SYN] | Mở kết nối |
| `[S.]` | [SYN, ACK] | Đồng ý mở |
| `[.]` | [ACK] | Xác nhận |
| `[P.]` | [PSH, ACK] | Gửi dữ liệu |
| `[F.]` | [FIN, ACK] | Đóng kết nối |
| `[FP.]` | [FIN, PSH, ACK] | Đóng kết nối (kèm cờ PSH) |
| `[R]` | [RST] | Hủy kết nối |

Dấu `.` luôn biểu thị cờ ACK.

**Phân tích theo giai đoạn:**

| Giai đoạn | Gói | Diễn giải |
|---|---|---|
| ① DNS | 1–2 | Transaction ID `17004`; hỏi `A? example.com.`; trả lời `2/0/1` = 2 answer, 0 authority, 1 additional (bản ghi EDNS `[1au]`). DNS server là `192.168.140.2` (DNS của VMware NAT) |
| ② Bắt tay | 3–5 | `[S]` seq 4230435935 → `[S.]` ack **4230435936** (= seq + 1) → `[.]` ack 1 |
| ③ HTTP | 6–9 | GET 75 byte (`seq 1:76`), server `ack 76`; server trả 933 byte kèm `200 OK` (`seq 1:934`), máy `ack 934` |
| ④ Đóng | 10–13 | `[F.]` seq 76 → `[.]` ack 77 → `[FP.]` seq 934 → `[.]` ack 935 |

**Nhận xét:**

- Thứ tự luôn là **DNS → bắt tay TCP → HTTP → đóng kết nối**: máy phải có IP trước khi kết nối.
- curl kết nối tới `104.20.23.154`, IP đầu tiên trong kết quả DNS.
- **Số tương đối:** từ gói thứ 5, tcpdump in Seq/Ack tương đối (= số thật − ISN). Ví dụ `ack 1` tương ứng số thật `180752818` = `180752817 + 1`. Dùng tùy chọn `-S` để in số thật.
- Lần này kết nối đóng bằng **4 gói** (server gửi ACK và FIN riêng), khác với **3 gói** khi bắt trên Windows (server gộp FIN và ACK). Cả hai cách đều hợp lệ.
- Toàn bộ quá trình mở trang mất khoảng **0,19 giây**: DNS khoảng 44 ms, bắt tay khoảng 44 ms.

Dùng `-A` để xem nội dung HTTP ngay trong tcpdump:
```
sudo tcpdump -i ens33 -n -A port 80
```

---

## 7. Kết luận

- **Wireshark** giúp quan sát và phân tích chi tiết gói tin theo từng lớp của mô hình TCP/IP thông qua giao diện đồ họa, bộ lọc và tính năng Follow Stream.
- **tcpdump** bắt gói bằng dòng lệnh, phù hợp với server Linux không có giao diện. Kết quả hiển thị gọn trên một dòng mỗi gói và có thể lưu ra file `.pcap`.
- Đã quan sát thực tế các giao thức:
  - **ICMP**: echo request/reply, Identifier, Sequence Number, TTL
  - **DNS**: query/response qua UDP port 53, Transaction ID, các bản ghi A, AAAA, PTR
  - **TCP**: bắt tay 3 bước, quy tắc Seq/Ack, các cờ SYN/ACK/PSH/FIN, đóng kết nối
  - **HTTP**: yêu cầu GET, phản hồi 200 OK, nội dung không mã hóa
- Hiểu được vai trò của MAC (chặng kế tiếp) và IP (đích cuối cùng), sự khác nhau giữa TCP và UDP, và ảnh hưởng của NAT tới TTL.
- Quy trình thực tế: **tcpdump bắt và lưu file trên server → chép file về → phân tích bằng Wireshark**.
- Kỹ năng này sẽ được dùng để kiểm chứng các phần tiếp theo: static route, firewall (iptables, Windows Defender Firewall) và load balancer HAProxy.

**File đính kèm:** [`lab-tcpdump.pcap`](labs/lab-tcpdump.pcap)
