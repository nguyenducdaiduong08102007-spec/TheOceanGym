# BÁO CÁO ĐỒ ÁN

## THIẾT KẾ VÀ XÂY DỰNG WEBSITE THE OCEAN GYM

**Trường:** [Tên trường]  
**Khoa/Bộ môn:** [Tên khoa/bộ môn]  
**Học phần:** [Tên học phần]  
**Giảng viên hướng dẫn:** [Họ tên giảng viên]  
**Sinh viên thực hiện:** [Họ tên]  
**Mã số sinh viên:** [Mã số]  
**Lớp:** [Tên lớp]  
**Thời gian thực hiện:** [Tháng/năm]

> **Lưu ý trước khi nộp:** Điền các thông tin trong ngoặc vuông; bổ sung ảnh giao diện, ảnh triển khai và kết quả kiểm thử thực tế. Bản này được soạn dựa trên mã nguồn hiện có, không giả định số liệu người dùng hay kết quả đo hiệu năng.

## TÓM TẮT

Đề tài tập trung thiết kế và xây dựng website giới thiệu, tư vấn và hỗ trợ vận hành cho The Ocean Gym, mô hình phòng tập cá nhân tại Thủ Đức. Khác với một trang giới thiệu chỉ cung cấp thông tin tĩnh, website được tổ chức thành nhiều khu vực phục vụ cả khách truy cập, hội viên, huấn luyện viên và quản trị viên.

Giao diện giới thiệu không gian phòng tập, các chương trình luyện tập, đội ngũ huấn luyện viên, cộng đồng và bảng giá. Người quan tâm có thể xem lộ trình phù hợp và gửi yêu cầu tư vấn. Các luồng dành cho tài khoản hỗ trợ đăng nhập hội viên/huấn luyện viên, đặt lịch tập, xem thông tin buổi tập và trao đổi tin nhắn. Khu vực quản trị cung cấp chức năng theo dõi yêu cầu tư vấn, tài khoản, hồ sơ ứng tuyển huấn luyện viên và doanh thu.

Hệ thống được xây dựng bằng HTML, CSS và JavaScript ở phía trình duyệt; một số kiểu giao diện sử dụng Tailwind CSS đã biên dịch. Phần API được triển khai theo mô hình Netlify Functions, kết nối Supabase để lưu trữ dữ liệu trên PostgreSQL. Một số dữ liệu giao diện vẫn sử dụng localStorage ở phía trình duyệt, do đó cần phân biệt rõ dữ liệu đồng bộ qua API với dữ liệu lưu cục bộ.

**Từ khóa:** thiết kế website, phòng tập cá nhân, HTML, CSS, JavaScript, Netlify Functions, Supabase.

## MỤC LỤC

1. Chương 1: Giới thiệu đề tài và phân tích yêu cầu  
2. Chương 2: Khảo sát cơ sở lý thuyết và các hệ thống liên quan  
3. Chương 3: Thiết kế và triển khai website  
4. Chương 4: Kiểm thử, đánh giá và triển khai website  
5. Chương 5: Kết luận và hướng phát triển

# CHƯƠNG 1: GIỚI THIỆU ĐỀ TÀI VÀ PHÂN TÍCH YÊU CẦU

## 1.1. Giới thiệu chung

Trong hoạt động kinh doanh dịch vụ, website là một kênh quan trọng để giới thiệu thương hiệu, cung cấp thông tin và tiếp nhận nhu cầu của khách hàng. Đối với phòng tập thể hình, khách hàng thường muốn tìm hiểu chương trình tập, huấn luyện viên, không gian, chi phí và cách đăng ký trước khi quyết định trải nghiệm. Nếu những thông tin này nằm rải rác ở nhiều kênh, khách hàng có thể mất thời gian tìm kiếm; phía phòng tập cũng khó quản lý yêu cầu và phản hồi một cách thống nhất.

The Ocean Gym được định hướng là mô hình private gym tại Thủ Đức, tập trung vào trải nghiệm tập luyện có hướng dẫn và không gian riêng tư. Từ nhu cầu đó, đề tài xây dựng website vừa đóng vai trò giới thiệu dịch vụ, vừa hỗ trợ một số quy trình tương tác giữa khách hàng, hội viên, huấn luyện viên và quản trị viên.

Đề tài có ý nghĩa thực tiễn ở việc vận dụng kiến thức thiết kế giao diện, lập trình web phía trình duyệt, xây dựng API và tích hợp cơ sở dữ liệu vào một sản phẩm cụ thể. Sản phẩm cũng tạo cơ sở để mở rộng các chức năng quản lý hoạt động phòng tập trong tương lai.

## 1.2. Mục tiêu và nhiệm vụ của đề tài

### Mục tiêu

- Xây dựng website có giao diện nhất quán với hình ảnh thương hiệu The Ocean Gym.
- Trình bày thông tin về không gian, chương trình tập, huấn luyện viên, cộng đồng và bảng giá.
- Tạo các luồng tương tác để khách hàng gửi yêu cầu tư vấn, hội viên đặt lịch và huấn luyện viên theo dõi hoạt động liên quan.
- Cung cấp khu vực quản trị để hỗ trợ xử lý yêu cầu, hồ sơ ứng tuyển, tài khoản và thông tin doanh thu.
- Tổ chức mã nguồn theo hướng có thể triển khai website tĩnh cùng API serverless và cơ sở dữ liệu đám mây.

### Nhiệm vụ thực hiện

1. Khảo sát nhu cầu thông tin của khách truy cập và các vai trò sử dụng hệ thống.
2. Xác định yêu cầu chức năng, yêu cầu phi chức năng và phạm vi của sản phẩm.
3. Thiết kế bố cục giao diện cho màn hình máy tính và thiết bị di động.
4. Xây dựng các trang và tương tác bằng HTML, CSS, JavaScript.
5. Xây dựng API bằng Netlify Functions và kết nối Supabase.
6. Kiểm tra các luồng chính, ghi nhận lỗi và hoàn thiện tài liệu triển khai.

## 1.3. Phạm vi và giới hạn

### Phạm vi

- Website giới thiệu The Ocean Gym với giao diện tiếng Việt và tùy chọn tiếng Anh.
- Các nội dung chính gồm chương trình tập, không gian, huấn luyện viên, cộng đồng và bảng giá.
- Biểu mẫu đăng ký trải nghiệm/tư vấn và biểu mẫu ứng tuyển huấn luyện viên.
- Các luồng tài khoản hội viên, huấn luyện viên và quản trị viên được thể hiện trong mã nguồn.
- Các chức năng đặt lịch, ghi nhận buổi tập, hội thoại và quản lý một số thông tin vận hành thông qua API.
- Phương án triển khai gồm chế độ chạy cục bộ và cấu hình Netlify Functions kết nối Supabase.

### Giới hạn

- Đề tài tập trung vào website; không xây dựng ứng dụng di động riêng hoặc hệ thống thanh toán trực tuyến.
- Nội dung, hình ảnh, đánh giá và bài viết mẫu trên giao diện cần được thay bằng dữ liệu chính thức trước khi đưa vào sử dụng.
- Một số dữ liệu giao diện được lưu bằng localStorage; không nên xem đây là dữ liệu dùng chung giữa nhiều thiết bị.
- Chức năng phụ thuộc Supabase và Netlify chỉ hoạt động đầy đủ khi các dịch vụ, schema và biến môi trường được cấu hình đúng.
- Báo cáo chưa đưa ra số liệu tải trang, khả năng chịu tải hay mức độ hài lòng vì chưa có kết quả đo và khảo sát thực tế kèm theo.

## 1.4. Phân tích yêu cầu

### 1.4.1. Yêu cầu chức năng

| Nhóm người dùng | Yêu cầu chức năng chính |
|---|---|
| Khách truy cập | Xem thông tin phòng tập, chương trình, huấn luyện viên, bảng giá; chuyển ngôn ngữ; tìm lộ trình phù hợp; gửi yêu cầu tư vấn. |
| Hội viên | Đăng nhập, cập nhật thông tin đăng nhập, đặt lịch với huấn luyện viên, xem lịch/buổi tập, gửi đánh giá và trao đổi theo các luồng được cấp quyền. |
| Huấn luyện viên | Đăng nhập, quản lý thông tin hồ sơ liên quan, xem lịch đặt và cập nhật thông tin buổi tập theo quyền được cấp. |
| Ứng viên huấn luyện viên | Gửi hồ sơ ứng tuyển để quản trị viên xem xét. |
| Quản trị viên | Đăng nhập; theo dõi yêu cầu tư vấn; quản lý tài khoản và hồ sơ ứng tuyển; theo dõi hội thoại; ghi nhận và xem thống kê doanh thu. |

### 1.4.2. Yêu cầu phi chức năng

- **Dễ sử dụng:** điều hướng cần rõ ràng, biểu mẫu có nhãn và thông báo khi dữ liệu không hợp lệ.
- **Responsive:** bố cục cần thích ứng với màn hình máy tính và thiết bị di động.
- **Tính nhất quán:** màu sắc, kiểu chữ và thành phần tương tác cần thống nhất với nhận diện thương hiệu.
- **Bảo mật:** thông tin bí mật của backend không đặt trong mã chạy ở trình duyệt; các API cần kiểm tra dữ liệu và quyền truy cập.
- **Khả năng bảo trì:** mã giao diện, xử lý ứng dụng, API và cấu hình triển khai được phân chia theo thư mục/chức năng.
- **Khả năng triển khai:** website tĩnh và API cần có cấu hình phù hợp với môi trường chạy thực tế.
- **Khả năng tương thích:** cần kiểm thử trên các trình duyệt và kích thước màn hình mục tiêu trước khi nghiệm thu.

## 1.5. Cấu trúc báo cáo

Báo cáo gồm năm chương. Chương 1 giới thiệu đề tài và phân tích yêu cầu. Chương 2 trình bày cơ sở lý thuyết, công nghệ và các giải pháp liên quan. Chương 3 mô tả kiến trúc, thiết kế và quá trình triển khai website. Chương 4 đề xuất và ghi nhận hoạt động kiểm thử, đánh giá, triển khai. Chương 5 tổng kết kết quả và nêu hướng phát triển.

# CHƯƠNG 2: KHẢO SÁT CƠ SỞ LÝ THUYẾT VÀ CÁC HỆ THỐNG LIÊN QUAN

## 2.1. Cơ sở lý thuyết

### 2.1.1. Website và mô hình client-server

Website gồm phần giao diện được trình duyệt tải và hiển thị cho người dùng, cùng các dịch vụ phía máy chủ xử lý những yêu cầu cần xác thực hoặc lưu trữ dữ liệu. Trình duyệt gửi yêu cầu đến API; API kiểm tra dữ liệu, quyền truy cập, sau đó đọc hoặc cập nhật cơ sở dữ liệu và trả về kết quả.

Trong đề tài, các trang HTML, CSS và JavaScript đảm nhiệm phần giao diện. Các thao tác cần dùng dữ liệu dùng chung được gửi đến API. Cách phân chia này cho phép cập nhật nội dung giao diện độc lập tương đối với xử lý dữ liệu phía máy chủ.

### 2.1.2. Thiết kế giao diện và trải nghiệm người dùng

Giao diện cần giúp người dùng nhận biết nhanh nội dung, hành động chính và trạng thái sau mỗi thao tác. Những nguyên tắc được áp dụng trong đề tài gồm phân cấp tiêu đề, nhóm nội dung theo khu vực, sử dụng lời kêu gọi hành động cho đăng ký, và cung cấp điều hướng cho các phần chính của trang.

Thiết kế responsive giúp bố cục thích ứng theo chiều rộng màn hình. Các thành phần như menu di động, lưới nội dung và hộp thoại cần được kiểm tra ở nhiều kích thước, đặc biệt với biểu mẫu và bảng quản trị.

### 2.1.3. API và xử lý dữ liệu

API cung cấp điểm giao tiếp giữa giao diện và backend. Các yêu cầu thường sử dụng phương thức HTTP phù hợp như GET để đọc dữ liệu, POST để tạo dữ liệu, PATCH để cập nhật và DELETE để xóa. Dữ liệu trao đổi trong các luồng của hệ thống được xử lý dưới dạng JSON.

Phía máy chủ cần kiểm tra kiểu dữ liệu, độ dài và định dạng trước khi ghi cơ sở dữ liệu. Kết quả trả về cần thể hiện rõ thành công hoặc lỗi để giao diện thông báo phù hợp.

### 2.1.4. Cơ sở dữ liệu quan hệ

Cơ sở dữ liệu quan hệ tổ chức dữ liệu thành các bảng có cấu trúc và liên kết. Schema của dự án có các nhóm dữ liệu như hội viên, huấn luyện viên, đăng ký tư vấn, lịch đặt, buổi tập, hội thoại, tin nhắn, đánh giá và doanh thu. Khóa chính định danh bản ghi; các ràng buộc và chỉ mục hỗ trợ tính toàn vẹn và tra cứu.

### 2.1.5. Xác thực và bảo vệ dữ liệu

Chức năng cần xác thực không nên chỉ dựa vào trạng thái giao diện. Máy chủ phải kiểm tra phiên đăng nhập và quyền của vai trò đối với từng yêu cầu. Bí mật triển khai như khóa dịch vụ và mật khẩu quản trị được cấu hình qua biến môi trường. Mật khẩu tài khoản cần lưu dưới dạng giá trị băm thay vì văn bản rõ.

## 2.2. Công nghệ sử dụng

| Công nghệ | Vai trò trong đề tài |
|---|---|
| HTML | Xây dựng cấu trúc nội dung và biểu mẫu trên các trang. |
| CSS | Tạo bố cục, màu sắc, hiệu ứng và điều chỉnh giao diện theo kích thước màn hình. |
| Tailwind CSS | Hỗ trợ xây dựng các lớp giao diện; tệp CSS sử dụng thực tế đã được biên dịch sẵn. |
| JavaScript | Xử lý tương tác giao diện, trạng thái, biểu mẫu và giao tiếp với API. |
| Node.js | Môi trường thực thi các Netlify Functions. |
| Netlify Functions | Cung cấp API serverless cho các luồng backend. |
| Supabase / PostgreSQL | Lưu trữ dữ liệu có cấu trúc và cung cấp API cơ sở dữ liệu cho backend. |
| Git | Quản lý phiên bản mã nguồn. |

## 2.3. Khảo sát giải pháp liên quan

Một website phòng tập cơ bản thường tập trung vào giới thiệu địa chỉ, dịch vụ, bảng giá và thông tin liên hệ. Cách tiếp cận này dễ triển khai nhưng có thể chưa hỗ trợ tốt quy trình tiếp nhận yêu cầu, đặt lịch hoặc tương tác giữa các vai trò.

Ở hướng ngược lại, một hệ thống quản lý phòng tập đầy đủ có thể bao gồm thanh toán, quản lý gói hội viên, điểm danh, lịch làm việc, báo cáo và phân quyền chi tiết. Tuy nhiên, phạm vi này lớn hơn đáng kể so với mục tiêu của một website giới thiệu kết hợp một số luồng nghiệp vụ cốt lõi.

Đề tài chọn giải pháp trung gian: ưu tiên trải nghiệm giới thiệu và đăng ký, đồng thời xây dựng một số chức năng quản lý tài khoản, lịch tập, hội thoại và quản trị. Việc giới hạn phạm vi giúp tập trung vào các luồng có giá trị trực tiếp với khách hàng và nhân sự phòng tập.

## 2.4. Lựa chọn giải pháp

HTML, CSS và JavaScript phù hợp với cấu trúc website hiện có, không yêu cầu framework frontend bổ sung. Tailwind CSS được biên dịch trước để trang không phải tải trình biên dịch Tailwind runtime. Netlify Functions phù hợp với các endpoint API cần triển khai cùng website tĩnh. Supabase cung cấp PostgreSQL và hỗ trợ lưu trữ dữ liệu dùng chung giữa các phiên truy cập.

Giải pháp này có chi phí vận hành và độ phức tạp khởi đầu thấp hơn một backend máy chủ luôn chạy. Đổi lại, hệ thống phụ thuộc vào cấu hình dịch vụ đám mây, giới hạn của nền tảng serverless và việc thiết lập biến môi trường chính xác.

# CHƯƠNG 3: THIẾT KẾ VÀ TRIỂN KHAI WEBSITE

## 3.1. Kiến trúc tổng thể

Hệ thống được chia thành ba lớp:

1. **Lớp giao diện:** trang chính và trang quản trị trong thư mục `html`, xử lý tương tác trong thư mục `js`, kiểu giao diện trong thư mục `css`.
2. **Lớp API:** Netlify Function trong `netlify/functions`, tiếp nhận yêu cầu, xác thực, kiểm tra dữ liệu và gọi cơ sở dữ liệu.
3. **Lớp dữ liệu:** Supabase PostgreSQL, lưu các dữ liệu nghiệp vụ như yêu cầu tư vấn, tài khoản, lịch đặt, hội thoại và doanh thu.

Luồng tổng quát: người dùng thao tác trên trình duyệt → JavaScript gửi yêu cầu đến API → API kiểm tra phiên và dữ liệu → API truy vấn Supabase → kết quả được trả về giao diện.

Một số dữ liệu nội dung/trải nghiệm ở phía trình duyệt sử dụng localStorage. Vì vậy, localStorage không thay thế cơ sở dữ liệu dùng chung và dữ liệu ở đó có thể chỉ tồn tại trên trình duyệt hiện tại.

## 3.2. Thiết kế chức năng

### 3.2.1. Trang giới thiệu

Trang chính được tổ chức thành các khu vực:

- Thanh điều hướng đến chương trình, huấn luyện viên, không gian, cộng đồng và bảng giá.
- Khu vực mở đầu giới thiệu thương hiệu và hành động đăng ký trải nghiệm.
- Nội dung giới thiệu định hướng tập luyện và không gian phòng tập.
- Danh sách chương trình tập và thông tin huấn luyện viên.
- Khu vực cộng đồng, bảng giá và câu hỏi/biểu mẫu tương tác.
- Hộp thoại đăng ký, đăng nhập, đặt lịch, đánh giá và các cổng thông tin theo vai trò.

Website có nội dung tiếng Việt và tiếng Anh. Việc chuyển ngôn ngữ cần được kiểm tra với toàn bộ nhãn, thông báo và nội dung động để tránh trường hợp chỉ một phần trang được dịch.

### 3.2.2. Vai trò người dùng

- **Khách truy cập:** xem thông tin công khai và gửi yêu cầu.
- **Hội viên:** sử dụng chức năng liên quan đến lịch tập, buổi tập và tương tác được cấp quyền.
- **Huấn luyện viên:** theo dõi lịch, hồ sơ và các tương tác liên quan đến mình.
- **Quản trị viên:** xử lý dữ liệu vận hành thông qua bảng điều khiển.

Việc phân quyền cần được áp dụng ở backend, không chỉ ẩn/hiện nút ở giao diện.

### 3.2.3. Trang quản trị

Trang quản trị được thiết kế riêng, bao gồm các thẻ thống kê, khu vực theo dõi yêu cầu tư vấn, quản lý huấn luyện viên và tài khoản, cùng chức năng ghi nhận doanh thu. Các hành động thay đổi dữ liệu cần phản hồi thành công hoặc hiển thị lỗi để người quản trị biết kết quả.

## 3.3. Thiết kế dữ liệu

Các bảng chính trong schema gồm:

| Bảng | Mục đích |
|---|---|
| `registrations` | Lưu yêu cầu tư vấn/đăng ký trải nghiệm. |
| `members` | Lưu thông tin tài khoản hội viên. |
| `coaches` | Lưu thông tin và tài khoản huấn luyện viên. |
| `coach_applications` | Lưu hồ sơ ứng tuyển huấn luyện viên. |
| `bookings` | Lưu lịch đặt giữa hội viên và huấn luyện viên. |
| `training_sessions` | Lưu thông tin buổi tập liên quan đến lịch đặt. |
| `conversations`, `messages` | Lưu hội thoại và tin nhắn. |
| `reviews`, `community_posts` | Lưu đánh giá và nội dung cộng đồng. |
| `revenue` | Lưu khoản doanh thu do quản trị viên ghi nhận. |
| `rate_limits` | Hỗ trợ lưu trạng thái giới hạn tần suất yêu cầu. |

Các bảng có ràng buộc cho một số trường như số điện thoại, thời lượng buổi tập, mức đánh giá và trạng thái. Khi triển khai, cần chạy schema trên đúng project Supabase và kiểm tra quyền truy cập/Row Level Security theo cấu hình của ứng dụng.

## 3.4. Tổ chức mã nguồn

- `html/index.html`: cấu trúc trang chính, các khu vực giới thiệu và hộp thoại tương tác.
- `html/admin.html`: giao diện bảng điều khiển quản trị.
- `js/ocean-app.js`: logic dùng chung cho dữ liệu và các thao tác ứng dụng ở phía trình duyệt.
- `js/admin.js`: logic giao diện quản trị.
- `css/`: kiểu giao diện và tệp Tailwind đã biên dịch.
- `netlify/functions/api.js`: xử lý các API backend.
- `supabase/schema.sql`: khai báo cấu trúc dữ liệu và ràng buộc.
- `netlify.toml`: cấu hình thư mục triển khai, functions, chuyển hướng và header.
- `docs/`: hướng dẫn chạy cục bộ và triển khai.

## 3.5. Một số luồng xử lý

### Gửi yêu cầu tư vấn

Người dùng nhập họ tên, số điện thoại và mục tiêu tập luyện. API kiểm tra yêu cầu cùng định dạng dữ liệu trước khi lưu. Khi triển khai cloud, dữ liệu được ghi vào bảng đăng ký để quản trị viên tiếp nhận.

### Đăng nhập tài khoản

Giao diện gửi thông tin đăng nhập đến API. Backend xác thực thông tin, tạo phiên và trả về cookie có các thuộc tính bảo vệ. Các thao tác sau đó cần gửi kèm cookie và được backend kiểm tra quyền trước khi xử lý.

### Đặt lịch và ghi nhận buổi tập

Hội viên chọn huấn luyện viên, ngày và khung giờ để tạo lịch. Dữ liệu buổi tập gắn với lịch đặt tương ứng. Cần kiểm tra quyền truy cập và trạng thái lịch ở cả phía máy chủ để tránh cập nhật lịch không thuộc tài khoản hiện tại.

### Quản lý dữ liệu

Quản trị viên đăng nhập để truy cập các chức năng được bảo vệ. Dữ liệu thống kê và danh sách được truy vấn từ backend; các thao tác cập nhật phải được kiểm tra phiên và quyền trước khi thay đổi cơ sở dữ liệu.

## 3.6. Triển khai giao diện

Giao diện sử dụng tông màu tối làm nền, màu đỏ làm màu nhấn và các khối nội dung tương phản để tạo phân cấp thị giác. Các thành phần điều hướng, thẻ thông tin, nút đăng ký và hộp thoại được dùng xuyên suốt trang. CSS Tailwind được biên dịch trước thành tệp tĩnh để phục vụ website.

Trước khi nghiệm thu, cần kiểm tra trực tiếp menu di động, biểu mẫu và hộp thoại trên thiết bị thật hoặc giả lập, đồng thời thay các nội dung/hình ảnh mẫu bằng nội dung đã được đơn vị sở hữu cho phép sử dụng.

# CHƯƠNG 4: KIỂM THỬ, ĐÁNH GIÁ VÀ TRIỂN KHAI WEBSITE

## 4.1. Môi trường kiểm thử

Điền cấu hình thực tế tại thời điểm kiểm thử:

- Hệ điều hành: [Windows/macOS/Linux và phiên bản]
- Trình duyệt: [Chrome/Edge/Firefox và phiên bản]
- Kích thước màn hình: [máy tính, máy tính bảng, điện thoại]
- Backend: [chạy cục bộ hoặc Netlify]
- Cơ sở dữ liệu: [Supabase project kiểm thử]
- Ngày kiểm thử: [ngày/tháng/năm]

Không ghi khóa API, mật khẩu hoặc giá trị bí mật vào báo cáo, ảnh chụp màn hình hay kho mã nguồn.

## 4.2. Kịch bản kiểm thử đề xuất

| Mã | Kịch bản | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| TC-01 | Mở trang chính trên màn hình máy tính và điện thoại | Nội dung hiển thị, không tràn ngang; các mục điều hướng sử dụng được. | [Điền sau khi kiểm thử] |
| TC-02 | Chuyển ngôn ngữ Việt/Anh | Nội dung và nhãn liên quan chuyển đúng ngôn ngữ. | [Điền sau khi kiểm thử] |
| TC-03 | Gửi biểu mẫu với dữ liệu hợp lệ | Hệ thống thông báo nhận yêu cầu và lưu dữ liệu theo cấu hình backend. | [Điền sau khi kiểm thử] |
| TC-04 | Gửi biểu mẫu với số điện thoại sai định dạng hoặc trường bắt buộc bị bỏ trống | Hệ thống từ chối dữ liệu và thông báo cách sửa. | [Điền sau khi kiểm thử] |
| TC-05 | Đăng nhập với thông tin hợp lệ và không hợp lệ | Thông tin hợp lệ tạo phiên; thông tin sai không được cấp quyền. | [Điền sau khi kiểm thử] |
| TC-06 | Truy cập chức năng quản trị khi chưa đăng nhập | API từ chối truy cập và giao diện hướng người dùng đăng nhập. | [Điền sau khi kiểm thử] |
| TC-07 | Hội viên đặt lịch với huấn luyện viên | Lịch được lưu và hiển thị đúng tài khoản liên quan. | [Điền sau khi kiểm thử] |
| TC-08 | Gửi hồ sơ ứng tuyển huấn luyện viên | Hồ sơ xuất hiện trong khu vực xử lý của quản trị viên. | [Điền sau khi kiểm thử] |
| TC-09 | Quản trị viên ghi nhận doanh thu | Dữ liệu được lưu và thống kê hiển thị đúng kỳ. | [Điền sau khi kiểm thử] |
| TC-10 | Backend thiếu biến môi trường hoặc không kết nối được cơ sở dữ liệu | Hệ thống báo lỗi rõ ràng; không hiển thị trạng thái thành công giả. | [Điền sau khi kiểm thử] |

**Lưu ý:** Bảng trên là bộ ca kiểm thử cần thực hiện, không phải kết quả đã chạy. Chỉ đổi cột “Kết quả thực tế” thành Đạt/Không đạt sau khi kiểm thử trên môi trường cụ thể; kèm ảnh hoặc log đã loại bỏ thông tin bí mật.

## 4.3. Đánh giá

### Kết quả đạt được theo phạm vi mã nguồn

- Có trang giới thiệu được chia thành các khu vực theo nội dung dịch vụ.
- Có giao diện quản trị riêng và các luồng phục vụ nhiều vai trò người dùng.
- Mã nguồn có API backend, schema dữ liệu và cấu hình triển khai Netlify.
- Tài liệu dự án mô tả cách chạy cục bộ, cấu hình Supabase và triển khai Functions.
- Có các cơ chế phía backend như xác thực phiên, kiểm tra dữ liệu đầu vào và giới hạn tần suất cho một số yêu cầu.

### Hạn chế và nội dung cần xác minh

- Chưa có số liệu kiểm thử thực tế trong bản nháp này; cần chạy toàn bộ ca kiểm thử và lưu minh chứng.
- Một số dữ liệu trên giao diện sử dụng localStorage hoặc nội dung mẫu, nên chưa đảm bảo đồng bộ giữa nhiều thiết bị.
- Trải nghiệm phụ thuộc kết nối mạng, cấu hình dịch vụ bên ngoài và việc thiết lập Supabase/Netlify đúng cách.
- Chưa đánh giá định lượng về tốc độ, khả năng truy cập (accessibility), SEO thực tế hoặc khả năng chịu tải.
- Cần rà soát nội dung, quyền sử dụng hình ảnh và thông tin liên hệ trước khi công khai website.

## 4.4. Triển khai

Dự án có hai hướng vận hành. Khi chạy thử tại máy cá nhân, có thể sử dụng hướng dẫn trong tài liệu backend-setup. Khi triển khai website và API trên Netlify, cần tạo/cấu hình Supabase, chạy schema, khai báo các biến môi trường bí mật và deploy Netlify Functions. Sau khi triển khai, cần kiểm tra lại các luồng chính trên domain thực tế và xem log của Functions nếu phát sinh lỗi.

Không đưa `service_role` key, mật khẩu quản trị, session secret hoặc rate-limit secret vào HTML, JavaScript phía trình duyệt hay Git. Cần sao lưu dữ liệu và chỉ sử dụng HTTPS trong môi trường thực tế. Việc triển khai chỉ được xem là hoàn tất sau khi xác nhận website, API và kết nối cơ sở dữ liệu hoạt động đúng.

# CHƯƠNG 5: KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

## 5.1. Kết luận

Đề tài đã xây dựng cơ sở cho website The Ocean Gym với mục tiêu kết hợp giới thiệu dịch vụ và hỗ trợ một số quy trình tương tác của phòng tập. Sản phẩm tổ chức các nội dung công khai thành những khu vực rõ ràng, đồng thời có các giao diện và API dành cho hội viên, huấn luyện viên và quản trị viên.

Qua đề tài, sinh viên vận dụng kiến thức về cấu trúc website, thiết kế giao diện responsive, xử lý JavaScript phía trình duyệt, giao tiếp API, cơ sở dữ liệu quan hệ và triển khai ứng dụng web. Kiến trúc hiện tại tạo nền tảng để tiếp tục hoàn thiện sản phẩm theo phản hồi thực tế.

Kết quả cuối cùng cần được đánh giá sau khi chạy các ca kiểm thử trong Chương 4, xác nhận môi trường triển khai và bổ sung minh chứng. Báo cáo không xem các chức năng có trong mã nguồn là đã được nghiệm thu nếu chưa kiểm thử thành công.

## 5.2. Hướng phát triển

- Hoàn thiện kiểm thử tự động cho các API và các luồng nghiệp vụ quan trọng.
- Chuyển các dữ liệu còn lưu cục bộ sang backend nếu cần đồng bộ giữa nhiều thiết bị.
- Bổ sung quản lý gói tập, thanh toán trực tuyến, điểm danh và thông báo lịch.
- Hoàn thiện phân quyền theo vai trò và bổ sung nhật ký thao tác quản trị.
- Tối ưu khả năng truy cập, SEO, tốc độ tải và trải nghiệm trên thiết bị di động.
- Bổ sung quy trình sao lưu, giám sát, xử lý sự cố và quản lý dữ liệu cá nhân.
- Thực hiện khảo sát người dùng để cải tiến nội dung và luồng đăng ký.

# TÀI LIỆU THAM KHẢO

> Cập nhật ngày truy cập và cách trích dẫn theo quy định của giảng viên/khoa.

1. MDN Web Docs, “HTML: HyperText Markup Language”, https://developer.mozilla.org/docs/Web/HTML
2. MDN Web Docs, “CSS: Cascading Style Sheets”, https://developer.mozilla.org/docs/Web/CSS
3. MDN Web Docs, “JavaScript”, https://developer.mozilla.org/docs/Web/JavaScript
4. Tailwind CSS Documentation, https://tailwindcss.com/docs
5. Netlify Documentation, “Functions”, https://docs.netlify.com/functions/overview/
6. Supabase Documentation, https://supabase.com/docs
7. Mã nguồn và tài liệu kỹ thuật của dự án The Ocean Gym.

# PHỤ LỤC GỢI Ý

- Ảnh trang chủ ở màn hình máy tính và điện thoại.
- Ảnh các khu vực chương trình tập, huấn luyện viên, bảng giá và biểu mẫu.
- Ảnh trang quản trị sau khi đăng nhập bằng tài khoản kiểm thử.
- Ảnh kết quả của từng ca kiểm thử; che thông tin cá nhân và thông tin bí mật.
- Sơ đồ luồng đăng ký, đăng nhập, đặt lịch và xử lý hồ sơ ứng tuyển.
- Sơ đồ cơ sở dữ liệu hoặc ảnh schema Supabase.
