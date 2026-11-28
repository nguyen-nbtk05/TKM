# Kiến trúc và topology Campus

Đây là bộ thiết kế đã được người dùng duyệt ngày 24/11/2026 theo [PLAN.md](../PLAN.md), gồm các giả định A-01–A-05. Nguồn yêu cầu là mục 1 và mục 5 của [đề bài](../references/TKM.pdf). Danh sách tòa và cổng máy đại diện thuộc [buildings.md](buildings.md), các giá trị VLAN/IP và chuyển mạch thuộc [vlan-ip.md](vlan-ip.md), chính sách bảo vệ thuộc [security.md](security.md).

Tài liệu bao phủ REQ-01, REQ-05, REQ-07 và REQ-08. Các phép thử chính là DES-01/02/03, PRO-01/04/09, TOP-01 và RES-01/02 trong checklist.

## Dữ kiện và giả định đã duyệt

| Mã | Nội dung | Cơ sở và trạng thái |
| --- | --- | --- |
| F-01 | 32 tòa, mạng ba lớp, Core và máy chủ quản trị tập trung tại Thư viện | Yêu cầu mục 1 |
| F-02 | A1 và máy văn phòng Khoa được cấp quyền truy cập dịch vụ quản trị | Yêu cầu mục 1, được cụ thể hóa trong `security.md` |
| F-03 | Mọi máy Campus mở được hai website theo đề bài | Yêu cầu mục 1 |
| A-01 | Đánh số 01 cho A1, 02 cho Thư viện, dùng B03–B32 cho 30 tòa chưa có tên | Ánh xạ logic đã duyệt cho mô phỏng. Danh sách tên, chức năng và vị trí thực địa còn thiếu |
| A-02 | Hai cụm logic C1 và C2, mỗi cụm 16 tòa, một Access đại diện bốn tòa | Phục vụ mô phỏng và chia cổng. Cự ly và sự gần nhau ngoài thực địa cần khảo sát khi có dữ liệu |
| A-03 | B03, B11, B19, B27 mỗi tòa có một máy văn phòng Khoa được cấp quyền, cạnh một máy giảng viên thông thường | Giả định đã duyệt để kiểm chứng bốn nhánh Access. Vị trí này là ánh xạ logic của mô hình |
| A-04 | Dùng HTTP tại SRV-MGMT để đại diện dịch vụ quản trị, thêm ICMP echo cho nguồn được cấp quyền | Lựa chọn dịch vụ mô phỏng để quan sát cho phép/từ chối và tái kiểm thử |
| A-05 | Một Core làm gateway, hai Distribution tạo đường dự phòng, tám Access và địa chỉ tĩnh cho máy đại diện | Lựa chọn kỹ thuật trong phạm vi đề bài. Các giá trị cụ thể thuộc `vlan-ip.md` |

Gói đã duyệt bao gồm A-01 đến A-05. Khi có danh sách tòa thực tế, cập nhật `buildings.md`, rà lại các cổng, trunk và phép thử chịu ảnh hưởng, rồi duyệt thay đổi hợp đồng thiết kế theo AGENTS.md. Vai trò máy đại diện thể hiện kịch bản mô phỏng đã chọn. Chức năng thực tế của các tòa B03–B32 hiện chưa xác minh.

## Lựa chọn quy mô

| Phương án | Khả năng đáp ứng và hệ quả |
| --- | --- |
| 1 Core, 1 Distribution, 8 Access | Có ba lớp và gộp đường Distribution–Core. Mọi đường Access cùng phụ thuộc một Distribution |
| 1 Core, 2 Distribution, 8 Access | Phương án đã duyệt. Hai uplink cho từng Access cho phép kiểm thử chuyển đường qua Distribution còn lại. Mỗi Access dùng 4–5 cổng người dùng trong 24 cổng FastEthernet |
| 2 Core, 2 Distribution, 8 Access | Thêm switch và EtherChannel liên Core. Khả năng dự phòng gateway còn cần quyết định riêng trong giới hạn Layer 3 của đề bài |
| 1 Access cho từng tòa | Ánh xạ trực quan, cần 32 Access và 64 uplink nếu duy trì hai đường lên cho mỗi switch |

Phương án chọn có 11 switch, đủ các lớp và các đường dự phòng cần trình diễn. Quy mô dựa trên 36 máy đại diện, giới hạn cổng đã khám phá và mục tiêu giữ mô hình dễ kiểm tra. Số lượng người dùng thực tế, tải và khoảng cách cáp chưa có dữ liệu để tính dung lượng triển khai thật.

## Sơ đồ logic

```mermaid
flowchart TB
    subgraph OUTSIDE["Internet giả lập"]
        EXT["SRV-INTERNET<br/>test.com"] --- EDGE["EDGE-01"]
    end
    subgraph LIBRARY["Data Center tại Thư viện"]
        CORE["CORE-01<br/>SVI, ACL, VTP Server, STP Root"]
        MGMT["SRV-MGMT<br/>HTTP quản trị được bảo vệ"]
        subgraph PUBLIC["DMZ"]
            DMZ["SRV-DMZ<br/>dlu.edu.vn và DNS"]
        end
        CORE --- MGMT
        CORE --- DMZ
    end
    subgraph DIST["Distribution"]
        D1["DIST-01"]
        D2["DIST-02"]
    end
    subgraph C1["Access C1 · A1, Thư viện và B03–B16"]
        A1["ACC-01 đến ACC-04"] --- PCsC1["18 máy đại diện"]
    end
    subgraph C2["Access C2 · B17–B32"]
        A2["ACC-05 đến ACC-08"] --- PCsC2["18 máy đại diện"]
    end
    EDGE --- CORE
    CORE ===|"Po1, hai thành viên LACP"| D1
    CORE ===|"Po2, hai thành viên LACP"| D2
    D1 --- A1
    D2 --- A1
    D1 --- A2
    D2 --- A2
    style LIBRARY fill:#EEF2FB,stroke:#4967A4,color:#233D70
    style PUBLIC fill:#FFF2C7,stroke:#9B6A0B,color:#694700
    style OUTSIDE fill:#FFE7DC,stroke:#AA4E27,color:#743414
    style DIST fill:#F2E9FA,stroke:#745293,color:#4F3566
    style C1 fill:#DCF3F4,stroke:#26777B,color:#185456
    style C2 fill:#E6F2DC,stroke:#4A7540,color:#31552A
```

Sáu khung chữ nhật trên canvas dùng cùng bảng màu với sơ đồ. Vàng đánh dấu DMZ bên trong Data Center màu xanh lam, cam đánh dấu Internet giả lập, tím dành cho Distribution, xanh ngọc và xanh lá dành cho C1 và C2. Nhãn dưới mỗi nhánh Access ghi bốn tòa mà switch đại diện. Có thể chỉnh vị trí, màu và nhãn của từng khung trong [bản vẽ SVG](../packet-tracer/campus-zones.svg).

Mỗi hộp Access gộp trong sơ đồ biểu diễn bốn switch riêng. Mỗi switch có một uplink tới từng Distribution. Hai đường này do STP lựa chọn theo VLAN. Cả C1 và C2 dùng DIST-01 làm đường chính và DIST-02 làm đường dự phòng theo cơ chế phân xử mặc định và priority đã chọn. Toàn bộ đường tới dịch vụ tập trung đi qua CORE-01.

Đối với từng VLAN trên đường dự phòng, SW-04 đối chiếu trạng thái cổng Access và cổng đối diện tại DIST-02. Tiêu chí vị trí cổng chặn và phép thử khi mất đường chính được người dùng duyệt ngày 25/11/2026. [Tiêu chí Rapid-PVST](vlan-ip.md#rapid-pvst-và-etherchannel)

Điều chỉnh STP này được người dùng duyệt khi thử prototype ngày 24/11/2026 với xác nhận “Duyệt dùng STP cost mặc định và DIST-02 dự phòng”. Prototype trên Packet Tracer 9.0.1.0858 đã lưu interface cost 8 trong running-config nhưng vẫn quan sát cost 4 và Root Port qua DIST-01, kể cả sau mở lại tệp. Phạm vi thay đổi gồm cấu hình cost trên các uplink Access và kỳ vọng chọn đường của cụm C2. PRO-03 cùng các phép thử hồi quy truy cập xác minh phương án mới trước triển khai rộng.

## Thiết bị và vị trí logic

| Tên | Model | Số lượng | Vai trò và vị trí |
| --- | --- | --- | --- |
| CORE-01 | 3650-24PS | 1 | Core, gateway SVI và điểm hội tụ tại Data Center Thư viện |
| DIST-01, DIST-02 | 3650-24PS | 2 | Tổng hợp hai đường lên của cả tám Access, đặt theo lớp Distribution trong canvas |
| ACC-01 đến ACC-08 | 2960-24TT | 8 | Access cho các nhóm bốn tòa theo `buildings.md` |
| EDGE-01 | 2911 | 1 | Thiết bị định tuyến tối thiểu nối Campus tới mạng ngoài giả lập |
| SRV-MGMT | Server-PT | 1 | Máy chủ quản trị tại Thư viện |
| SRV-DMZ | Server-PT | 1 | Máy chủ HTTP/DNS thuộc DMZ tại Thư viện |
| SRV-INTERNET | Server-PT | 1 | Máy chủ `test.com` trong mạng ngoài giả lập |
| Máy đại diện theo `buildings.md` | PC-PT | 36 | Mỗi tòa một máy, thêm bốn máy văn phòng Khoa theo A-03 |

Tổng dự kiến 51 thiết bị mạng và 60 liên kết vật lý. Các máy chủ nối trực tiếp Core tại Data Center. Máy sử dụng dịch vụ tại Thư viện vẫn nối qua Access, Distribution và Core như các đường truy cập Campus còn lại.

Khi dựng prototype, Packet Tracer xuất thêm `Power Distribution Device0` sau khi tạo các switch 3650, ngoài các thiết bị mạng ở bảng trên. Người dùng đã duyệt ghi nhận đối tượng phụ trợ này trong inventory ngày 24/11/2026. Prototype có 15 thiết bị mạng, 1 đối tượng phụ trợ và 18 liên kết mạng dự kiến. Khi kiểm tra Campus, đối chiếu riêng 51 thiết bị mạng, 60 liên kết và số đối tượng phụ trợ do simulator xuất thực tế. Đối tượng phụ trợ quan sát hiện tại nằm ngoài vùng canvas mạng và có 0 liên kết mạng.

## Cổng và liên kết

Ký hiệu `Gi` là `GigabitEthernet`, `Fa` là `FastEthernet`, `Po` là giao diện logic `Port-channel`. Tên cổng đầy đủ dưới đây đã có trong danh mục MCP. Trước khi thêm liên kết, đọc lại cổng thực tế của thiết bị vừa tạo bằng công cụ hỗ trợ.

| Đầu thứ nhất | Đầu thứ hai | Cáp đề xuất trong PT | Chức năng |
| --- | --- | --- | --- |
| CORE-01 Gi1/0/1 | DIST-01 Gi1/0/1 | `cross` | Thành viên Po1 |
| CORE-01 Gi1/0/2 | DIST-01 Gi1/0/2 | `cross` | Thành viên Po1 |
| CORE-01 Gi1/0/3 | DIST-02 Gi1/0/1 | `cross` | Thành viên Po2 |
| CORE-01 Gi1/0/4 | DIST-02 Gi1/0/2 | `cross` | Thành viên Po2 |
| CORE-01 Gi1/0/21 | SRV-MGMT FastEthernet0 | `straight` | Cổng access tới máy chủ được bảo vệ |
| CORE-01 Gi1/0/22 | SRV-DMZ FastEthernet0 | `straight` | Cổng access tới máy chủ DMZ |
| CORE-01 Gi1/0/23 | EDGE-01 GigabitEthernet0/0 | `straight` | Liên kết Layer 3 tới mạng ngoài |
| EDGE-01 GigabitEthernet0/1 | SRV-INTERNET FastEthernet0 | `cross` | Mạng ngoài giả lập |

| Access | C1/C2 | GigabitEthernet0/1 tới DIST-01 | GigabitEthernet0/2 tới DIST-02 |
| --- | --- | --- | --- |
| ACC-01 | C1 | GigabitEthernet1/0/3 | GigabitEthernet1/0/3 |
| ACC-02 | C1 | GigabitEthernet1/0/4 | GigabitEthernet1/0/4 |
| ACC-03 | C1 | GigabitEthernet1/0/5 | GigabitEthernet1/0/5 |
| ACC-04 | C1 | GigabitEthernet1/0/6 | GigabitEthernet1/0/6 |
| ACC-05 | C2 | GigabitEthernet1/0/7 | GigabitEthernet1/0/7 |
| ACC-06 | C2 | GigabitEthernet1/0/8 | GigabitEthernet1/0/8 |
| ACC-07 | C2 | GigabitEthernet1/0/9 | GigabitEthernet1/0/9 |
| ACC-08 | C2 | GigabitEthernet1/0/10 | GigabitEthernet1/0/10 |

Tất cả liên kết Access–Distribution dùng `cross`. 36 liên kết PC dùng `straight`, cổng `FastEthernet0` ở PC và cổng Access duy nhất ghi trong `buildings.md`. Bảng này và bảng liên kết dịch vụ xác định đủ 60 liên kết, tránh phải lưu thêm một bản ánh xạ cổng người dùng.

## Ngân sách cổng và dự phòng

| Thiết bị | Sử dụng dự kiến | Cổng có trong catalog |
| --- | --- | --- |
| CORE-01 | 4 cổng backbone, 2 máy chủ, 1 cổng routed | 24 Gi1/0/x và 4 Gi1/1/x. Phương án sử dụng 7 cổng Gi1/0/x |
| Mỗi Distribution | 2 thành viên LACP, 8 đường tới Access | 24 Gi1/0/x và 4 Gi1/1/x. Phương án sử dụng 10 cổng Gi1/0/x |
| ACC-01, ACC-03, ACC-05, ACC-07 | 5 Fa cho máy, 2 Gi cho uplink | 24 Fa0/x và 2 Gi0/x |
| ACC-02, ACC-04, ACC-06, ACC-08 | 4 Fa cho máy, 2 Gi cho uplink | 24 Fa0/x và 2 Gi0/x |
| EDGE-01 | 2 cổng Ethernet | 3 cổng GigabitEthernet0/0–0/2 |
| Mỗi PC/Server | 1 cổng | FastEthernet0 |

Mỗi EtherChannel có hai thành viên GigabitEthernet, tổng tốc độ danh định 2 Gbit/s theo cơ chế phân phối luồng. Mỗi uplink Access là GigabitEthernet, cổng PC/Server là FastEthernet. Đây là thông số cổng từ catalog dùng cho thiết kế. Thông lượng thực nghiệm chưa được đo.

Các phép thử dự phòng bao gồm mất một thành viên EtherChannel và mất uplink Access đang chuyển tiếp. Sự cố CORE-01 làm gián đoạn gateway và dịch vụ tập trung. Phạm vi dự phòng của phương án là liên kết và đường chuyển mạch qua Distribution.

## Khả năng thiết bị và kiểm thử prototype

[Minh chứng khám phá thiết bị](../verification/cli/platform-capabilities.txt) ghi nhận bridge kết nối, PT `9.0.1.0858`, canvas 0 thiết bị/0 liên kết và dự án chưa lưu. `pt_list_devices` cùng `pt_get_device_details` xác nhận tên model và danh sách cổng. Catalog này cung cấp dữ liệu thiết kế, còn hỗ trợ từng lệnh IOS được đối chiếu qua các phép thử prototype.

| Nội dung cần xác minh trên model đã chọn | Phép thử prototype |
| --- | --- |
| VTP phiên bản, mật khẩu, Server/Client và học VLAN xuyên trunk đã lọc | PRO-02 |
| Rapid-PVST, ưu tiên root, cost uplink, PortFast và BPDU Guard | PRO-03 |
| Hai bundle LACP trên 3650-24PS, cùng trạng thái trunk/allowed/native | PRO-04 |
| Port security sticky và violation shutdown trên 2960-24TT | PRO-05 |
| SVI, routed port, ACL mở rộng trên SVI và hướng lọc của 3650-24PS | PRO-06, PRO-08 |
| HTTP quản trị, DNS, hai trang có tiếng Việt và trình duyệt PC | PRO-06, PRO-07 |
| Tuyến mặc định trên Core và tuyến về trên 2911 | PRO-08 |
| Lưu/mở lại `.pkt` trên NixOS và giữ cấu hình, dịch vụ | PRO-09 |

Công cụ EtherChannel có ghi nhận đã đo trên 2960-24TT. PRO-04 xác nhận LACP hoạt động trên 3650-24PS. Khả năng HTTP qua MCP có giới hạn bật lại dịch vụ khi cả HTTP/HTTPS đang tắt và sửa trang mới, nên phép thử dùng trang `index.html` sẵn có, đọc trạng thái dịch vụ trước khi sửa. Khả năng chụp UI tự động trên Linux cần kiểm tra, có thể dùng ảnh do người vận hành chụp kèm mô tả quan sát nếu công cụ chụp cửa sổ yêu cầu Windows.

## Phạm vi prototype

Dự kiến dùng CORE-01, DIST-01, DIST-02, ACC-01, ACC-02, EDGE-01 và ba máy chủ. Giữ nguyên các tên/cổng/IP từ thiết kế. Chọn các máy đại diện của A1, B03, B03-VPK, B05-LAB, B06-SV và B08-OPS để bao phủ nhóm cho phép, nhóm bị chặn, các VLAN chức năng và một Access có trunk loại VLAN cấp quyền. Trước khi dựng, xác minh lại canvas và filename. Checklist PRO-01–PRO-09 quyết định khả năng mở rộng.

## Duyệt thiết kế

Gói đã duyệt gồm bốn tài liệu `design/`, README và checklist, bao gồm A-01 đến A-05 cùng phương án cổng, VLAN/IP, ACL và các thủ tục thử/khôi phục liên quan. Xác nhận của người dùng được ghi trong `PLAN.md` và phép thử DES-03. Các phép thử vận hành bắt đầu trên prototype, rồi lặp lại trên Campus theo kế hoạch.
