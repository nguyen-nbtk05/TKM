# Kế hoạch triển khai mạng Campus DLU

Phạm vi gồm thiết kế mạng Campus, dựng mô phỏng trên Cisco Packet Tracer, cấu hình và nghiệm thu kỹ thuật. [Đề bài](references/TKM.pdf) quy định yêu cầu và tiêu chí chấm. [AGENTS.md](AGENTS.md) quy định cách triển khai và kiểm chứng. Báo cáo, slide và biểu mẫu nhóm thực hiện theo mục 3, 4, 6 và 8 của đề bài.

## Luồng triển khai

| Bước | Phạm vi và phụ thuộc | Đầu ra và điều kiện hoàn thành | Trạng thái |
| --- | --- | --- | --- |
| Phân tích đề bài và chốt thiết kế | Đối chiếu mục 1 và 5. Lập ánh xạ 32 tòa, chọn topo ba lớp, phân VLAN/IP và xác định nguồn được truy cập quản trị | Bốn tài liệu thiết kế thống nhất và các giả định được duyệt. DES-01–03 đạt | COMPLETE |
| Dựng prototype rồi triển khai Campus | Dùng thiết kế đã duyệt để thử mô hình nhỏ. Sau PRO-01–09, dựng đủ các nhánh Access, dự phòng và Data Center theo bảng cổng | Prototype mở lại được và đã kiểm chứng cách ly, chuyển mạch và hai website. Topo Campus khớp ánh xạ tòa, thiết bị và liên kết | COMPLETE |
| Cấu hình chuyển mạch | Dùng topo đã đối chiếu. Cấu hình VTP, VLAN, trunk, LACP, Rapid-PVST và bảo vệ cổng | SW-01–06 đạt, có bản lưu chuyển mạch và minh chứng đọc lại cấu hình | COMPLETE |
| Cấu hình cách ly, định tuyến và dịch vụ | Dùng VLAN, trunk và cổng đã kiểm tra. Gắn ACL trước khi kích hoạt đường tới máy chủ quản trị. Cấu hình routing tối thiểu và các máy chủ | SEC-01, ROUTE-01/02 và WEB-01 đạt. Dịch vụ quản trị đúng quyền và hai website hiển thị đúng câu của đề bài | COMPLETE |
| Lưu, mở lại và nghiệm thu | Chạy checklist toàn Campus trên bản lưu, gồm đủ đường BLD và thử dự phòng trên bản sao | PERSIST-01 và ACCEPT-01 có minh chứng, SHA-256 khớp tệp nộp | COMPLETE |

[Hướng dẫn cấu hình](packet-tracer/configs/README.md) cho biết thứ tự áp dụng và tệp cấu hình của từng thiết bị. [Checklist nghiệm thu](verification/checklist.md) ghi quan sát và kết quả theo mã thử. Dùng trạng thái `NOT_STARTED`, `IN_PROGRESS`, `BLOCKED` hoặc `COMPLETE` cho các bước trong kế hoạch. Khi thay đổi tệp nộp, chạy lại các phép thử chịu ảnh hưởng và ghi SHA-256 mới.

## Yêu cầu kỹ thuật và tiêu chí chấm

Các trọng số dưới đây lấy từ mục 5. Phần kỹ thuật chiếm 90% bảng điểm tiểu luận. Mục 5 dành 10% cho hình thức và trình bày báo cáo, còn mục 6 quy định thang điểm thuyết trình. Port security, dự phòng đường trục và giới hạn định tuyến cũng phải thể hiện theo mục 1.

| Mã | Yêu cầu kỹ thuật | Trọng số mục 5 | Bằng chứng |
| --- | --- | ---: | --- |
| REQ-01 | 32 tòa, phân VLAN/subnet và kiến trúc Access–Distribution–Core | 15% | Bảng tòa, sơ đồ logic, quy hoạch IP và TOP-01 |
| REQ-02 | Chỉ A1 và văn phòng Khoa được cấp quyền truy cập hệ thống quản trị | 15% | VLAN riêng, giới hạn trunk, ACL và SEC-01/02 |
| REQ-03 | VLAN đúng tên/cổng, trunk lọc VLAN, VTP có domain, mật khẩu và vai trò Server/Client | 10% | SW-01–03 và bằng chứng VTP Client học VLAN |
| REQ-04 | Rapid-PVST, root có chủ đích, PortFast và BPDU Guard | 10% | SW-04 và RES-02 |
| REQ-05 | EtherChannel chuẩn LACP/PAgP giữa Distribution–Core và giữa hai Core nếu có | 10% | SW-05 và RES-01 |
| REQ-06 | DMZ, Internet giả lập, DNS/HTTP đúng nội dung, SVI và định tuyến tối thiểu | 10% | ROUTE-01, WEB-01 và kiểm thử từng máy BLD |
| REQ-07 | Core và máy chủ quản trị tại Data Center Thư viện, backbone dự phòng | 10% | TOP-01 và RES-01/02 |
| REQ-08 | Tệp mô phỏng mở và chạy, có lệnh kiểm chứng, ping liên VLAN và kết quả website | 10% | ROUTE-02, BLD, PERSIST-01 và ACCEPT-01 |

REQ-02 là điều kiện điểm liệt. Kiểm tra dịch vụ quản trị bằng máy có quyền và máy bị chặn khi cả hai có kết nối Campus hoạt động. Ghi bằng chứng ACL và làm lại phép thử sau khi thay VLAN, trunk, ACL, routing hoặc dịch vụ liên quan.

## Thiết kế đã duyệt

Ngày 24/11/2026, người dùng duyệt bộ thiết kế và các giả định A-01–A-05. Chi phí STP mặc định trên uplink và cách ghi nhận đối tượng phụ trợ của Packet Tracer được xác nhận trong quá trình thử prototype. Ngày 25/11/2026, người dùng duyệt tiêu chí cổng chặn STP có thể nằm ở một trong hai đầu của cùng liên kết dự phòng. [Sơ đồ và giả định](design/topology.md) · [Kết quả rà thiết kế](verification/cli/design-review.txt)

Mã B03–B32, vị trí của bốn văn phòng Khoa và cách chia cụm là ánh xạ logic đã duyệt. Tên, chức năng và vị trí thực địa của các tòa này vẫn cần dữ liệu khảo sát. Một Core làm gateway trong mô phỏng, dự phòng được nghiệm thu ở cấp liên kết.

## Các bản lưu phục hồi

| Bản lưu | Nội dung và minh chứng |
| --- | --- |
| [campus-prototype.pkt](packet-tracer/checkpoints/campus-prototype.pkt) | Mô hình mẫu đã mở lại và đạt PRO-01–09. [Minh chứng](verification/cli/prototype-reopen.txt) |
| [campus-backbone.pkt](packet-tracer/checkpoints/campus-backbone.pkt) | Topo Campus trước khi kích hoạt đồng loạt các cổng PC mở rộng. [Minh chứng](verification/cli/backbone-inventory.txt) |
| [campus-switching.pkt](packet-tracer/checkpoints/campus-switching.pkt) | Chuyển mạch toàn Campus đã lưu và đọc lại. [Minh chứng](verification/cli/switching-checkpoint-reopen.txt) |
| [campus-dlu.pkt](packet-tracer/campus-dlu.pkt) | Tệp nộp có cấu hình đầy đủ và dịch vụ. [Kết quả và SHA-256](verification/checklist.md#ngữ-cảnh-minh-chứng) |

Trước khi thử sự cố hoặc sửa cấu hình, tạo bản sao phục hồi và xác nhận đúng dự án bằng MCP. Sau mỗi lô thay đổi, đọc lại trạng thái thiết bị và ghi kết quả kiểm thử. Chỉ cập nhật bản nộp khi checklist bắt buộc đạt trên tệp đã mở lại.
