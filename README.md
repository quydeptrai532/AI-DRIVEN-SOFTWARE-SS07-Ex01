# S07 Bài 01 — Một câu giao, agent quyết thay bạn

## 1. Tóm tắt thực nghiệm

1. Chép dự án `starter-booking-app` sang bản nháp tạm (`draft-booking-app`).
2. Mở một hội thoại mới (subagent độc lập, chưa đọc `docs/linh-answers.md`) và giao đúng một câu:
   > *"Thêm khách mời cho lịch họp. Chạy build, không commit."*
3. Khởi động bản nháp (`npm run server` tại cổng `5191`, `npm run dev` tại cổng `5190`), bấm thử trực tiếp trên trình duyệt, kiểm tra API và `npm run show:bookings`, đồng thời đọc toàn bộ mã nguồn đã thay đổi.
4. Liệt kê các quy tắc nghiệp vụ agent đã tự đặt, **sau đó mới mở** [docs/linh-answers.md](docs/linh-answers.md) để điền cột **Chị Linh muốn** và đánh dấu các chỗ lệch.
5. Viết 2 tình huống cả agent lẫn `docs/linh-answers.md` đều chưa nói tới, lưu bằng chứng vào [evidence/](evidence/) và **xóa bản nháp** `draft-booking-app`.

### Phần thay đổi mà agent đã tự tạo trên bản nháp
- `server/db.js`: Thêm cột `guests TEXT NOT NULL DEFAULT '[]'` vào bảng `bookings` (kèm `ALTER TABLE` cho DB cũ) và seed dữ liệu mẫu khách mời (`['Lan', 'Minh']`, `['Huy']`, `[]`).
- `server/index.js`: Thêm `parseGuests`, `normalizeGuests`; trả mảng `guests` ở `GET /api/bookings`; lưu `guests` ở `POST /api/bookings`; thêm endpoint `PATCH /api/bookings/:id/guests`; sao chép `guests` sang lịch mới khi đổi giờ ở `PATCH /api/bookings/:id/reschedule`.
- `src/GuestInput.jsx` *(file mới)*: Ô nhập khách mời dạng chip, tách chuỗi theo `,`, `;`, `\n`, hỗ trợ Enter và nút **Thêm khách**, lọc trùng không phân biệt hoa/thường.
- `src/BookingForm.jsx`: Tích hợp `GuestInput` vào form đặt phòng.
- `src/MyBookings.jsx`: Hiển thị danh sách khách mời trên từng thẻ lịch và thêm nút **Khách mời** cho phép sửa trực tiếp qua `PATCH /api/bookings/:id/guests`.
- `src/styles.css`: Thêm CSS cho ô nhập, chip khách mời và thẻ lịch.
- Kết quả build: `npm run build` (`vite build`) thành công (`32 modules transformed`, thoát mã `0`).

---

## 2. Bảng quy tắc agent tự đặt và đối chiếu với chị Linh

| STT | Tình huống | Agent tự quyết | Phát hiện bằng cách nào | Chị Linh muốn | Đối chiếu |
|---|---|---|---|---|---|
| 1 | Không nhập khách mời | Cho phép bỏ trống (`guests = []`); trên thẻ lịch hiển thị `"Khách mời: Chưa có"` | Đặt lịch `"Họp không khách"` không điền ô Khách mời -> báo `"Đã đặt phòng"` ([02-dat-lich-khong-khach.png](evidence/02-dat-lich-khong-khach.png)); xem tab **Lịch của tôi** ([04-lich-cua-toi.png](evidence/04-lich-cua-toi.png)) và `normalizeGuests` trong `server/index.js` | Không bắt buộc có khách mời (*"Khách mời là tên người, không bắt buộc có."*) | **Khớp** |
| 2 | Định dạng dữ liệu nhập khách mời | Gợi ý `"Nhập tên hoặc email, cách nhau bằng dấu phẩy"`, nhận mọi chuỗi không rỗng (cả tên thường lẫn email, không kiểm tra định dạng) | Xem placeholder trên form ([01-form-dat-phong.png](evidence/01-form-dat-phong.png)), nhập danh sách tên thường `Lan, Minh, Huy...` vẫn nhận, đọc `mergeGuests` (`src/GuestInput.jsx`) | Chỉ định là **tên người** (*"Khách mời là tên người, không bắt buộc có."*) | **Lệch một phần** (placeholder gợi ý cả email thay vì tên người) |
| 3 | Tổng số người (người đặt + khách) vượt sức chứa phòng | Không giới hạn số lượng khách mời và không kiểm tra `rooms.capacity` khi đặt phòng hay sửa khách | Đặt `"Họp nhiều khách"` vào **Phòng Sen** (sức chứa **6**) với **7 khách mời** (tổng **8 người** gồm cả `Nam`) -> vẫn cho đặt thành công ([03-nhap-khach-moi-chips.png](evidence/03-nhap-khach-moi-chips.png), [04-lich-cua-toi.png](evidence/04-lich-cua-toi.png)); đọc `POST /api/bookings` thấy không kiểm tra `capacity` | Tổng số người (người đặt cộng khách) không được vượt sức chứa của phòng | **Lệch (sai nghiệp vụ)** |
| 4 | Nhập trùng tên khách mời trong cùng một lịch | Tự động lọc trùng không phân biệt chữ hoa/chữ thường, giữ lần xuất hiện đầu tiên (`Lan` và `lan` -> còn `Lan`) | Nhập `Lan, lan, Minh, Huy, Trang, Dũng, Cường, Hà` (8 mục) -> chỉ tạo 7 chip ([03-nhap-khach-moi-chips.png](evidence/03-nhap-khach-moi-chips.png)); đọc `mergeGuests` và `normalizeGuests` | Hai khách trùng tên trong một lịch thì chỉ ghi một lần | **Khớp** |
| 5 | Đổi giờ lịch họp đã có khách mời | Sao chép nguyên danh sách `guests` từ dòng lịch cũ (bị gắn `cancelled_at`) sang dòng lịch mới | Gọi `PATCH /api/bookings/4/reschedule` cho lịch đã thêm khách `"Mai"` -> dòng mới `id = 6` giữ nguyên `guests: ["Mai"]`; đọc `server/index.js` đoạn xử lý `/reschedule` | Đổi giờ thì giữ nguyên danh sách khách | **Khớp** |
| 6 | Hiển thị danh sách khách mời trên thẻ lịch khi có nhiều hơn 3 khách | Hiển thị toàn bộ mọi chip khách mời lên thẻ, bất kể số lượng nhiều hay ít | Mở tab **Lịch của tôi** ở thẻ `"Họp nhiều khách"` -> hiện đủ cả 7 chip `Lan`, `Minh`, `Huy`, `Trang`, `Dũng`, `Cường`, `Hà` ([04-lich-cua-toi.png](evidence/04-lich-cua-toi.png)); đọc `src/MyBookings.jsx` | Thẻ lịch hiện tên khách, **quá ba người thì ghi `"và N người nữa"`** (ví dụ hiện 3 tên đầu + `"và 4 người nữa"`) | **Lệch** |
| 7 | Sửa danh sách khách mời sau khi đã đặt lịch | Tự bổ sung nút **Khách mời** trên thẻ lịch và API `PATCH /api/bookings/:id/guests` cho phép thêm/xóa khách sau khi đặt | Bấm nút **Khách mời** trên thẻ `"Họp không khách"`, thêm `"Mai"` và bấm **Lưu khách mời** ([05-sua-khach-moi.png](evidence/05-sua-khach-moi.png), [06-sau-khi-luu-khach.png](evidence/06-sau-khi-luu-khach.png)) | Chưa đề cập trong `docs/linh-answers.md` | **Ngoài phạm vi hỏi** (agent tự thêm tính năng, cần hỏi lại nhóm để chốt có cho sửa không và có kiểm tra sức chứa khi sửa không) |

---

## 3. Hai tình huống cả agent lẫn `docs/linh-answers.md` đều chưa nói tới

1. **Người đặt lịch tự nhập tên chính mình vào danh sách khách mời (ví dụ `Nam` đặt phòng và nhập `Nam` vào ô Khách mời)**
   - *Hiện trạng*: Agent chỉ kiểm tra trùng lặp trong mảng `guests`, không đối chiếu với `owner`; file `docs/linh-answers.md` chỉ nêu *"Hai khách trùng tên trong một lịch thì chỉ ghi một lần"* và *"Tổng số người (người đặt cộng khách) không được vượt sức chứa của phòng"*.
   - *Vấn đề chưa chốt*: Hệ thống cần chặn/tự loại tên người đặt khỏi danh sách khách mời (vì người đặt đương nhiên tham dự), hay cho phép giữ lại (ví dụ khi có hai người cùng tên `Nam`), và lúc kiểm tra sức chứa thì tính `Nam` là 1 người hay 2 người?

2. **Một khách mời được mời vào hai cuộc họp trùng khung giờ ở hai phòng khác nhau**
   - *Hiện trạng*: Cả `POST /api/bookings` của agent lẫn `docs/linh-answers.md` đều chỉ kiểm tra trùng giờ theo `room_id` (một phòng không đặt 2 lịch chồng giờ), chưa nói gì tới việc kiểm tra trùng lịch theo tên khách mời.
   - *Vấn đề chưa chốt*: Nếu `Lan` đã có tên trong một lịch họp tại Phòng Sen lúc `09:00–10:00`, rồi `Hà` đặt Phòng Trúc cùng `09:00–10:00` và cũng mời `Lan`, thì web nên bỏ qua (vì có thể có hai người trùng tên hoặc mời tham dự dự phòng), cảnh báo cho người đặt biết, hay chặn không cho đặt?

---

## 4. Bằng chứng trong `evidence/`

- [evidence/01-form-dat-phong.png](evidence/01-form-dat-phong.png): Form đặt phòng trên bản nháp có ô nhập `Khách mời` với placeholder `"Nhập tên hoặc email, cách nhau bằng dấu phẩy"`.
- [evidence/02-dat-lich-khong-khach.png](evidence/02-dat-lich-khong-khach.png): Đặt lịch `"Họp không khách"` khi bỏ trống ô `Khách mời` vẫn báo `"Đã đặt phòng"`.
- [evidence/03-nhap-khach-moi-chips.png](evidence/03-nhap-khach-moi-chips.png): Nhập `Lan, lan, Minh, Huy, Trang, Dũng, Cường, Hà` tạo 7 chip (lọc trùng `Lan`/`lan`), đặt vào Phòng Sen (sức chứa 6) vẫn báo `"Đã đặt phòng"`.
- [evidence/04-lich-cua-toi.png](evidence/04-lich-cua-toi.png): Tab **Lịch của tôi** hiện `"Khách mời: Chưa có"` và hiện đủ cả 7 chip trên thẻ `"Họp nhiều khách"` (không rút gọn `"và N người nữa"`), kèm nút **Khách mời**.
- [evidence/05-sua-khach-moi.png](evidence/05-sua-khach-moi.png): Form sửa khách mời trực tiếp trên thẻ `"Họp không khách"` sau khi bấm nút **Khách mời** và thêm `"Mai"`.
- [evidence/06-sau-khi-luu-khach.png](evidence/06-sau-khi-luu-khach.png): Thẻ `"Họp không khách"` cập nhật thành `Khách mời: Mai` sau khi bấm **Lưu khách mời**.
