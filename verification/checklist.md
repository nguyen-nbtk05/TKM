# Checklist nghiệm thu kỹ thuật

Checklist này liên kết yêu cầu [PLAN.md](../PLAN.md) và [đề bài](../references/TKM.pdf) với thiết kế, mô phỏng và bằng chứng. Mỗi dòng chỉ được `PASS` khi đủ kết quả quan sát và tham chiếu minh chứng. Các trạng thái dùng gồm `PASS`, `FAIL`, `BLOCKED`, `ERROR`, `NOT_RUN`. Các phép thử được trình bày theo yêu cầu kỹ thuật và phạm vi kiểm tra.

## Kiểm tra lại tệp mô phỏng chính

Ngày 28/11/2026, đã mở lại đúng tệp nộp và đối chiếu SHA-256. Rà đủ 32 tòa, 60 liên kết, 12 cấu hình IOS, VLAN/Trunk/VTP, Rapid-PVST, hai LACP, 36 cổng port security, định tuyến và ACL. Ping giữa VLAN 20 và VLAN 30 nhận 1/1 phản hồi. Cả năm máy được cấp quyền tải đúng trang quản trị. Bốn nguồn mẫu bị chặn trong khi bộ đếm ACL deny tăng từ 3 lên 11.

Trình duyệt trả đúng nội dung hai website từ 10 PC qua cả tám Access, gồm PC-B19-GV trên ACC-05. PC-B19-VPK tải đúng trang DMZ. Với `test.com`, truy vết xác nhận máy chủ trả HTTP và trình duyệt PC-B19-VPK nhận phản hồi để hiển thị. MCP hết thời gian chờ khi đọc lại văn bản riêng từ máy này. Kết quả nghiệm thu đầy đủ cho cả 36 PC và các phép thử tạo sự cố thuộc lần đo ngày 25/11/2026 trên cùng SHA-256. [Nhật ký kiểm tra lại ngày 28/11](cli/campus-recheck-2026-11-28.txt)

## Ma trận yêu cầu

| Yêu cầu | Thiết kế sở hữu | Test ID nghiệm thu |
| --- | --- | --- |
| REQ-01, 32 tòa, VLAN/subnet, ba lớp | `design/buildings.md`, `design/topology.md`, `design/vlan-ip.md` | DES-01, DES-02, TOP-01, SW-01, BLD-* |
| REQ-02, cách ly quản trị | `design/security.md`, ánh xạ cổng ở `design/buildings.md` | DES-03, PRO-06, SW-02, SEC-01, SEC-02, BLD-* |
| REQ-03, VLAN/Trunk/VTP | `design/vlan-ip.md` | PRO-02, SW-01, SW-02, SW-03 |
| REQ-04, Rapid-PVST và bảo vệ cổng | `design/vlan-ip.md`, `design/security.md` | PRO-03, SW-04 |
| REQ-05, EtherChannel | `design/topology.md`, `design/vlan-ip.md` | PRO-04, SW-05, RES-01 |
| REQ-06, DMZ/Internet và định tuyến tối thiểu | `design/vlan-ip.md`, `design/security.md` | PRO-07, PRO-08, ROUTE-01, WEB-01, BLD-* |
| REQ-07, Data Center Thư viện và backbone | `design/topology.md` | TOP-01, RES-01, RES-02 |
| REQ-08, mô phỏng hoạt động | Cả bốn tài liệu thiết kế | ROUTE-02, BLD-*, PERSIST-01, ACCEPT-01 |
| Yêu cầu bổ sung, port security, tính duy nhất, dự phòng và giới hạn Layer 3 | `AGENTS.md` và bốn tài liệu thiết kế | DES-02, PRO-05, TOP-01, SW-06, ROUTE-01, RES-01, RES-02 |

## Rà soát thiết kế và môi trường

| ID | Yêu cầu | Đối tượng | Phương pháp và kỳ vọng | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| DES-01 | REQ-01–08 | Đề bài, bốn thiết kế, README, checklist | Đối chiếu yêu cầu với quyết định và phép thử, đủ đầu ra thiết kế | Đã rà mục 1/5 của đề bài, đủ bốn thiết kế/README/checklist và ma trận REQ-01–08 | PASS | [Bộ thiết kế](../design/topology.md), [rà soát thiết kế](cli/design-review.txt) |
| DES-02 | REQ-01,02,03,05,06,07 | Bảng tòa, địa chỉ, liên kết, allowed VLAN và phép thử | Kiểm tra 32 tòa/36 máy, IP/subnet/cổng duy nhất, đủ uplink và VLAN cho đường đi | Đã đối chiếu 32 tòa, 36 máy, 51 thiết bị/60 liên kết, subnet/cổng duy nhất và bao phủ phép thử | PASS | [design-review.txt](cli/design-review.txt) |
| DES-03 | REQ-01,02,07 | Bộ thiết kế và giả định A-01–A-05 | Người dùng duyệt ánh xạ logic, văn phòng Khoa, dịch vụ và phương án kỹ thuật trước khi dựng prototype | Ngày 24/11/2026 người dùng duyệt bộ thiết kế và các giả định A-01–A-05 | PASS | [Ghi nhận phê duyệt](../PLAN.md#thiết-kế-đã-duyệt) |
| ENV-01 | Tiền điều kiện | Bridge, metadata, canvas hiện tại | Đọc bằng MCP hỗ trợ để nhận diện môi trường | Bridge HTTP/file kết nối, PT 9.0.1.0858, dự án chưa lưu, 0 thiết bị/0 liên kết | PASS | [platform-capabilities.txt](cli/platform-capabilities.txt) |
| ENV-02 | Tiền điều kiện | 3650-24PS, 2960-24TT, 2911, PC-PT, Server-PT | `pt_list_devices`, `pt_get_device_details`, kiểm tra model và cổng dùng trong thiết kế | Đã đọc được năm model và danh sách cổng. Hỗ trợ lệnh IOS sẽ đo ở prototype | PASS | [platform-capabilities.txt](cli/platform-capabilities.txt) |

## Prototype

Đối tượng là mô hình nhỏ trong `design/topology.md`. IP/cổng/nhóm quyền giữ theo thiết kế. Mỗi phép thử dưới đây thực hiện trên dự án prototype được nhận diện và có checkpoint trước thao tác rủi ro.

| ID | Yêu cầu | Đối tượng | Phương pháp và kỳ vọng | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| PRO-01 | REQ-01,07 | 5 switch, EDGE-01, 3 server và 6 PC prototype | Đọc topology/cổng, đủ 15 thiết bị mạng, 1 đối tượng phụ trợ Power Distribution Device0 và 18 liên kết mạng, model/cổng trùng thiết kế. Cách đếm phụ trợ được người dùng duyệt ngày 24/11/2026 | 15 thiết bị mạng đúng model/cổng và 18 liên kết. PT liệt kê thêm `Power Distribution Device0` với 0 liên kết mạng | PASS | [Inventory](cli/prototype-inventory.txt), [canvas](screenshots/prototype.png) |
| PRO-02 | REQ-03 | Core Server và 4 Client mẫu | Đọc VTP domain/version/role/authentication, chứng minh Client mới học VLAN 50 cùng tên từ Server, kiểm tra lọc trunk | CORE-01 chạy VTP Server v2 trong miền DLU-CAMPUS. Bốn Client học VLAN 50 GIAM_SAT sau khi tạo trên Core. Hai đầu trunk khớp danh sách VLAN cho phép | PASS | [VTP trước/sau](cli/prototype-vtp-learning.txt), [trunk](cli/prototype-switching.txt) |
| PRO-03 | REQ-04 | Switch mẫu và cổng edge | `pt_read_stp`, CLI hỗ trợ, rapid-pvst, đúng root/cost, Root/Alternate hợp lý, PortFast/BPDU Guard đúng cổng, gồm DMZ local | CORE-01 là Root cho VLAN 10–70 theo bước 10 và VLAN 999. Trên các VLAN đi qua Access, Gi0/1 Root/FWD và Gi0/2 Alternate/BLK, cost 4. Cổng PC có PortFast và BPDU Guard | PASS | [STP và cổng](cli/prototype-switching.txt), [điều chỉnh cost](cli/prototype-stp-cost.txt) |
| PRO-04 | REQ-05 | Hai Port-channel Core–Distribution | Đọc summary và trunk, mỗi Po hoạt động Layer 2 với hai member bundled, native/allowed khớp hai đầu | Core có Po1(SU) và Po2(SU) dùng LACP, mỗi nhóm có hai cổng trạng thái P. Đã đối chiếu trunk hai đầu và đọc lại sau mở tệp | PASS | [EtherChannel và trunk](cli/prototype-switching.txt), [mở lại](cli/prototype-reopen.txt) |
| PRO-05 | REQ-03 và port security | ACC-01, PC-B03-GV, PC-B08-OPS | Theo thủ tục trong `security.md`, MAC khác gây violation shutdown, sau khôi phục máy gốc hoạt động | MAC của PC-B08-OPS làm Fa0/13 trên ACC-01 chuyển Secure-shutdown, ghi một vi phạm. Sau khi trả đúng hai dây và bật lại cổng, máy GV gốc trở về Secure-up | PASS | [Thử và khôi phục cổng](cli/prototype-port-security.txt), [hồi quy](cli/prototype-reopen.txt) |
| PRO-06 | REQ-02 | PC-A1-AUTH, PC-B03-VPK/GV, PC-B05-LAB, PC-B06-SV, PC-B08-OPS, SRV-MGMT | HTTP đúng marker từ A1/VPK, các nguồn GV/SV/LAB/OPS bị chặn với bằng chứng ACL. Đọc luật/binding và đối chứng dịch vụ trước/sau | A1 và B03-VPK mở đúng trang quản trị. B03-GV, B05-LAB, B06-SV và B08-OPS bị chặn, vẫn dùng được cả hai website. Bộ đếm ACL và trace tại Core xác nhận nguyên nhân | PASS | [ACL, trace và định tuyến](cli/prototype-routing-and-acl.txt), [HTTP từng máy](cli/prototype-reopen.txt) |
| PRO-07 | REQ-06 | Cả 6 PC prototype, SRV-DMZ, SRV-INTERNET | `nslookup` và trình duyệt cho cả hai hostname, mỗi PC thấy đúng hai câu của đề bài | Cả sáu PC phân giải đúng hai tên miền và mở được hai trang với nguyên văn nội dung của đề bài sau hội tụ | PASS | [DNS và trình duyệt từng máy](cli/prototype-reopen.txt) |
| PRO-08 | REQ-06,08 | SVI/Core, transit, EDGE-01 và các host | Đọc routes/ports/ACL, SVI up, default route active, tuyến về đúng. Ping liên VLAN trên đường cho phép | Core có SVI, tuyến mặc định qua 10.24.254.2 và EDGE có tuyến về 10.24.0.0/16 qua 10.24.254.1. Ping từ PC-B03-GV (10.24.20.103, VLAN 20) đến PC-B06-SV (10.24.30.106, VLAN 30) nhận 1/1 phản hồi | PASS | [Bảng định tuyến và ACL](cli/prototype-routing-and-acl.txt), [ping sau mở lại](cli/prototype-reopen.txt) |
| PRO-09 | REQ-08 | `packet-tracer/checkpoints/campus-prototype.pkt` | Lưu riêng, mở lại đúng tệp, kiểm tra cấu hình và lặp PRO-06–08 với kết quả đạt | Mở lại đúng campus-prototype.pkt trong PT 9.0.1.0858. Cấu hình, tuyến, ping liên VLAN và 30 kết quả DNS/HTTP/quản trị trên sáu máy đạt sau hội tụ | PASS | [Mở lại và hồi quy](cli/prototype-reopen.txt), [cấu hình và SHA-256](cli/prototype-config-readback.txt) |

## Topology và chuyển mạch Campus

TOP-01 và SW-01–06 được đo trên [campus-dlu.pkt](../packet-tracer/campus-dlu.pkt) mở lại trong Packet Tracer 9.0.1.0858, SHA-256 `dfaccd364970ace9c11eeb603f2f07b79647aed30f5f4b8e5c45dd6cb49ede57`. Các ca chủ động tạo sự cố dùng bản sao trùng byte. [Minh chứng mở lại](cli/campus-reopen.txt)

| ID | Yêu cầu | Đối tượng | Phương pháp và kỳ vọng | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| TOP-01 | REQ-01,07,08 | Toàn Campus | Đọc topology/ports và ảnh canvas, đủ 51 thiết bị mạng/60 liên kết, ghi riêng đối tượng phụ trợ của simulator, 32 tòa/36 máy, ba lớp, Core/server tại Thư viện, không xung đột cổng/IP. Đối chiếu bốn thiết kế | Đã đối chiếu 32 tòa, 36 PC, 51 thiết bị mạng, một đối tượng phụ trợ và 60 liên kết trên tệp nộp mở lại. Nhìn rõ ba lớp mạng, Data Center Thư viện, DMZ và mạng ngoài giả lập trên canvas. | PASS | [Inventory và cổng](cli/campus-inventory.txt), [ảnh Campus](screenshots/campus-dlu.png) |
| SW-01 | REQ-01,03 | Tất cả switch và 36 cổng PC, 2 cổng server Core | `show vlan brief`/`pt_read_vlans`, đúng VLAN ID/tên và membership, đối chiếu mọi cổng máy | Đủ tám VLAN thiết kế trên 11 switch. 36 cổng PC cùng cổng SRV-DMZ và SRV-MGMT thuộc đúng VLAN sau mở lại. | PASS | [CLI từng switch](cli/campus-switching.txt), [đối chiếu 36 PC](cli/campus-inventory.txt) |
| SW-02 | REQ-02,03 | 16 trunk Access–Distribution, 2 Po Distribution–Core | `show interfaces trunk` và cấu hình hai đầu, operational allowed/native khớp `vlan-ip.md`, VLAN cấp quyền chỉ trên uplink cần thiết, DMZ/server local | Cả 16 trunk Access–Distribution và hai port-channel có native 999 và danh sách VLAN khớp hai đầu. VLAN 10 có mặt trên các uplink cần cấp quyền. VLAN 60 và 70 phục vụ hai cổng máy chủ tại Core. | PASS | [Native và allowed VLAN](cli/campus-switching.txt) |
| SW-03 | REQ-03 | CORE-01 và 10 VTP Client | Đọc domain/version/role/password cấu hình và chứng minh mỗi Client học VLAN từ Server trong lúc đưa vào miền | CORE-01 và mười Client chạy VTP v2 cùng miền DLU-CAMPUS và mật khẩu lab. Cả 11 switch báo revision 143 sau mở lại, các byte digest hiển thị khớp và VLAN giữ đúng ID/tên. Quá trình học VLAN 50 được đo trên prototype và khi đưa Client vào Campus. | PASS | [VTP trên tệp cuối](cli/campus-switching.txt), [Client học VLAN trên prototype](cli/prototype-vtp-learning.txt), [Client học VLAN trên Campus](cli/vtp-campus-learning.txt) |
| SW-04 | REQ-04 | Mọi VLAN Campus trên switch mang VLAN đó | Đọc rapid-pvst, Root Bridge ID theo từng VLAN, Root/Alternate và cost hai cụm, PortFast/BPDU Guard cổng edge, gồm VLAN DMZ và native | CORE-01 là Root Bridge trên 63 trường hợp switch/VLAN cần đo. Cả 43 đường Access/VLAN đi chính qua DIST-01 và có đúng một đầu Altn/BLK trên liên kết dự phòng. PortFast và BPDU Guard đúng cổng edge. | PASS | [STP hai đầu trunk](cli/campus-stp-port-roles.txt), [CLI và cấu hình edge](cli/campus-switching.txt) |
| SW-05 | REQ-05 | Core Po1/Po2, Distribution Po tương ứng | `show etherchannel summary`, cả hai Po hoạt động và đủ hai member bundled, settings/trunk hai đầu khớp | Po1, Po2 và các đầu tương ứng tại Distribution hoạt động LACP với hai member P. Từng Po duy trì chuyển tiếp khi thử ngắt một member và phục hồi đủ hai member. | PASS | [EtherChannel trên tệp cuối](cli/campus-switching.txt), [Po1](cli/resilience-po1-member.txt), [Po2](cli/resilience-po2-member.txt) |
| SW-06 | Port security | Mọi cổng PC và ca đại diện ACC-01 | Đọc cấu hình max 1/sticky/shutdown, kiểm thử enforcement theo `security.md`, khôi phục và hồi quy máy liên quan | Cả 36 cổng PC giữ sticky MAC, maximum 1 và violation shutdown khi mở lại. MAC thay thế làm ACC-01 Fa0/13 chuyển Secure-shutdown và tăng bộ đếm 0 → 1. Cáp gốc, Secure-up và truy cập B03/B08 phục hồi sau ca thử. | PASS | [Sticky MAC trên tệp cuối](cli/campus-switching.txt), [thử vi phạm và khôi phục](cli/port-security-enforcement.txt) |

## Chính sách, dịch vụ và định tuyến

| ID | Yêu cầu | Đối tượng | Phương pháp và kỳ vọng | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| SEC-01 | REQ-02 | CORE-01, SRV-MGMT, năm máy AUTH và các nhóm bị chặn | Đọc ACL/binding theo security contract, HTTP từ AUTH thành công, từ chối các nhóm còn lại qua mọi nhánh BLD. Kiểm tra cặp GV/VPK tại B03/11/19/27 | A1 và bốn máy văn phòng Khoa mở đúng trang quản trị. ACL Core chặn 31 PC còn lại, SRV-DMZ và SRV-INTERNET. Bộ đếm deny tăng theo từng nguồn. Bốn cặp GV/VPK ở B03, B11, B19 và B27 có kết quả đúng quyền. | PASS | [HTTP và bộ đếm ACL](cli/management-access.txt), [ACL và binding](cli/campus-routing.txt), [kết quả từng máy](#kiểm-thử-từng-đường-truy-cập-tòa-nhà) |
| SEC-02 | REQ-02,06 | Các đường bị ảnh hưởng sau thay đổi bảo mật/dịch vụ | Lặp SEC-01 và các BLD liên quan, xác nhận ACL deny có nguyên nhân đúng và cả hai website hoạt động. Lưu minh chứng mới sau mỗi thay đổi | Sau các ca thử và khôi phục trên bản sao, toàn bộ 36 PC được kiểm tra trên tệp nộp mở lại cùng SHA-256. Hai website hoạt động ở mọi máy và kết quả quản trị đúng quyền. Hai đối chứng AUTH trước/sau nhóm từ chối đều tải đúng trang. | PASS | [C1](cli/campus-access-c1.txt), [C2](cli/campus-access-c2.txt), [đối chứng và bộ đếm](cli/management-access.txt) |
| ROUTE-01 | REQ-06,08 | Core, EDGE-01 và server | `show ip interface brief`, `show ip route`/`pt_read_routes`, active default route đúng next hop, tuyến về và subnet connected. Layer 3 đúng phạm vi thiết kế | Bảy SVI và transit up/up. CORE-01 có tuyến S* 0.0.0.0/0 qua 10.24.254.2. EDGE-01 có tuyến về 10.24.0.0/16 qua 10.24.254.1 và nối trực tiếp mạng 198.51.100.0/24. Traceroute qua Core và EDGE cùng các phản hồi HTTP cho thấy đường đi và đường về hoạt động. | PASS | [CLI và traceroute](cli/campus-routing.txt) |
| ROUTE-02 | REQ-08 | PC-B03-GV và PC-B06-SV | Ping từ 10.24.20.103/VLAN 20 tới 10.24.30.106/VLAN 30, ghi cả hai IP/VLAN và output nhận reply, thử lại sau ARP nếu cần | PC-B03-GV 10.24.20.103 ở VLAN 20 ping PC-B06-SV 10.24.30.106 ở VLAN 30 và nhận phản hồi trên tệp nộp mở lại. | PASS | [Ping liên VLAN](cli/campus-routing.txt) |
| WEB-01 | REQ-06 | Hai server website và DNS | Đọc dịch vụ/DNS records, `index.html`, xác nhận nội dung UTF-8 nguyên văn theo `vlan-ip.md`, rồi kiểm tra qua hostname từ các BLD | Cả 36 máy của 32 tòa phân giải đúng hai bản ghi A, mở hai URL gốc và nhận nguyên văn nội dung đề bài. Đã đọc lại HTML UTF-8 cùng trạng thái HTTP và DNS trên các máy chủ. | PASS | [C1](cli/campus-access-c1.txt), [C2](cli/campus-access-c2.txt), [dịch vụ](../packet-tracer/configs/services/servers.txt), [ảnh dlu.edu.vn](screenshots/dlu-edu-vn.png), [ảnh test.com](screenshots/test-com.png) |

SEC-01/02, ROUTE-01/02, WEB-01 và đủ 36 dòng BLD được xác nhận trên tệp nộp mở lại. Các kết quả C1/C2 có cùng SHA-256.

## Kiểm thử từng đường truy cập tòa nhà

Mỗi dòng BLD kiểm tra một máy, với yêu cầu REQ-01/02/06/08. Cổng, IP, VLAN lấy theo tên máy từ `buildings.md` và `vlan-ip.md`. Thực hiện đủ các bước sau và ghi kết quả thành phần trong cột quan sát hoặc trong minh chứng liên kết.

1. Đọc cấu hình IP/mask/gateway/DNS, kiểm tra liên kết và ping gateway có reply sau hội tụ/ARP.
2. Phân giải riêng `dlu.edu.vn` và `test.com` bằng `nslookup`, đối chiếu hai địa chỉ máy chủ đã thiết kế.
3. Mở riêng từng hostname bằng trình duyệt PC, ghi URL và toàn bộ câu hiển thị theo bảng nội dung trong `vlan-ip.md`. Ghi kết quả tải mới và phân biệt với trang đang lưu từ lần trước.
4. Mở địa chỉ IP HTTP của SRV-MGMT. Dòng có quyền AUTH phải thấy đúng marker quản trị. Dòng bị từ chối phải thất bại do ACL, có bằng chứng binding/hit count hoặc trace theo `security.md` và đối chứng máy AUTH trước/sau.

Trạng thái một dòng chỉ `PASS` khi toàn bộ thành phần đạt. Khi lỗi, ghi thành phần nào lỗi, kết quả quan sát thực tế và `FAIL`/`ERROR`/`BLOCKED` thích hợp. Cần bao phủ đủ 36 dòng cho toàn bộ mô hình. Chạy mẫu trước khi đóng cấu hình dịch vụ và kiểm tra đủ 36 dòng trên tệp nộp mở lại.

| ID | Máy đích kiểm thử | Yêu cầu | Kỳ vọng HTTP quản trị | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| BLD-01 | PC-A1-AUTH | REQ-01,02,06,08 | Cho phép | 10.24.10.101 tại ACC-01 Fa0/1, VLAN 10. Gateway, DNS và nội dung hai website đạt. HTTP quản trị trả đúng trang. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt) |
| BLD-02 | PC-LIB-PUBLIC | REQ-01,02,06,08 | Từ chối | 10.24.30.102 tại ACC-01 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 0 → 12. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-03 | PC-B03-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.103 tại ACC-01 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 12 → 24. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-03-VPK | PC-B03-VPK | REQ-01,02,06,08 | Cho phép | 10.24.10.203 tại ACC-01 Fa0/14, VLAN 10. Gateway, DNS và nội dung hai website đạt. HTTP quản trị trả đúng trang. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt) |
| BLD-04 | PC-B04-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.104 tại ACC-01 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 24 → 36. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-05 | PC-B05-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.105 tại ACC-02 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 36 → 48. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-06 | PC-B06-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.106 tại ACC-02 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 48 → 60. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-07 | PC-B07-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.107 tại ACC-02 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 60 → 72. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-08 | PC-B08-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.108 tại ACC-02 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 72 → 83. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-09 | PC-B09-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.109 tại ACC-03 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 84 → 95. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-10 | PC-B10-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.110 tại ACC-03 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 96 → 107. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-11 | PC-B11-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.111 tại ACC-03 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 108 → 120. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-11-VPK | PC-B11-VPK | REQ-01,02,06,08 | Cho phép | 10.24.10.211 tại ACC-03 Fa0/14, VLAN 10. Gateway, DNS và nội dung hai website đạt. HTTP quản trị trả đúng trang. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt) |
| BLD-12 | PC-B12-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.112 tại ACC-03 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 120 → 132. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-13 | PC-B13-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.113 tại ACC-04 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 132 → 135. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-14 | PC-B14-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.114 tại ACC-04 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 137 → 140. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-15 | PC-B15-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.115 tại ACC-04 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 140 → 144. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-16 | PC-B16-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.116 tại ACC-04 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 144 → 149. | PASS | [Dịch vụ C1](cli/campus-access-c1.txt), [ACL](cli/management-access.txt) |
| BLD-17 | PC-B17-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.117 tại ACC-05 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 153 → 160. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-18 | PC-B18-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.118 tại ACC-05 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 161 → 163. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-19 | PC-B19-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.119 tại ACC-05 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 165 → 167. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-19-VPK | PC-B19-VPK | REQ-01,02,06,08 | Cho phép | 10.24.10.219 tại ACC-05 Fa0/14, VLAN 10. Gateway, DNS và nội dung hai website đạt. HTTP quản trị trả đúng trang. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt) |
| BLD-20 | PC-B20-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.120 tại ACC-05 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 168 → 175. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-21 | PC-B21-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.121 tại ACC-06 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 175 → 186. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-22 | PC-B22-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.122 tại ACC-06 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 186 → 209. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-23 | PC-B23-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.123 tại ACC-06 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 209 → 227. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-24 | PC-B24-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.124 tại ACC-06 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 231 → 250. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-25 | PC-B25-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.125 tại ACC-07 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 253 → 267. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-26 | PC-B26-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.126 tại ACC-07 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 269 → 273. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-27 | PC-B27-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.127 tại ACC-07 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 273 → 284. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-27-VPK | PC-B27-VPK | REQ-01,02,06,08 | Cho phép | 10.24.10.227 tại ACC-07 Fa0/14, VLAN 10. Gateway, DNS và nội dung hai website đạt. HTTP quản trị trả đúng trang. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt) |
| BLD-28 | PC-B28-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.128 tại ACC-07 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 285 → 289. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-29 | PC-B29-LAB | REQ-01,02,06,08 | Từ chối | 10.24.40.129 tại ACC-08 Fa0/1, VLAN 40. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 295 → 304. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-30 | PC-B30-SV | REQ-01,02,06,08 | Từ chối | 10.24.30.130 tại ACC-08 Fa0/7, VLAN 30. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 306 → 307. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-31 | PC-B31-GV | REQ-01,02,06,08 | Từ chối | 10.24.20.131 tại ACC-08 Fa0/13, VLAN 20. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 307 → 317. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |
| BLD-32 | PC-B32-OPS | REQ-01,02,06,08 | Từ chối | 10.24.50.132 tại ACC-08 Fa0/19, VLAN 50. Gateway, DNS và nội dung hai website đạt. ACL chặn HTTP quản trị, deny 317 → 329. | PASS | [Dịch vụ C2](cli/campus-access-c2.txt), [ACL](cli/management-access.txt) |

## Dự phòng, lưu trữ và nghiệm thu

Thực hiện thủ tục tạm ngắt sau khi ca thử được duyệt, có checkpoint phục hồi riêng và đã ghi trạng thái nền. Từng ca chỉ thay đổi một đường, rồi khôi phục và kiểm tra lại trước ca tiếp theo.

| ID | Yêu cầu | Đối tượng | Phương pháp và kỳ vọng | Quan sát | Trạng thái | Minh chứng |
| --- | --- | --- | --- | --- | --- | --- |
| RES-01 | REQ-05,07,08 | Core Po1 và Po2, thử lần lượt | Shutdown một member của từng Po trên Core, quan sát member còn lại/Po forwarding và lặp ROUTE-02 cùng HTTP quản trị/website từ nguồn AUTH và bị chặn qua Distribution đó. `no shutdown`, xác nhận hai member bundled, kiểm tra lại truy cập. Với Po2, thêm ca được duyệt trên bản sao mô phỏng để ưu tiên DIST-02 cho VLAN 10/20 trước khi thử ngắt một member. Xác nhận cổng nhận lưu lượng tại Core qua bảng MAC hoặc trace gói, sau đó khôi phục cấu hình và kiểm tra đường chính DIST-01 | Po1 và Po2 duy trì chuyển tiếp khi mất một member. Ping liên VLAN, hai website và đối chứng quản trị đạt. Trong ca bổ sung được duyệt, trace từ hai máy B19 xác nhận CORE-01 nhận gói ở Gi1/0/4, member còn lại của Po2. Cấu hình, priority và các bundle trở về trạng thái nền. | PASS | [Po1](cli/resilience-po1-member.txt), [Po2](cli/resilience-po2-member.txt), [HTTP qua Po2](cli/resilience-po2-forwarding.txt), [trace và khôi phục](cli/resilience-po2-trace.txt) |
| RES-02 | REQ-04,07,08 | Uplink ưu tiên ACC-01 của C1, ACC-05 của C2, thử lần lượt | Shutdown uplink Root của Access, quan sát Alternate chuyển forwarding qua Distribution còn lại, ghi truy cập quản trị và hai website từ cả AUTH/GV cùng switch. `no shutdown`, xác nhận root/cost/roles trở lại thiết kế và lặp kiểm thử | ACC-01 và ACC-05 lần lượt chuyển Gi0/2 sang Root/FWD qua DIST-02 khi ngắt Gi0/1. Cặp GV/VPK trên mỗi nhánh truy cập hai website và nhận đúng quyền quản trị. Sau khôi phục, cả hai quay về DIST-01, cấu hình và truy cập khớp trạng thái nền. | PASS | [ACC-01](cli/resilience-acc01-uplink.txt), [ACC-05](cli/resilience-acc05-uplink.txt) |
| PERSIST-01 | REQ-08 | `packet-tracer/campus-dlu.pkt` | Lưu cấu hình, lưu tệp, mở lại đúng đường dẫn, đọc topology/config/server, chạy lại toàn bộ kiểm tra bắt buộc với trạng thái mở lại và xác nhận sticky/ACL/dịch vụ giữ nguyên | Đã mở lại đúng đường dẫn campus-dlu.pkt, đối chiếu topology, cấu hình chạy/lưu, VLAN, STP, LACP, 36 sticky MAC, ACL và các dịch vụ sau mở lại. Các ca chủ động tạo sự cố dùng bản sao của đúng dữ liệu đã nghiệm thu. | PASS | [Tệp, phiên bản và SHA-256](cli/campus-reopen.txt), [CLI chuyển mạch](cli/campus-switching.txt), [kết quả từng máy](#kiểm-thử-từng-đường-truy-cập-tòa-nhà) |
| ACCEPT-01 | REQ-01–08 | Tệp và toàn checklist | Các phép thử bắt buộc PASS, đối chiếu cấu hình xuất với tệp mở lại, ghi version/checksum/ngữ cảnh/minh chứng, trạng thái phục hồi bình thường | Tất cả phép thử kỹ thuật bắt buộc đạt. Tệp nộp, cấu hình xuất và minh chứng cùng chỉ đến một SHA-256. Mạng ở trạng thái bình thường, đủ liên kết và member sau mọi ca thử. | PASS | [Biên bản mở lại](cli/campus-reopen.txt), [cấu hình](../packet-tracer/configs/README.md), [ảnh](screenshots/) |

Nếu kết quả sau khi ngắt không đạt, ghi lỗi và trạng thái thực tế, phục hồi cổng/tệp theo checkpoint đã lưu, kiểm tra trạng thái bình thường rồi xử lý nguyên nhân trước khi thử tiếp. Thời gian hội tụ chỉ ghi khi đã quan sát và có phương pháp đo.

## Ngữ cảnh minh chứng

Mỗi tệp kết quả ghi thời điểm quan sát, phiên bản PT, dự án/checkpoint nguồn, máy/cổng/IP/VLAN, lệnh hoặc URL, kỳ vọng, kết quả thật và trạng thái. Cấu hình dùng `packet-tracer/configs/`, CLI dùng `verification/cli/`, ảnh dùng `verification/screenshots/`. Các đường dẫn minh chứng chỉ được thêm khi tệp có thật. Cần lưu kết quả thay đổi theo lần hồi quy để truy vết checkpoint tương ứng.

| Thuộc tính mô phỏng nghiệm thu | Giá trị hiện tại |
| --- | --- |
| Tệp `.pkt` được nghiệm thu | [packet-tracer/campus-dlu.pkt](../packet-tracer/campus-dlu.pkt) |
| SHA-256 của tệp nghiệm thu | `dfaccd364970ace9c11eeb603f2f07b79647aed30f5f4b8e5c45dd6cb49ede57` |
| Phiên bản Packet Tracer | 9.0.1.0858 |
| Nghiệm thu đầy đủ | 25/11/2026. [Mở đúng tệp nộp](cli/campus-reopen.txt) |
| Kiểm tra lại trên tệp cùng SHA-256 | 28/11/2026. [Nhật ký kiểm tra lại](cli/campus-recheck-2026-11-28.txt) |
| Cấu hình xuất và bằng chứng cho tệp nghiệm thu | [12 thiết bị IOS và ba máy chủ](../packet-tracer/configs/README.md), [CLI](cli/), [ảnh](screenshots/) |
| Phạm vi mô phỏng | 30 tòa dùng mã B03–B32. Bốn văn phòng Khoa theo ánh xạ logic đã duyệt. CORE-01 là gateway duy nhất. Các ca dự phòng đo ở cấp liên kết. |
