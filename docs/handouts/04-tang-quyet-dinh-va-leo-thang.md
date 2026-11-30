# Handout 04 · Tầng quyết định, leo thang và tầng quy tắc

Tờ này gom sáu bài học lý thuyết của Ngày 2 và các bài kiểm tra nhanh đi kèm. Kiểm tra nhanh **không chấm điểm** và **không in lời giải**: giảng viên chữa trên lớp.

## 1 · Bốn tầng, mỗi tầng một người ký

| Tầng | Ai ký | Ký những gì | Nhịp |
|---|---|---|---|
| Steward | Steward của bảng dữ liệu | Định nghĩa, quy tắc chất lượng, trong khuôn khổ tiêu chuẩn đã duyệt | Hằng tuần |
| Owner | Một chức danh nghiệp vụ | Ai được dùng dữ liệu, cho việc gì | Khi có việc |
| Hội đồng dữ liệu | Chủ tịch hội đồng | Chính sách, chia sẻ ra ngoài, phân xử giữa các owner | 2 tuần một lần |
| Ban chỉ đạo | Tổng giám đốc (CEO) | Ưu tiên, ngân sách, tranh chấp còn lại | Hằng quý |

## 2 · Bốn tín hiệu leo thang

Một quyết định được đưa lên tầng trên khi có ít nhất một tín hiệu:

1. **Chạm hơn một owner.**
2. **Dữ liệu rời công ty.**
3. **Rủi ro pháp lý** (ví dụ theo Luật 91/2025, xem [handout 08](08-trich-luat-91-2025.md)).
4. **Cần ngân sách hoặc đổi ưu tiên.**

Không có tín hiệu nào thì **tầng dưới quyết và ghi sổ**. Đưa lên cao khi không cần cũng là một lỗi: tầng trên nghẽn, còn tầng dưới không bao giờ học cách quyết.

## 3 · Văn phòng governance và hội đồng

- Văn phòng governance **soạn chương trình họp, giữ sổ quyết định, theo dõi thực hiện**. Nó không phải một tầng ký. Nếu văn phòng tự ký, công ty đã trượt sang mô hình tập trung.
- **"Hội đồng" không phải A.** Một cuộc họp không ký và không chịu trách nhiệm được. Chủ tịch hội đồng ký; thành viên là C.

### Thảo luận nhóm (ca Uber)

Mỗi nhóm điền bảng trắng ba cột **Quyết định gì · Ai ký · Bằng chứng nào** cho tình huống của mình ở CaseCo:

| Nhóm | Tình huống |
|---|---|
| 1 và 4 | Một nhà báo hỏi: nhân viên CaseCo có xem được chuyến đi của khách không? |
| 2 và 5 | CaseCo cần quy tắc ai ở chăm sóc khách hàng được xem chuyến đi, khi nào |
| 3 và 6 | Data Engineering xin tắt hệ thống giám sát truy cập trong 6 tháng để giảm chi phí |

### Kiểm tra nhanh 1 · Sáu thẻ

Xếp mỗi thẻ vào một tầng và ghi người ký. Nếu thấy không cần quyết định mới, nói vì sao.

1. Quy tắc: giá cước phải lớn hơn hoặc bằng 0.
2. Định nghĩa lại "chuyến hoàn thành"; chỉ khối Vận hành dùng định nghĩa này.
3. Một định nghĩa "doanh thu" chung cho khối Tài chính và khối Marketing.
4. Một hãng bảo hiểm xin dữ liệu chuyến đi kèm tên và số điện thoại khách.
5. Mua công cụ catalog, 2 tỷ đồng mỗi năm.
6. Xóa log ứng dụng quá 24 tháng, theo lịch lưu trữ đã được duyệt.

## 4 · Bốn tầng quy tắc

| Tầng quy tắc | Trả lời câu hỏi | Ai duyệt |
|---|---|---|
| Nguyên tắc | Vì sao | Ban chỉ đạo |
| Chính sách | Điều gì phải đúng, ai chịu trách nhiệm | Hội đồng soạn, ban chỉ đạo ban hành |
| Tiêu chuẩn | Cụ thể, đo được | Hội đồng |
| Quy trình | Các bước, ai làm, trong bao lâu | Owner hoặc văn phòng governance |

### Thảo luận nhóm (ca Equifax)

- Chấm chiều "chính sách và tiêu chuẩn" của Equifax trên thang 1–5 ở mục 5. Bằng chứng nào cho điểm đó?
- Biến email yêu cầu vá gửi hơn 400 người thành **một quy trình** có người ký và chỉ số.
- Nhân viên IT bị đổ lỗi là R hay A?

### Kiểm tra nhanh 2 · Tám câu

Mỗi câu thuộc một tầng quy tắc. Ghi tầng và lý do một dòng.

1. Ngày giờ lưu theo múi giờ UTC+7, định dạng ISO 8601.
2. Khi khách yêu cầu xóa dữ liệu: chăm sóc khách hàng ghi ticket trong 1 ngày; Data Engineering xóa trong 5 ngày; steward kiểm tra và đóng ticket.
3. Dữ liệu là tài sản chung của công ty, không thuộc riêng khối nào.
4. Mỗi bảng dữ liệu dùng chung phải có một owner là chức danh nghiệp vụ, chịu trách nhiệm về quyền truy cập.
5. Tỷ lệ bản ghi chuyến đi thiếu điểm đón không vượt quá 0,5% mỗi ngày.
6. Chúng tôi chỉ dùng dữ liệu hành khách theo cách hành khách có thể đoán trước.
7. Khi có bảng mới: Data Engineering tạo mục trong catalog; steward viết định nghĩa trong 3 ngày; owner phê duyệt.
8. Dữ liệu cá nhân chỉ được giữ trong thời hạn ghi ở lịch lưu trữ đã ban hành; trưởng mỗi khối chịu trách nhiệm việc tuân thủ trong khối mình.

## 5 · Mức trưởng thành

| Mức | Tên | Dấu hiệu |
|---|---|---|
| 1 | Tự phát | Làm theo người, không có văn bản hay người giữ |
| 2 | Lặp lại được | Có người giữ và cách làm lặp lại được, chưa thống nhất toàn công ty |
| 3 | Đã định nghĩa | Viết ra, ban hành, áp dụng chung |
| 4 | Được đo | Có chỉ số, có người đọc định kỳ |
| 5 | Cải tiến | Chỉ số dẫn tới thay đổi, có vòng lặp |

Thang tham chiếu: DMBOK2 (0–5), CMMI DMM (1–5), DCAM (1–6). Quy tắc của lớp: **mọi điểm trên 1 phải trả lời được "cho tôi xem"**. Có văn bản chưa chắc đã trên 1.

Đọc thêm: BIS (28/11/2023) báo cáo chỉ 2 trong 31 ngân hàng quan trọng toàn cầu tuân thủ đầy đủ BCBS 239, khoảng 10 năm sau khi bộ nguyên tắc ra đời.

## 6 · Mô hình vận hành

| Mô hình | Ý chính | Rủi ro thường gặp |
|---|---|---|
| Tập trung | Một đội trung tâm quyết mọi thứ | Nghẽn cổ chai; đội trung tâm thành owner thay nghiệp vụ |
| Phi tập trung | Mỗi khối tự quyết | Mỗi khối một định nghĩa "doanh thu" |
| Liên bang | Trung tâm đặt chính sách, tiêu chuẩn, công cụ; owner và steward ngồi ở khối | Ranh giới giữa trung tâm và khối phải viết ra |
| Data mesh | Sở hữu theo miền, dữ liệu như sản phẩm, nền tảng tự phục vụ, governance liên bang tính toán được (Dehghani, 2020) | Tốn kém; làm khi các khối chưa sẵn sàng thì thành phi tập trung |

Ở mọi mô hình, owner là **một chức danh nghiệp vụ**. Nhóm chọn mô hình cho CaseCo trong bài về nhà ([handout 07](07-tu-cham-capstone.md)) và phải nêu lý do từ hồ sơ.

### Thảo luận nhóm (ca Facebook)

- Với các lựa chọn A, B, C trong ca: nhóm chọn gì, ai ký?
- CEO có nên chủ trì hội đồng dữ liệu không?
- Một ủy ban giám sát có ký thay một người có tên được không?
- Hợp đồng chia sẻ dữ liệu với bên thứ ba cần những điều khoản gì, ai ký?
