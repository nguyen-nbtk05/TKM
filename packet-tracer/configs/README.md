# Cấu hình mạng Campus DLU

Áp dụng theo thứ tự dưới đây trên Cisco Packet Tracer 9.0.1.0858. [Sơ đồ và bảng liên kết](../../design/topology.md), [bảng tòa và cổng PC](../../design/buildings.md), [quy hoạch VLAN/IP](../../design/vlan-ip.md) và [chính sách cách ly](../../design/security.md) là nguồn cho các giá trị cấu hình.

| Thiết bị | Cấu hình xuất từ tệp mô phỏng |
| --- | --- |
| Core | [CORE-01](core/CORE-01.cfg) |
| Distribution | [DIST-01](distribution/DIST-01.cfg) · [DIST-02](distribution/DIST-02.cfg) |
| Access | [ACC-01](access/ACC-01.cfg) · [ACC-02](access/ACC-02.cfg) · [ACC-03](access/ACC-03.cfg) · [ACC-04](access/ACC-04.cfg) · [ACC-05](access/ACC-05.cfg) · [ACC-06](access/ACC-06.cfg) · [ACC-07](access/ACC-07.cfg) · [ACC-08](access/ACC-08.cfg) |
| Định tuyến biên | [EDGE-01](edge/EDGE-01.cfg) |
| Server-PT | [Thông số, bản ghi DNS và HTML của ba máy chủ](services/servers.txt) |

Các tệp `.cfg` là kết quả đọc lại IOS trên [tệp mô phỏng chính](../campus-dlu.pkt). Khi dựng mới, vào `configure terminal` và áp dụng từng khối tương ứng với bước đang thực hiện. Các dòng tiêu đề, dấu phân cách và thông số IOS tự sinh phục vụ đối chiếu. Khai báo cơ sở dữ liệu VLAN và VTP theo bước 2 vì hai phần này được Packet Tracer lưu riêng với cấu hình IOS xuất ra.

## 1. Dựng thiết bị và xếp cáp

Tạo thiết bị đúng model, đặt hostname và bố trí Thư viện, DMZ, Internet giả lập, Distribution và Access theo [sơ đồ](../../design/topology.md). Dùng bảng liên kết để chuẩn bị từng sợi cáp, giữ các uplink dự phòng ở trạng thái shutdown cho tới khi hai đầu đã có cấu hình trunk và STP. Dựa vào [bảng tòa và cổng](../../design/buildings.md) để nối các PC vào đúng cổng đã cấu hình ở bước 4.

## 2. Tạo VLAN và thống nhất miền VTP

1. Trên CORE-01, cấu hình Server bằng `vtp mode server`. Đặt domain, phiên bản và mật khẩu lab theo [bảng VTP](../../design/vlan-ip.md#vtp). Tạo VLAN 10–70 theo bước 10 và VLAN 999 bằng `vlan <ID>` và `name <tên IOS>` theo [bảng VLAN](../../design/vlan-ip.md#vlan-và-subnet).
2. Cấu hình hai Distribution và tám Access ở chế độ `vtp mode client`, cùng domain, phiên bản và mật khẩu. Kiểm tra revision của Client trước khi nối vào miền.
3. Sau khi kích hoạt trunk ở bước 3, dùng `show vtp status`, `show vtp password` và `show vlan brief` để xác nhận Server, Client, thông tin xác thực và VLAN Client học được trước khi gán cổng user.

## 3. Gộp đường trục, cấu hình trunk và Rapid-PVST

1. Dùng khối `spanning-tree` trong từng tệp switch để bật Rapid-PVST và đặt priority chủ đích tại Core, Distribution. Access dùng priority và path cost như [thiết kế STP](../../design/vlan-ip.md#rapid-pvst-và-etherchannel).
2. Cấu hình hai Port-channel giữa Core và từng Distribution. Dùng đúng nhóm, cổng thành viên và chế độ LACP `active` ở cả hai đầu theo tệp cấu hình. Đồng bộ native VLAN và allowed list trên member và Port-channel.
3. Cấu hình hai trunk Access–Distribution cho từng Access ở cả hai đầu. Dùng [bảng allowed VLAN](../../design/vlan-ip.md#trunk-được-phép), đặc biệt đối chiếu VLAN 10 theo từng nhánh. Bật các cổng đã chuẩn bị, chờ hội tụ rồi kiểm tra bằng `show etherchannel summary`, `show interfaces trunk` và `show spanning-tree`. Hai Port-channel phải có hai member ở trạng thái `P`, còn CORE-01 phải là root trên các VLAN thiết kế.

## 4. Gán cổng người dùng và địa chỉ PC

Dùng các khối FastEthernet của từng Access để gán access VLAN, bật PortFast, BPDU Guard, port security với tối đa một MAC, sticky và hành động shutdown khi vi phạm. Chỉ cấp VLAN 10 cho cổng PC đã ghi trong [chính sách quyền](../../design/security.md#nhóm-nguồn-và-quyền). Giữ cổng trống ở trạng thái shutdown.

Khi dựng một mô hình mới, áp dụng dòng bật sticky và cho từng cổng học MAC từ đúng PC của mô hình mới. Các dòng sticky có địa chỉ cụ thể trong tệp xuất gắn với PC của `campus-dlu.pkt`. Đặt IP tĩnh, mask, gateway và DNS tại Desktop → IP Configuration theo [bảng địa chỉ](../../design/vlan-ip.md#địa-chỉ-máy-đại-diện). Sau khi đường dữ liệu hoạt động, kiểm tra `show port-security` và `show port-security address` trước khi lưu.

## 5. Áp dụng ACL, mở SVI và tuyến tĩnh

1. Tạo `CAMPUS-UNAUTH-IN` và `MGMT-SERVER-OUT` trên CORE-01 theo [cấu hình Core](core/CORE-01.cfg). Gắn ACL tại SVI và cổng transit theo đúng hướng trong [chính sách cách ly](../../design/security.md#acl-và-hướng-áp-dụng). Giữ cổng dẫn tới SRV-MGMT ở trạng thái shutdown cho tới khi hoàn tất các điểm gắn ACL.
2. Cấu hình các SVI, cổng routed giữa CORE-01 và EDGE-01 và cổng mạng ngoài của EDGE-01. Bật `ip routing` trên Core. Áp dụng default route trên Core và tuyến về Campus trên EDGE-01 theo hai tệp IOS.
3. Gán các cổng máy chủ trên Core vào VLAN tương ứng, bật cổng sau khi luật cách ly đã gắn đủ rồi kiểm tra `show ip interface brief`, `show access-lists` và `show ip route`.

## 6. Cấu hình DNS và HTTP trên Server-PT

Đặt IP, mask và gateway của từng máy chủ theo [bảng dịch vụ](../../design/vlan-ip.md#máy-chủ-dns-và-nội-dung). Trên SRV-DMZ, vào Services → DNS, bật DNS và tạo hai bản ghi A. Trên từng Server-PT, vào Services → HTTP để bật HTTP và lưu `index.html` với đúng nội dung UTF-8. [Bản ghi và HTML đã đọc lại](services/servers.txt)

Từ máy người dùng, dùng `nslookup` và trình duyệt để xác nhận hai tên mô phỏng. Truy cập trang quản trị bằng IP theo checklist và đối chiếu bộ đếm ACL hoặc trace khi thử ca từ chối.

## 7. Lưu và kiểm chứng sau khi mở lại

Lưu cấu hình trên 12 thiết bị IOS bằng `copy running-config startup-config` sau khi đã học MAC đúng. Lưu tệp Packet Tracer để giữ cả VLAN/VTP, sơ đồ và dịch vụ. Mở lại đúng tệp vừa lưu, chờ liên kết hội tụ, rồi chạy [checklist nghiệm thu](../../verification/checklist.md). Ghi minh chứng và SHA-256 của tệp đã kiểm tra. Khi thử ngắt cáp hoặc vi phạm port security, dùng bản sao có cùng SHA-256 và kiểm tra lại trạng thái vận hành sau khi khôi phục.
