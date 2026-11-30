# Ca 3 · Facebook và Cambridge Analytica: ai giám sát người quyết định?
**Mục tiêu học tập.** Sau ca này, học viên:

- phân biệt được quyền quyết định về dữ liệu với quyền giám sát quyết định đó;
- đánh giá được rủi ro khi dữ liệu rời công ty qua bên thứ ba, và giới hạn của một lời cam kết trên giấy;
- so sánh được các mô hình vận hành governance và chọn mô hình phù hợp với một tổ chức cụ thể.

### Tình huống mở đầu
Tháng 12/2015. Một mạng xã hội có hơn một tỷ người dùng đọc trên báo rằng một công ty tư vấn chính trị đang dùng dữ liệu hồ sơ của hàng chục triệu người dùng của mình. Dữ liệu đó đi ra từ một ứng dụng trắc nghiệm tính cách, do một nhà nghiên cứu đại học viết, chạy hoàn toàn hợp lệ trên nền tảng. Công ty đang chịu một lệnh của cơ quan quản lý từ năm 2012, có hiệu lực 20 năm, về đúng chủ đề quyền riêng tư.

Giả sử bạn là trưởng nhóm chính sách nền tảng. Bạn có trên bàn ba lựa chọn, và một cuộc họp với ban điều hành chiều nay.

### Bối cảnh: một nền tảng mở cho bên thứ ba
Từ cuối thập niên 2000, Facebook mở nền tảng cho nhà phát triển bên ngoài. Một ứng dụng dùng Facebook Login có thể xin quyền đọc hồ sơ của người dùng, và ở phiên bản giao diện lập trình đầu tiên (Graph API v1), đọc được cả một phần dữ liệu của bạn bè người dùng đó. Khi Facebook siết quyền này, các ứng dụng đã có từ trước được giữ quyền cũ thêm một thời gian (FTC, đơn kiện Kogan và Nix (https://www.ftc.gov/system/files/documents/cases/182_3106_and_182_3107_complaint.pdf)).

Năm 2011, FTC kiện Facebook về tám hành vi lừa dối người dùng liên quan đến quyền riêng tư, trong đó có việc chia sẻ thông tin vượt quá cài đặt mà người dùng đã chọn (FTC (https://www.ftc.gov/sites/default/files/documents/cases/2011/11/111129facebookanal.pdf)). Lệnh cuối cùng năm 2012 yêu cầu Facebook thông báo rõ và xin đồng ý trước khi chia sẻ thông tin vượt quá cài đặt riêng tư, duy trì một chương trình quyền riêng tư toàn diện, và kiểm toán độc lập hai năm một lần trong 20 năm (FTC (https://www.ftc.gov/sites/default/files/documents/cases/2012/08/120810facebookcmbltrs.pdf)).

Lệnh năm 2012 trao trách nhiệm cho công ty. Nó không nói trong công ty ai quyết định một thay đổi về chia sẻ dữ liệu, và ai kiểm tra người quyết định.

### Diễn biến
**Ứng dụng.** Năm 2014, nhà nghiên cứu Aleksandr Kogan của Đại học Cambridge phát hành ứng dụng “thisisyourdigitallife”, tự giới thiệu là một ứng dụng nghiên cứu dành cho nhà tâm lý học. Khoảng 270.000 người tải ứng dụng (Facebook Newsroom (https://about.fb.com/news/2018/03/suspending-cambridge-analytica/)). Theo FTC, ứng dụng lấy dữ liệu hồ sơ của 250.000 đến 270.000 người dùng trực tiếp, và của 50 đến 65 triệu người bạn của họ (FTC (https://www.ftc.gov/system/files/documents/cases/182_3107_kogan_nix_analysis.pdf)). Người dùng được bảo rằng ứng dụng không thu tên hay thông tin định danh, điều FTC sau này kết luận là sai (FTC, 12/2019 (https://www.ftc.gov/news-events/news/press-releases/2019/12/ftc-issues-opinion-order-against-cambridge-analytica-deceiving-consumers-about-collection-facebook)).

**Dữ liệu đi tiếp.** Trong hai năm 2014 và 2015, Cambridge Analytica trả tiền cho nhà nghiên cứu, qua một công ty do ông kiểm soát, để thu và chuyển dữ liệu từ Facebook. Ngoài điểm tính cách, dữ liệu gốc như tên, giới tính, vị trí, ngày sinh và các trang đã thích cũng được chuyển đi, trái với chính sách của Facebook (SEC (https://www.sec.gov/newsroom/press-releases/2019-140)).

**Facebook biết.** Tháng 12/2015, báo The Guardian đưa tin đầu tiên về việc Cambridge Analytica thu dữ liệu này (The Guardian (https://www.theguardian.com/us-news/2015/dec/11/senator-ted-cruz-president-campaign-facebook-user-data)). Cùng tháng, Facebook biết bộ dữ liệu đã được chia sẻ với Cambridge Analytica (TechRepublic (https://www.techrepublic.com/de/article/facebook-data-privacy-scandal-a-cheat-sheet/)). Ứng dụng bị gỡ, và Facebook yêu cầu Kogan cùng những bên đã nhận dữ liệu xác nhận đã hủy. Các bên đều gửi xác nhận (TechCrunch (https://techcrunch.com/2018/03/16/facebook-suspends-cambridge-analytica-the-data-analysis-firm-that-worked-for-the-trump-campaign)).

### Điểm quyết định
Tháng 12/2015. Bạn có ba lựa chọn để trình ban điều hành:

- **Lựa chọn A · Đóng hồ sơ bằng cam kết.** Gỡ ứng dụng, lấy xác nhận đã hủy dữ liệu bằng văn bản, kết thúc. Nhanh, rẻ, không gây chú ý.
- **Lựa chọn B · Kiểm chứng.** Ngoài xác nhận, yêu cầu quyền kiểm tra hoặc kiểm toán tại các bên đã nhận dữ liệu. Tốn kém, có thể bị từ chối, có thể kéo dài nhiều tháng.
- **Lựa chọn C · Công khai.** Kiểm chứng như B, đồng thời thông báo cho người dùng bị ảnh hưởng và cho cơ quan quản lý, và cập nhật mô tả rủi ro gửi cổ đông. Minh bạch nhất, nhưng có thể kéo theo điều tra.

Bạn đề xuất lựa chọn nào? Và ai trong công ty có quyền chọn?

### Phụ lục 1 · Dòng thời gian

| Thời điểm | Sự kiện |
|---|---|
| 11/2011 | FTC kiện Facebook về tám hành vi lừa dối liên quan đến quyền riêng tư |
| 8/2012 | Lệnh cuối cùng của FTC: chương trình quyền riêng tư, kiểm toán hai năm một lần trong 20 năm |
| 2014 | Ứng dụng của Kogan thu dữ liệu người dùng và bạn bè |
| 2014–2015 | Dữ liệu được chuyển cho Cambridge Analytica |
| 12/2015 | The Guardian đưa tin; Facebook gỡ ứng dụng, đòi xác nhận đã hủy |

### Phụ lục 2 · Con số

| Chỉ số | Giá trị |
|---|---|
| Người tải ứng dụng | khoảng 270.000 |
| Người bạn bị lấy dữ liệu (FTC) | 50 đến 65 triệu |
| Ước tính sau này của Facebook | tới 87 triệu |
| Thời hạn lệnh FTC năm 2012 | 20 năm |

### Phụ lục 3 · Bốn mô hình vận hành

| Mô hình | Ai quyết định chia sẻ dữ liệu với bên thứ ba | Điểm yếu cần hỏi |
|---|---|---|
| Tập trung | Một văn phòng trung tâm | Có theo kịp tốc độ sản phẩm không? |
| Phi tập trung | Từng nhóm sản phẩm | Ai nhìn thấy toàn bộ rủi ro? |
| Liên bang | Nhóm sản phẩm quyết định trong khung chung, hội đồng giữ việc vượt khung | Ranh giới khung do ai vẽ? |
| Data mesh | Nhóm miền sở hữu dữ liệu như sản phẩm, có governance tính toán chung | Quy tắc chung có tự kiểm tra được không? |

### Câu hỏi chuẩn bị (cá nhân, trước giờ học)
1. Chọn A, B hoặc C, và viết một đoạn bảo vệ lựa chọn đó trước ban điều hành.
1. Một lời cam kết đã hủy dữ liệu, ký bởi bên nhận, chứng minh được gì và không chứng minh được gì?
1. Ai trong Facebook lẽ ra phải biết về lệnh FTC năm 2012 khi xử lý vụ này? Ai lẽ ra phải biết khi viết báo cáo rủi ro cho cổ đông?

### Câu hỏi thảo luận trên lớp (theo thứ tự)
1. **Bỏ phiếu.** A, B hay C? Mỗi bên một người bảo vệ trong một phút.
1. **Ai được chọn.** Quyết định này có chạm dấu hiệu leo thang nào không: nhiều owner, ra ngoài công ty, rủi ro pháp lý, cần ngân sách? Vậy nó thuộc tầng nào, ai ký?
1. **Giám sát người quyết định.** Nếu người có quyền cao nhất trong công ty chọn A, ai có thể nói không? Thiết kế một cơ chế sao cho có người như vậy.
1. **Bên thứ ba.** Từ ca này, viết ba điều khoản phải có trong mọi hợp đồng chia sẻ dữ liệu với bên ngoài.
1. **Mô hình vận hành.** Dùng Phụ lục 3: mô hình nào giúp phát hiện sớm vụ này nhất? Mô hình nào có nguy cơ bỏ lọt nhất?
1. **CaseCo.** CaseCo đang được một công ty bảo hiểm đề nghị mua danh sách khách hàng. Rút từ ca này hai bài học cho người phải ký quyết định đó.

### Câu hỏi suy nghĩ (cá nhân, sau giờ học)
- Dữ liệu của công ty bạn đang nằm ở những bên thứ ba nào? Bạn có danh sách không? Ai giữ danh sách đó?
- Bạn từng chấp nhận một lời cam kết trên giấy thay cho kiểm chứng chưa? Điều gì khiến bạn chấp nhận?
- Ở tổ chức của bạn, có quyết định nào về dữ liệu mà một người có thể tự quyết, không ai được phép phản đối? Đó là điểm mạnh hay điểm yếu?

---

[← Bộ ca học](../handouts/02-bo-ca-hoc.md) · Nguồn của cả ba ca: [nguon.md](nguon.md)
