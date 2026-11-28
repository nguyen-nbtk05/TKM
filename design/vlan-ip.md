# VLAN, địa chỉ và chuyển mạch

Các bảng dưới đây sở hữu giá trị VLAN, IP, VTP, trunk, STP, EtherChannel và định tuyến của thiết kế đã duyệt. [topology.md](topology.md) sở hữu thiết bị/liên kết, [buildings.md](buildings.md) sở hữu cổng máy và [security.md](security.md) sở hữu quyền truy cập. Trạng thái duyệt được ghi trong [PLAN.md](../PLAN.md).

Tài liệu bao phủ REQ-01, REQ-03, REQ-04, REQ-05, REQ-06 và REQ-08. Đối chiếu PRO-02/03/04/07/08, SW-01 đến SW-05, ROUTE-01/02, WEB-01 và các phép thử BLD trong checklist.

## VLAN và subnet

Chọn địa chỉ tĩnh cho các máy đại diện. Mỗi VLAN dịch vụ/người dùng có SVI trên CORE-01. Các Distribution và Access thực hiện chuyển mạch Layer 2. Kích thước `/24` phục vụ mô hình logic và địa chỉ dễ đối chiếu, còn nhu cầu số host thực tế cần dữ liệu khảo sát.

| VLAN | Tên IOS | Chức năng | Subnet | Gateway tại CORE-01 |
| --- | --- | --- | --- | --- |
| 10 | QUAN_TRI_TRUY_CAP | Máy A1 và văn phòng Khoa được cấp quyền | 10.24.10.0/24 | 10.24.10.1, Vlan10 |
| 20 | GIANG_VIEN | Máy giảng viên thông thường | 10.24.20.0/24 | 10.24.20.1, Vlan20 |
| 30 | SINH_VIEN | Máy sinh viên/người dùng công cộng | 10.24.30.0/24 | 10.24.30.1, Vlan30 |
| 40 | PHONG_MAY | Máy phòng thực hành | 10.24.40.0/24 | 10.24.40.1, Vlan40 |
| 50 | GIAM_SAT | Máy đại diện nhóm quản lý/giám sát | 10.24.50.0/24 | 10.24.50.1, Vlan50 |
| 60 | DMZ | HTTP/DNS toàn Campus | 10.24.60.0/24 | 10.24.60.1, Vlan60 |
| 70 | MAY_CHU_QUAN_TRI | Mạng máy chủ được bảo vệ | 10.24.70.0/24 | 10.24.70.1, Vlan70 |
| 999 | NATIVE | Native VLAN của các trunk | Chỉ Layer 2 | — |

VLAN 10 chứa máy được quyền truy cập, VLAN 70 chứa máy chủ. Việc tách hai subnet buộc lưu lượng truy cập máy chủ đi qua ACL tại Core. VLAN mặc định 1 được loại khỏi danh sách cho phép trên trunk và các cổng người dùng đang sử dụng. Các cổng chưa dùng được shutdown. VLAN 999 đi trên trunk để giữ native VLAN thống nhất, duy trì cây STP của VLAN hạ tầng và có thể quan sát root xuyên các lớp.

## Địa chỉ máy đại diện

Mọi máy trong bảng dùng mask `255.255.255.0`, gateway theo VLAN ở bảng trên và DNS là địa chỉ của SRV-DMZ trong bảng dịch vụ. Giữ nguyên địa chỉ khi dùng các máy này trong prototype. Quy tắc cấp IP cho máy chính là octet cuối `100 + STT tòa`, máy VPK dùng `200 + STT tòa`.

| Máy | VLAN | IPv4 |
| --- | --- | --- |
| PC-A1-AUTH | 10 | 10.24.10.101 |
| PC-LIB-PUBLIC | 30 | 10.24.30.102 |
| PC-B03-GV | 20 | 10.24.20.103 |
| PC-B03-VPK | 10 | 10.24.10.203 |
| PC-B04-OPS | 50 | 10.24.50.104 |
| PC-B05-LAB | 40 | 10.24.40.105 |
| PC-B06-SV | 30 | 10.24.30.106 |
| PC-B07-GV | 20 | 10.24.20.107 |
| PC-B08-OPS | 50 | 10.24.50.108 |
| PC-B09-LAB | 40 | 10.24.40.109 |
| PC-B10-SV | 30 | 10.24.30.110 |
| PC-B11-GV | 20 | 10.24.20.111 |
| PC-B11-VPK | 10 | 10.24.10.211 |
| PC-B12-OPS | 50 | 10.24.50.112 |
| PC-B13-LAB | 40 | 10.24.40.113 |
| PC-B14-SV | 30 | 10.24.30.114 |
| PC-B15-GV | 20 | 10.24.20.115 |
| PC-B16-OPS | 50 | 10.24.50.116 |
| PC-B17-LAB | 40 | 10.24.40.117 |
| PC-B18-SV | 30 | 10.24.30.118 |
| PC-B19-GV | 20 | 10.24.20.119 |
| PC-B19-VPK | 10 | 10.24.10.219 |
| PC-B20-OPS | 50 | 10.24.50.120 |
| PC-B21-LAB | 40 | 10.24.40.121 |
| PC-B22-SV | 30 | 10.24.30.122 |
| PC-B23-GV | 20 | 10.24.20.123 |
| PC-B24-OPS | 50 | 10.24.50.124 |
| PC-B25-LAB | 40 | 10.24.40.125 |
| PC-B26-SV | 30 | 10.24.30.126 |
| PC-B27-GV | 20 | 10.24.20.127 |
| PC-B27-VPK | 10 | 10.24.10.227 |
| PC-B28-OPS | 50 | 10.24.50.128 |
| PC-B29-LAB | 40 | 10.24.40.129 |
| PC-B30-SV | 30 | 10.24.30.130 |
| PC-B31-GV | 20 | 10.24.20.131 |
| PC-B32-OPS | 50 | 10.24.50.132 |

## Máy chủ, DNS và nội dung

| Máy | Địa chỉ/mask | Gateway | Dịch vụ |
| --- | --- | --- | --- |
| SRV-MGMT | 10.24.70.10/24 | Gateway VLAN 70 | HTTP quản trị, trang `index.html`, truy cập trực tiếp bằng IP. DNS trên máy này để trống |
| SRV-DMZ | 10.24.60.10/24 | Gateway VLAN 60 | HTTP `dlu.edu.vn`, DNS cho cả hai tên mô phỏng |
| SRV-INTERNET | 198.51.100.10/24 | 198.51.100.1 | HTTP `test.com`, thuộc phân đoạn ngoài Campus |

| Bản ghi DNS A trên SRV-DMZ | Giá trị |
| --- | --- |
| dlu.edu.vn | Địa chỉ SRV-DMZ |
| test.com | Địa chỉ SRV-INTERNET |

Nội dung hiển thị của trang `index.html` dùng UTF-8 và khớp nguyên văn các câu dưới đây, được kiểm tra bằng trình duyệt PC. Dịch vụ HTTP quản trị có dấu hiệu nhận biết riêng để phân biệt rõ trang đã tải thành công.

| Dịch vụ | Nội dung cần thấy |
| --- | --- |
| dlu.edu.vn | Xin chào DLU - Bạn đang học môn thiết kế mạng |
| test.com | Xin chào Internet, bạn đã truy cập Internet thành công |
| SRV-MGMT | DLU - Hệ thống quản trị đại học |

DNS/HTTP của hai website phải hoạt động từ cả nhóm được quyền quản trị và nhóm bị từ chối quản trị. Mỗi phép thử BLD ghi riêng kết quả phân giải tên và tải nội dung trang.

## VTP

| Thuộc tính | Giá trị |
| --- | --- |
| Domain | DLU-CAMPUS |
| Mật khẩu lab | DLU-VTP-LAB-2026 |
| Phiên bản | 2, đã xác minh trong PRO-02 và SW-03 |
| Server | CORE-01 |
| Client | DIST-01, DIST-02, ACC-01–ACC-08 |
| Cơ sở dữ liệu | Tất cả VLAN thiết kế ở bảng đầu tài liệu |

Thiết lập cơ sở dữ liệu Server và kiểm tra revision/domain/role của Client trước khi nối miền. Trong prototype dùng Client mới, ghi nhận VLAN 50 chưa có, rồi tạo VLAN đó với đúng tên trên Server và quan sát Client học được ID/tên. Khi triển khai đầy đủ, giữ minh chứng học VLAN trên cả 10 Client theo quá trình đưa từng thiết bị vào miền. Công cụ CLI là phương thức dự kiến để cấu hình VTP. Khả năng thực thi được đo tại PRO-02.

## Trunk được phép

Mọi trunk dùng native VLAN 999, chế độ trunk tĩnh và tắt thương lượng DTP bằng `switchport nonegotiate` nếu model hỗ trợ. Cấu hình hai đầu phải khớp. VLAN 60/70 chỉ phục vụ cổng local trên Core, được VTP phổ biến ID/tên tới Client. Việc học VLAN và việc mang lưu lượng trên trunk được kiểm chứng riêng.

| Liên kết logic | Allowed VLANs |
| --- | --- |
| CORE-01 Po1 ↔ DIST-01 Po1 | 10,20,30,40,50,999 |
| CORE-01 Po2 ↔ DIST-02 Po2 | 10,20,30,40,50,999 |
| Hai uplink của ACC-01 | 10,20,30,50,999 |
| Hai uplink của ACC-03, ACC-05, ACC-07 | 10,20,30,40,50,999 |
| Hai uplink của ACC-02, ACC-04, ACC-06, ACC-08 | 20,30,40,50,999 |

Mỗi dòng uplink áp dụng cho Gi0/1 và Gi0/2 của Access cùng cổng đối diện tại cả hai Distribution. ACC-01 có máy của các nhóm AUTH, GV, SV và OPS theo bảng tòa. Các Access số chẵn phục vụ các nhóm GV, SV, LAB và OPS, do đó VLAN cấp quyền quản trị được loại khỏi cả hai đường lên của chúng.

## Rapid-PVST và EtherChannel

Chạy `spanning-tree mode rapid-pvst` trên cả 11 switch. CORE-01 đặt priority 4096 cho các VLAN thiết kế, DIST-01 dùng 8192, DIST-02 dùng 12288, các Access dùng 32768. Đối chiếu Bridge ID thực tế trong phép thử SW-04.

| VLAN | Root dự kiến | Phạm vi đối chiếu Root ID |
| --- | --- | --- |
| 10 | CORE-01 | Core, hai Distribution, ACC-01/03/05/07 |
| 20,30,50,999 | CORE-01 | Tất cả switch |
| 40 | CORE-01 | Core, hai Distribution, ACC-02–ACC-08 |
| 60,70 | CORE-01 | Core với cổng máy chủ đang hoạt động |

Một Client vẫn có thể liệt kê VLAN mà uplink của nó loại khỏi allowed list. Chỉ đối chiếu root xuyên mạng ở những switch thực sự mang VLAN trong bảng trên. PRO-03 phải kiểm tra sự hoạt động local của STP trên DMZ cùng sự nhất quán của root trên các đường Campus.

Dùng STP cost mặc định theo tốc độ cổng trên Gi0/1 và Gi0/2 của Access. Với các uplink GigabitEthernet, short path cost quan sát là 4 trên mỗi cổng. CORE-01 là Root Bridge. Sau hội tụ, mỗi VLAN đi qua Access phải có Gi0/1 ở trạng thái Root/FWD qua DIST-01. Trên liên kết dự phòng tới DIST-02, đúng một đầu phải ở trạng thái Altn/BLK và đầu đối diện là Desg/FWD. Kiểm tra cả hai đầu theo từng VLAN. Khi ngắt đường chính, Gi0/2 của Access phải chuyển sang Root/FWD, lưu lượng đi được qua DIST-02. Sau khi khôi phục, đường chính phải quay về DIST-01. PortFast/BPDU Guard áp dụng cho các cổng edge theo `security.md`.

Ngày 25/11/2026, người dùng duyệt chấp nhận cổng chặn ở một trong hai đầu của cùng liên kết dự phòng. Khi mở lại checkpoint chuyển mạch, chín trường hợp Access/VLAN thuộc VLAN 30 và 50 có cổng chặn tại DIST-02. SW-04 kiểm tra vai trò ở cả hai đầu, kèm phép thử chuyển đường và khôi phục trên ACC-01. [Vai trò sau mở lại](../verification/cli/switching-checkpoint-readback.txt) · [Đo lại sau hội tụ](../verification/cli/switching-checkpoint-stp.txt)

Người dùng đã duyệt thay đổi từ phương án cost 4/8 khi thử prototype ngày 24/11/2026. Lý do và phạm vi ảnh hưởng được ghi tại `topology.md`. Bằng chứng prototype giữ riêng cấu hình cost thử nghiệm và trạng thái quan sát, sau đó phục hồi các cổng về cost mặc định trước nghiệm thu.

| Bundle | Hai đầu và số nhóm | Thành viên theo `topology.md` | Chế độ |
| --- | --- | --- | --- |
| Po1 | CORE-01 group 1 ↔ DIST-01 group 1 | Hai cổng Gi1/0/1–2 trên cả hai đầu | LACP active/active |
| Po2 | CORE-01 group 2 ↔ DIST-02 group 2 | Core Gi1/0/3–4 ↔ Distribution Gi1/0/1–2 | LACP active/active |

Member và Port-channel cùng native/allowed VLAN, tốc độ và duplex tương thích. Mỗi bundle kết thúc trên một cặp switch xác định. PRO-04 và SW-05 yêu cầu Po ở trạng thái Layer 2/in-use, hai thành viên bundled và trunk vận hành đúng trước khi chấp nhận.

## Định tuyến tối thiểu

| Giao diện | Địa chỉ | Vai trò |
| --- | --- | --- |
| CORE-01 GigabitEthernet1/0/23 | 10.24.254.1/30 | `no switchport`, phía Campus của transit |
| EDGE-01 GigabitEthernet0/0 | 10.24.254.2/30 | Phía ngoài của transit |
| EDGE-01 GigabitEthernet0/1 | 198.51.100.1/24 | Gateway của SRV-INTERNET |

Bật `ip routing` trên CORE-01, bật các SVI đã gán địa chỉ và giữ ít nhất một cổng/trunk forwarding cho mỗi VLAN tương ứng. Các SVI Vlan60 và Vlan70 dựa trên cổng máy chủ local. ACL phải được áp dụng theo `security.md` trước khi bật đường vào máy chủ được bảo vệ. Distribution và Access thực hiện Layer 2 trong thiết kế này.

| Thiết bị | Tuyến tĩnh dự kiến | Bằng chứng cần có |
| --- | --- | --- |
| CORE-01 | `ip route 0.0.0.0 0.0.0.0 10.24.254.2` | Tuyến mặc định active trong bảng định tuyến |
| EDGE-01 | `ip route 10.24.0.0 255.255.0.0 10.24.254.1` | Tuyến về các subnet Campus, subnet ngoài là connected |

Đường đi tới `test.com` là PC → Access → Distribution → Core → EDGE-01 → SRV-INTERNET. Gói trả lời dùng gateway ngoài và tuyến về ở EDGE-01. Đường tới DMZ là PC → Access → Distribution → SVI tại Core → SRV-DMZ. Phạm vi Layer 3 gồm SVI, ACL, liên kết transit, tuyến mặc định và tuyến tĩnh về Campus.
