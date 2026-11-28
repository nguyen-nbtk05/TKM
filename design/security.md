# Chính sách truy cập và bảo vệ cổng

Yêu cầu bắt buộc theo mục 1 và tiêu chí điểm liệt mục 5 của [đề bài](../references/TKM.pdf) là giới hạn hệ thống quản trị cho A1 và văn phòng Khoa được cấp quyền. [buildings.md](buildings.md) sở hữu ánh xạ máy/cổng, [vlan-ip.md](vlan-ip.md) sở hữu địa chỉ và VLAN. Các giả định vị trí văn phòng và dịch vụ mô phỏng được duyệt cùng A-01 đến A-05 trong [topology.md](topology.md).

Tài liệu bao phủ REQ-02, phần hạn chế VLAN của REQ-03, truy cập website của REQ-06 và yêu cầu port security. Các phép thử chính là PRO-05/06, SW-02/06, SEC-01/02 và BLD-*.

## Nhóm nguồn và quyền

| Nhóm | Đối tượng và phạm vi | VLAN tham chiếu | HTTP SRV-MGMT | ICMP echo SRV-MGMT | DNS và HTTP hai website |
| --- | --- | --- | --- | --- | --- |
| AUTH-A1 | PC-A1-AUTH đại diện nguồn A1 | QUAN_TRI_TRUY_CAP | Cho phép | Cho phép | Cho phép |
| AUTH-VPK | PC-B03-VPK, PC-B11-VPK, PC-B19-VPK, PC-B27-VPK | QUAN_TRI_TRUY_CAP | Cho phép | Cho phép | Cho phép |
| GV | Các PC có hậu tố GV, gồm máy giảng viên cùng tòa với văn phòng Khoa | GIANG_VIEN | Từ chối | Từ chối | Cho phép |
| SV | PC-LIB-PUBLIC và các PC có hậu tố SV | SINH_VIEN | Từ chối | Từ chối | Cho phép |
| LAB | Các PC có hậu tố LAB | PHONG_MAY | Từ chối | Từ chối | Cho phép |
| OPS | Các PC có hậu tố OPS, đại diện nhóm quản lý/giám sát | GIAM_SAT | Từ chối | Từ chối | Cho phép |

Danh sách được cấp quyền trong phương án gồm đúng năm máy AUTH ở hai dòng đầu. Cổng người dùng của VLAN cấp quyền chỉ được gán cho các máy đó theo `buildings.md`. Khi bổ sung máy A1 hoặc văn phòng Khoa vào mô hình, cập nhật ánh xạ và danh sách nguồn được phép, rồi duyệt thay đổi và chạy lại kiểm thử bảo mật.

SRV-MGMT thuộc mạng MAY_CHU_QUAN_TRI tại Data Center Thư viện. Dịch vụ đích là HTTP/TCP cổng 80, tải trang `index.html` bằng địa chỉ IP với nội dung nhận biết do `vlan-ip.md` quy định. ICMP echo phục vụ kiểm tra bổ trợ của nguồn AUTH. Chính sách từ chối các nguồn còn lại bao phủ toàn bộ IP tới subnet được bảo vệ. Việc xác định nhóm AUTH-VPK dựa trên từng máy/cổng được duyệt.

## Bảo vệ Access và trunk

Mọi cổng PC trong `buildings.md` dùng `switchport mode access`, VLAN theo nhóm nguồn, PortFast và BPDU Guard. Cấu hình port security với maximum 1, sticky MAC và violation `shutdown`. Trước khi học sticky, đối chiếu máy thật với cổng được duyệt. Lưu cấu hình có địa chỉ sticky sau khi kiểm thử để kiểm tra tính bền vững khi mở lại tệp.

Các cổng còn trống trên Access và switch tập trung được shutdown theo inventory. Uplink và thành viên Port-channel hoạt động ở chế độ trunk theo allowed/native list trong `vlan-ip.md`. Đặc biệt, hai uplink trên Access số chẵn loại VLAN cấp quyền và mọi cổng PC của chúng thuộc nhóm bị từ chối quản trị.

Cổng tới SRV-MGMT và SRV-DMZ trên Core dùng access VLAN máy chủ tương ứng, PortFast và BPDU Guard. Liên kết Core–EDGE-01 là cổng routed. Đường switch–switch giữ STP hoạt động với cấu hình uplink đã quy hoạch.

## ACL và hướng áp dụng

Tạo ACL trước khi bật định tuyến tới máy chủ. Thực hiện cấu hình trong một lô có kiểm tra để giữ máy chủ được bảo vệ khi các SVI được đưa lên. Các địa chỉ cụ thể khi cấu hình IOS lấy duy nhất từ bảng địa chỉ trong `vlan-ip.md`.

### ACL CAMPUS-UNAUTH-IN

| Thứ tự | Hành động |
| --- | --- |
| 10 | `deny ip any` tới toàn bộ subnet MAY_CHU_QUAN_TRI |
| 20 | `permit ip any any` cho phần lưu lượng còn lại |

Gắn ACL này theo hướng `in` trên các SVI GIANG_VIEN, SINH_VIEN, PHONG_MAY, GIAM_SAT và DMZ của CORE-01, cùng cổng routed Core nối EDGE-01. Việc xét đích ở đầu vào từng nhóm bảo vệ subnet quản trị kể cả khi máy của nhóm đó dùng địa chỉ nguồn khác với địa chỉ đã cấp. DNS và HTTP tới DMZ/mạng ngoài đi qua dòng cho phép, phản hồi của hai website vẫn được định tuyến bình thường.

### ACL MGMT-SERVER-OUT

| Thứ tự | Hành động |
| --- | --- |
| 10,20,30,40,50 | Năm dòng `permit tcp host <IP từng máy AUTH> host <IP SRV-MGMT> eq 80`, theo thứ tự PC-A1-AUTH, PC-B03-VPK, PC-B11-VPK, PC-B19-VPK, PC-B27-VPK |
| 60,70,80,90,100 | Năm dòng `permit icmp host <IP từng máy AUTH> host <IP SRV-MGMT> echo`, cùng thứ tự |
| 110 | `deny ip any any` |

Gắn ACL này theo hướng `out` trên SVI MAY_CHU_QUAN_TRI của CORE-01. Gói từ máy Campus tới SRV-MGMT được định tuyến ra SVI này, nên phải khớp nguồn, đích và dịch vụ cho phép. Phản hồi từ SRV-MGMT đi vào SVI rồi được định tuyến về nguồn. Cặp ACL cần có đủ danh sách luật và binding đúng hướng trong cấu hình đã đọc lại.

| Đường truy cập | Quyết định dự kiến |
| --- | --- |
| Máy AUTH → SVI người dùng → SVI máy chủ → SRV-MGMT | Khớp dòng permit tương ứng của MGMT-SERVER-OUT |
| Máy GV/SV/LAB/OPS → SVI nhóm → SRV-MGMT | Bị dòng deny của CAMPUS-UNAUTH-IN chặn |
| Nguồn từ DMZ hoặc mạng ngoài → SRV-MGMT | Bị CAMPUS-UNAUTH-IN chặn tại đầu vào Core |
| Máy Campus → DNS/HTTP SRV-DMZ | Được định tuyến và cho phép |
| Máy Campus → HTTP SRV-INTERNET | Được cho phép, dùng default route và tuyến về theo `vlan-ip.md` |

ACL dùng cơ chế lọc IPv4 của simulator. Phạm vi xác thực được mô hình hóa bằng máy/cổng, VLAN, địa chỉ đã cấp và port security. Thiết kế chưa có hạ tầng xác thực người dùng thực tế.

## Bằng chứng cách ly

Mỗi phép thử âm phải đi kèm địa chỉ/cổng/VLAN đúng, gateway hoạt động và kết quả DNS/HTTP thành công của hai website từ chính máy đó. Trước và sau nhóm thử âm, mở lại SRV-MGMT từ một máy AUTH để chứng minh dịch vụ sẵn sàng. Kết quả trình duyệt thử âm phải ghi rõ URL IP của dịch vụ quản trị.

Ghi cấu hình ACL và binding, số hit deny trước/sau nếu IOS cung cấp bộ đếm, hoặc trace PDU thể hiện lý do ACL deny tại Core. Phép thử HTTP thất bại được đối chiếu với quy tắc chặn toàn bộ IP và một lần trace tới đúng máy chủ. Khi lấy trace làm bằng chứng cần ghi giao thức của trace và kết quả HTTP riêng. PRO-06 xác minh cách thu bằng chứng phù hợp trên 3650-24PS.

Đối chiếu cặp PC-B03-VPK và PC-B03-GV trên hai cổng riêng của ACC-01 trong prototype. Khi mô phỏng đầy đủ, kiểm tra tương tự các cặp B11, B19 và B27. Nhờ đó mỗi nhánh Access có nguồn được cấp quyền đều có một phép thử giảng viên thông thường bị chặn trên cùng switch.

## Thử port security và khôi phục

Thủ tục này áp dụng cho PRO-05/SW-06 sau khi thiết kế và ca thử được duyệt. Thiết bị đích là ACC-01 với cổng hiện nối PC-B03-GV, máy thử thay thế là PC-B08-OPS. Tên cổng và địa chỉ gốc lấy theo hai bảng thiết kế tương ứng.

1. Lưu checkpoint phục hồi riêng, xuất trạng thái cổng, sticky MAC và địa chỉ hai PC. Xác nhận MAC đã học ở cổng đích đúng của PC-B03-GV, maximum 1 và violation shutdown.
2. Tạm tháo hai liên kết PC-B03-GV và PC-B08-OPS bằng công cụ hỗ trợ, nối PC-B08-OPS vào cổng PC-B03-GV, giữ cấu hình sticky gốc.
3. Phát lưu lượng từ máy thay thế, đọc port security, violation count và trạng thái err-disabled/secure-shutdown. Ghi kết quả thực tế.
4. Khôi phục hai liên kết và máy gốc về đúng cổng, giữ nguyên địa chỉ gốc. Dùng `shutdown`/`no shutdown` trên cổng đích theo khả năng IOS để phục hồi trạng thái an toàn. Đọc lại sticky MAC và cấu hình.
5. Chạy lại truy cập quản trị cho phép/từ chối từ cặp B03, kết nối nền và hai website từ các máy liên quan. Chỉ lưu checkpoint được xác minh sau khi mạng về đúng trạng thái thiết kế.

Nếu thủ tục gặp lỗi, giữ bằng chứng và dừng việc phụ thuộc, đối chiếu trạng thái thực tế với checkpoint để phục hồi. Kết quả thử enforcement phải được ghi nhận trước khi khôi phục.

## Hồi quy bảo mật

Mọi thay đổi VLAN cấp quyền, cổng người dùng, allowed VLAN, SVI, ACL, tuyến hoặc dịch vụ bảo vệ đều kích hoạt SEC-02 và những phép thử BLD chịu ảnh hưởng. Ghi lại MAC sticky sau thay đổi máy hợp lệ. Kiểm tra đủ năm nguồn AUTH cùng các nhóm GV/SV/LAB/OPS và cặp máy cùng tòa, rồi xác nhận hai website vẫn phục vụ các nguồn tương ứng.
