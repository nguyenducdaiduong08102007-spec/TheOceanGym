# Hướng dẫn backend The Ocean Gym cho người mới

> Tài liệu này giải thích backend hiện có trong dự án bằng ngôn ngữ dành cho người mới. Nội dung tập trung vào phiên bản triển khai bằng **Netlify Functions + Supabase**. Dự án cũng có cách chạy thử cục bộ riêng; hai môi trường đó không phải cùng một máy chủ hay cùng một nơi lưu dữ liệu.

## 1. Đọc nhanh trong 2 phút

Website có thể hình dung như một nhà hàng:

- **Trình duyệt** là khách hàng gửi yêu cầu.
- **API/backend** là nhân viên tiếp nhận yêu cầu, kiểm tra quy tắc và quyết định có cho làm hay không.
- **Database/cơ sở dữ liệu** là kho hồ sơ lưu thông tin lâu dài.
- **Netlify** là nơi phục vụ website và chạy backend theo yêu cầu.
- **Supabase** cung cấp cơ sở dữ liệu PostgreSQL và một giao diện HTTP để backend đọc/ghi dữ liệu.

Trong phiên bản cloud đang dùng:

```text
Trình duyệt
  ├─ tải HTML/CSS/JavaScript từ Netlify
  └─ gửi yêu cầu /api/...
          ↓
      Netlify redirect
          ↓
      Netlify Function: netlify/functions/api.js
          ↓  kiểm tra dữ liệu, quyền, phiên đăng nhập
      Supabase REST API (PostgREST)
          ↓
      PostgreSQL: các bảng trong supabase/schema.sql
```

Trình duyệt **không** kết nối trực tiếp đến database. Khóa đặc quyền của Supabase chỉ nằm trong biến môi trường ở server. Backend vừa là “cửa vào” của dữ liệu vừa thực hiện luật nghiệp vụ, ví dụ: chỉ hội viên được đặt lịch sau khi đăng nhập, hoặc chỉ HLV phụ trách mới được cập nhật buổi tập.

## 2. Backend là gì và dự án này làm gì ở backend?

**Backend** là phần chạy phía máy chủ. Người truy cập không nhìn thấy mã bí mật của nó trong trang web. Backend thường đảm nhiệm:

1. Nhận yêu cầu từ giao diện.
2. Kiểm tra dữ liệu có đúng định dạng và giới hạn hay không.
3. Xác thực người dùng và kiểm tra họ có quyền làm việc đó không.
4. Đọc hoặc ghi database.
5. Trả kết quả về cho trình duyệt, thường dưới dạng JSON.

Ví dụ người dùng gửi yêu cầu tư vấn:

1. Họ nhập họ tên, số điện thoại và mục tiêu tập.
2. JavaScript gửi `POST /api/register`.
3. Backend kiểm tra nguồn yêu cầu, giới hạn số lần gửi, rồi kiểm tra tên và số điện thoại.
4. Backend ghi một hàng mới vào bảng `registrations`.
5. Backend trả mã HTTP `201` cùng mã hồ sơ. Dashboard quản trị có thể đọc hồ sơ đó.

**Đăng ký tư vấn không đồng nghĩa với tạo tài khoản hội viên.** Hồ sơ tư vấn nằm trong `registrations`; tài khoản đăng nhập nằm trong `members`. Quản trị viên có thể tạo tài khoản hội viên sau khi tiếp nhận hồ sơ.

## 3. Các công nghệ đang dùng

| Thành phần | Nói đơn giản | Vai trò trong dự án |
|---|---|---|
| JavaScript phía trình duyệt | Mã chạy trong Chrome/Edge | Hiển thị giao diện và gửi yêu cầu API |
| Node.js | Môi trường chạy JavaScript ngoài trình duyệt | Chạy hàm backend của Netlify |
| Netlify Functions | Các hàm serverless | Chạy `api.js` khi có yêu cầu API |
| Supabase | Dịch vụ database trên cloud | Lưu dữ liệu bằng PostgreSQL |
| PostgREST | Lớp chuyển HTTP thành truy vấn PostgreSQL | Backend gọi `.../rest/v1/...` để đọc/ghi bảng |
| SQL | Ngôn ngữ khai báo cấu trúc và truy vấn dữ liệu | Tạo bảng, ràng buộc, quyền và hàm trong `schema.sql` |

### “Serverless” không có nghĩa là không có server

Netlify vẫn chạy mã trên máy chủ, nhưng nhóm không phải tự thuê và vận hành một máy chủ chạy liên tục. Netlify khởi chạy Function để xử lý yêu cầu; mỗi yêu cầu đến một đường dẫn API sẽ chạy vào hàm `handler` trong [api.js](../netlify/functions/api.js).

## 4. Các file cần biết

| File | Vai trò |
|---|---|
| [netlify.toml](../netlify.toml) | Cấu hình Node.js, thư mục Function, thư mục website và các đường dẫn chuyển tiếp |
| [api.js](../netlify/functions/api.js) | Backend cloud: định tuyến API, kiểm tra dữ liệu, đăng nhập, phân quyền và gọi Supabase |
| [schema.sql](../supabase/schema.sql) | Cấu trúc database: bảng, cột, ràng buộc, quyền và các hàm SQL |
| [ocean-app.js](../js/ocean-app.js) | Lớp JavaScript giao diện cho các tính năng hội viên/HLV; gọi API và quản lý một số trạng thái trình duyệt |
| [admin.js](../js/admin.js) | Giao diện quản trị; gọi API dashboard, tài khoản, yêu cầu tư vấn, doanh thu và chat |
| [index.html](../html/index.html) | Trang chính; có biểu mẫu gửi đăng ký tư vấn |
| [backend-setup.md](./backend-setup.md) | Hướng dẫn cấu hình và triển khai Netlify/Supabase |

## 5. Đường đi của một yêu cầu

### 5.1 Từ đường dẫn đến hàm backend

Trong [netlify.toml](../netlify.toml), các yêu cầu `/api/*` được chuyển tiếp tới Function `api`. Vì vậy, khi giao diện gọi `/api/register`, Netlify chạy `exports.handler` trong [api.js](../netlify/functions/api.js).

Hàm `requestPath` chuẩn hóa đường dẫn. Sau đó `handler`:

1. Đọc phương thức HTTP, ví dụ `GET`, `POST`, `PATCH`.
2. Đọc cấu hình bí mật từ `process.env`.
3. Chuyển yêu cầu qua các nhóm xử lý tài khoản, chat, quản trị hoặc đăng ký.
4. Nếu route phù hợp, nhóm xử lý trả phản hồi JSON.
5. Nếu không route nào nhận diện, API trả `404 Not found`.
6. Nếu lỗi không được xử lý ở một nhánh cụ thể, lớp ngoài ghi log và trả lỗi máy chủ `500`.

Các nhóm hàm lớn trong `api.js` gồm:

- Hàm chung: tạo JSON, đọc body, kiểm tra cùng origin, cookie và mật khẩu.
- Hàm database: `supabaseRequest`, `fetchAccounts`, `findAccount`.
- Hàm chat: `handleAccountChatRequest`, `handleAdminChatRequest`.
- Hàm hội viên/HLV: `handleAccountRequest`.
- Hàm quản trị tài khoản/hồ sơ ứng tuyển: `handleAdminAccountRequest`.
- Bộ định tuyến chính: `exports.handler`.

### 5.2 JSON là gì?

JSON là cách phổ biến để gửi các cặp tên/giá trị qua mạng. Ví dụ:

```json
{
  "name": "Nguyễn Văn A",
  "phone": "0912345678",
  "goal": "Tăng sức khỏe"
}
```

Giao diện thường gửi JSON trong body của yêu cầu. Backend đọc body bằng `parseBody`, giới hạn tối đa **16 KB**, rồi kiểm tra từng trường. Không nên tin dữ liệu chỉ vì giao diện đã kiểm tra: người dùng có thể tự gửi yêu cầu khác, nên backend phải kiểm tra lại.

### 5.3 Mã trạng thái HTTP thường gặp

| Mã | Ý nghĩa trong giao tiếp web |
|---|---|
| `200` | Yêu cầu thành công |
| `201` | Đã tạo dữ liệu mới |
| `400` | Dữ liệu gửi lên sai hoặc thiếu |
| `401` | Chưa đăng nhập, phiên hết hạn hoặc thông tin xác thực không hợp lệ |
| `403` | Đã nhận diện yêu cầu nhưng không được phép, ví dụ sai nguồn hoặc sai vai trò |
| `404` | Không tìm thấy dữ liệu/đường dẫn hoặc không có quyền truy cập hội thoại |
| `409` | Xung đột, ví dụ khung giờ vừa có người đặt |
| `429` | Gửi quá nhiều lần trong khoảng thời gian giới hạn |
| `500` | Backend hoặc dịch vụ dữ liệu gặp lỗi |

Giao diện gọi `response.json()`, sau đó nếu `response.ok` là sai thì hiển thị trường `error` của server. Các API đặt `Cache-Control: no-store` để tránh lưu cache những phản hồi có dữ liệu nhạy cảm.

## 6. Database nhập môn

Database là nơi lưu dữ liệu có cấu trúc. Có thể hình dung một **bảng** như một sheet trong Excel:

- **Bảng (table)**: nhóm dữ liệu cùng loại, như `members`.
- **Cột (column)**: thuộc tính, như `name`, `phone`.
- **Hàng (row)**: một bản ghi cụ thể, như một hội viên.
- **Kiểu dữ liệu**: loại giá trị được phép, như chữ (`text`), số nguyên (`integer`) hay thời điểm (`timestamptz`).
- **Khóa chính (primary key)**: mã phân biệt mỗi hàng, thường là UUID trong dự án.
- **Ràng buộc (constraint)**: luật database phải giữ, như một giá trị không được rỗng hoặc một cột phải duy nhất.
- **Khóa ngoại (foreign key)**: liên kết một bản ghi với bản ghi ở bảng khác.

Ví dụ: một hội viên có `id`; lịch trong `bookings` có thể lưu `member_id` để chỉ ra ai đặt. Một **UUID** là mã định danh dài được tạo tự động; nó giúp phân biệt bản ghi mà không phải dùng số 1, 2, 3 dễ đoán.

### 6.1 Các bảng trong schema

Các bảng dưới đây được khai báo trong [schema.sql](../supabase/schema.sql). Cột chính được nêu để dễ học; muốn biết mọi giá trị mặc định và ràng buộc cụ thể, hãy xem SQL tương ứng.

| Bảng | Lưu gì? | Một số cột tiêu biểu |
|---|---|---|
| `registrations` | Khách gửi yêu cầu tư vấn | `id`, `name`, `phone`, `goal`, `status`, `submitted_at`, `source` |
| `revenue` | Khoản doanh thu admin ghi nhận | `id`, `amount`, `created_at` |
| `rate_limits` | Bộ đếm giới hạn tần suất theo khóa | `rate_key`, `window_started_at`, `attempts` |
| `members` | Tài khoản hội viên | `id`, `name`, `phone`, `username`, `password_hash`, `plan`, `status`, `goal` |
| `coaches` | Hồ sơ và tài khoản HLV | `id`, `name`, `role`, `bio`, `experience`, `certificates`, `username`, `password_hash`, `status` |
| `coach_applications` | Hồ sơ ứng tuyển HLV trước/sau khi duyệt | `id`, `name`, `phone`, `role_applied`, `experience`, `status`, `coach_id`, `account_username` |
| `bookings` | Ca tập đã đặt | `id`, `member_id`, `member_name`, `coach_id`, `booking_date`, `time_slot`, `status`, `note` |
| `training_sessions` | Nhật ký buổi tập | `id`, `booking_id`, `member_id`, `coach_id`, `training_date`, `focus`, `duration_minutes`, `exercises`, `effectiveness`, `energy`, `notes` |
| `conversations` | Hội thoại giữa người dùng và admin hoặc hội viên với HLV | `id`, `participant_id`, `participant_role`, `coach_id`, `created_at`, `updated_at` |
| `messages` | Nội dung tin nhắn | `id`, `conversation_id`, `sender_id`, `sender_name`, `sender_role`, `content`, `sent_at` |
| `reviews` | Đánh giá | `id`, `user_name`, `rating`, `target_type`, `target_name`, `comment` |
| `community_posts` | Bài viết cộng đồng | `id`, `author_name`, `author_role`, `content`, `likes`, `created_at` |

**Lưu ý quan trọng:** `reviews` và `community_posts` hiện có trong schema SQL, nhưng không thấy API tương ứng trong `api.js`. Có bảng trong database **không tự động có nghĩa** là website hiện đang cung cấp tính năng đọc/ghi bảng đó.

### 6.2 Liên kết dữ liệu chính

```text
members ──(member_id)── bookings ──(coach_id)── coaches
                           │
                           └──(booking_id)── training_sessions

members ── conversations ── coaches (khi hội thoại gắn với một ca/HLV)
                    │
                    └── messages

coach_applications ──(sau khi duyệt)── coaches
registrations ──(quản trị viên xử lý)── có thể dẫn tới tài khoản members
```

Một số liên kết được database bảo vệ bằng khóa ngoại, ví dụ `training_sessions.booking_id` liên kết với `bookings.id`. Một số ID khác, như `bookings.coach_id`, là cột chữ được ứng dụng kiểm tra trong logic; schema hiện không khai báo khóa ngoại cho mọi ID. Nói cách khác, một phần quy tắc được kiểm tra bởi backend chứ không chỉ database.

### 6.3 Ràng buộc và chỉ mục

- Tên đăng nhập hội viên có ràng buộc duy nhất; tên đăng nhập HLV có chỉ mục duy nhất không phân biệt chữ hoa/chữ thường.
- Số điện thoại đăng ký được kiểm tra định dạng ở database và backend.
- `training_sessions.booking_id` là duy nhất: mỗi booking chỉ gắn tối đa một bản ghi nhật ký tập.
- Hội thoại có chỉ mục duy nhất theo người tham gia/vai trò/HLV để tránh tạo trùng cùng một cuộc trò chuyện.
- Các cột tìm kiếm thường dùng như `member_id`, `coach_id`, ngày tập có chỉ mục để truy vấn nhanh hơn.
- Bảng bật **RLS** (Row Level Security), nhưng schema không định nghĩa policy RLS. API kết nối bằng `service_role`, trong khi quyền truy cập trực tiếp qua vai trò `anon`/`authenticated` bị thu hồi. Vì thế, quyền theo từng người dùng chủ yếu được kiểm tra trong backend trước khi truy vấn dữ liệu.

**Câu nói khi báo cáo:** “RLS là lớp kiểm soát ở PostgreSQL. Trong cấu hình hiện tại, ứng dụng không gửi khóa Supabase ra trình duyệt; Netlify Function sử dụng khóa server-side và tự kiểm tra phiên, vai trò, quyền truy cập trước khi thao tác dữ liệu.”

### 6.4 Hàm SQL (RPC)

Schema có hai hàm đáng chú ý:

- `consume_rate_limit`: tăng/kiểm tra bộ đếm giới hạn yêu cầu. Backend gọi qua endpoint RPC để xử lý giới hạn theo cách nguyên tử ở database.
- `admin_dashboard`: tổng hợp doanh thu, yêu cầu đăng ký và thống kê cho dashboard. Nó cũng có bước xử lý hồ sơ tư vấn đang chờ nếu số điện thoại tương ứng đã có hội viên.

**RPC** (Remote Procedure Call) nghĩa là backend yêu cầu database chạy một hàm đã khai báo sẵn, thay vì tự lấy mọi hàng rồi tính hết ở JavaScript.

### 6.5 Schema vừa tạo cấu trúc vừa nâng cấp dữ liệu cũ

`schema.sql` có lệnh `CREATE TABLE IF NOT EXISTS` và một số `ALTER TABLE`. Vì vậy, file dùng để tạo bảng khi mới cài và bổ sung một số cột/đối tượng cho database cũ. Nó còn cập nhật hàm, quyền và cache schema của PostgREST. `IF NOT EXISTS` không tự sửa mọi định nghĩa cột đã tồn tại; khi cập nhật database cần xem các `ALTER` cụ thể và sao lưu trước thao tác thay đổi schema.

## 7. Danh mục API theo chức năng

API là “các cửa” mà giao diện gọi. `GET` thường đọc dữ liệu; `POST` thường tạo/thực hiện hành động; `PATCH` cập nhật một phần; `DELETE` xóa dữ liệu.

### 7.1 Khách chưa đăng nhập

| Phương thức và đường dẫn | Công dụng | Dữ liệu/giới hạn đáng chú ý |
|---|---|---|
| `POST /api/register` | Gửi yêu cầu tư vấn từ biểu mẫu trang chính | Tên 2–100 ký tự; số điện thoại Việt Nam hợp lệ; mục tiêu tối đa 120 ký tự; tối đa 5 lần/10 phút theo IP |
| `GET /api/public/coaches` | Lấy danh sách HLV đang hoạt động để hiển thị | Không trả mật khẩu/hash |
| `POST /api/public/bookings` | Khách chưa đăng nhập đặt lịch trải nghiệm | Cần tên, số điện thoại, HLV, ngày, một trong các khung giờ hợp lệ; tối đa 5 lần/giờ |
| `POST /api/coach-applications` | Gửi hồ sơ ứng tuyển HLV | Tên, số điện thoại, vai trò, kinh nghiệm; tối đa 5 hồ sơ/giờ |

`/api/register` là một luồng khác với `/api/accounts/login`: route thứ nhất ghi **hồ sơ cần tư vấn**, không cấp username/mật khẩu.

### 7.2 Hội viên và huấn luyện viên đã đăng nhập

| Phương thức và đường dẫn | Ai dùng? | Công dụng |
|---|---|---|
| `POST /api/accounts/login` | Hội viên, HLV, admin | Đăng nhập và nhận cookie phiên phù hợp |
| `GET /api/accounts/session` | Hội viên/HLV | Khôi phục/kiểm tra phiên hiện tại |
| `POST /api/accounts/logout` | Hội viên/HLV | Xóa cookie phiên |
| `POST /api/accounts/credentials` | Hội viên/HLV | Đổi tên đăng nhập và/hoặc mật khẩu sau khi nhập mật khẩu hiện tại |
| `GET /api/accounts/bookings` | Hội viên/HLV | Hội viên xem lịch của mình; HLV xem lịch được giao |
| `POST /api/accounts/bookings` | Hội viên | Đặt lịch khi đăng nhập |
| `PATCH /api/accounts/bookings/{id}` | HLV | Đánh dấu ca đã xác nhận thành hoàn thành hoặc hủy |
| `GET /api/accounts/training-sessions` | Hội viên/HLV | Xem nhật ký buổi tập của chính mình |
| `POST /api/accounts/bookings/{id}/training-session` | HLV | Ghi/cập nhật nhật ký của ca đã hoàn thành do chính HLV phụ trách |
| `PATCH /api/accounts/coach-profile` | HLV | Cập nhật kinh nghiệm, chứng chỉ, mô tả và ảnh hồ sơ |
| `GET /api/accounts/conversations` | Hội viên/HLV | Lấy danh sách hội thoại được phép truy cập |
| `GET /api/accounts/conversations/{id}/messages` | Hội viên/HLV | Đọc tối đa 200 tin nhắn trong hội thoại được phép |
| `POST /api/accounts/conversations/{id}/messages` | Hội viên/HLV | Gửi tin nhắn, tối đa 2.000 ký tự và 60 tin/phút |

Mật khẩu tài khoản có độ dài 8–128 ký tự. Tên đăng nhập đổi được phải dài 3–30 ký tự và chỉ gồm chữ, số, dấu chấm, gạch dưới hoặc gạch ngang.

### 7.3 Quản trị viên

Các đường dẫn bắt đầu bằng `/api/admin/` yêu cầu phiên admin hợp lệ. Các thao tác ghi còn kiểm tra yêu cầu cùng nguồn website.

| Phương thức và đường dẫn | Công dụng |
|---|---|
| `GET /api/admin/session` | Kiểm tra cookie admin có hợp lệ hay không |
| `POST /api/accounts/login` | Admin cũng đăng nhập qua route chung này bằng email/mật khẩu từ biến môi trường |
| `POST /api/admin/logout` | Đăng xuất admin |
| `GET /api/admin/dashboard` | Lấy thống kê, doanh thu và yêu cầu tư vấn gần đây |
| `PATCH /api/admin/registrations/{id}` | Cập nhật trạng thái yêu cầu tư vấn |
| `POST /api/admin/revenue` | Ghi nhận khoản doanh thu |
| `GET /api/admin/accounts/members` | Liệt kê hội viên |
| `POST /api/admin/accounts/members` | Tạo tài khoản hội viên |
| `POST /api/admin/accounts/members/import` | Nhập tối đa 10 tài khoản hội viên cũ mỗi lần |
| `PATCH /api/admin/accounts/members/{id}` | Khóa hoặc mở tài khoản (`inactive`/`active`) |
| `DELETE /api/admin/accounts/members/{id}` | Xóa tài khoản hội viên |
| Các route `/api/admin/accounts/coaches...` | Thao tác tương tự với tài khoản HLV |
| `GET /api/admin/coach-applications` | Xem hồ sơ ứng tuyển |
| `POST /api/admin/coach-applications/import` | Nhập hồ sơ ứng tuyển cũ |
| `POST /api/admin/coach-applications/{id}/approve` | Duyệt hồ sơ và tạo tài khoản HLV |
| `GET /api/admin/chat/conversations` | Liệt kê tối đa 100 hội thoại gần nhất |
| `GET /api/admin/chat/conversations/{id}/messages` | Đọc tối đa 200 tin nhắn |
| `POST /api/admin/chat/conversations/{id}/messages` | Admin gửi tin nhắn |

Khi admin tạo tài khoản hoặc duyệt HLV, backend trả username/mật khẩu vừa cấp để giao diện hiển thị cho admin. Mật khẩu lưu trong database dưới dạng hash; mật khẩu rõ chỉ cần trả lúc cấp để gửi cho người dùng, không dùng hash để đăng nhập.

## 8. Các luồng nghiệp vụ quan trọng

### 8.1 Từ khách gửi tư vấn đến hội viên

```text
Biểu mẫu trang chính
  → POST /api/register
  → kiểm tra origin, giới hạn tần suất, dữ liệu đầu vào
  → INSERT vào registrations, status = pending
  → admin xem trên dashboard
  → admin tạo tài khoản ở /api/admin/accounts/members
  → có thể đánh dấu yêu cầu tư vấn cùng số điện thoại là converted
```

Một registration có các trạng thái như `pending`, `accepted`, `rejected`, `consulted`, `converted`. API admin cho phép đặt các giá trị đó. Việc ghi nhận doanh thu là luồng riêng, admin gửi một số tiền hợp lệ tới `/api/admin/revenue`.

### 8.2 Đăng nhập và quyền

1. Trình duyệt gửi tên đăng nhập/mật khẩu tới `POST /api/accounts/login`.
2. Backend thử đối chiếu admin bằng email, phần đứng trước `@` trong email hoặc chuỗi `admin`, cùng mật khẩu cấu hình ở server. Nếu không khớp, backend tìm hội viên/HLV theo tên đăng nhập, số điện thoại hoặc email.
3. Với tài khoản thường, backend so sánh mật khẩu nhập với `password_hash`.
4. Khi hợp lệ, server ký cookie phiên rồi gửi qua `Set-Cookie`.
5. Trình duyệt tự gửi cookie trong các yêu cầu cùng site; JavaScript dùng `credentials: 'same-origin'`.
6. Mỗi route nhạy cảm tự kiểm tra cookie và vai trò. Ví dụ, hội viên mới được tạo booking, HLV mới ghi nhật ký ca tập.

Giao diện cũng lưu một bản thông tin người dùng để cập nhật màn hình, nhưng backend không tin bản đó để quyết định quyền; backend đọc cookie đã ký và tìm lại tài khoản trong database.

### 8.3 Mật khẩu và phiên đăng nhập

- Mật khẩu hội viên/HLV được băm bằng **scrypt**, với salt ngẫu nhiên riêng cho từng mật khẩu. Đây là cách tạo giá trị kiểm tra một chiều; database không lưu mật khẩu rõ.
- Khi đăng nhập, server tính lại hash từ mật khẩu nhập và salt đã lưu, rồi so sánh an toàn.
- Mật khẩu admin không nằm trong bảng tài khoản; email và mật khẩu admin được đọc từ biến môi trường Netlify.
- Phiên dùng HMAC để ký payload. Cookie không chứa mật khẩu. Đây là phiên stateless: server không lưu từng phiên vào bảng; đăng xuất xóa cookie phía trình duyệt, còn chữ ký phiên đã bị lấy cắp có thể vẫn dùng được đến lúc hết hạn nếu chưa xoay secret.
- Cookie có `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/` và hết hạn sau **8 giờ**. `HttpOnly` hạn chế JavaScript đọc cookie; `Secure` yêu cầu HTTPS; `SameSite=Strict` hạn chế gửi cookie trong ngữ cảnh cross-site.
- Cookie admin là `theocean_admin`; cookie hội viên/HLV là `theocean_account`. Hai loại phiên không đại diện cho cùng một quyền.

### 8.4 Đặt lịch và ghi nhật ký tập

1. Backend xác nhận HLV tồn tại và đang hoạt động.
2. Kiểm tra ngày hợp lệ, không ở quá khứ; ca tập phải thuộc một trong các khung giờ cố định; ghi chú tối đa 500 ký tự.
3. Tìm booking chưa hủy ở cùng HLV/ngày/giờ. Nếu thấy booking, trả `409`.
4. Tạo booking trạng thái `confirmed`.
5. HLV phụ trách có thể đổi booking từ `confirmed` thành `completed` hoặc `cancelled`.
6. Chỉ ca `completed` của chính HLV đó mới cho phép ghi nhật ký. Database giới hạn mỗi booking một nhật ký.

Khách có thể đặt lịch mà chưa có tài khoản; khi đó `member_id` để trống và backend dùng số điện thoại để nối với tài khoản sau này. Nếu một tài khoản hội viên đã đăng nhập, backend lấy ID/tên/số điện thoại từ tài khoản trong database, không dựa vào ID do trình duyệt tự chọn.

### 8.5 Ứng tuyển và duyệt HLV

1. Khách gửi hồ sơ; backend kiểm tra dữ liệu và tạo `coach_applications` trạng thái `pending`.
2. Admin xem danh sách.
3. Khi duyệt, backend đổi trạng thái tạm thành `provisioning` để ngăn hai lần duyệt đồng thời.
4. Backend tạo tài khoản trong `coaches`, tạo username tự động và băm mật khẩu admin cung cấp.
5. Hồ sơ chuyển thành `approved`, lưu `coach_id` và username tài khoản.
6. Giao diện hiển thị thông tin đăng nhập cho admin gửi riêng cho HLV.

Nếu bước tạo tài khoản thất bại, backend cố đưa trạng thái hồ sơ về `pending`.

### 8.6 Chat

- Mỗi hội viên/HLV có thể có hội thoại với admin.
- Hội viên có thể có hội thoại riêng với HLV mà mình có booking chưa hủy.
- HLV chỉ xem các hội thoại hội viên liên kết đến các booking của mình.
- Admin có thể xem danh sách hội thoại gần nhất và đọc/gửi tin nhắn.
- Tin nhắn lưu vào `messages`, gắn với `conversation_id`; thao tác gửi đồng thời cập nhật `conversations.updated_at`.
- Tin nhắn được đọc theo thứ tự thời gian, tối đa 200 tin mỗi lần tải. Danh sách admin giới hạn 100 hội thoại gần đây.

## 9. Kiểm tra bảo mật: backend bảo vệ thế nào?

| Cơ chế | Tác dụng | Nói đơn giản |
|---|---|---|
| Biến môi trường | Giữ URL/key Supabase, mật khẩu admin và secret ngoài mã nguồn | Không ghi chìa khóa vào file giao diện |
| Kiểm tra cùng origin | Chặn nhiều yêu cầu ghi từ website khác | Kiểm tra yêu cầu có xuất phát từ site này không |
| Cookie HttpOnly/Secure/SameSite | Bảo vệ cookie phiên tốt hơn | Trình duyệt giữ cookie; JavaScript không đọc trực tiếp |
| HMAC session | Phát hiện cookie phiên bị sửa | Server ký và xác nhận chữ ký trước khi tin nội dung |
| Scrypt + salt | Tránh lưu mật khẩu rõ | Database lưu hash khó đảo ngược hơn |
| `timingSafeEqual` | So sánh bí mật ít phụ thuộc thời gian khớp từng ký tự | Giảm rò rỉ thông tin qua thời gian phản hồi |
| Rate limit | Hạn chế spam/thử mật khẩu liên tục | Đếm số lần theo IP và nhóm hành động |
| Kiểm tra quyền theo vai trò | Ngăn người dùng tự đổi ID để xem dữ liệu người khác | Server xác nhận “ai đang đăng nhập và được làm gì” |
| Giới hạn body và độ dài trường | Hạn chế yêu cầu quá lớn/giá trị không hợp lệ | Không nhận dữ liệu tùy ý |
| RLS và thu hồi quyền browser | Không cho trình duyệt truy cập thẳng các bảng | Chỉ backend tin cậy mới gọi database bằng service role |

Một yêu cầu ghi thường cần cả cookie hợp lệ **và** kiểm tra `sameOrigin`. CORS, origin-check và xác thực là những khái niệm liên quan nhưng không giống nhau: kiểm tra origin không tự chứng minh danh tính; cookie phiên và kiểm tra quyền mới làm việc đó.

### Rate limit đang áp dụng

| Hành động | Giới hạn trong code |
|---|---:|
| Gửi yêu cầu tư vấn | 5 lần/10 phút |
| Khách đặt lịch | 5 lần/giờ |
| Ứng tuyển HLV | 5 lần/giờ |
| Đăng nhập tài khoản | 8 lần/15 phút |
| Gửi chat | 60 lần/phút |

IP dùng để tạo khóa giới hạn được lấy từ header Netlify rồi được HMAC hóa trước khi lưu vào `rate_limits`; raw IP không phải dữ liệu khóa được lưu ở cột đó. Cơ chế này phụ thuộc vào hàm `consume_rate_limit` trong schema.

## 10. Cấu hình triển khai và bí mật

Backend cloud cần các biến môi trường sau (xem [netlify-functions-setup.md](./netlify-functions-setup.md) và phần `getConfig` trong [api.js](../netlify/functions/api.js)):

| Biến | Dùng để làm gì? |
|---|---|
| `SUPABASE_URL` | Địa chỉ project Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Khóa server-side để Function truy cập database |
| `THEOCEAN_ADMIN_EMAIL` | Email admin |
| `THEOCEAN_ADMIN_PASSWORD` | Mật khẩu admin, tối thiểu 12 ký tự |
| `THEOCEAN_SESSION_SECRET` | Ký cookie phiên, tối thiểu 32 ký tự |
| `THEOCEAN_RATE_LIMIT_SECRET` | HMAC khóa rate limit, tối thiểu 32 ký tự |

Không đưa giá trị thật của các biến này vào tài liệu, ảnh chụp, frontend hoặc Git. Không gửi `service_role` key qua chat. Khóa `service_role` có quyền cao; nếu lộ, cần xoay khóa và kiểm tra hoạt động database.

`netlify.toml` chỉ ra thư mục Function `netlify/functions`, dùng Node.js 20 và chuyển `/api/*` tới Function. Sau khi đổi biến môi trường trên Netlify, cần deploy lại để Function chạy với cấu hình đó.

## 11. Hai môi trường: cloud và chạy ở máy cá nhân

Đây là điểm dễ nhầm nhất khi báo cáo:

| Phiên bản | Backend chạy ở đâu? | Nơi lưu dữ liệu |
|---|---|---|
| Đang triển khai cloud | Netlify Function trong `netlify/functions/api.js` | Supabase PostgreSQL |
| Chạy local theo `backend-setup.md` | Script PowerShell `server.ps1` | Tệp JSON cục bộ trong thư mục dữ liệu người dùng, theo cấu hình local |

Hai cách chạy có thể có giao diện tương tự nhưng không đồng nghĩa là cùng backend hoặc đồng bộ dữ liệu. `server.ps1` không phải Function production trên Netlify. Khi hỏi “dữ liệu ở đâu?”, cần nêu rõ đang nói môi trường nào.

## 12. Hành vi dự phòng và giới hạn cần trình bày trung thực

Tài liệu báo cáo tốt nên nêu cả giới hạn thực tế, không khẳng định quá mức:

1. **Thiếu biến môi trường:** `getConfig` yêu cầu đủ cấu hình. Tuy nhiên có nhánh tương thích riêng: nếu cấu hình thiếu, `POST /api/register` trả thông báo thành công dự phòng nhưng không lưu vào Supabase. Khi cấu hình production đầy đủ, luồng bình thường mới ghi dữ liệu database. Đây là lý do phải kiểm tra cấu hình và xác nhận dữ liệu trong dashboard/database khi kiểm thử.
2. **Dashboard fallback:** nếu RPC `admin_dashboard` không dùng được, API thử truy vấn trực tiếp các đăng ký gần đây. Dữ liệu fallback đặt doanh thu về 0 và chỉ đếm những hồ sơ đã truy vấn, nên không tương đương đầy đủ với thống kê RPC.
3. **Một số fallback trả danh sách rỗng:** ví dụ đọc hồ sơ ứng tuyển, tài khoản hoặc hội thoại có nhánh dự phòng trả `[]` nếu database lỗi. Danh sách trống trong trường hợp đó có thể là lỗi kết nối, không chắc chắn có nghĩa database thật sự không có dữ liệu.
4. **Cập nhật trạng thái tư vấn:** nếu thao tác database thất bại, nhánh PATCH hiện ghi cảnh báo log nhưng vẫn có thể trả phản hồi thành công. Vì vậy, khi kiểm thử cần xác minh trạng thái đã cập nhật thật.
5. **Tranh chấp đặt lịch đồng thời:** code kiểm tra khung giờ còn trống rồi mới tạo booking. Schema hiện không khai báo ràng buộc duy nhất cho tổ hợp HLV/ngày/giờ; hai yêu cầu đồng thời sát nhau có thể vượt qua bước kiểm tra trước khi một bên ghi xong. Không nên giới thiệu đây là hệ thống khóa chỗ tuyệt đối dưới tải đồng thời.
6. **Các bảng chưa có route:** `reviews` và `community_posts` hiện có trong schema nhưng không có API tương ứng trong `api.js`.
7. **RLS không thay thế logic API:** schema bật RLS nhưng không có policy; server role được cấp quyền cần thiết. Bảo vệ theo tài khoản/booking/hội thoại được thực hiện trong backend. Nếu sau này cho trình duyệt gọi Supabase trực tiếp, phải thiết kế policy RLS phù hợp trước.
8. **Rate-limit có dự phòng:** nếu kiểm tra rate limit gặp lỗi, luồng đăng ký tư vấn và đăng nhập có nhánh ghi cảnh báo rồi tiếp tục; các route khác không phải route nào cũng có cùng dự phòng.

Các mục trên là mô tả hành vi hiện tại của mã nguồn, không phải hướng dẫn để bỏ qua lỗi. Khi demo, hãy dùng dữ liệu kiểm thử và xác nhận thao tác thực sự được lưu.

## 13. Cách tự theo dõi một tính năng trong mã

Khi được hỏi “nút này hoạt động ra sao?”, có thể lần theo bốn bước:

1. **Tìm giao diện:** xác định nút/form trong `html/` và hàm xử lý trong `js/`.
2. **Tìm route:** tìm chuỗi `/api/...` được truyền vào `fetch` hoặc helper API.
3. **Tìm backend:** trong `api.js`, tìm nhánh route tương ứng; đọc cách kiểm tra dữ liệu/quyền.
4. **Tìm database:** tìm tên bảng trong lời gọi `supabaseRequest`, rồi xem bảng/cột/ràng buộc trong `schema.sql`.

Ví dụ với đăng ký tư vấn:

```text
html/index.html
  → fetch('/api/register')
  → netlify/functions/api.js: nhánh POST /api/register
  → supabaseRequest(... 'registrations?...')
  → supabase/schema.sql: bảng registrations
```

Trong VS Code có thể dùng tìm kiếm toàn workspace (`Ctrl+Shift+F`) với các từ như `'/api/register'`, `registrations`, hoặc tên route.

## 14. Kịch bản trình bày miệng khoảng 1 phút

> “Backend của The Ocean Gym được triển khai theo mô hình serverless. Netlify phục vụ giao diện và chạy Netlify Function viết bằng JavaScript/Node.js tại `netlify/functions/api.js`. Khi giao diện gửi các yêu cầu như đăng ký, đăng nhập, đặt lịch hoặc chat, Function nhận yêu cầu, kiểm tra dữ liệu và phiên đăng nhập, kiểm tra quyền theo vai trò rồi mới gọi Supabase. Supabase dùng PostgreSQL; cấu trúc bảng và các hàm SQL được định nghĩa trong `supabase/schema.sql`. Khóa truy cập database và thông tin admin được lưu trong biến môi trường server, không gửi xuống trình duyệt. Mật khẩu hội viên và HLV được băm bằng scrypt; phiên dùng cookie có chữ ký, HttpOnly, Secure và hết hạn sau tám giờ. API còn giới hạn tần suất và có phân quyền cho admin, hội viên, HLV. Đăng ký tư vấn là một hồ sơ riêng, không phải tài khoản đăng nhập. Dự án cũng có cách chạy local bằng PowerShell và tệp JSON, nhưng đó là môi trường khác với bản cloud Netlify–Supabase.” 

## 15. Câu hỏi thường gặp khi bảo vệ

### “Frontend và backend khác nhau thế nào?”

Frontend là phần người dùng nhìn và thao tác trong trình duyệt. Backend chạy phía máy chủ, nhận yêu cầu, kiểm tra quyền và làm việc với database. Ẩn một nút ở frontend không phải là bảo mật; backend vẫn phải từ chối yêu cầu không được phép.

### “API là gì?”

API là tập hợp các địa chỉ và quy tắc để frontend yêu cầu backend làm việc. Ví dụ `POST /api/register` yêu cầu tạo hồ sơ tư vấn.

### “Tại sao không kết nối database thẳng từ website?”

Vì trình duyệt là môi trường người dùng kiểm soát. Nếu đặt khóa đặc quyền trong JavaScript, bất kỳ ai cũng có thể xem và dùng khóa đó. Backend giữ khóa ở server, đồng thời kiểm tra dữ liệu và quyền.

### “Supabase có phải database không?”

Supabase là nền tảng cung cấp nhiều dịch vụ; dự án này dùng database PostgreSQL của Supabase và REST API do PostgREST cung cấp.

### “RLS và backend phân quyền có giống nhau không?”

Không. RLS là chính sách ở tầng PostgreSQL áp dụng lên hàng dữ liệu. Backend là mã ứng dụng kiểm tra phiên, vai trò, quyền trước khi truy vấn. Cấu hình hiện tại bật RLS nhưng không khai báo policy và dựa vào Function dùng service role; vì thế không nên nói rằng mỗi hội viên đang có policy RLS riêng.

### “Đăng ký có tạo tài khoản ngay không?”

Không. `POST /api/register` tạo hồ sơ tư vấn trong `registrations`. Admin tạo tài khoản hội viên riêng trong `members` sau đó.

### “Mật khẩu lưu như thế nào?”

Mật khẩu hội viên/HLV được xử lý bằng scrypt với salt ngẫu nhiên; database lưu chuỗi hash, không cần lưu mật khẩu rõ. Mật khẩu admin được cấu hình server-side chứ không nằm trong bảng hội viên.

### “Nếu database lỗi thì sao?”

Backend ghi log và nhiều route trả lỗi máy chủ; một số danh sách/dashboard có nhánh dự phòng. Vì có nhánh trả danh sách rỗng hoặc dữ liệu thống kê giản lược, cần kiểm tra log và xác nhận database thay vì chỉ nhìn giao diện.

### “Nếu nhiều người đặt cùng một ca thì sao?”

Backend kiểm tra booking chưa bị hủy trước khi chèn bản ghi mới và trả `409` nếu thấy lịch đã có. Tuy nhiên schema hiện chưa có unique constraint cho HLV/ngày/giờ; vì vậy code hiện tại chưa đảm bảo khóa slot tuyệt đối cho hai yêu cầu đồng thời.

## 16. Thuật ngữ cần nhớ

| Thuật ngữ | Nghĩa ngắn gọn |
|---|---|
| Backend | Mã chạy phía máy chủ |
| Frontend | Mã giao diện chạy trên trình duyệt |
| API | Cách frontend giao tiếp với backend |
| Endpoint/route | Một địa chỉ API cụ thể |
| Request/response | Yêu cầu gửi đi / phản hồi nhận về |
| HTTP method | Hành động như đọc (`GET`), tạo (`POST`), sửa (`PATCH`), xóa (`DELETE`) |
| JSON | Định dạng trao đổi dữ liệu dạng tên và giá trị |
| Database | Nơi lưu dữ liệu có cấu trúc |
| SQL | Ngôn ngữ tạo và làm việc với database |
| PostgreSQL | Hệ quản trị cơ sở dữ liệu quan hệ được Supabase sử dụng |
| PostgREST | Lớp cung cấp REST API cho PostgreSQL |
| REST API | Kiểu API biểu diễn tài nguyên bằng đường dẫn và HTTP method |
| UUID | Mã định danh duy nhất dạng dài |
| Hash | Giá trị một chiều dùng để kiểm tra mật khẩu mà không lưu mật khẩu rõ |
| Salt | Giá trị ngẫu nhiên thêm vào trước khi băm mật khẩu |
| Cookie | Dữ liệu nhỏ trình duyệt tự gửi lại cho cùng website |
| Session/phiên | Trạng thái chứng minh người dùng đã đăng nhập |
| HMAC | Chữ ký tạo bằng khóa bí mật để phát hiện dữ liệu bị sửa |
| RLS | Cơ chế PostgreSQL kiểm soát hàng dữ liệu |
| Rate limit | Giới hạn số yêu cầu trong một khoảng thời gian |
| RPC | Gọi một hàm đã định nghĩa ở database |
| Serverless | Chạy mã phía server theo yêu cầu mà không tự quản lý server thường trực |
| Environment variable | Biến cấu hình tại môi trường chạy, thường dùng để giữ bí mật |

## 17. Tài liệu tham khảo trong dự án

- [Backend cloud](../netlify/functions/api.js)
- [Cấu trúc database](../supabase/schema.sql)
- [Cấu hình Netlify](../netlify.toml)
- [Hướng dẫn deploy Netlify/Supabase](./netlify-functions-setup.md)
- [Hướng dẫn chạy local](./backend-setup.md)
- [JavaScript quản lý tài khoản và hội viên/HLV](../js/ocean-app.js)
- [JavaScript dashboard quản trị](../js/admin.js)
