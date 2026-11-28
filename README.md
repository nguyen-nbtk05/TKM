# Mạng Campus Đại học Đà Lạt

[Tệp mô phỏng chính](packet-tracer/campus-dlu.pkt) mở bằng Cisco Packet Tracer 9.0.1.0858. Mô hình có 36 PC đại diện cho 32 tòa, ba lớp Access–Distribution–Core, Data Center tại Thư viện, DMZ riêng và một mạng Internet giả lập. [Ảnh Campus](verification/screenshots/campus-dlu.png)

## Đọc và triển khai theo thứ tự

1. Đọc mục 1, 3 và 5 của [đề bài](references/TKM.pdf) và xem [kế hoạch triển khai](PLAN.md).
2. Dựng thiết bị và nối cáp theo [sơ đồ topo](design/topology.md) và [bảng tòa, máy, cổng](design/buildings.md). Dùng [quy hoạch VLAN/IP](design/vlan-ip.md) và [chính sách cách ly quản trị](design/security.md) khi cấu hình.
3. Đi theo [hướng dẫn cấu hình](packet-tracer/configs/README.md) từ VTP, trunk, LACP và Rapid-PVST đến SVI, ACL, định tuyến tĩnh, DNS và HTTP.
4. Chạy [checklist nghiệm thu](verification/checklist.md). Checklist ghi kết quả theo từng yêu cầu, minh chứng cho cả 36 PC và SHA-256 của tệp chính.

## Mở mô phỏng để trình diễn

Mở [campus-dlu.pkt](packet-tracer/campus-dlu.pkt) và chờ các liên kết hội tụ. Từ PC-A1-AUTH, mở trang quản trị tại `http://10.24.70.10/index.html`, rồi đối chiếu với PC-B03-GV bị chặn và PC-B03-VPK được phép. Cả ba máy mở được `dlu.edu.vn` và `test.com` trong mô phỏng. Dùng bản sao của tệp chính cho các ca thử ngắt đường hoặc đổi thiết bị ở cổng đã học MAC.

## Minh chứng và hồ sơ nộp

- [CLI chuyển mạch](verification/cli/campus-switching.txt), [định tuyến và ping](verification/cli/campus-routing.txt), [cách ly quản trị](verification/cli/management-access.txt) và [ảnh demo](verification/screenshots/) phục vụ chương triển khai, đánh giá và demo dự phòng. Dùng [bộ cấu hình theo thiết bị](packet-tracer/configs/README.md) cho phụ lục cấu hình. Checklist dẫn tới các ca kiểm thử chi tiết.
- Thư mục `submission/` hiện trống. Đặt báo cáo Word/PDF, slide và bảng phân công, bảng tự đánh giá đã được các thành viên xác nhận vào đây khi hoàn tất theo mục 3, 4, 6 và 8 của đề bài. Lấy tệp mô phỏng từ [campus-dlu.pkt](packet-tracer/campus-dlu.pkt).
