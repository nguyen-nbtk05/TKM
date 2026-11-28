# TÀI LIỆU HƯỚNG DẪN

# QUẢN LÝ NHÓM & ĐÁNH GIÁ TIỂU LUẬN THIẾT KẾ HỆ THỐNG MẠNG CAMPUS

# Môn Thiết kế mạng – Trường Đại học Đà Lạt

> Bản trích này gồm các mục 1, 3 và 5 của tài liệu hướng dẫn học phần. Khi đối chiếu yêu cầu hoặc tiêu chí chấm, xem [bản PDF đầy đủ](TKM.pdf).

## 1. TỔNG QUAN ĐỀ BÀI

Mỗi nhóm 4 sinh viên (1 nhóm trưởng + 3 thành viên) thiết kế hệ thống mạng Campus cho Trường Đại học Đà Lạt (DLU), nộp dưới dạng tiểu luận kèm file mô phỏng và thuyết trình. Bài toán chủ yếu nằm trong phạm vi các công nghệ Switching đã học; phần DMZ/Web Server bên dưới là ngoại lệ bắt buộc duy nhất cần thêm Layer 3 (SVI/định tuyến cơ bản) để mô phỏng truy cập ra ngoài.

### Bối cảnh hệ thống

- 32 tòa nhà (phòng chức năng và các Khoa) cần được nhóm vào các Access Switch/tủ mạng theo tòa nhà hoặc cụm tòa nhà gần nhau.
- Hệ thống quản trị đại học (phần mềm quản lý sinh viên, học vụ...) **chỉ được truy cập từ tòa A1 và các văn phòng Khoa** — đây là yêu cầu bắt buộc phải thể hiện bằng VLAN riêng + ACL/giới hạn truy cập ở lớp Access, không phải mọi tòa nhà đều thấy được hệ thống này.
- Data Center đặt tại tòa Thư viện — nơi đặt các Core Switch và server quản trị, phải là điểm hội tụ (aggregation point) của toàn bộ hệ thống.
- Có vùng DMZ đặt Web Server nội bộ, tên miền **dlu.edu.vn** — khác với hệ thống quản trị ở trên, Web Server này **mọi máy trong toàn bộ Campus đều truy cập được**.

### Vùng DMZ và mô phỏng truy cập Internet

- Web Server nội bộ (DMZ) — tên miền **dlu.edu.vn**: đặt trong VLAN DMZ riêng, gắn gần Data Center tại Thư viện. Cấu hình DNS + dịch vụ HTTP trên Server của Packet Tracer sao cho mọi máy ở bất kỳ tòa nhà nào trong Campus gõ dlu.edu.vn đều hiển thị đúng trang với nội dung:
- **“Xin chào DLU - Bạn đang học môn thiết kế mạng”**
- Web Server mô phỏng Internet bên ngoài — tên miền **test.com**: đặt ở một phân đoạn riêng ngoài Campus (ví dụ sau một thiết bị định tuyến biên/Cloud tối thiểu, chỉ dùng cho mục đích định tuyến ra "Internet" giả lập — không cần cấu hình Firewall/WAN đầy đủ). Máy trong Campus truy cập test.com phải hiển thị đúng nội dung:
- **“Xin chào Internet, bạn đã truy cập Internet thành công”**

Vì DMZ và Internet giả lập nằm khác VLAN/subnet với máy người dùng, nhóm cần bật định tuyến giữa VLAN (SVI tại Distribution/Core, như đã nêu ở kiến trúc 3 lớp) và một định tuyến mặc định tối thiểu hướng ra phân đoạn Internet giả lập — đây là phần Layer 3 duy nhất được phép dùng trong đồ án.

#### Kiến trúc bắt buộc: mô hình 3 lớp Access – Distribution – Core

- **Access:** kết nối thiết bị đầu cuối tại từng tòa nhà/phòng chức năng, phân VLAN theo chức năng (quản trị, giảng viên, sinh viên, phòng máy, camera/an ninh...).
- **Distribution:** tổng hợp các Access Switch theo khu vực/cụm tòa nhà, là nơi đặt ranh giới VLAN và routing giữa VLAN (có thể dùng SVI nếu môn học cho phép Layer 3 switch).

- **Core:** xương sống tốc độ cao kết nối các Distribution về Data Center tại Thư viện, yêu cầu dự phòng (redundant links) và băng thông cao.

### Công nghệ bắt buộc thể hiện trong đồ án

| Công nghệ          | Yêu cầu tối thiểu                                                                                                                                                                                      |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VLAN               | Tối thiểu 4–5 VLAN theo chức năng (Quản trị, Giảng viên/Khoa, Sinh viên, Phòng máy/Lab, Quản lý/Camera), đặt tên và đánh subnet rõ ràng                                                                |
| Trunking           | Trunk link giữa Access–Distribution và Distribution–Core, lọc VLAN không cần thiết trên từng trunk                                                                                                     |
| VTP                | Một miền VTP (domain) với Server/Client hợp lý, có mật khẩu domain                                                                                                                                     |
| STP/PVST           | Chạy Rapid-PVST trên toàn bộ các VLAN, chỉ định Root Bridge chủ đích tại lớp Core/Distribution, có cấu hình bảo vệ (PortFast, BPDU Guard trên cổng Access)                                             |
| EtherChannel       | Gộp link vật lý giữa Distribution–Core và giữa 2 Core Switch (nếu có) bằng LACP/PAgP để tăng băng thông và dự phòng                                                                                    |
| Bảo mật lớp Access | Port security cơ bản, cô lập VLAN quản trị khỏi các tòa nhà không phải A1/văn phòng Khoa                                                                                                               |
| DMZ & Web Server   | VLAN DMZ riêng chứa Web Server dlu.edu.vn (toàn Campus truy cập được) + 1 Web Server test.com đại diện Internet bên ngoài, định tuyến tối thiểu giữa VLAN để cả 2 trang hiển thị đúng nội dung yêu cầu |

Sản phẩm nộp của mỗi nhóm gồm: (1) báo cáo tiểu luận (Word/PDF), (2) file mô phỏng Packet Tracer/GNS3 chạy được, (3) slide thuyết trình, (4) các biểu mẫu quản lý nhóm ở các mục bên dưới.


## 3. BẢNG PHÂN CÔNG CÔNG VIỆC VÀ THEO ĐỐI TIẾN ĐỘ

Nhóm trưởng lập bảng này ngay sau khi chia nhóm, gửi kèm file nộp cuối kỳ để giảng viên đối chiếu với kết quả thực tế. Cập nhật cột Trạng thái hàng tuần.

| STT | Nhiệm vụ                                                           | Người phụ trách | Hạn hoàn thành | Trạng thái   | Minh chứng / Sản phẩm  |
|-----|--------------------------------------------------------------------|-----------------|----------------|--------------|------------------------|
| 1   | Phân tích yêu cầu, quy hoạch VLAN/subnet                           |                 |                | Chưa bắt đầu | Sơ đồ địa chỉ IP       |
| 2   | Vẽ sơ đồ 3 lớp Access–Distribution–Core                            |                 |                | Chưa bắt đầu | File sơ đồ             |
| 3   | Cấu hình VLAN, Trunk trên Packet Tracer/GNS3                       |                 |                | Chưa bắt đầu | File .pkt/.pka         |
| 4   | Cấu hình VTP (domain, server/client)                               |                 |                | Chưa bắt đầu | File .pkt/.pka         |
| 5   | Cấu hình STP/Rapid-PVST, PortFast, BPDU Guard                      |                 |                | Chưa bắt đầu | File .pkt/.pka         |
| 6   | Cấu hình EtherChannel (LACP/PAgP)                                  |                 |                | Chưa bắt đầu | File .pkt/.pka         |
| 7   | Cấu hình DMZ: Web Server dlu.edu.vn + Web Server Internet test.com |                 |                | Chưa bắt đầu | File .pkt/.pka         |
| 8   | Kiểm tra, chạy thử toàn bộ hệ thống mô phỏng                       |                 |                | Chưa bắt đầu | Video/ảnh chụp kết quả |
| 9   | Viết báo cáo tiểu luận                                             |                 |                | Chưa bắt đầu | File Word/PDF          |
| 10  | Làm slide thuyết trình                                             |                 |                | Chưa bắt đầu | File slide             |
| 11  | Tổng hợp, rà soát và nộp bài                                       | Nhóm trưởng     |                | Chưa bắt đầu | Toàn bộ file nộp       |

Giảng viên kiểm tra phân công bằng cách đối chiếu cột "Người phụ trách" với Bản tự đánh giá (mục 4) của từng thành viên – nếu lệch nhau đáng kể, yêu cầu nhóm giải trình.

## 5. TIÊU CHÍ ĐÁNH GIÁ KẾT QUẢ TIỂU LUẬN (100 ĐIỂM)

| Tiêu chí                                        | Trọng số | Yêu cầu cụ thể                                                                                                                                                                                                                   |
|-------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Phân tích yêu cầu & thiết kế logic              | 15%      | Xác định đúng số VLAN/tòa nhà, quy hoạch địa chỉ IP hợp lý, sơ đồ 3 lớp Access–Distribution–Core rõ ràng                                                                                                                         |
| Cách ly hệ thống quản trị (A1 + văn phòng Khoa) | 15%      | Thể hiện đúng yêu cầu chỉ A1 và văn phòng Khoa truy cập được hệ thống quản trị — qua VLAN riêng, giới hạn trunk/ACL, không để lọ ra các tòa nhà khác                                                                             |
| Cấu hình VLAN/Trunk/VTP                         | 10%      | VLAN đặt tên, gán đúng cổng; trunk lọc VLAN hợp lý; VTP domain + mật khẩu, chế độ server/client phù hợp                                                                                                                          |
| Cấu hình STP/Rapid-PVST                         | 10%      | Root Bridge chủ đích đặt đúng vị trí, có PortFast/BPDU Guard ở Access, không còn loop                                                                                                                                            |
| Cấu hình EtherChannel                           | 10%      | Gộp link đúng chuẩn LACP/PAgP, kiểm tra port-channel hoạt động                                                                                                                                                                   |
| DMZ & Web Server (dlu.edu.vn + test.com)        | 10%      | Web Server dlu.edu.vn trong DMZ truy cập được từ mọi tòa nhà, hiển thị đúng nội dung "Xin chào DLU..."; Web Server test.com mô phỏng Internet hiển thị đúng nội dung "Xin chào Internet..."; định tuyến tối thiểu hoạt động đúng |
| Data Center tại Thư viện                        | 10%      | Bố trí Core Switch/server hợp lý tại Thư viện, là điểm hội tụ dữ liệu toàn trường                                                                                                                                                |
| Kết quả mô phỏng (Packet Tracer/GNS3)           | 10%      | File chạy được, show lệnh kiểm chứng (VLAN, STP, EtherChannel, ping giữa VLAN, truy cập dlu.edu.vn/test.com)                                                                                                                     |
| Hình thức & trình bày báo cáo                   | 10%      | Đúng cấu trúc báo cáo kỹ thuật ở mục 8, có sơ đồ/bảng địa chỉ IP, trích dẫn cấu hình đặt đúng chỗ, không lỗi chính tả                                                                                                            |

### Điểm liệt

Tiêu chí "Cách ly hệ thống quản trị" là điểm liệt (0 điểm toàn bài) nếu nhóm thiết kế để mọi tòa nhà đều truy cập được hệ thống quản trị, vì đây là yêu cầu cốt lõi của đề bài.
