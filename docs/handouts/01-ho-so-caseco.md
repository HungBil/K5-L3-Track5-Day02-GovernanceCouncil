# Handout 01 · Hồ sơ CaseCo (Ngày 2)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Ngày 1 bạn đã biết CaseCo vận hành một ứng dụng đặt xe và đã vẽ bản đồ vai trò cho từng bảng dữ liệu. Ngày 2 hỏi câu tiếp theo: **khi một quyết định dữ liệu vượt quá một người, ai ký, ở tầng nào?**

## Bộ máy hiện tại

- Khoảng **350 nhân sự**, 4 khối, trong đó có khối Vận hành, khối Tài chính và khối Marketing. Đội **Data Engineering** có 8 người.
- **1 DPO** (người phụ trách bảo vệ dữ liệu cá nhân), thuộc phòng Pháp chế.
- **Văn phòng governance**, 2 người. Trưởng văn phòng làm **chủ tịch hội đồng dữ liệu**.
- **Ban điều hành** kiêm **ban chỉ đạo dữ liệu**, họp mỗi quý.
- Chưa có danh mục tài sản dữ liệu (catalog), chưa có bộ chính sách, chưa có sổ quyết định.

## Bốn tầng ra quyết định (quy chế dự thảo)

| Tầng | Ai ký | Ký những gì | Nhịp |
|---|---|---|---|
| Steward | Steward của bảng dữ liệu | Định nghĩa, quy tắc chất lượng, trong khuôn khổ tiêu chuẩn đã duyệt | Hằng tuần |
| Owner | Chức danh nghiệp vụ giữ bảng | Ai được dùng dữ liệu của mình, cho việc gì | Khi có việc |
| Hội đồng dữ liệu | Chủ tịch hội đồng | Chính sách, chia sẻ ra ngoài, phân xử giữa các owner | 2 tuần một lần |
| Ban chỉ đạo | Tổng giám đốc (CEO) | Ưu tiên, ngân sách, tranh chấp còn lại | Hằng quý |

**Văn phòng governance** soạn chương trình họp, giữ sổ quyết định, theo dõi việc thực hiện. Văn phòng **không phải một tầng ký**.

Chi tiết về bốn tín hiệu leo thang và cách chọn tầng: [handout 04](04-tang-quyet-dinh-va-leo-thang.md).

## Đề xuất MKT-07 (dùng trong Lab)

Người đề xuất: **trưởng khối Marketing**. Mong muốn: duyệt cả hai phần trong phiên hôm nay, triển khai từ 15/12.

**Phần A · dùng trong công ty.** Gửi SMS khuyến mãi cho hành khách đi một tuyến lặp lại (ví dụ từ nhà đến công ty). Dữ liệu: điểm đón, điểm trả, giờ đi, số điện thoại. Mục tiêu: tăng 10% chuyến lặp lại trong quý I/2027.

**Phần B · đưa ra ngoài.** Khách đi sân bay từ 2 lần mỗi tháng: gửi tên, số điện thoại, ngày đón cho một đối tác bảo hiểm du lịch. Đối tác trả 15.000 đồng cho mỗi khách trong danh sách.

## Bảy vai trong phiên hội đồng

Mỗi người chỉ đọc **thẻ vai của mình** trên [trang lab](../lab/lab-ngay-2.html). Tờ này chỉ ghi vai là ai; thông tin riêng của từng vai nằm trên thẻ.

| Vai | Là ai |
|---|---|
| Chủ tịch hội đồng | Trưởng văn phòng governance; điều khiển phiên, giữ thời gian, kết luận |
| Trưởng khối Marketing | Người đề xuất MKT-07 |
| Trưởng khối Vận hành | Owner của bảng dữ liệu chuyến đi |
| Steward dữ liệu chuyến đi | Người hiểu rõ chất lượng và nghĩa của từng trường |
| DPO | Người phụ trách bảo vệ dữ liệu cá nhân, thuộc Pháp chế |
| Trưởng Data Engineering | Custodian; trả lời câu hỏi kỹ thuật |
| Quan sát viên | Không phát biểu; ghi diễn biến bằng [phiếu quan sát](06-phieu-quan-sat.md) |

Nhóm 6 người: chủ tịch kiêm ghi chép. Nhóm thiếu vai DE: giảng viên đóng vai.

Hồ sơ này cố ý **không** ghi mỗi phần nên quyết ở tầng nào và ai ký: đó là việc của nhóm trong phiên.
