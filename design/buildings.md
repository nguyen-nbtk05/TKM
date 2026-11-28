# Ánh xạ 32 tòa nhà

Nguồn xác nhận quy mô, A1 và Thư viện là mục 1 của [đề bài](../references/TKM.pdf). Quy ước đánh số, cụm logic và văn phòng Khoa nằm tại A-01 đến A-03 trong [topology.md](topology.md), đã được người dùng duyệt cho mô phỏng ngày 24/11/2026. Các dòng B03–B32 dùng ánh xạ logic đã duyệt, tên/chức năng thực tế còn chờ nguồn xác minh. C1/C2 biểu diễn hai cụm mô phỏng, lựa chọn đường đi theo thiết kế STP hiện hành tại `vlan-ip.md`.

Tài liệu bao phủ REQ-01, REQ-02, REQ-06 và REQ-08 qua TOP-01 và từng phép thử BLD trong bảng ánh xạ.

Mỗi dòng đại diện đúng một tòa. Mỗi máy có một cổng riêng trên Access, cổng phía PC là `FastEthernet0`. `Fa` trong bảng là `FastEthernet`. Nhóm quyền và quan hệ VLAN thuộc [security.md](security.md), địa chỉ máy thuộc [vlan-ip.md](vlan-ip.md). Mã `BLD-*` liên kết đến [checklist](../verification/checklist.md), mỗi phép thử bao gồm kết nối nền, truy cập quản trị, DNS/HTTP DMZ và DNS/HTTP Internet giả lập.

Vai trò GV, SV, LAB và OPS của máy đại diện là phương án mô phỏng. Chức năng thực địa còn thiếu được ghi rõ trong cột thông tin nguồn. Bốn máy VPK thuộc A-03 đã được duyệt và là các nguồn văn phòng Khoa có quyền quản trị trong mô hình.

| STT | Mã tòa | Thông tin đã biết và nguồn | Cụm | Máy đại diện, cổng Access và nhóm quyền | Test ID |
| --- | --- | --- | --- | --- | --- |
| 01 | A1 | Tòa được quyền truy cập quản trị, mục 1 đề bài | C1 | PC-A1-AUTH → ACC-01 Fa0/1 → AUTH-A1 | BLD-01 |
| 02 | LIB | Thư viện đặt Data Center, mục 1 đề bài. Máy người dùng đề xuất thuộc SV | C1 | PC-LIB-PUBLIC → ACC-01 Fa0/7 → SV | BLD-02 |
| 03 | B03 | Tên/chức năng chưa xác minh, A-01. Văn phòng Khoa logic theo A-03 | C1 | PC-B03-GV → ACC-01 Fa0/13 → GV<br>PC-B03-VPK → ACC-01 Fa0/14 → AUTH-VPK | BLD-03, BLD-03-VPK |
| 04 | B04 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B04-OPS → ACC-01 Fa0/19 → OPS | BLD-04 |
| 05 | B05 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B05-LAB → ACC-02 Fa0/1 → LAB | BLD-05 |
| 06 | B06 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B06-SV → ACC-02 Fa0/7 → SV | BLD-06 |
| 07 | B07 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B07-GV → ACC-02 Fa0/13 → GV | BLD-07 |
| 08 | B08 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B08-OPS → ACC-02 Fa0/19 → OPS | BLD-08 |
| 09 | B09 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B09-LAB → ACC-03 Fa0/1 → LAB | BLD-09 |
| 10 | B10 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B10-SV → ACC-03 Fa0/7 → SV | BLD-10 |
| 11 | B11 | Tên/chức năng chưa xác minh, A-01. Văn phòng Khoa logic theo A-03 | C1 | PC-B11-GV → ACC-03 Fa0/13 → GV<br>PC-B11-VPK → ACC-03 Fa0/14 → AUTH-VPK | BLD-11, BLD-11-VPK |
| 12 | B12 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B12-OPS → ACC-03 Fa0/19 → OPS | BLD-12 |
| 13 | B13 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B13-LAB → ACC-04 Fa0/1 → LAB | BLD-13 |
| 14 | B14 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B14-SV → ACC-04 Fa0/7 → SV | BLD-14 |
| 15 | B15 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B15-GV → ACC-04 Fa0/13 → GV | BLD-15 |
| 16 | B16 | Tên/chức năng chưa xác minh, A-01 | C1 | PC-B16-OPS → ACC-04 Fa0/19 → OPS | BLD-16 |
| 17 | B17 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B17-LAB → ACC-05 Fa0/1 → LAB | BLD-17 |
| 18 | B18 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B18-SV → ACC-05 Fa0/7 → SV | BLD-18 |
| 19 | B19 | Tên/chức năng chưa xác minh, A-01. Văn phòng Khoa logic theo A-03 | C2 | PC-B19-GV → ACC-05 Fa0/13 → GV<br>PC-B19-VPK → ACC-05 Fa0/14 → AUTH-VPK | BLD-19, BLD-19-VPK |
| 20 | B20 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B20-OPS → ACC-05 Fa0/19 → OPS | BLD-20 |
| 21 | B21 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B21-LAB → ACC-06 Fa0/1 → LAB | BLD-21 |
| 22 | B22 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B22-SV → ACC-06 Fa0/7 → SV | BLD-22 |
| 23 | B23 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B23-GV → ACC-06 Fa0/13 → GV | BLD-23 |
| 24 | B24 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B24-OPS → ACC-06 Fa0/19 → OPS | BLD-24 |
| 25 | B25 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B25-LAB → ACC-07 Fa0/1 → LAB | BLD-25 |
| 26 | B26 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B26-SV → ACC-07 Fa0/7 → SV | BLD-26 |
| 27 | B27 | Tên/chức năng chưa xác minh, A-01. Văn phòng Khoa logic theo A-03 | C2 | PC-B27-GV → ACC-07 Fa0/13 → GV<br>PC-B27-VPK → ACC-07 Fa0/14 → AUTH-VPK | BLD-27, BLD-27-VPK |
| 28 | B28 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B28-OPS → ACC-07 Fa0/19 → OPS | BLD-28 |
| 29 | B29 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B29-LAB → ACC-08 Fa0/1 → LAB | BLD-29 |
| 30 | B30 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B30-SV → ACC-08 Fa0/7 → SV | BLD-30 |
| 31 | B31 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B31-GV → ACC-08 Fa0/13 → GV | BLD-31 |
| 32 | B32 | Tên/chức năng chưa xác minh, A-01 | C2 | PC-B32-OPS → ACC-08 Fa0/19 → OPS | BLD-32 |

Máy chủ và Core thuộc Data Center của LIB và được kiểm tra qua TOP-01, SEC-01, WEB-01, ROUTE-01 cùng các phép thử máy nguồn ở bảng trên. Ba máy chủ bổ sung này nằm trong inventory của `topology.md`.

## Kiểm tra trước khi chuyển sang mô phỏng

Đối chiếu 32 mã tòa duy nhất, 36 tên máy, 36 cặp switch/cổng và 36 mã BLD với bảng địa chỉ và checklist. Giữ đúng vị trí bốn máy AUTH-VPK và phạm vi AUTH-A1 đã duyệt. Khi tên thật hoặc vai trò nguồn thay đổi, rà lại chính sách truy cập trước khi sửa bảng cổng, danh sách VLAN cho phép trên uplink và ACL.
