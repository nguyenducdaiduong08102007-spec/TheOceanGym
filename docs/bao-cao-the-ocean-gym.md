# BÁO CÁO ĐỒ ÁN

## THIẾT KẾ VÀ XÂY DỰNG WEBSITE THE OCEAN GYM

**Trường:** [Tên trường]  
**Khoa/Bộ môn:** [Tên khoa/bộ môn]  
**Học phần:** [Tên học phần]  
**Giảng viên hướng dẫn:** [Họ và tên giảng viên]  
**Sinh viên thực hiện:** [Họ và tên sinh viên]  
**Mã số sinh viên:** [Mã số sinh viên]  
**Lớp:** [Tên lớp]  
**Thời gian thực hiện:** [Tháng/năm]

---

## LỜI CAM ĐOAN

Tôi cam đoan báo cáo này trình bày quá trình khảo sát, thiết kế và xây dựng website The Ocean Gym trong phạm vi đồ án. Các mô tả về hệ thống được đối chiếu với mã nguồn dự án tại thời điểm hoàn thiện tài liệu. Các đoạn mã được trích dẫn nhằm minh họa, không thay thế toàn bộ mã nguồn. Tài liệu tham khảo được liệt kê ở cuối báo cáo.

Các kết quả kiểm thử chỉ được ghi nhận khi có minh chứng tương ứng. Báo cáo không xem chức năng có trong mã nguồn là chức năng đã được nghiệm thu nếu chưa chạy kiểm thử trên môi trường phù hợp. Những thông tin cá nhân, thông tin đăng nhập và khóa dịch vụ không được đưa vào báo cáo.

**Sinh viên thực hiện**  
[Họ và tên]

## LỜI CẢM ƠN

Em xin cảm ơn giảng viên hướng dẫn đã định hướng yêu cầu, góp ý về phạm vi và hỗ trợ em trong quá trình thực hiện đồ án. Em cũng xin cảm ơn các thầy cô trong khoa/bộ môn đã trang bị kiến thức nền tảng về thiết kế giao diện, phát triển ứng dụng web và tổ chức mã nguồn.

Do giới hạn về thời gian, kinh nghiệm và điều kiện kiểm thử, sản phẩm vẫn còn những điểm cần hoàn thiện. Em mong nhận được góp ý để cải thiện cả chất lượng kỹ thuật lẫn trải nghiệm sử dụng của website.

## TÓM TẮT

Đề tài xây dựng website giới thiệu và hỗ trợ một số hoạt động vận hành của The Ocean Gym, mô hình phòng tập cá nhân được định vị tại khu vực Thủ Đức. Hệ thống hướng đến nhiều nhóm sử dụng: khách truy cập cần tìm hiểu dịch vụ; hội viên cần xem hoặc đặt lịch; huấn luyện viên cần theo dõi các hoạt động liên quan; và quản trị viên cần tiếp nhận đăng ký, xử lý dữ liệu vận hành.

Trang giới thiệu trình bày không gian tập luyện, tám lộ trình, đội ngũ huấn luyện viên, cộng đồng, đánh giá và bảng giá. Người quan tâm có thể gửi yêu cầu trải nghiệm hoặc làm khảo sát để nhận gợi ý chương trình. Giao diện còn có các luồng đăng nhập, đặt lịch, hồ sơ hội viên/huấn luyện viên và trao đổi tin nhắn. Khu vực quản trị cung cấp thống kê đăng ký, doanh thu, quản lý yêu cầu, tài khoản, hồ sơ ứng tuyển và hội thoại.

Mã nguồn giao diện sử dụng HTML, CSS và JavaScript thuần; các trang nằm trong `html`, logic phía trình duyệt trong `js`, kiểu giao diện trong `css`. Tệp Tailwind CSS đã được biên dịch sẵn. Dự án có hai cấu hình backend riêng biệt, không nên nhầm lẫn: Netlify Functions kết nối Supabase/PostgreSQL dành cho triển khai cloud; `server.ps1` là máy chủ cục bộ đơn giản, chỉ phục vụ trang tĩnh cùng API đăng ký và quản trị cơ bản, lưu đăng ký/doanh thu vào tệp JSON cục bộ. Hai cấu hình không cung cấp cùng một tập chức năng.

Đề tài tập trung mô tả kiến trúc, thiết kế UX/UI, các luồng dữ liệu, cấu trúc mã nguồn và phương án triển khai. Báo cáo có minh họa giao diện được chụp từ mã nguồn ở hai kích thước màn hình, ảnh không gian phòng tập, sơ đồ và trích đoạn code. Việc kiểm thử API cloud, cơ sở dữ liệu production, hiệu năng và tương thích nhiều trình duyệt cần được thực hiện riêng trước khi nghiệm thu.

**Từ khóa:** website phòng tập, HTML, CSS, JavaScript, responsive design, Netlify Functions, Supabase, PostgreSQL.

## ABSTRACT

This project designs and implements a website for The Ocean Gym, a private-gym concept in Thu Duc. The website combines public-facing service information with selected operational workflows for visitors, members, coaches, and administrators. Its user interface is built with HTML, CSS, and vanilla JavaScript. The repository contains a Netlify Functions backend connected to Supabase/PostgreSQL for cloud deployment and a separate PowerShell server for limited local use. These deployment modes have different capabilities and data stores. This report documents the requirements, interface, architecture, data model, source-code organization, deployment options, and test evidence. It also distinguishes implemented code from functionality that still requires end-to-end verification.

**Keywords:** gym website, user interface, responsive design, serverless API, Supabase, PostgreSQL.

## MỤC LỤC

1. Chương 1 — Giới thiệu đề tài và phân tích yêu cầu  
2. Chương 2 — Cơ sở lý thuyết, khảo sát giải pháp và định hướng thiết kế  
3. Chương 3 — Thiết kế và triển khai website  
4. Chương 4 — Kiểm thử, tối ưu hóa và triển khai  
5. Chương 5 — Kết luận, hạn chế và hướng phát triển  
6. Tài liệu tham khảo  
7. Phụ lục mã nguồn và minh chứng

> **Ghi chú về số liệu:** các ảnh desktop/mobile trong báo cáo được chụp bằng Microsoft Edge ở kích thước khung nhìn 1440 × 1000 và 390 × 844 tại thời điểm 02/11/2026. Đây là ảnh giao diện chạy từ mã nguồn cục bộ, không phải kết quả kiểm thử backend production. Ảnh mobile cho thấy một số nội dung vượt chiều rộng khung nhìn; hạn chế này được ghi nhận trong Chương 4 thay vì trình bày như một kết quả responsive đạt yêu cầu.

# CHƯƠNG 1. GIỚI THIỆU ĐỀ TÀI VÀ PHÂN TÍCH YÊU CẦU

## 1.1. Giới thiệu chung

### 1.1.1. Bối cảnh

Website là một trong những điểm chạm đầu tiên giữa một đơn vị dịch vụ và khách hàng. Với phòng tập thể hình, người quan tâm thường cần trả lời một số câu hỏi trước khi đăng ký: loại hình tập luyện là gì, địa điểm và không gian ra sao, chương trình có phù hợp mục tiêu cá nhân hay không, huấn luyện viên có chuyên môn nào, mức phí và cách đặt lịch như thế nào. Nếu mỗi thông tin chỉ được cung cấp qua một kênh riêng lẻ, quá trình tìm hiểu và phản hồi có thể thiếu nhất quán.

Một website giới thiệu có thể tập hợp nội dung thương hiệu và dịch vụ. Khi bổ sung biểu mẫu đăng ký, luồng đặt lịch và giao diện quản trị, website còn giúp chuẩn hóa một phần quá trình tiếp nhận nhu cầu. Đây là lý do đề tài không chỉ dừng ở một trang giới thiệu tĩnh mà khảo sát thêm vai trò hội viên, huấn luyện viên và nhân viên quản trị.

### 1.1.2. Ý tưởng và lĩnh vực

The Ocean Gym được định vị trong mã giao diện là mô hình “private gym” tại Thủ Đức. Nội dung nhấn mạnh trải nghiệm tập luyện riêng tư, các khu vực theo công năng, chương trình có mục tiêu và sự hướng dẫn của huấn luyện viên. Bản thân những nội dung giới thiệu trên website là thông tin thiết kế/marketing của sản phẩm; báo cáo không xem các tuyên bố như số lượng huấn luyện viên, thiết bị hay cam kết vận hành là số liệu đã được kiểm chứng độc lập.

Đề tài thuộc lĩnh vực thiết kế và phát triển website, kết hợp các chủ đề: thiết kế giao diện đáp ứng nhiều kích thước màn hình; xử lý tương tác phía trình duyệt; giao tiếp HTTP API; xác thực phiên; lưu trữ dữ liệu quan hệ; và triển khai website tĩnh cùng chức năng serverless.

### 1.1.3. Ý nghĩa thực tế và học tập

Ở góc độ thực tế, cấu trúc website tạo một điểm tập trung cho thông tin dịch vụ và các lời kêu gọi hành động. Biểu mẫu tư vấn đưa thông tin ban đầu vào quy trình tiếp nhận; giao diện quản trị giúp nhân sự quan sát danh sách yêu cầu và doanh thu; các luồng tài khoản là cơ sở để mở rộng hoạt động giữa hội viên và huấn luyện viên.

Ở góc độ học tập, đề tài giúp kết nối kiến thức từ nhiều phần của môn học. Người thực hiện phải phân tích yêu cầu trước khi chia khu vực nội dung; xây giao diện bằng HTML/CSS; dùng JavaScript để quản lý tương tác và trạng thái; xác định cấu trúc dữ liệu; tổ chức API; rồi cân nhắc cách cấu hình môi trường triển khai. Việc phân biệt rõ dữ liệu demo, dữ liệu localStorage và dữ liệu được backend lưu dùng chung cũng là một bài học quan trọng về tính nhất quán trong ứng dụng web.

## 1.2. Mục tiêu và nhiệm vụ của đề tài

### 1.2.1. Mục tiêu tổng quát

Xây dựng một website thể hiện nhận diện The Ocean Gym, giúp người truy cập khám phá dịch vụ và hỗ trợ một số quy trình tương tác/vận hành cơ bản. Thiết kế cần có cấu trúc nội dung dễ hiểu, các hành động chính có thể nhận biết, bố cục có khả năng thích nghi với màn hình nhỏ và phần xử lý dữ liệu được phân tách khỏi giao diện khi cần.

### 1.2.2. Mục tiêu cụ thể

1. Trình bày thông tin về không gian, chương trình tập, huấn luyện viên, cộng đồng và bảng giá.
2. Cung cấp đường đi đến hành động đăng ký trải nghiệm hoặc yêu cầu tư vấn.
3. Thể hiện các luồng dành cho hội viên và huấn luyện viên như đăng nhập, đặt lịch, xem lịch/buổi tập và trao đổi.
4. Cung cấp giao diện quản trị để hỗ trợ xử lý yêu cầu, hồ sơ ứng tuyển, tài khoản và doanh thu.
5. Tổ chức mã nguồn giao diện, API, dữ liệu và cấu hình triển khai theo nhóm chức năng.
6. Mô tả được giới hạn giữa phiên bản chạy tại máy cá nhân và phương án triển khai cloud.
7. Xây dựng bộ ca kiểm thử có thể lặp lại và ghi rõ trạng thái thực hiện, không suy diễn kết quả.

### 1.2.3. Nhiệm vụ thực hiện

| Giai đoạn | Nhiệm vụ | Sản phẩm đầu ra |
|---|---|---|
| Khảo sát | Đọc cấu trúc báo cáo, mã nguồn, nội dung và tệp cấu hình | Danh sách vai trò, tính năng, giới hạn |
| Phân tích | Xác định mục tiêu, phạm vi và yêu cầu chức năng/phi chức năng | Bảng yêu cầu và luồng nghiệp vụ |
| Thiết kế | Phác thảo sitemap, bố cục, màu sắc, kiểu chữ và trạng thái giao diện | Sơ đồ, quy tắc UI, ảnh minh họa |
| Xây dựng | Tạo các trang HTML, style, tương tác, API và schema dữ liệu | Mã nguồn website |
| Kiểm thử | Chụp giao diện, lập ca kiểm thử và ghi nhận lỗi/giới hạn | Ảnh minh chứng, bảng kiểm thử |
| Tài liệu hóa | Mô tả kiến trúc, triển khai và hướng phát triển | Báo cáo đồ án |

### 1.2.4. Tiêu chí đánh giá mục tiêu

Việc hoàn thành được xem xét theo bốn nhóm. Nhóm nội dung đánh giá khả năng trình bày thông tin dịch vụ và điều hướng. Nhóm giao diện đánh giá sự nhất quán, tính dễ đọc và khả năng sử dụng trên thiết bị mục tiêu. Nhóm chức năng đánh giá việc biểu mẫu, tài khoản, lịch, dashboard và API phản hồi đúng luồng. Nhóm vận hành đánh giá khả năng triển khai, cấu hình bí mật, lưu dữ liệu và xem lỗi.

Mỗi nhóm cần có bằng chứng tương ứng. Ảnh chụp giúp chứng minh giao diện tại một kích thước cụ thể nhưng không chứng minh API hoạt động. Mã nguồn cho thấy có cài đặt chức năng nhưng không thay cho phép thử end-to-end. Vì vậy, báo cáo tách riêng “có trong mã nguồn” và “đã kiểm thử thành công”.

## 1.3. Phạm vi và giới hạn

### 1.3.1. Phạm vi nội dung

- Trang giới thiệu thương hiệu và thông tin phòng tập.
- Khu vực mô tả bốn tầng/khu chức năng tập luyện.
- Tám lộ trình tập được trình bày trên trang.
- Hồ sơ một số huấn luyện viên mẫu.
- Khu vực cộng đồng và đánh giá.
- Bảng giá và hành động đăng ký.
- Biểu mẫu đăng ký trải nghiệm/tư vấn và khảo sát mục tiêu.
- Giao diện đăng nhập, đặt lịch, hồ sơ hội viên/huấn luyện viên.
- Trang quản trị với thống kê, danh sách và các tab nghiệp vụ.
- Backend cloud Netlify Functions/Supabase và backend local PowerShell trong phạm vi mã nguồn hiện có.

### 1.3.2. Phạm vi kỹ thuật

Phần giao diện sử dụng HTML, CSS và JavaScript thuần; tệp Tailwind CSS được biên dịch sẵn. Backend cloud được viết theo dạng Netlify Function chạy trên Node.js, gọi Supabase qua API/PostgREST và các hàm RPC. Schema dữ liệu dùng PostgreSQL. `server.ps1` là lựa chọn chạy local riêng, sử dụng `HttpListener` và JSON file để lưu một tập dữ liệu nhỏ.

Git được dùng để theo dõi mã nguồn. Cấu hình Netlify nằm trong `netlify.toml`; tài liệu triển khai và schema ở `docs` và `supabase`. Báo cáo tập trung vào web app, không triển khai ứng dụng native cho điện thoại.

### 1.3.3. Giới hạn

1. Bản báo cáo không khẳng định các số liệu marketing trên giao diện là dữ liệu vận hành đã xác thực.
2. Chưa có dữ liệu khảo sát khách hàng hoặc phép đo hiệu năng lặp lại để kết luận về mức độ hài lòng hay tốc độ thực tế.
3. Các tài khoản, đánh giá, bài đăng và hồ sơ được khởi tạo trong trình duyệt có thể là dữ liệu mẫu/localStorage.
4. Local server không thay thế backend cloud: nó chỉ hỗ trợ đăng ký, đăng nhập admin, xem dashboard và ghi doanh thu; không cung cấp toàn bộ luồng Supabase dành cho hội viên, huấn luyện viên và chat.
5. Tài khoản cloud, lịch tập, hồ sơ, chat và dashboard phụ thuộc biến môi trường Netlify, schema Supabase và kết nối mạng.
6. Thanh toán trực tuyến, quản lý gói thuê bao, gửi email/SMS, điểm danh bằng thiết bị và ứng dụng di động không nằm trong phạm vi.
7. Báo cáo không chứa thông tin đăng nhập, khóa bí mật hoặc dữ liệu cá nhân thật.

### 1.3.4. Định hướng mở rộng ngoài phạm vi

Các phần có thể phát triển tiếp gồm quản lý gói tập và số buổi còn lại; tích hợp cổng thanh toán; đồng bộ lịch với dịch vụ bên ngoài; thông báo lịch qua email/SMS; quản lý nội dung qua CMS; dashboard phân tích; phân quyền chi tiết; nhật ký thao tác; và quy trình sao lưu/khôi phục.

## 1.4. Phân tích yêu cầu

### 1.4.1. Tác nhân và nhu cầu

| Tác nhân | Nhu cầu | Quyền/giới hạn cần lưu ý |
|---|---|---|
| Khách truy cập | Tìm hiểu dịch vụ, xem giá, xem coach, gửi yêu cầu | Chỉ thao tác trên nội dung công khai; dữ liệu gửi phải được kiểm tra |
| Hội viên | Đăng nhập, đặt/xem lịch, xem buổi tập, trao đổi | Chỉ truy cập dữ liệu gắn với tài khoản của mình |
| Huấn luyện viên | Xem lịch được phân công, cập nhật hồ sơ/buổi tập, trao đổi | Không được truy cập tài khoản hoặc lịch của coach khác |
| Ứng viên coach | Gửi thông tin ứng tuyển | Nội dung cần có giới hạn độ dài và định dạng |
| Quản trị viên | Xử lý yêu cầu, quản lý tài khoản/ứng tuyển, xem doanh thu và hội thoại | API cần xác thực phiên; thao tác thay đổi cần được ghi nhận |

### 1.4.2. Yêu cầu chức năng

**FR-01 — Điều hướng nội dung.** Người dùng có thể di chuyển đến chương trình, huấn luyện viên, không gian, cộng đồng và bảng giá từ thanh điều hướng.

**FR-02 — Trình bày dịch vụ.** Trang hiển thị giới thiệu phòng tập, khu vực tập, chương trình và thông tin huấn luyện viên.

**FR-03 — Chọn ngôn ngữ.** Người dùng có thể chuyển giao diện Việt/Anh ở các khu vực đã được gắn khóa dịch.

**FR-04 — Gửi yêu cầu tư vấn.** Người dùng nhập họ tên, số điện thoại và mục tiêu; máy chủ kiểm tra dữ liệu trước khi lưu.

**FR-05 — Gửi hồ sơ ứng tuyển.** Ứng viên gửi vai trò, kinh nghiệm, liên hệ và nội dung liên quan; hồ sơ được đưa vào khu vực quản trị ở chế độ cloud.

**FR-06 — Đăng nhập.** Hội viên/coach đăng nhập theo loại tài khoản; admin xác thực bằng cấu hình môi trường.

**FR-07 — Đặt và theo dõi lịch.** Người dùng tạo lịch theo coach/ngày/khung giờ; quyền cập nhật hoặc xem phụ thuộc vai trò và trạng thái.

**FR-08 — Quản lý buổi tập.** Buổi tập gắn với lịch, thành viên và coach; thông tin gồm nhóm trọng tâm, thời lượng, bài tập và đánh giá buổi tập.

**FR-09 — Trao đổi.** Tài khoản có thể trao đổi trong các hội thoại được cấp quyền; quyền xem hội thoại phải dựa trên phiên.

**FR-10 — Quản trị.** Admin xem thống kê, xử lý yêu cầu, hồ sơ coach, tài khoản, lịch, cộng đồng, hội thoại và doanh thu theo chức năng của môi trường.

### 1.4.3. Yêu cầu phi chức năng

| Mã | Yêu cầu | Cách đánh giá |
|---|---|---|
| NFR-01 | Giao diện có tương phản và phân cấp thị giác | Rà soát màu, cỡ chữ, thứ bậc tiêu đề |
| NFR-02 | Bố cục thích ứng | Thử tối thiểu desktop, tablet và mobile; không tràn ngang |
| NFR-03 | Phản hồi biểu mẫu rõ ràng | Kiểm tra dữ liệu hợp lệ, sai và lỗi máy chủ |
| NFR-04 | Dữ liệu chỉ được truy cập đúng vai trò | Kiểm thử API với/không phiên và nhiều vai trò |
| NFR-05 | Bí mật không xuất hiện trong bundle trình duyệt | Tìm khóa/mật khẩu trong HTML, JS công khai và artifact |
| NFR-06 | Có khả năng bảo trì | Cấu trúc tệp và nhiệm vụ từng mô-đun nhận biết được |
| NFR-07 | Triển khai có thể lặp lại | Làm theo tài liệu deploy trong môi trường sạch |
| NFR-08 | Nội dung dễ lập chỉ mục | Rà soát metadata, tiêu đề, canonical và semantic HTML |
| NFR-09 | Tôn trọng dữ liệu cá nhân | Thu thập đúng nhu cầu, hạn chế hiển thị và che dữ liệu trong minh chứng |

### 1.4.4. Độ ưu tiên

Các luồng được phân thành ba mức. Mức P1 là hiển thị nội dung, điều hướng, gửi yêu cầu tư vấn và khả năng khởi động website. Mức P2 là đăng nhập, đặt lịch, hồ sơ coach và tác vụ quản trị. Mức P3 là cộng đồng, đánh giá, chat và thống kê nâng cao. P1 cần được ưu tiên kiểm thử trước vì ảnh hưởng trực tiếp đến mục tiêu giới thiệu và chuyển đổi; P2/P3 cần phụ thuộc cấu hình cloud đúng.

## 1.5. Cấu trúc báo cáo

Chương 1 giới thiệu bối cảnh, mục tiêu, phạm vi và yêu cầu. Chương 2 trình bày công nghệ nền tảng, khảo sát các nhóm giải pháp cùng lĩnh vực và định hướng thiết kế. Chương 3 mô tả sitemap, UI/UX, chức năng, kiến trúc, dữ liệu, cấu trúc thư mục và các đoạn code tiêu biểu. Chương 4 đưa ra môi trường, ca kiểm thử, bằng chứng đã có, các điểm cần đo thêm và hướng triển khai. Chương 5 tổng kết mức độ đạt mục tiêu, hạn chế và kế hoạch phát triển.

# CHƯƠNG 2. CƠ SỞ LÝ THUYẾT, KHẢO SÁT GIẢI PHÁP VÀ ĐỊNH HƯỚNG THIẾT KẾ

## 2.1. Cơ sở lý thuyết

### 2.1.1. Website và mô hình client-server

Website hiện đại thường gồm một client (trình duyệt) và một hoặc nhiều dịch vụ phía máy chủ. Client tải HTML, CSS, JavaScript và tài nguyên; sau khi người dùng tương tác, client có thể gửi yêu cầu HTTP đến API. Máy chủ xác thực, kiểm tra đầu vào, đọc/ghi dữ liệu và trả về mã trạng thái cùng nội dung.

Trong dự án, tệp HTML mô tả cấu trúc, CSS mô tả cách hiển thị, JavaScript xử lý thao tác phía trình duyệt. Với luồng có dữ liệu dùng chung, frontend gọi đường dẫn `/api/...`. Cách phân tách này cho phép hosting tệp tĩnh và xử lý nghiệp vụ ở một dịch vụ riêng, nhưng đồng thời tạo thêm yêu cầu về cấu hình route, CORS/origin, phiên đăng nhập và biến môi trường.

Các mã trạng thái thường gặp gồm 200/201 khi thao tác thành công; 400 khi nội dung đầu vào không hợp lệ; 401 khi chưa có phiên hợp lệ; 403 khi không đủ quyền/không cùng nguồn; 404 khi không có tài nguyên; 429 khi vượt giới hạn tần suất; và 500 khi hệ thống không thể xử lý do lỗi cấu hình hoặc dữ liệu. Giao diện cần phân biệt lỗi người dùng có thể sửa với lỗi hệ thống cần thử lại hoặc báo quản trị.

### 2.1.2. HTML5 và cấu trúc ngữ nghĩa

HTML mô tả nội dung và quan hệ giữa các thành phần. Các phần tử như `header`, `nav`, `main`, `section`, `article`, `form` và `footer` giúp nội dung có ý nghĩa hơn so với việc sử dụng các phần tử không đặc tả. Tiêu đề cần theo thứ bậc; mỗi trường biểu mẫu cần nhãn; ảnh nội dung cần văn bản thay thế thích hợp. Cấu trúc ngữ nghĩa hỗ trợ khả năng sử dụng bằng bàn phím, trình đọc màn hình và quá trình lập chỉ mục.

Trang chính sử dụng các mục điều hướng có liên kết neo như `#chuong-trinh`, `#huan-luyen-vien`, `#khong-gian`, `#cong-dong` và `#bang-gia`. Các hành động mở hộp thoại được gọi bằng sự kiện từ nút. Khi dùng các thao tác inline handler, cần bảo đảm nút có kiểu phù hợp, trạng thái focus rõ ràng và hành động thay thế khi JavaScript không tải được.

### 2.1.3. CSS, bố cục và thiết kế đáp ứng

CSS quy định màu sắc, khoảng cách, typography, lưới và trạng thái tương tác. CSS Grid phù hợp với các lưới nội dung; Flexbox phù hợp với hàng điều hướng và nhóm nút; media query điều chỉnh khi viewport đổi kích thước. Đơn vị tương đối như `%`, `rem`, `vw` và các hàm `min()`, `max()`, `clamp()` giúp bố cục linh hoạt hơn giá trị cố định.

Responsive không chỉ là giảm cỡ chữ. Cần xem thứ tự thông tin, khả năng cuộn, chiều rộng bảng, kích thước vùng chạm, nội dung modal, ảnh/video, menu và các hành động ở từng breakpoint. Một giao diện chỉ được xem là đạt khi thông tin quan trọng không bị cắt, không buộc người dùng phóng to để thao tác và không tạo cuộn ngang ngoài chủ ý.

### 2.1.4. JavaScript phía trình duyệt

JavaScript điều khiển việc mở/đóng modal, chuyển tab, lọc hoặc dựng dữ liệu, chuyển ngôn ngữ và gửi yêu cầu bất đồng bộ. `fetch()` là giao diện phổ biến để gửi HTTP request. Khi xử lý phản hồi, cần kiểm tra `response.ok`, giải mã đúng định dạng, đưa trạng thái loading về bình thường và hiển thị lỗi rõ ràng. Nếu dùng `localStorage`, dữ liệu được lưu theo origin trên thiết bị hiện tại và không tự đồng bộ giữa người dùng hoặc thiết bị khác.

Trong The Ocean Gym, `js/ocean-app.js` duy trì các kho dữ liệu phía trình duyệt cho thành viên, coach, ứng tuyển, lịch, review, bài đăng, chat và yêu cầu; một số thao tác gọi API. Vì vậy, khi mô tả tính năng cần phân biệt dữ liệu khởi tạo/localStorage với dữ liệu được API trả về và lưu trong Supabase.

### 2.1.5. UI/UX, tương phản và khả năng truy cập

UI (User Interface) là phần nhìn thấy và thao tác được; UX (User Experience) là chất lượng trải nghiệm trong toàn bộ hành trình. Một quy trình có UX tốt cần làm rõ người dùng đang ở đâu, có thể làm gì tiếp theo, dữ liệu nào cần nhập và điều gì xảy ra sau khi gửi.

Nguyên tắc áp dụng gồm: phân cấp nội dung theo mức quan trọng; dùng nhãn có nghĩa; giữ cách dùng màu/nút nhất quán; đưa hành động chính gần với nội dung liên quan; thông báo thành công/lỗi bằng văn bản; hỗ trợ bàn phím; thể hiện focus; cung cấp alt text; và kiểm tra tương phản. Màu đỏ của thương hiệu không nên là tín hiệu duy nhất cho lỗi hay thành công; trạng thái nên có nhãn văn bản hoặc biểu tượng bổ trợ.

### 2.1.6. REST API và kiểm tra dữ liệu

API của dự án được tổ chức theo các đường dẫn và phương thức HTTP. Ví dụ: `POST /api/register` nhận đăng ký; `POST /api/accounts/login` tạo phiên hội viên/coach; `GET /api/accounts/bookings` đọc lịch; `PATCH /api/admin/registrations/{id}` cập nhật trạng thái yêu cầu. Nội dung gửi nhận chủ yếu là JSON.

Kiểm tra đầu vào phải thực hiện ở server, kể cả khi trình duyệt đã có kiểm tra trước. Các kiểm tra phù hợp gồm loại dữ liệu, khoảng độ dài, định dạng số điện thoại/email, danh sách giá trị cho phép, quan hệ quyền sở hữu và kích thước request. Phản hồi không nên trả thông tin nội bộ nhạy cảm; log có thể ghi lỗi kỹ thuật nhưng không ghi mật khẩu/khóa.

### 2.1.7. PostgreSQL và toàn vẹn dữ liệu

PostgreSQL lưu dữ liệu trong bảng có kiểu cột, khóa chính, khóa ngoại, chỉ mục và ràng buộc. Cấu trúc quan hệ giúp liên kết hội viên, coach, lịch và buổi tập; ràng buộc giúp loại bỏ một số bản ghi sai ngay ở tầng dữ liệu. JSONB được dùng cho trường có cấu trúc linh hoạt như danh sách bài tập của buổi tập.

Schema của dự án bao gồm đăng ký, doanh thu, giới hạn tần suất, thành viên, huấn luyện viên, ứng tuyển, booking, training sessions, reviews, community posts, conversations và messages. Row Level Security được bật trên các bảng; API server sử dụng khóa dịch vụ ở phía server. Khóa dịch vụ có quyền cao vì vậy phải giữ kín, không đưa vào JavaScript công khai.

### 2.1.8. Xác thực và quản lý phiên

Xác thực kiểm tra danh tính; phân quyền xác định thao tác được phép. Ẩn nút ở giao diện không thay cho kiểm tra quyền ở API. Dự án cloud sử dụng cookie phiên có chữ ký, thuộc tính `HttpOnly`, `Secure`, `SameSite=Strict` và thời hạn hữu hạn. Thông tin tài khoản được kiểm tra dựa trên hash mật khẩu `scrypt`; so sánh token/chữ ký được thực hiện theo cách giảm rủi ro so sánh thời gian biến thiên.

Các endpoint thay đổi dữ liệu cần xem xét same-origin, xác thực, vai trò, quyền truy cập bản ghi, xác thực đầu vào và rate limiting. Phiên admin và phiên hội viên/coach có cookie khác nhau. Môi trường local không hoàn toàn đồng nhất với cloud: cookie `Secure` chỉ được thêm khi nhận diện proxy HTTPS đáng tin cậy; hệ thống local có tập chức năng nhỏ hơn.

### 2.1.9. Serverless, hosting và domain

Website tĩnh có thể được phục vụ từ CDN; API serverless được kích hoạt khi có request. Netlify đọc cấu hình `netlify.toml`, triển khai nội dung từ thư mục được chỉ định và ánh xạ `/api/*` đến Netlify Functions. Function dùng biến môi trường để kết nối Supabase. Lợi ích là giảm nhu cầu vận hành máy chủ luôn chạy; giới hạn là phụ thuộc nhà cung cấp, cấu hình build/deploy, thời hạn thực thi và dịch vụ lưu trữ.

Địa chỉ hosting là nơi website được phục vụ; domain là tên truy cập. Việc deploy không đồng nghĩa hệ thống đã sẵn sàng: cần kiểm tra route, HTTPS, biến môi trường, schema, cookie, quyền, log, sao lưu và luồng nghiệp vụ trên site sau deploy.

### 2.1.10. SEO cơ bản và tối ưu tài nguyên

Trang chính có title, description, canonical, Open Graph, Twitter Card và các liên kết tài nguyên. Đây là nền tảng SEO kỹ thuật; không tự chứng minh thứ hạng tìm kiếm. Ảnh cần đúng kích thước, nén hợp lý và có alt; video hero cần cân nhắc kích thước tải, poster, autoplay, phụ đề/giảm chuyển động. Tệp CSS và JavaScript nên tránh tải thư viện thừa; font bên ngoài cần có fallback.

Hiệu năng cần được đo bằng công cụ nhất quán như Lighthouse/PageSpeed trên cùng môi trường, nhiều lần và trước/sau tối ưu. Các chỉ số có thể theo dõi gồm LCP, INP, CLS, dung lượng chuyển tải, số request và thời gian API. Báo cáo này không tự tạo điểm số hiệu năng khi chưa chạy phép đo đó.

## 2.2. Khảo sát các giải pháp cùng lĩnh vực

### 2.2.1. Phương pháp khảo sát

Phần này so sánh ba nhóm giải pháp dựa trên mục tiêu, đặc điểm phổ biến và yêu cầu sử dụng; không gán tên thương hiệu, không khẳng định đã đo website bên ngoài. Đối tượng tham chiếu gồm: (A) trang giới thiệu phòng tập; (B) hệ thống quản lý hội viên/phòng tập; (C) website The Ocean Gym trong phạm vi đồ án. Khi cần so sánh trực tiếp với sản phẩm thương mại cụ thể, cần khảo sát phiên bản hiện hành, ghi ngày truy cập và lưu minh chứng riêng.

Các tiêu chí được chọn: mức độ đầy đủ thông tin; độ ngắn của hành trình đăng ký; khả năng hỗ trợ vận hành; yêu cầu cấu hình; độ phức tạp; và khả năng mở rộng.

### 2.2.2. Nhóm A — Website giới thiệu

Loại website này thường ưu tiên trang chủ, dịch vụ, huấn luyện viên, bảng giá, địa chỉ và liên hệ. Ưu điểm là hành trình xem thông tin ngắn, ít phụ thuộc backend, dễ cập nhật nội dung và phù hợp để quảng bá. Hạn chế là yêu cầu đến từ khách có thể nằm trong email/mạng xã hội; website không tự cung cấp quy trình quản lý tài khoản, lịch hoặc hoạt động sau đăng ký.

Bài học cho đề tài là nội dung cần được chia theo câu hỏi người truy cập thường đặt ra. Hành động đăng ký nên xuất hiện ở nhiều điểm hợp lý nhưng không làm gián đoạn việc đọc. Trang cần có địa chỉ/liên hệ dễ tìm và nội dung minh họa đáng tin cậy.

### 2.2.3. Nhóm B — Phần mềm quản lý phòng tập

Hệ thống quản lý chuyên dụng thường tập trung hội viên, gói tập, thanh toán, lịch, điểm danh, nhân sự, báo cáo và thông báo. Ưu điểm là nghiệp vụ có thể tập trung; dữ liệu dễ dùng chung và có lịch sử. Đổi lại, quy trình cấu hình, phân quyền, đào tạo và chi phí triển khai cao hơn một trang tĩnh. Với đồ án nhỏ, việc xây toàn bộ hệ thống tương tự có thể làm vượt phạm vi.

Bài học là chỉ nên đưa vào website các luồng nghiệp vụ có giá trị trực tiếp, như đăng ký, đặt lịch, xem thông tin và dashboard cơ bản; các nghiệp vụ tài chính/tuân thủ cần được xác định phạm vi riêng thay vì trình bày như đã hoàn tất.

### 2.2.4. Nhóm C — The Ocean Gym

Sản phẩm kết hợp mặt tiền giới thiệu với một số giao diện vận hành. Mặt tiền có nhiều khu vực nội dung, chuyển ngôn ngữ, biểu mẫu và cổng tài khoản. Backend cloud có các route cho đăng ký, tài khoản, lịch, buổi tập, chat, quản lý coach và dashboard admin. Kiến trúc này giàu chức năng hơn landing page thuần, nhưng tăng độ phức tạp kiểm thử và yêu cầu vận hành.

Điểm khác biệt quan trọng là repository có hai cách chạy. Local PowerShell server hỗ trợ website, yêu cầu tư vấn và dashboard admin với dữ liệu JSON cục bộ; không nên dùng để minh họa toàn bộ chức năng cloud. Bản Netlify/Supabase là phương án dữ liệu dùng chung nhưng cần thiết lập biến môi trường và schema. Việc tài liệu hóa hai mô hình giúp người triển khai hiểu đúng giới hạn.

### 2.2.5. Bảng so sánh

| Tiêu chí | A. Website giới thiệu | B. Hệ thống quản lý chuyên dụng | C. The Ocean Gym trong đồ án |
|---|---|---|---|
| Nội dung thương hiệu | Tốt | Có thể hạn chế | Có nhiều khu vực nội dung |
| Biểu mẫu tư vấn | Thường có | Có thể có | Có endpoint đăng ký ở cloud/local |
| Tài khoản và lịch tập | Thường không | Thường đầy đủ | Có luồng cloud trong mã nguồn |
| Dashboard quản trị | Đơn giản hoặc không có | Thường nhiều báo cáo | Có dashboard và một số tab |
| Độ phức tạp triển khai | Thấp | Trung bình/cao | Trung bình, phụ thuộc cấu hình |
| Dữ liệu dùng chung | Không bắt buộc | Là yêu cầu cốt lõi | Có với cấu hình Supabase; local dùng JSON |
| Phạm vi kiểm thử | Nội dung và form | Nghiệp vụ sâu | Cần kiểm thử cả giao diện, API, quyền và dữ liệu |
| Giới hạn chính | Ít hỗ trợ vận hành | Có thể vượt nhu cầu nhỏ | Chưa có thanh toán và chưa nghiệm thu cloud trong báo cáo |

### 2.2.6. Nhận xét và bài học

Không có một mô hình phù hợp cho mọi quy mô. Trang giới thiệu phù hợp giai đoạn quảng bá; hệ thống quản lý phù hợp khi có quy trình vận hành và dữ liệu cần chia sẻ; mô hình kết hợp cần kiểm soát phạm vi để tránh làm giao diện hứa nhiều hơn backend có thể hỗ trợ. Với The Ocean Gym, nội dung công khai là luồng chính, còn các chức năng sâu cần được bật theo môi trường đã cấu hình và kiểm thử.

## 2.3. Tổng hợp và định hướng thiết kế

### 2.3.1. Lựa chọn kiến trúc

Frontend tĩnh phù hợp với HTML/CSS/JS đang có, không bắt buộc chuyển framework. Tailwind CSS được build trước để tránh đưa trình biên dịch vào trình duyệt. Netlify Functions phục vụ API cho phương án cloud; Supabase lưu dữ liệu quan hệ. PowerShell server được giữ như công cụ chạy local, không thay thế production backend.

### 2.3.2. Lựa chọn giao diện

Màu nền tối kết hợp chữ sáng và màu đỏ nhấn được sử dụng để tạo cảm giác mạnh, phù hợp hình ảnh thể thao. Các đoạn chuyển màu sáng/tối phân biệt khu vực. Font Be Vietnam Pro hỗ trợ nội dung tiếng Việt; Inter dùng cho một số tiêu đề/điểm nhấn. Ảnh không gian và huấn luyện viên làm tăng tính trực quan. Biểu tượng Lucide giúp đồng nhất các thao tác nhỏ.

### 2.3.3. Nguyên tắc UX được áp dụng

- Điều hướng theo các chủ đề người dùng cần tìm.
- Đưa lời kêu gọi hành động vào hero và lặp lại ở khu vực liên quan.
- Tách hành động “đăng ký trải nghiệm” và “tìm cách tập phù hợp” thành hai hướng.
- Nhóm chương trình thành thẻ để người dùng quét nhanh.
- Dùng modal cho những tác vụ ngắn, tránh chuyển trang không cần thiết.
- Cho phép đổi ngôn ngữ ở thanh điều hướng.
- Dành trang quản trị riêng thay vì trộn công cụ nội bộ vào trang công khai.

### 2.3.4. Nội dung cần xác thực trước khi công bố

Trước khi website được dùng chính thức, chủ sở hữu cần xác nhận giá, giờ hoạt động, địa chỉ, thông tin liên hệ, tên/ảnh coach, chứng chỉ, các tuyên bố về thiết bị và các lời hứa về dịch vụ. Nội dung review/bài đăng minh họa cần được thay bằng nội dung đã được đồng ý công khai. Quyền sử dụng ảnh và nội dung của người khác cần được xác minh.

# CHƯƠNG 3. THIẾT KẾ VÀ TRIỂN KHAI WEBSITE

## 3.1. Thiết kế giao diện (UI Design)

### 3.1.1. Sitemap

Website có một trang chính dạng cuộn dài, một trang quản trị riêng và các modal/cổng tài khoản. Sitemap mô tả cấu trúc điều hướng, không đại diện cho tất cả endpoint API.

![Sơ đồ sitemap website The Ocean Gym](report-assets/sitemap.png)

**Hình 3.1.** Sơ đồ trang và các nhóm vai trò. Các nhánh “Hội viên”, “Huấn luyện viên” và “Quản trị” là các luồng giao diện; khả năng sử dụng đầy đủ phụ thuộc backend được cấu hình.

### 3.1.2. Bố cục trang chủ

Trang chủ bắt đầu với thanh điều hướng cố định có logo, liên kết nội dung, tìm kiếm, đăng nhập, chuyển ngôn ngữ và nút đăng ký. Hero dùng video nền có poster, lớp phủ tối, tiêu đề và các nút kêu gọi hành động. Dải chân hero dẫn đến khu đánh giá, bản đồ và nội dung tiếp theo.

Các khu vực tiếp theo lần lượt giới thiệu triết lý/điểm nổi bật; bốn tầng với tab chuyển nội dung; tám chương trình; đội ngũ huấn luyện viên; cộng đồng và đánh giá; bảng giá; phần hỏi đáp/đăng ký; và chân trang. Việc xen kẽ nền tối/sáng giúp phân biệt các khối nội dung dài.

![Ảnh chụp trang chủ trên màn hình desktop](report-assets/homepage-desktop.png)

**Hình 3.2.** Giao diện trang chủ ở viewport 1440 × 1000. Ảnh được chụp từ mã nguồn cục bộ; không hiển thị dữ liệu từ backend production.

### 3.1.3. Thiết kế cho màn hình di động

Ở kích thước hẹp, thanh điều hướng cần rút gọn; nội dung dạng nhiều cột chuyển sang một cột; ảnh dùng tỉ lệ và cách crop phù hợp; các modal phải cuộn được; nút đủ lớn để chạm. Các bảng dữ liệu quản trị có thể cuộn ngang trong panel riêng nhưng không làm tràn toàn trang.

Ảnh chụp hiện tại là minh chứng kiểm tra, không phải hình mẫu hoàn hảo: một số phần điều hướng, tiêu đề hero và nhóm nút vượt chiều rộng viewport 390 px. Vì vậy, báo cáo ghi nhận responsive ở kích thước này **chưa đạt** và đưa vào danh sách cải tiến. Không dùng ảnh này để tuyên bố giao diện mobile đã hoàn thiện.

![Ảnh chụp trang chủ trên viewport di động](report-assets/homepage-mobile.png)

**Hình 3.3.** Trang chủ tại viewport 390 × 844. Nội dung bị cắt theo chiều ngang ở một số khu vực; cần sửa và chụp lại sau khi hoàn thiện.

### 3.1.4. Trang quản trị

Trang `html/admin.html` có màn hình đăng nhập và vùng dashboard. Sau xác thực, người quản trị nhìn thấy thanh trạng thái, nút ghi doanh thu, nút đăng xuất, ba thẻ tổng quan và biểu đồ doanh thu sáu tháng. Các tab phân chia yêu cầu tư vấn/cấp tài khoản, tuyển dụng/coach, lịch tập, cộng đồng/đánh giá, chat và quản lý tài khoản.

Mỗi bảng cần có trạng thái rỗng, trạng thái đang tải và thông báo lỗi. Bảng nhiều cột có thể cần cuộn ngang; hành động nhạy cảm như cấp, khóa hoặc xóa tài khoản nên có bước xác nhận và phản hồi sau khi thao tác. Không nên sử dụng dữ liệu mẫu như số liệu vận hành.

### 3.1.5. Bộ màu và typography

| Thành phần | Cách dùng quan sát được | Nguyên tắc |
|---|---|---|
| Nền tối | Hero, nội dung cộng đồng, một số section | Tạo nền cho ảnh/video và nội dung trắng |
| Đỏ thương hiệu | Nút chính, điểm nhấn, trạng thái | Dùng có tiết chế, không làm mất tương phản |
| Trắng/xám | Tiêu đề, nội dung phụ, đường phân cách | Phân biệt mức độ quan trọng |
| Be Vietnam Pro | Nội dung tiếng Việt | Hạn chế lỗi glyph tiếng Việt |
| Inter | Tiêu đề/điểm nhấn trong một số khu vực | Tạo phong cách hiện đại, gọn |

Các giá trị màu chính có thể đọc từ CSS nội tuyến trong trang và cấu hình utility class; không có một bảng design token thống nhất cho toàn dự án. CSS `variables.css` còn chứa một bộ biến riêng khác (nền xanh đen và cyan), trong khi một số trang dùng giá trị màu inline. Khi phát triển tiếp nên hợp nhất design token để tránh chênh lệch.

### 3.1.6. Ảnh, video và biểu tượng

Tài nguyên tại `assets/images` gồm các ảnh khu tập và coach; `assets/video/hero.mp4` dùng cho nền hero. Hình ảnh làm tăng khả năng hình dung không gian nhưng cũng ảnh hưởng thời gian tải và quyền sử dụng. Nên chuẩn hóa kích thước hiển thị, định dạng tối ưu, lazy loading cho ảnh dưới màn hình đầu tiên và alt text mô tả có ý nghĩa.

Thư viện Lucide được lưu trong `js/vendor`; tệp giấy phép đi kèm. Khi thêm thư viện khác, cần xem kích thước, giấy phép và khả năng tương thích. Video nên có poster (hiện tại dùng ảnh strength), tắt tiếng để đáp ứng autoplay phổ biến và có phương án giảm chuyển động/ảnh tĩnh.

### 3.1.7. Nguyên tắc usability và accessibility

Kiểm tra accessibility cần bao gồm thứ tự focus, trạng thái focus dễ nhận biết, thao tác bằng bàn phím, nhãn biểu mẫu, thông báo lỗi gắn với trường, tên truy cập của nút biểu tượng, alt ảnh, tương phản và ngữ nghĩa heading. Modal cần trả focus về phần tử mở modal khi đóng và khóa/điều phối focus phù hợp.

Một số ảnh động/biểu tượng chỉ trang trí nên được ẩn khỏi cây trợ năng; ảnh hồ sơ coach cần alt theo tên người; icon-only button cần `aria-label`. Những thuộc tính này cần được rà soát trực tiếp trong HTML và qua công cụ kiểm tra, không chỉ dựa vào ảnh chụp.

## 3.2. Chức năng và tương tác (UX Design)

### 3.2.1. Hành trình khách truy cập

1. Mở trang và nhận biết định vị qua hero.
2. Dùng điều hướng để xem không gian, chương trình, huấn luyện viên, cộng đồng và bảng giá.
3. Chọn “Đăng ký trải nghiệm” để gửi thông tin, hoặc chọn khảo sát mục tiêu để nhận hướng gợi ý.
4. Nhận thông báo trạng thái; khi backend hoạt động, yêu cầu được gửi đến API và hiển thị cho quản trị viên.

Hành trình cần tránh yêu cầu quá nhiều thông tin ở bước đầu. Số điện thoại là dữ liệu liên hệ cá nhân nên cần thông báo mục đích sử dụng và tránh để lộ trong ảnh demo.

### 3.2.2. Hành trình ứng viên huấn luyện viên

Ứng viên chọn hành động ứng tuyển, điền thông tin cá nhân/kỹ năng/kinh nghiệm và gửi biểu mẫu. Backend cloud giới hạn độ dài và kiểm tra họ tên, số điện thoại, email, vị trí và kinh nghiệm. Hồ sơ được lưu với trạng thái ban đầu; admin xem xét rồi có thể duyệt và cấp tài khoản theo quy trình được hỗ trợ.

### 3.2.3. Hành trình hội viên và huấn luyện viên

Người dùng chọn loại tài khoản, nhập thông tin đăng nhập và gửi đến endpoint đăng nhập. Sau khi xác thực, server phát cookie phiên và client khôi phục thông tin tài khoản. Hội viên có thể đọc lịch/buổi tập và tạo lịch; coach theo dõi lịch liên quan. API phải kiểm tra quyền ở mỗi thao tác, không tin các ID do client tự gửi nếu không đối chiếu phiên và bản ghi.

### 3.2.4. Hành trình quản trị viên

Admin xác thực bằng cấu hình môi trường. Dashboard lấy số liệu tổng quan và danh sách gần đây; các tab quản lý phân nhóm công việc. Khi cập nhật trạng thái, cấp/khóa tài khoản hoặc ghi doanh thu, client gửi request có cookie; server kiểm tra phiên và dữ liệu rồi ghi cơ sở dữ liệu.

### 3.2.5. Luồng đăng ký tư vấn

![Sơ đồ xử lý yêu cầu tư vấn](report-assets/registration-flow.png)

**Hình 3.4.** Luồng đăng ký từ trình duyệt đến lớp lưu trữ. Nhánh lưu trữ khác nhau tùy chạy local hay Netlify/Supabase.

### 3.2.6. Luồng xác thực và quyền

![Sơ đồ kiến trúc và các ranh giới hệ thống](report-assets/architecture.png)

**Hình 3.5.** Sơ đồ kiến trúc phân biệt frontend, local server, Netlify Functions và Supabase. Local mode không cung cấp đầy đủ luồng tài khoản cloud.

Nguyên tắc phân quyền tối thiểu:

- Khách được đọc nội dung công khai và gửi yêu cầu có giới hạn.
- Hội viên chỉ đọc/cập nhật dữ liệu của tài khoản mình.
- Coach chỉ xem lịch/hội thoại thuộc phạm vi được phân công.
- Admin truy cập tác vụ quản trị sau khi xác thực.
- API kiểm tra quyền trước khi truy cập dữ liệu; frontend chỉ hỗ trợ trải nghiệm, không là ranh giới bảo vệ.

### 3.2.7. Quản lý trạng thái và lưu trữ

Một phần trạng thái giao diện được lưu dưới khóa `theocean_*` trong localStorage. Cách này hữu ích cho dữ liệu demo và giữ trạng thái giữa lần tải lại trên cùng trình duyệt. Nhưng nó không phù hợp làm nguồn dữ liệu chính cho nhiều thiết bị, không cung cấp quản lý phiên an toàn và có thể bị người dùng sửa trực tiếp.

Trong cloud, account session dùng cookie HttpOnly; JavaScript không đọc trực tiếp token. Request account gửi `credentials: 'same-origin'` để trình duyệt gửi cookie cùng nguồn. Dữ liệu lưu trong Supabase dùng chung giữa các phiên. Việc chuyển dữ liệu cũ từ localStorage sang cloud có quy trình import admin; cần xác minh xung đột username và chỉ đánh dấu đã nhập khi hoàn tất.

### 3.2.8. Xử lý lỗi và trạng thái giao diện

Mỗi luồng bất đồng bộ nên có bốn trạng thái: chưa bắt đầu, đang gửi, thành công và thất bại. Nút cần ngăn gửi lặp khi đang xử lý. Lỗi đầu vào cần chỉ rõ trường; lỗi mạng cần hướng dẫn thử lại; lỗi quyền cần yêu cầu đăng nhập; lỗi cấu hình cần hiển thị thông báo chung cho người dùng và chi tiết an toàn trong log. Không nên báo thành công giả khi backend không lưu được dữ liệu.

### 3.2.9. Đặc tả kiểm tra đầu vào tiêu biểu

| Dữ liệu | Quy tắc trong API cloud (theo mã hiện tại) | Mục tiêu |
|---|---|---|
| Họ tên đăng ký | Chuỗi 2–100 ký tự sau trim | Loại rỗng/quá dài |
| Điện thoại | Đầu số Việt Nam 03/05/07/08/09, 10 chữ số hoặc +84 | Chuẩn hóa trường liên hệ |
| Mục tiêu | Tối đa 120 ký tự | Hạn chế dữ liệu bất thường |
| JSON body | Tối đa 16 KiB | Giới hạn tài nguyên request |
| Đăng nhập account | Username tối đa 254; password tối đa 128 ký tự | Giới hạn trường đầu vào |
| Ứng tuyển | Tên, role, kinh nghiệm có giới hạn; email định dạng cơ bản | Giảm dữ liệu sai |
| Tin nhắn | 1–2.000 ký tự | Giới hạn nội dung chat |

Đây là mô tả quy tắc trong mã nguồn, không thay thế kiểm thử ranh giới và các trường hợp Unicode/ký tự đặc biệt.

## 3.3. Kiến trúc và thiết kế dữ liệu

### 3.3.1. Kiến trúc tổng thể

Ở lớp trình duyệt, HTML dựng khung trang; CSS tạo giao diện; JavaScript quản lý tương tác, trạng thái local và gọi API. Ở lớp cloud, Netlify Function định tuyến request và gọi các hàm nghiệp vụ; hàm kiểm tra biến môi trường, session, đầu vào và quyền; Supabase cung cấp PostgreSQL. Ở local, `server.ps1` phục vụ static files và xử lý một nhóm endpoint cơ bản.

Hai đường triển khai có chung trang HTML nhưng không đồng nhất API. Cần chọn một profile khi hướng dẫn chạy và không trộn dữ liệu local JSON với dữ liệu Supabase trong cùng một kết luận.

### 3.3.2. Sơ đồ quan hệ dữ liệu

![Sơ đồ nhóm bảng dữ liệu](report-assets/data-model.png)

**Hình 3.6.** Sơ đồ khái quát các bảng và liên kết cốt lõi, rút gọn từ `supabase/schema.sql`. Sơ đồ không thể hiện mọi cột/chỉ mục.

### 3.3.3. Các bảng dữ liệu chính

| Bảng | Dữ liệu chính | Quan hệ/ghi chú |
|---|---|---|
| `registrations` | Tên, điện thoại, mục tiêu, nguồn, trạng thái, thời điểm gửi | Đầu vào từ khách truy cập |
| `revenue` | Số tiền, thời điểm ghi nhận | Admin ghi nhận; thống kê theo tháng |
| `rate_limits` | Khóa, thời gian cửa sổ, số lần thử | Dùng cho giới hạn request |
| `members` | Hồ sơ, username, hash mật khẩu, trạng thái | Tài khoản hội viên |
| `coaches` | Hồ sơ, kỹ năng, ảnh, username, hash, trạng thái | Thông tin và tài khoản coach |
| `coach_applications` | Thông tin ứng tuyển, trạng thái, account được cấp | Có thể liên kết coach sau duyệt |
| `bookings` | Hội viên, coach, ngày, khung giờ, ghi chú, trạng thái | Lịch giữa hội viên và coach |
| `training_sessions` | Booking, ngày, trọng tâm, thời lượng, bài tập, đánh giá | `booking_id` duy nhất và khóa ngoại |
| `reviews` | Người đánh giá, điểm 1–5, nội dung | Nội dung nhận xét |
| `community_posts` | Người đăng, nội dung, ảnh, lượt thích | Bảng tin cộng đồng |
| `conversations` | Người tham gia, vai trò, coach liên quan | Có chỉ mục duy nhất theo participant |
| `messages` | Người gửi, hội thoại, nội dung, thời điểm | Gắn conversation khi dùng luồng chat mới |

### 3.3.4. Ràng buộc và tính toàn vẹn

Schema khai báo khóa chính UUID cho nhiều bảng; một số trường có `NOT NULL`, `CHECK`, `UNIQUE` hoặc khóa ngoại. Ví dụ, điểm đánh giá nằm trong khoảng 1–5; thời lượng buổi tập trong khoảng 5–360 phút; trọng tâm buổi tập bị giới hạn trong danh sách; một booking chỉ có một training session. Những ràng buộc này bổ trợ validation của API.

Schema còn có các câu lệnh `ALTER TABLE` để nâng cấp cơ sở dữ liệu đã tồn tại, bổ sung trạng thái, cột và index. Khi chạy script trên project Supabase thực, cần đọc migration kỹ, backup và xác minh không có schema drift. Không nên đưa `service_role` key vào client; RLS cần được cấu hình phù hợp với mô hình truy cập qua backend.

### 3.3.5. Tổ chức thư mục

```text
TheOcean/
├── html/
│   ├── index.html              # Trang giới thiệu và các modal
│   └── admin.html              # Giao diện quản trị
├── css/
│   ├── tailwind.css            # Tailwind đã biên dịch
│   ├── tailwind.input.css      # Nguồn CSS Tailwind
│   ├── variables.css           # Biến CSS dùng chung
│   ├── layout.css              # Bố cục
│   └── components.css          # Thành phần giao diện
├── js/
│   ├── ocean-app.js            # Kho dữ liệu và logic trang chính
│   ├── admin.js                # Tương tác dashboard
│   └── vendor/lucide.min.js    # Thư viện icon kèm license
├── assets/
│   ├── images/                 # Ảnh coach và khu tập
│   └── video/hero.mp4          # Video nền hero
├── netlify/functions/api.js    # Backend cloud
├── supabase/schema.sql         # Schema PostgreSQL
├── docs/                       # Hướng dẫn và báo cáo
├── netlify.toml                # Route, build và headers
└── server.ps1                  # Backend local giới hạn
```

### 3.3.6. Vai trò các mô-đun

`index.html` chứa nội dung trang chính và một số đoạn JavaScript gắn vào trang. `ocean-app.js` cung cấp đối tượng ứng dụng, các getter/setter, helper lưu trữ và hàm gọi API. `admin.html` cung cấp cấu trúc và CSS của dashboard; `admin.js` dựng dữ liệu và xử lý các tab. `api.js` định tuyến tài khoản, booking, buổi tập, chat, admin và đăng ký. `schema.sql` cung cấp cấu trúc dữ liệu; `netlify.toml` ánh xạ URL và đặt headers.

Một điểm cần cải tiến là trang chính khá lớn và chứa style/script nội tuyến. Khi phát triển tiếp có thể tách nội dung, style, module theo tính năng và đưa quy ước lint/format vào quy trình build. Việc tách cần thực hiện theo bước nhỏ để tránh làm hỏng liên kết nội bộ và handler.

### 3.3.7. Quản lý phiên bản và cấu hình

Git giúp theo dõi thay đổi. `package.json` hiện chủ yếu khai báo thông tin dự án và yêu cầu Node; chưa định nghĩa script test/build riêng. Vì vậy, quy trình xác minh cần ghi rõ lệnh sử dụng và môi trường. Các giá trị secret phải đặt ở Environment variables của Netlify hoặc biến môi trường local, không lưu trong repository.

## 3.4. Mã nguồn và logic tiêu biểu

### 3.4.1. Gọi API cùng nguồn

Đoạn rút gọn dưới đây trích từ `js/ocean-app.js`; request gửi cookie cùng nguồn, đọc JSON và báo lỗi khi phản hồi không thành công.

```javascript
async function accountApiRequest(path, options = {}) {
    const response = await fetch(path, {
        credentials: 'same-origin',
        ...options,
        headers: {
            ...(options.body ? { 'Content-Type': 'application/json' } : {}),
            ...options.headers
        }
    });

    let result;
    try {
        result = await response.json();
    } catch {
        throw new Error('Máy chủ trả về dữ liệu không hợp lệ.');
    }
    if (!response.ok) {
        throw new Error(result.error || 'Yêu cầu không thành công.');
    }
    return result;
}
```

Request cùng nguồn giúp browser gửi cookie phiên đã đặt. `response.ok` cần được kiểm tra vì `fetch` không tự reject chỉ do status 400/500. Lỗi parse JSON được chuyển thành lỗi hiển thị được thay vì dùng dữ liệu sai định dạng.

### 3.4.2. Lưu trữ trạng thái trình duyệt

Mẫu helper dưới đây thể hiện cách dự án đọc JSON từ localStorage và dùng giá trị mặc định nếu dữ liệu chưa có hoặc không parse được.

```javascript
function loadStorage(key, defaultValue) {
    try {
        const data = localStorage.getItem(key);
        return data ? JSON.parse(data) : defaultValue;
    } catch (error) {
        console.warn('Storage read failed:', error);
        return defaultValue;
    }
}

function saveStorage(key, value) {
    try {
        localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
        console.warn('Storage write failed:', error);
    }
}
```

LocalStorage là nguồn lưu cục bộ cho một số dữ liệu, không phải database có quyền truy cập đáng tin cậy. Dữ liệu quan trọng và dùng chung phải được xác thực, lưu và đọc qua backend. Khi localStorage bị đầy hoặc bị trình duyệt vô hiệu hóa, ứng dụng cần có thông báo/trạng thái dự phòng phù hợp.

### 3.4.3. Xác thực dữ liệu đăng ký ở backend

Đoạn trích dưới đây rút gọn phần `/api/register` trong Netlify Function. Các kiểm tra trên server là bắt buộc kể cả khi biểu mẫu có `required` hoặc kiểm tra HTML.

```javascript
const name = typeof body.name === 'string' ? body.name.trim() : '';
const phone = typeof body.phone === 'string' ? body.phone.trim() : '';
const goal = typeof body.goal === 'string' ? body.goal.trim() : '';

if (name.length < 2 || name.length > 100 ||
    !/^(?:\+84|0)(?:3|5|7|8|9)[0-9]{8}$/.test(phone) ||
    goal.length > 120) {
    return json(400, {
        error: 'Vui lòng nhập họ tên và số điện thoại Việt Nam hợp lệ.'
    });
}
```

Sau validation, API gọi Supabase để lưu bản ghi. Trường `source` dùng để phân loại nguồn đăng ký; code có nhánh thử lại khi schema chưa có cột đó. Trong môi trường triển khai chính thức, schema và function cần được cập nhật đồng bộ để tránh phụ thuộc nhánh tương thích cũ.

### 3.4.4. Hash mật khẩu

Cloud Function sử dụng `scrypt` tạo hash kèm salt ngẫu nhiên; mật khẩu rõ không được trả về danh sách tài khoản.

```javascript
function hashPassword(password) {
    const salt = randomBytes(16).toString('base64url');
    const hash = scryptSync(password, salt, 64).toString('base64url');
    return `scrypt$${salt}$${hash}`;
}
```

Đây là trích đoạn minh họa, không bao gồm toàn bộ luồng nâng cấp dữ liệu cũ, so sánh hash hoặc xử lý phiên. Mật khẩu mẫu, mật khẩu admin và secret không được đưa vào code công khai.

### 3.4.5. Cookie phiên quản trị

Cookie quản trị cloud được tạo với thời hạn và thuộc tính bảo vệ.

```javascript
function sessionCookie(value, maxAge) {
    return `${SESSION_COOKIE}=${value}; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=${maxAge}`;
}
```

`HttpOnly` ngăn JavaScript đọc cookie; `Secure` yêu cầu HTTPS; `SameSite=Strict` hạn chế gửi cookie trong ngữ cảnh cross-site; `Max-Age` giới hạn thời gian sống. Cookie không thay thế xác minh quyền trên mỗi endpoint.

### 3.4.6. Phản hồi JSON của API

Hàm trợ giúp phản hồi thống nhất header JSON, `Cache-Control: no-store` và `X-Content-Type-Options`.

```javascript
function json(statusCode, body, extraHeaders = {}) {
    return {
        statusCode,
        headers: {
            'Content-Type': 'application/json; charset=utf-8',
            'Cache-Control': 'no-store',
            'X-Content-Type-Options': 'nosniff',
            ...extraHeaders
        },
        body: JSON.stringify(body)
    };
}
```

### 3.4.7. Ghi dữ liệu local an toàn hơn

`server.ps1` ghi tệp JSON tạm rồi thay thế tệp dữ liệu chính, giảm nguy cơ để lại tệp chính ở trạng thái ghi dở khi tiến trình bị gián đoạn.

```powershell
$temporaryFile = "$dataFile.tmp"
[System.IO.File]::WriteAllText(
    $temporaryFile,
    $serialized,
    (New-Object System.Text.UTF8Encoding($false))
)
Move-Item -LiteralPath $temporaryFile -Destination $dataFile -Force
```

Local server chỉ lưu đăng ký/doanh thu. Tệp dữ liệu đặt ngoài thư mục web và cần backup phù hợp; endpoint này không phải cơ sở dữ liệu đa người dùng.

### 3.4.8. Cấu hình route Netlify

Trích đoạn cấu hình cho biết thư mục publish, thư mục Functions và ánh xạ API.

```toml
[build]
  publish = "."
  functions = "netlify/functions"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/api/:splat"
  status = 200
  force = true
```

Các redirect khác đưa `/` về trang chính và `/admin` về giao diện quản trị; các đường dẫn nội bộ như `/docs/*` được chặn khỏi public hosting.

## 3.5. Cấu hình hai môi trường backend

### 3.5.1. Chạy local bằng PowerShell

Local server yêu cầu Windows PowerShell, biến `THEOCEAN_ADMIN_EMAIL` và `THEOCEAN_ADMIN_PASSWORD` (ít nhất 12 ký tự), mặc định chỉ bind `127.0.0.1`. Dữ liệu tạo tại `%LOCALAPPDATA%\TheOceanGym\theocean-data.json` hoặc thư mục tùy chọn `THEOCEAN_DATA_DIRECTORY`. Phạm vi local gồm static files, đăng ký, đăng nhập admin, dashboard và doanh thu; không nên dùng để nghiệm thu chức năng cloud.

### 3.5.2. Triển khai cloud

Phương án cloud cần tạo project Supabase; chạy `supabase/schema.sql`; cấu hình `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, email/mật khẩu admin, session secret và rate-limit secret ở môi trường deploy; liên kết repository/site Netlify; build và deploy Functions. Sau khi đổi biến, phải deploy lại và kiểm thử session/API trên domain HTTPS.

### 3.5.3. Ranh giới dữ liệu

| Hạng mục | Local PowerShell | Netlify/Supabase |
|---|---|---|
| Máy chủ | Process PowerShell trên localhost | Netlify Function |
| Nơi lưu đăng ký/doanh thu | Tệp JSON cục bộ | PostgreSQL/Supabase |
| Quản trị admin | Có | Có |
| Hội viên/coach cloud | Không phải mục tiêu của server local | Có trong API cloud |
| Booking, session, chat | Không đầy đủ | Có route/schema tương ứng |
| Chia sẻ nhiều thiết bị | Không | Có khi cấu hình đúng |
| Điều kiện bảo mật | Chỉ localhost; proxy HTTPS nếu mở rộng | HTTPS, secrets, RLS và cấu hình Netlify |

### 3.5.4. Hướng dẫn triển khai có kiểm soát

1. Sao lưu database trước khi thay đổi schema.
2. Tạo project Supabase riêng cho kiểm thử; không dùng production cho dữ liệu thử.
3. Chạy schema và xác minh bảng/index/RLS.
4. Khai báo secrets tại Netlify; không ghi giá trị vào tài liệu.
5. Liên kết đúng site và kiểm tra `netlify.toml`.
6. Deploy bản preview trước; xác minh route `/`, `/admin`, `/api`.
7. Chạy ca đăng nhập, đăng ký, quyền, lịch và dashboard bằng dữ liệu giả.
8. Xem Function logs; loại bỏ thông tin nhạy cảm khỏi ảnh/log.
9. Chỉ đưa production vào sử dụng sau khi có backup, giám sát, HTTPS và người chịu trách nhiệm dữ liệu.

# CHƯƠNG 4. KIỂM THỬ, TỐI ƯU HÓA VÀ TRIỂN KHAI

## 4.1. Môi trường và phương pháp kiểm thử

### 4.1.1. Môi trường đã dùng để chụp giao diện

| Hạng mục | Thông tin |
|---|---|
| Hệ điều hành công việc | Windows |
| Trình duyệt chụp ảnh | Microsoft Edge, chế độ headless |
| Viewport desktop | 1440 × 1000 |
| Viewport mobile | 390 × 844 |
| Nguồn trang | HTML/CSS/JS cục bộ |
| Backend | Không được kết nối trong ảnh chụp `file://` |
| Ngày chụp ảnh | 02/11/2026 |

Ảnh chụp xác nhận trang có thể hiển thị từ tệp cục bộ trong điều kiện chụp này. Ảnh không chứng minh mọi tương tác, domain deploy, backend cloud hay trình duyệt khác hoạt động chính xác.

### 4.1.2. Phân loại kết quả

- **Đạt:** kịch bản chạy đúng kết quả mong đợi, có log/ảnh hoặc dữ liệu đối chiếu.
- **Không đạt:** có lỗi quan sát được và ghi rõ bước tái hiện.
- **Chưa chạy:** chưa thực hiện hoặc thiếu môi trường.
- **Không áp dụng:** không thuộc cấu hình đang kiểm thử, cần nêu lý do.

### 4.1.3. Kiểm thử theo lớp

**Kiểm thử giao diện:** điều hướng, responsive, modal, nhãn, trạng thái rỗng và hiển thị trên trình duyệt mục tiêu.

**Kiểm thử API:** status code, schema request/response, validation, xác thực, phân quyền, rate limit và lỗi dependency.

**Kiểm thử dữ liệu:** ràng buộc, quan hệ, trạng thái, tính duy nhất và nhất quán giữa API với DB.

**Kiểm thử end-to-end:** bắt đầu từ thao tác giao diện, hoàn tất request, kiểm tra dữ liệu lưu và xác nhận phản hồi trong dashboard.

## 4.2. Ca kiểm thử

> Các ca dưới đây là kế hoạch kiểm thử có thể lặp lại. Chỉ các kết quả có bằng chứng trong cột “Kết quả quan sát” được xem là đã chạy.

| ID | Tiền điều kiện / thao tác | Kết quả mong đợi | Kết quả quan sát |
|---|---|---|---|
| UI-01 | Mở trang chính desktop 1440 × 1000 | Điều hướng, hero và CTA hiển thị | Đã chụp ảnh desktop; ảnh trong Phụ lục |
| UI-02 | Mở trang chính mobile 390 × 844 | Không có tràn ngang; CTA sử dụng được | **Không đạt:** ảnh hiện tại có phần nav/hero bị cắt ngang |
| UI-03 | Mở từng liên kết điều hướng | Cuộn đến section đích | Chưa kiểm thử tương tác |
| UI-04 | Mở/đóng modal bằng nút, bàn phím | Modal đóng đúng; focus hợp lý | Chưa kiểm thử |
| UI-05 | Chuyển VI/EN | Nhãn và nội dung tương ứng cập nhật | Chưa kiểm thử toàn trang |
| API-01 | Gửi đăng ký đủ trường hợp lệ | Trả 201, bản ghi tồn tại ở backend | Chưa chạy trên backend |
| API-02 | Bỏ tên hoặc tên ngoài giới hạn | Trả 400; không tạo bản ghi | Chưa chạy |
| API-03 | Điện thoại sai định dạng | Trả 400; có thông báo | Chưa chạy |
| API-04 | Gửi JSON vượt 16 KiB | Server từ chối request | Chưa chạy |
| AUTH-01 | Đăng nhập admin đúng cấu hình | Cookie phiên được đặt; dashboard tải | Chưa chạy cloud |
| AUTH-02 | Đăng nhập sai mật khẩu | Không tạo phiên; trả lỗi phù hợp | Chưa chạy |
| AUTH-03 | Gọi API admin khi không có cookie | Trả 401 | Chưa chạy |
| AUTH-04 | Thử cookie hết hạn/chữ ký sai | Từ chối truy cập | Chưa chạy |
| ROLE-01 | Hội viên đọc lịch của tài khoản khác | API từ chối hoặc không lộ dữ liệu | Chưa chạy |
| ROLE-02 | Coach đọc booking không thuộc mình | API từ chối | Chưa chạy |
| BOOK-01 | Tạo booking dữ liệu hợp lệ | Tạo lịch đúng ngày/coach/member | Chưa chạy |
| BOOK-02 | Tạo lịch xung đột hoặc payload thiếu | Trả lỗi; dữ liệu không bị nhân đôi | Chưa chạy |
| COACH-01 | Gửi hồ sơ ứng tuyển hợp lệ | Bản ghi pending xuất hiện cho admin | Chưa chạy |
| CHAT-01 | Hội viên chat với coach không có booking | Không tạo/không đọc hội thoại trái phép | Chưa chạy |
| ADM-01 | Admin ghi doanh thu trong giới hạn | Ghi nhận, tổng tháng cập nhật | Chưa chạy |
| ADM-02 | Ghi số tiền 0, âm hoặc quá ngưỡng | API từ chối; không cập nhật dashboard | Chưa chạy |
| DEP-01 | Thiếu biến môi trường Supabase | API báo lỗi cấu hình; không giả thành công | Chưa chạy |
| DEP-02 | Database không khả dụng | Có lỗi rõ ràng; log không lộ secrets | Chưa chạy |
| SEC-01 | Gọi API từ origin khác | Endpoint thay đổi dữ liệu từ chối | Chưa chạy |
| SEC-02 | Thử vượt ngưỡng rate limit | API trả 429 theo cấu hình | Chưa chạy |

## 4.3. Đánh giá giao diện và các lỗi quan sát được

### 4.3.1. Kết quả giao diện

Ảnh desktop cho thấy được cấu trúc hero, điều hướng, thông điệp chính và nút hành động. Màu nền tối, ảnh/video và màu nhấn nhất quán với chủ đề thể thao. Các section phía dưới có bố cục nội dung phong phú và nhiều điểm chuyển đổi.

Ảnh viewport 390 px bộc lộ vấn đề bố cục: một phần menu desktop, tiêu đề lớn và các nút CTA không co hoặc xếp lại hoàn toàn; nội dung bị cắt cạnh phải. Đây là lỗi responsive thực tế quan sát được. Cần kiểm tra breakpoint, `min-width`, `white-space`, flex-wrap, kích thước heading, nhóm nút và phần tử fixed. Sau khi sửa cần chụp lại cùng viewport để so sánh trước/sau; không chỉ đặt `overflow-x:hidden` vì có thể che nội dung thay vì giải quyết nguyên nhân.

### 4.3.2. Đánh giá chức năng theo mã nguồn

Repository có các lớp mã cho đăng ký, đăng nhập, dashboard, tài khoản, booking, training session, chat và schema tương ứng. Đây là bằng chứng chức năng được triển khai ở mức mã nguồn. Không có trong báo cáo này log kiểm thử cloud và DB production, vì vậy chưa kết luận tất cả endpoint chạy end-to-end.

### 4.3.3. Tính đúng đắn giữa tài liệu và cấu hình

Điểm dễ nhầm là mô tả toàn bộ backend là Supabase. Thực tế `server.ps1` local lưu đăng ký và doanh thu vào JSON, trong khi Netlify Function dùng Supabase. Tài liệu chạy local và cloud cần giữ tách biệt. Khi cấu hình thiếu biến môi trường, đoạn API cloud hiện có nhánh dự phòng riêng cho `/api/register` trả thành công giả dạng thông báo nhận đăng ký. Hành vi này cần được đánh giá trước khi triển khai thật vì UI có thể báo đã nhận dù dữ liệu chưa được lưu; đề xuất thay bằng lỗi cấu hình rõ ràng hoặc hàng đợi có lưu trữ thực sự.

### 4.3.4. Kiểm tra bảo mật ở mức cấu hình

Điểm cần xác minh trong nghiệm thu gồm: RLS và quyền của khóa service role; cookie HTTPS trên domain thực; giới hạn tần suất; kiểm tra same-origin; việc log không chứa thông tin cá nhân; phục hồi password hash; quyền từng role; trạng thái admin; và đường dẫn dữ liệu cá nhân. Báo cáo này mô tả yêu cầu kiểm tra, không phải kết luận đánh giá bảo mật toàn diện.

## 4.4. Tối ưu hóa hiệu suất

### 4.4.1. Hiện trạng tài nguyên

Ảnh trong `assets/images` có độ phân giải từ 800 × 533 đến 1200 × 1350; dung lượng quan sát được khoảng 61–249 KB mỗi ảnh. Trang dùng video hero và tải Google Fonts bên ngoài; các tài nguyên này có thể tác động đến LCP và trải nghiệm kết nối chậm. File ảnh hiện là JPEG; có thể đánh giá WebP/AVIF, responsive `srcset` và lazy loading cho ảnh dưới màn hình đầu.

### 4.4.2. Kế hoạch đo

1. Chạy Lighthouse trên URL HTTPS production/preview ở cùng cấu hình máy.
2. Ghi ngày, thiết bị mô phỏng, throttling và phiên bản trình duyệt.
3. Lặp mỗi kịch bản ít nhất vài lần và so sánh median, tránh kết luận từ một lần.
4. Lưu báo cáo JSON/HTML cùng commit hoặc phiên bản deploy.
5. Đo LCP, INP, CLS, TBT, kích thước chuyển tải, request count và ảnh/video.
6. Chạy lại sau mỗi nhóm thay đổi và kiểm tra không giảm accessibility/SEO.

### 4.4.3. Cải tiến đề xuất

- Nén ảnh và tạo kích thước phù hợp cho mobile/desktop.
- Thêm `loading="lazy"` cho ảnh nội dung dưới màn hình đầu tiên.
- Cân nhắc video poster, phiên bản dung lượng thấp và giảm tải cho thiết bị yếu.
- Dùng font subset/fallback và cân nhắc self-host font nếu phù hợp giấy phép.
- Tách các tệp CSS/JS theo trách nhiệm và loại bỏ style không dùng.
- Tránh dựng lại toàn bộ danh sách khi chỉ một item thay đổi.
- Đặt cache policy theo loại tài nguyên; không cache response riêng tư.
- Theo dõi endpoint chậm và truy vấn dashboard, thêm index khi có dữ liệu đo.

## 4.5. SEO và tương thích

### 4.5.1. SEO cơ bản trong trang

`index.html` có title, description, keywords, canonical, Open Graph và Twitter Card. Đây là cơ sở chia sẻ liên kết và mô tả trang. Nội dung cần đảm bảo title/description khớp nội dung thực; canonical cần đúng URL chính thức. `admin.html` đặt `noindex, nofollow`, phù hợp trang công cụ quản trị.

### 4.5.2. Các điểm cần tiếp tục rà soát

- Mỗi ảnh nội dung cần alt mô tả; avatar trang trí có thể dùng alt rỗng.
- Kiểm tra duy nhất một H1 có ý nghĩa và thứ bậc heading không nhảy tùy tiện.
- Rà soát link ngoài có `rel`/`target` an toàn.
- Tạo sitemap/robots phù hợp khi website chính thức có nội dung ổn định.
- Kiểm tra canonical, OG image và social preview trên URL production.
- Rà soát text tiếng Anh và toàn bộ nội dung động khi đổi ngôn ngữ.
- Kiểm tra trên Chromium, Firefox và Safari/WebKit nếu thuộc phạm vi hỗ trợ.

## 4.6. Triển khai lên hosting và server

### 4.6.1. Triển khai Netlify

1. Tạo/định danh site Netlify và kết nối repository.
2. Xác nhận `publish = "."`, `functions = "netlify/functions"` và Node 20.
3. Tạo project Supabase riêng; chạy và xác minh schema.
4. Đặt biến môi trường cần thiết trong settings Netlify; tuyệt đối không commit giá trị.
5. Deploy preview, mở trang chính và admin, kiểm tra route API.
6. Kiểm thử đăng ký, xác thực, phân quyền, lịch và dashboard.
7. Xem Function logs và sửa lỗi trước production deploy.
8. Tạo backup dữ liệu và ghi nhận phiên bản deploy.

Domain production ghi trong metadata của trang là `https://theoceangym.netlify.app/`. Báo cáo không khẳng định URL hiện hoạt động trong môi trường internet tại thời điểm người đọc; cần kiểm tra trực tiếp trước khi nộp.

### 4.6.2. Chạy local

Chạy local bằng `server.ps1` cần thiết lập email và mật khẩu admin trước khi khởi động. Server mặc định bind loopback, lưu tệp JSON riêng ngoài web root và không nên mở trực tiếp lên Internet. Nếu có reverse proxy HTTPS, cần thiết lập cấu hình tương ứng và đánh giá lại rủi ro. Hướng dẫn chi tiết nằm ở `docs/backend-setup.md`.

### 4.6.3. Kiểm tra sau triển khai

- Trang chính mở bằng HTTPS, ảnh/video/CSS/JS tải thành công.
- `/admin` chuyển tới đúng trang quản trị và không bị index.
- `/api` route đến Function chứ không trả tệp tĩnh.
- Cookie có thuộc tính phù hợp theo HTTPS.
- Cơ sở dữ liệu khớp schema và RLS.
- Form test tạo bản ghi trong môi trường kiểm thử.
- Admin thao tác cập nhật dữ liệu và dashboard phản ánh đúng.
- Thiếu biến môi trường hoặc DB lỗi không tạo trạng thái thành công giả.
- Backup/restore được thử trước khi lưu dữ liệu thật.

# CHƯƠNG 5. KẾT LUẬN, HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN

## 5.1. Kết quả đạt được

Đề tài đã xây dựng cấu trúc website giới thiệu The Ocean Gym với các nhóm nội dung về không gian, chương trình, coach, cộng đồng và bảng giá. Các hình thức chuyển đổi gồm đăng ký trải nghiệm và khảo sát mục tiêu. Mã nguồn có giao diện quản trị và các luồng phục vụ hội viên, coach, ứng viên và admin.

Về kỹ thuật, dự án tổ chức HTML/CSS/JavaScript ở phía trình duyệt; định tuyến API serverless bằng Netlify Functions; khai báo dữ liệu PostgreSQL trong Supabase schema; và có server PowerShell phục vụ chạy local giới hạn. Các cơ chế được thể hiện trong mã gồm kiểm tra đầu vào, cookie phiên, hash mật khẩu, giới hạn request và các trường/ràng buộc dữ liệu.

Về tài liệu, báo cáo bổ sung sitemap, kiến trúc, mô hình dữ liệu, mô tả luồng, code mẫu, bộ ca kiểm thử, ảnh giao diện và phương án triển khai. Điểm quan trọng là phân biệt các chức năng đã quan sát với những chức năng mới chỉ được xác nhận trong mã nguồn.

## 5.2. Đánh giá mức độ hoàn thành mục tiêu

| Mục tiêu | Mức độ theo mã nguồn/bằng chứng hiện có | Nội dung còn thiếu |
|---|---|---|
| Trang giới thiệu thương hiệu và dịch vụ | Có trong trang chính; đã chụp ảnh desktop | Kiểm chứng nội dung chính thức và tương tác |
| Giao diện responsive | Có style và media query ở một số trang | Ảnh mobile cho thấy tràn ngang; cần sửa |
| Biểu mẫu đăng ký | Có route cloud/local trong mã | Chưa xác minh lưu DB trên cloud |
| Tài khoản hội viên/coach | Có route cloud và giao diện | Chưa chạy test nhiều role end-to-end |
| Dashboard quản trị | Có UI và API/data path | Chưa nghiệm thu trên môi trường deploy |
| Lưu trữ dùng chung | Có Supabase schema/function | Cần xác minh secrets, RLS, schema, production |
| Hiệu năng/SEO | Có metadata và tài nguyên tĩnh | Chưa có Lighthouse/Pagespeed report |
| Triển khai | Có cấu hình Netlify và hướng dẫn local/cloud | Cần xác nhận URL và log production |

## 5.3. Hạn chế

1. Giao diện di động tại viewport 390 × 844 còn hiện tượng tràn/cắt nội dung.
2. Trang chính có lượng nội dung và JavaScript lớn; một số style/logic còn nội tuyến.
3. Dữ liệu localStorage và cloud có phạm vi khác nhau; người dùng có thể hiểu nhầm trạng thái đồng bộ.
4. Local server chỉ bao phủ nghiệp vụ admin cơ bản, không cung cấp mọi chức năng trong Function cloud.
5. Tài liệu và schema cần được giữ đồng bộ khi endpoint hoặc cột DB thay đổi.
6. Chưa có kết quả kiểm thử production, kiểm thử nhiều trình duyệt, kiểm thử tải hoặc đo Core Web Vitals.
7. Nội dung mẫu, ảnh, tên, review và claim cần được chủ sở hữu phê duyệt trước khi công khai.
8. Chưa tích hợp thanh toán, email/SMS, CMS, backup tự động có kiểm chứng và quy trình xử lý yêu cầu dữ liệu cá nhân.

## 5.4. Hướng phát triển

### Giai đoạn 1 — Hoàn thiện giao diện và kiểm thử cơ bản

- Sửa tràn ngang mobile bằng kiểm tra nguyên nhân ở nav, heading, button group và phần tử fixed.
- Kiểm tra từng modal, form, trạng thái loading, thành công và lỗi.
- Rà soát bàn phím, focus, alt, label, contrast và `prefers-reduced-motion`.
- Tách testable functions khỏi script nội tuyến; thêm lint/format/check syntax.

### Giai đoạn 2 — Ổn định backend và dữ liệu

- Chốt một môi trường cloud kiểm thử và viết API tests.
- Thêm kiểm thử role-based và xác nhận quyền truy cập từng bản ghi.
- Quản lý migration có phiên bản và backup trước khi áp dụng.
- Xem lại hành vi khi thiếu cấu hình: không báo thành công nếu không lưu được.
- Định nghĩa chuẩn đồng bộ và xung đột khi import dữ liệu localStorage.
- Bổ sung audit log cho thao tác cấp/khóa/xóa tài khoản và doanh thu.

### Giai đoạn 3 — Mở rộng nghiệp vụ

- Quản lý gói tập, hạn dùng và số buổi.
- Thanh toán qua đơn vị phù hợp, có kiểm soát trạng thái webhook.
- Lịch làm việc coach, xác nhận/hủy lịch và nhắc lịch.
- Email thông báo xác nhận và quên mật khẩu.
- Báo cáo hoạt động theo khoảng thời gian, loại gói và coach.
- CMS để cập nhật nội dung mà không sửa source trực tiếp.

### Giai đoạn 4 — Vận hành, hiệu năng và quyền riêng tư

- Thiết lập giám sát lỗi API, cảnh báo và chính sách lưu log.
- Định kỳ kiểm thử backup/restore.
- Tối ưu ảnh/video, cache và truy vấn theo dữ liệu đo.
- Viết thông báo quyền riêng tư, thời hạn lưu và quy trình yêu cầu xóa dữ liệu.
- Thực hiện đánh giá bảo mật độc lập trước khi xử lý thông tin hội viên thật.

## 5.5. Kết luận

The Ocean Gym thể hiện hướng tiếp cận kết hợp giữa website giới thiệu và một số nghiệp vụ vận hành. Sản phẩm tạo nền tảng về bố cục, nội dung và kiến trúc để phát triển tiếp; đồng thời cho thấy việc thêm tài khoản, lịch, chat và dashboard kéo theo yêu cầu nghiêm túc về quyền truy cập, dữ liệu và kiểm thử.

Mục tiêu thiết kế và tổ chức các luồng đã có nền tảng trong mã nguồn. Tuy nhiên, bằng chứng hiện có chưa đủ để kết luận toàn bộ hệ thống cloud, responsive mobile, hiệu năng và bảo mật đã được nghiệm thu. Bước tiếp theo cần ưu tiên sửa lỗi giao diện mobile đã quan sát, chạy test end-to-end trên Supabase/Netlify kiểm thử, ghi log/ảnh minh chứng và xác nhận nội dung chính thức với chủ sở hữu.

# TÀI LIỆU THAM KHẢO

> Ngày truy cập tài liệu web: 02/11/2026. Cần điều chỉnh kiểu trích dẫn theo quy định của giảng viên/khoa.

1. WHATWG, *HTML Living Standard*, https://html.spec.whatwg.org/
2. MDN Web Docs, *HTML*, https://developer.mozilla.org/docs/Web/HTML
3. MDN Web Docs, *CSS*, https://developer.mozilla.org/docs/Web/CSS
4. MDN Web Docs, *JavaScript*, https://developer.mozilla.org/docs/Web/JavaScript
5. Tailwind CSS, *Documentation*, https://tailwindcss.com/docs
6. Netlify, *Functions overview*, https://docs.netlify.com/functions/overview/
7. Netlify, *Configuration file*, https://docs.netlify.com/configure-builds/file-based-configuration/
8. Supabase, *Database documentation*, https://supabase.com/docs/guides/database/overview
9. PostgreSQL Global Development Group, *PostgreSQL Documentation*, https://www.postgresql.org/docs/
10. W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*, https://www.w3.org/TR/WCAG22/
11. web.dev, *Web Vitals*, https://web.dev/articles/vitals
12. Microsoft, *PowerShell documentation*, https://learn.microsoft.com/powershell/
13. The Ocean Gym, mã nguồn dự án: `html/index.html`, `html/admin.html`, `js/ocean-app.js`, `js/admin.js`, `netlify/functions/api.js`, `supabase/schema.sql`, `netlify.toml`, `server.ps1`.
14. The Ocean Gym, tài liệu cấu hình: `docs/backend-setup.md`, `docs/netlify-functions-setup.md`.

# PHỤ LỤC A. DANH MỤC ẢNH VÀ SƠ ĐỒ

| Mã | Nội dung | Tệp |
|---|---|---|
| A-01 | Trang chủ desktop | `docs/report-assets/homepage-desktop.png` |
| A-02 | Trang chủ mobile và hiện tượng overflow | `docs/report-assets/homepage-mobile.png` |
| A-03 | Sitemap và vai trò | `docs/report-assets/sitemap.png` |
| A-04 | Kiến trúc triển khai | `docs/report-assets/architecture.png` |
| A-05 | Luồng đăng ký | `docs/report-assets/registration-flow.png` |
| A-06 | Mô hình dữ liệu khái quát | `docs/report-assets/data-model.png` |
| A-07 | Không gian tập sức mạnh | `assets/images/gym-floor-strength.jpg` |
| A-08 | Khu cardio | `assets/images/gym-floor-cardio.jpg` |
| A-09 | Khu recovery | `assets/images/gym-floor-recovery.jpg` |
| A-10 | Huấn luyện viên | `assets/images/coach-hai.jpg`, `coach-thao.jpg`, `coach-huy.jpg` |

## A.1. Không gian tập luyện

![Khu vực tập sức mạnh](../assets/images/gym-floor-strength.jpg)

**Hình A.1.** Ảnh khu vực tập sức mạnh trong thư mục tài nguyên dự án.

![Khu vực cardio](../assets/images/gym-floor-cardio.jpg)

**Hình A.2.** Ảnh khu vực cardio trong thư mục tài nguyên dự án.

![Khu vực phục hồi](../assets/images/gym-floor-recovery.jpg)

**Hình A.3.** Ảnh khu vực recovery trong thư mục tài nguyên dự án.

## A.2. Hồ sơ huấn luyện viên minh họa

![Ảnh huấn luyện viên Hải](../assets/images/coach-hai.jpg)

**Hình A.4.** Ảnh coach có trong thư mục tài nguyên. Cần xác nhận quyền sử dụng và nội dung hồ sơ trước khi public.

![Ảnh huấn luyện viên Thảo](../assets/images/coach-thao.jpg)

**Hình A.5.** Ảnh coach có trong thư mục tài nguyên.

![Ảnh huấn luyện viên Huy](../assets/images/coach-huy.jpg)

**Hình A.6.** Ảnh coach có trong thư mục tài nguyên.

# PHỤ LỤC B. MA TRẬN ĐỐI CHIẾU YÊU CẦU

| Yêu cầu | Thành phần mã nguồn liên quan | Minh chứng cần lưu khi nghiệm thu |
|---|---|---|
| Nội dung trang chủ | `html/index.html`, `css/` | Ảnh desktop/mobile, kiểm tra link |
| Hiển thị coach | `js/ocean-app.js`, `api.js` | API response đã loại dữ liệu nhạy cảm |
| Đăng ký tư vấn | `api.js` hoặc `server.ps1` | Request/response + bản ghi kiểm thử |
| Đăng nhập | `api.js`, `ocean-app.js` | Kiểm thử đúng/sai, cookie thuộc tính |
| Đặt lịch | `api.js`, `schema.sql` | Bản ghi booking và kiểm tra quyền |
| Hồ sơ ứng tuyển | `api.js`, `schema.sql` | Trạng thái pending và admin xử lý |
| Dashboard | `admin.html`, `admin.js`, API | Số liệu đối chiếu với DB |
| Doanh thu | API admin, bảng `revenue` | Tạo record giả và xác nhận tổng tháng |
| Chat | account/admin chat routes, `messages`/`conversations` | Kiểm thử role và hội thoại |
| Triển khai | `netlify.toml`, docs | URL preview, version deploy, logs |

# PHỤ LỤC C. CHECKLIST TRƯỚC KHI NỘP VÀ ĐƯA LÊN MẠNG

- [ ] Điền trường, khoa, học phần, giảng viên, sinh viên, mã số và lớp.
- [ ] Xác nhận nội dung thương hiệu, giá, liên hệ, giờ hoạt động và tên/ảnh coach.
- [ ] Kiểm tra quyền sử dụng từng ảnh và nội dung review.
- [ ] Sửa tràn ngang ở viewport 390 px; chụp ảnh lại cùng kích thước.
- [ ] Kiểm thử menu, modal, form, chuyển ngôn ngữ, validation và trạng thái lỗi.
- [ ] Tạo Supabase project kiểm thử, chạy schema và xác nhận RLS.
- [ ] Deploy Netlify preview với secrets chỉ đặt trong settings.
- [ ] Kiểm thử login đúng/sai, cookie, role, booking, chat và admin.
- [ ] Gửi đăng ký test và xác minh dữ liệu được lưu đúng một lần.
- [ ] Kiểm tra các route khi thiếu cấu hình; loại bỏ phản hồi thành công giả.
- [ ] Chạy Lighthouse và lưu kết quả có môi trường/ngày/phiên bản.
- [ ] Rà soát accessibility, alt text, keyboard focus và contrast.
- [ ] Chụp minh chứng đã che thông tin cá nhân và secrets.
- [ ] Cập nhật bảng kết quả kiểm thử; không để “chưa chạy” nếu đã nghiệm thu.
- [ ] Backup và thử restore trước khi dùng dữ liệu thật.

# PHỤ LỤC D. THUẬT NGỮ

| Thuật ngữ | Giải thích |
|---|---|
| API | Giao diện để các thành phần phần mềm trao đổi dữ liệu |
| Backend | Phần xử lý phía máy chủ |
| Frontend | Phần giao diện và logic chạy trong trình duyệt |
| Responsive | Khả năng thích nghi giao diện theo kích thước màn hình |
| Serverless Function | Hàm backend được nền tảng chạy khi có request |
| Supabase | Dịch vụ backend cung cấp PostgreSQL và các API liên quan |
| RLS | Row Level Security, chính sách giới hạn dòng dữ liệu trong PostgreSQL |
| Session | Trạng thái xác thực người dùng trong một khoảng thời gian |
| Hash mật khẩu | Biểu diễn một chiều dùng để xác minh, không lưu mật khẩu rõ |
| localStorage | Kho khóa/giá trị phía trình duyệt, không tự đồng bộ giữa thiết bị |
| Endpoint | Đường dẫn API cho một thao tác |
| Viewport | Vùng trang web đang hiển thị trong cửa sổ trình duyệt |
| LCP | Thời gian hiển thị phần tử nội dung lớn nhất |
| INP | Độ trễ phản hồi tương tác |
| CLS | Mức độ dịch chuyển bố cục không mong muốn |

# PHỤ LỤC E. HƯỚNG DẪN CẬP NHẬT KẾT QUẢ KIỂM THỬ

Với mỗi ca kiểm thử, người thực hiện ghi ngày, môi trường, commit/deploy ID, dữ liệu giả đã dùng, bước chạy, kết quả mong đợi, kết quả thực tế và đường dẫn ảnh/log. Nếu ca không chạy được, ghi nguyên nhân thay vì để trống. Nếu phát hiện lỗi, ghi bước tái hiện tối thiểu và mức độ ảnh hưởng.

Không chụp email/mật khẩu/điện thoại thật hoặc giá trị secret. Khi cần kiểm tra dữ liệu cá nhân, sử dụng tài khoản kiểm thử. Không sửa cột kết quả của báo cáo thành “Đạt” chỉ vì endpoint tồn tại hoặc trang nhìn thấy được; cần kiểm tra trạng thái HTTP, dữ liệu ghi nhận và hành vi quyền tương ứng.

