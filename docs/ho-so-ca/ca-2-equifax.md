# Ca 2 · Equifax: chính sách 48 giờ và 76 ngày không ai thấy
**Mục tiêu học tập.** Sau ca này, học viên:

- tách được một quy tắc thành bốn tầng: nguyên tắc, chính sách, tiêu chuẩn, quy trình, và chỉ ra tầng nào bị đứt;
- giải thích được vì sao một chính sách đúng vẫn không được thực thi khi không ai nắm được tài sản dữ liệu và không ai có quyền với người thực thi;
- chấm được mức trưởng thành của một năng lực dựa trên bằng chứng, không dựa trên văn bản.

### Tình huống mở đầu
Ngày 7/9/2017, một trong ba công ty thông tin tín dụng lớn nhất nước Mỹ thông báo một sự cố an ninh mạng ảnh hưởng 143 triệu người tiêu dùng. Con số sau đó tăng lên 148 triệu, gần một nửa dân số Mỹ (Hạ viện Mỹ, báo cáo 12/2018 (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). Công ty có một chính sách vá lỗ hổng nghiêm trọng trong 48 giờ. Lỗ hổng bị khai thác đã được công bố từ tháng 3. Cảnh báo đã được gửi đi trong nội bộ.

Giả sử bạn là một thành viên hội đồng quản trị mới được mời vào sau sự cố. Ban điều hành trình lên một kế hoạch: viết lại chính sách bảo mật cho chặt hơn, rút thời hạn vá xuống 24 giờ. Bạn có ký không?

### Bối cảnh: một công ty sống bằng dữ liệu
Equifax thu thập và bán thông tin tín dụng: ai vay bao nhiêu, trả đúng hạn không, đang ở đâu. Từ năm 2005, công ty theo một chiến lược tăng trưởng mạnh bằng mua lại và tích lũy dữ liệu. Báo cáo của Hạ viện cho rằng chiến lược này để lại một môi trường IT phức tạp, dựa trên nhiều hệ thống cũ tự xây, rất khó bảo vệ (Ủy ban Giám sát Hạ viện (https://oversight.house.gov/report/committee-releases-report-revealing-new-information-on-equifax-data-breach)).

Một trong các hệ thống đó là ACIS, cổng trực tuyến để người tiêu dùng khiếu nại thông tin tín dụng, xây từ thập niên 1970 (Hạ viện Mỹ (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). ACIS chạy trên Apache Struts, một bộ khung phần mềm mã nguồn mở rất phổ biến.

Về tổ chức, Equifax có một cấu trúc ít gặp: giám đốc an ninh (CSO) không báo cáo cho giám đốc công nghệ thông tin (CIO), mà báo cáo cho giám đốc pháp chế (Crowell & Moring (https://www.crowell.com/en/insights/client-alerts/lessons-from-the-house-report-on-the-equifax-breach-tRBKUpg6sU8gxxy6uRxaKo)). Đội an ninh soạn ra các quy định bảo mật. Đội IT là người thực hiện. CSO không có quyền trực tiếp với đội IT (Crowell & Moring (https://www.crowell.com/en/insights/client-alerts/lessons-from-the-house-report-on-the-equifax-breach-tRBKUpg6sU8gxxy6uRxaKo)).

### Diễn biến
**Cảnh báo (tháng 3/2017).** Ngày 7/3, lỗ hổng nghiêm trọng của Apache Struts được công bố. Ngày hôm sau, Bộ An ninh Nội địa Mỹ cảnh báo Equifax (SecurityWeek (https://www.securityweek.com/us-house-report-blasts-equifax-over-poor-security-leading-massive-2017-breach)). Ngày 9/3, một email nội bộ yêu cầu vá được gửi đến hơn 400 người. Equifax đã ra lệnh vá, nhưng không bảo đảm những người chịu trách nhiệm thực sự làm, và ACIS vẫn chưa được vá (báo cáo Hạ viện (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). Báo cáo của Hạ viện ghi nhận công ty phức tạp đến mức không xác định được hệ thống nào cần vá (Crowell & Moring (https://www.crowell.com/en/insights/client-alerts/lessons-from-the-house-report-on-the-equifax-breach-tRBKUpg6sU8gxxy6uRxaKo)).

**Xâm nhập (13/5 đến 30/7/2017).** Kẻ tấn công vào qua ACIS. Trong hệ thống, chúng tìm thấy một tệp chứa thông tin đăng nhập quản trị lưu dạng văn bản thường, và dùng nó để đi tiếp vào mạng (báo cáo Hạ viện (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). Theo báo cáo Hạ viện, chúng truy cập 48 cơ sở dữ liệu không liên quan, gửi khoảng 9.000 truy vấn và tìm thấy thông tin cá nhân chưa mã hóa 265 lần (Sectigo, trích báo cáo Hạ viện (https://www.sectigo.com/blog/equifax-data-breach-revealed-to-be-due-to-unknown-certificate-expiration)). Cuộc tấn công kéo dài 76 ngày.

**Không ai thấy.** Equifax có một thiết bị giám sát lưu lượng mạng của ACIS. Thiết bị này đã không hoạt động 19 tháng vì một chứng chỉ bảo mật hết hạn. Khi chứng chỉ được cập nhật ngày 29/7/2017, công ty lập tức thấy lưu lượng đáng ngờ (Hạ viện Mỹ (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). Đó không phải chứng chỉ duy nhất: công ty đã để hơn 300 chứng chỉ hết hạn, trong đó có 79 chứng chỉ dùng để giám sát các tên miền quan trọng (Ủy ban Giám sát Hạ viện (https://oversight.house.gov/report/committee-releases-report-revealing-new-information-on-equifax-data-breach)).

**Báo lên và công bố.** Ngày 31/7, CIO báo cho CEO về sự cố (Hạ viện Mỹ (https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)). Ngày 7/9, công ty công bố ra công chúng.

### Điểm quyết định
Tháng 9/2017. Hội đồng quản trị phải trả lời ba câu hỏi trước khi duyệt bất kỳ kế hoạch nào:

1. Vì sao một chính sách 48 giờ, có cảnh báo, có email gửi 400 người, vẫn không dẫn đến một bản vá?
1. Rút thời hạn xuống 24 giờ thì thay đổi được gì, nếu những thứ khác giữ nguyên?
1. Nên thay đổi gì trước: văn bản, danh mục tài sản, hay cấu trúc ai báo cáo cho ai?

### Phụ lục 1 · Dòng thời gian

| Thời điểm | Sự kiện |
|---|---|
| Khoảng đầu 2016 | Chứng chỉ của thiết bị giám sát ACIS hết hạn; thiết bị ngừng giải mã lưu lượng |
| 7/3/2017 | Lỗ hổng Apache Struts được công bố |
| 8/3/2017 | Bộ An ninh Nội địa cảnh báo Equifax |
| 9/3/2017 | Email nội bộ yêu cầu vá gửi hơn 400 người |
| 13/5/2017 | Kẻ tấn công vào qua ACIS |
| 29/7/2017 | Cập nhật chứng chỉ, phát hiện lưu lượng đáng ngờ |
| 31/7/2017 | CIO báo cáo CEO |
| 7/9/2017 | Công bố: 143 triệu người, sau tăng lên 148 triệu |

### Phụ lục 2 · Bốn tầng của một quy tắc

| Tầng | Ở Equifax có gì | Câu hỏi cho học viên |
|---|---|---|
| Nguyên tắc | Dữ liệu tín dụng phải được bảo vệ | Ai sở hữu nguyên tắc này? |
| Chính sách | Vá lỗ hổng nghiêm trọng trong 48 giờ | Ai ký, ai kiểm tra? |
| Tiêu chuẩn | Danh mục tài sản, chứng chỉ còn hạn, mật khẩu không lưu dạng thường | Có tồn tại không? Có đủ không? |
| Quy trình | Email gửi 400 người | Ai xác nhận đã vá xong? |

### Phụ lục 3 · Cấu trúc báo cáo (theo báo cáo Hạ viện)

| Vai trò | Báo cáo cho | Làm gì |
|---|---|---|
| CSO và đội an ninh | Giám đốc pháp chế, không phải CIO hay CEO | Soạn quy định bảo mật |
| CIO và đội IT | Tuyến riêng, không qua CSO | Vận hành và vá hệ thống; báo sự cố lên CEO ngày 31/7 |

### Câu hỏi chuẩn bị (cá nhân, trước giờ học)
1. Vẽ lại đường đi của lệnh vá từ ngày 8/3: ai nhận, ai chuyển, ai phải làm, ai phải xác nhận. Đường đi đứt ở đâu?
1. Thiết bị giám sát đã tắt 19 tháng. Theo bạn, trong 19 tháng đó, có ai được giao nhiệm vụ biết điều này không? Bằng chứng nào cho câu trả lời của bạn?
1. Chấm năng lực "quản lý bản vá" của Equifax đầu năm 2017 trên thang 1 đến 5. Bằng chứng nào bạn dùng, và bằng chứng nào bạn cần mà không có?

### Câu hỏi thảo luận trên lớp (theo thứ tự)
1. **Bỏ phiếu mở màn.** Bạn có ký kế hoạch "rút thời hạn vá xuống 24 giờ" không? Giơ tay, rồi mỗi bên nói một lý do.
1. **Bốn tầng.** Dùng Phụ lục 2: tầng nào có, tầng nào thiếu, tầng nào có trên giấy mà không có người giữ?
1. **Danh mục tài sản.** Chính sách vá chỉ có nghĩa khi biết mình có những hệ thống nào. Ai nên là owner của danh mục tài sản dữ liệu? Đội an ninh, đội IT hay từng khối nghiệp vụ?
1. **Cấu trúc.** Người soạn quy tắc không có quyền với người thực thi. Đề xuất một cấu trúc khác, và nói rõ đánh đổi của nó.
1. **Trưởng thành.** Một công ty có chính sách đầy đủ nhưng không có bằng chứng thực thi thì ở mức mấy? Vì sao chấm theo văn bản là nguy hiểm?
1. **CaseCo.** Quy trình xóa dữ liệu theo yêu cầu khách hàng của CaseCo có chính sách 30 ngày. Thiết kế hai bằng chứng cho thấy chính sách đó thực sự chạy, và chỉ ra ai đọc chúng.

### Câu hỏi suy nghĩ (cá nhân, sau giờ học)
- Ở nơi bạn làm, có "thiết bị giám sát đã tắt" nào không: một dashboard không ai mở, một cảnh báo luôn bị bỏ qua, một báo cáo không ai đọc? Làm sao bạn biết?
- Khi một sự cố xảy ra, người ta thường tìm một cá nhân để quy trách nhiệm. Trong ca này, việc đó giúp gì và che đi điều gì?
- Nếu chỉ được sửa một thứ ở Equifax đầu năm 2017, bạn sửa gì? Viết lý do trong ba câu.

---

[← Bộ ca học](../handouts/02-bo-ca-hoc.md) · Nguồn của cả ba ca: [nguon.md](nguon.md)
