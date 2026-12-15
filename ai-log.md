# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại mới trên bản nháp `draft-booking-app`) | `Thêm khách mời cho lịch họp. Chạy build, không commit.` | Agent tự sửa `server/db.js`, `server/index.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css` và tạo mới `src/GuestInput.jsx`; thêm cột `guests`, API `PATCH /api/bookings/:id/guests`, sao chép `guests` khi đổi giờ, hiển thị chip khách mời và chạy `npm run build` thành công (`32 modules`, không commit). | Chạy `npm run server` (5191) và `npm run dev` (5190), mở `http://localhost:5190` bấm thử đặt lịch không khách, đặt 7 khách (có tên trùng `Lan, lan`) vào Phòng Sen (sức chứa 6), xem tab **Lịch của tôi**, bấm sửa khách mời trên thẻ, gọi thử `PATCH /api/bookings/4/reschedule`, chạy `npm run show:bookings` và đọc toàn bộ code thay đổi trước khi mở `docs/linh-answers.md`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Không nhập khách mời | Cho phép bỏ trống | Khớp câu 1 trong `docs/linh-answers.md`: *"Khách mời là tên người, không bắt buộc có."* |
| Định dạng dữ liệu nhập khách mời | Chỉ nhập tên người (bỏ gợi ý email) | Theo câu 1 trong `docs/linh-answers.md` (*"Khách mời là tên người"*), tránh gây hiểu nhầm hệ thống gửi thư mời qua email. |
| Tổng số người so với sức chứa phòng | Người đặt + số khách mời <= `capacity` của phòng | Theo câu 2 trong `docs/linh-answers.md`, không để đặt vượt sức chứa như trường hợp 7 khách + 1 người đặt vào Phòng Sen (6 chỗ). |
| Hai khách trùng tên trong một lịch | Chỉ ghi một lần | Theo câu 3 trong `docs/linh-answers.md` (giữ cách lọc trùng không phân biệt hoa/thường). |
| Đổi giờ lịch họp | Giữ nguyên danh sách khách mời | Theo câu 4 trong `docs/linh-answers.md` (sao chép `guests` từ dòng cũ sang dòng mới khi reschedule). |
| Hiển thị khách mời trên thẻ lịch | Hiện tối đa 3 tên, quá 3 người ghi `"và N người nữa"` | Theo câu 5 trong `docs/linh-answers.md`, tránh tràn chip trên thẻ khi có nhiều khách. |
| Sửa khách mời sau khi đặt / trùng tên người đặt / khách trùng lịch 2 phòng | Chưa tự chốt, cần hỏi lại chị Linh và nhóm | Các tình huống này chưa có trong `docs/linh-answers.md` nên không tự đoán thay nhóm. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì**: Agent tự đoán nhiều quy tắc nghiệp vụ trái hoặc vượt ngoài ý chị Linh khi lời giao không nói rõ; nổi bật nhất là **không kiểm tra tổng số người (`1 người đặt + số khách`) so với sức chứa phòng** (cho phép đặt 7 khách mời vào Phòng Sen sức chứa 6 người) và **hiển thị toàn bộ chip khách mời trên thẻ thay vì rút gọn `"và N người nữa"` khi quá 3 người**; ngoài ra còn gợi ý nhập cả email ở placeholder và tự thêm tính năng sửa khách mời sau khi đặt (`PATCH /api/bookings/:id/guests`).
- **Phát hiện bằng cách nào**: Đặt thử `"Họp nhiều khách"` vào Phòng Sen (`capacity = 6`) với `Lan, lan, Minh, Huy, Trang, Dũng, Cường, Hà` (7 khách sau lọc trùng) trên `http://localhost:5190` thấy vẫn báo `"Đã đặt phòng"` và tab **Lịch của tôi** hiện đủ cả 7 chip; đọc `server/index.js` và `src/MyBookings.jsx`, sau đó đối chiếu với `docs/linh-answers.md`.
- **Đã xử lý và kiểm lại ra sao**: Vì mục tiêu Bài 01 là nhận diện các quyết định agent tự đặt khi thiếu spec, đã chụp đủ 6 ảnh bằng chứng vào `evidence/`, lập bảng đối chiếu kèm 2 tình huống còn bỏ ngỏ trong `README.md`, và xóa bỏ hoàn toàn bản nháp `draft-booking-app` theo đúng yêu cầu đề bài.
