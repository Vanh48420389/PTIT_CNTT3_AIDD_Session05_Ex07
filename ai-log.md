# Nhật ký giao việc — Session 05 Bài 07

## Bảng đối chiếu từng dòng quy ước trong `AGENTS.md` (11 dòng, <= 15 dòng)

| STT | Dòng quy ước trong `AGENTS.md` | Đạt hay không | Đã bấm / kiểm gì |
|---|---|---|---|
| 1 | Chỉ dùng Node 22 (`node:http`, `node:sqlite`), React và CSS thuần; không cài thêm thư viện ngoài. | Đạt | Kiểm tra `package.json` và `git diff`: không thêm gói npm nào, chỉ dùng React và CSS có sẵn. |
| 2 | Dữ liệu hủy lịch là xóa mềm (`cancelled_at`); mọi truy vấn hiển thị lọc `cancelled_at IS NULL`. | Đạt | Hủy lịch #1 ở "Lịch của tôi", sau đó mở "Lịch theo phòng" chọn `Phòng Sen` -> lịch đã hủy không hiện nữa; `GET /api/bookings?roomId=1` trả `[]`. |
| 3 | Danh sách lịch sắp theo `date ASC, start_time ASC` và hỗ trợ `GET /api/bookings?roomId=<id>`. | Đạt | Đặt thêm 2 lịch khác giờ cho cùng một phòng, kiểm tra thứ tự thẻ trên màn "Lịch theo phòng" xếp đúng ngày tăng dần, giờ tăng dần. |
| 4 | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`. | Đạt | Mở "Lịch theo phòng" chọn `Phòng Trúc` -> thẻ hiển thị `Thứ Hai, 14/12 · 13:30–14:30`; chọn `Phòng Mai` -> `Thứ Ba, 15/12 · 14:00–15:30`. |
| 5 | Hiển thị bằng thẻ `.booking-card` trong `.booking-list`, không dùng `<table>`. | Đạt | Kiểm tra DOM & ảnh chụp `evidence/01-room-schedule.png`: dùng `<div class="booking-list">` và `<article class="booking-card">`. |
| 6 | Màu chính `#b3121b`, nút bo góc `8px`, tái sử dụng `src/styles.css`. | Đạt | Bấm tab "Lịch theo phòng" thấy nút active màu `#b3121b`, bo góc `8px`, thẻ và ô `<select>` đồng bộ với các màn cũ. |
| 7 | Hủy lịch xác nhận nội tuyến bằng `"Chắc chắn hủy"`, không dùng `window.confirm()`. | Đạt | Quay lại màn "Lịch của tôi", bấm `Hủy lịch` -> hiện nút `"Chắc chắn hủy"` và `"Giữ lại"`, không bật hộp thoại trình duyệt. |
| 8 | Trạng thái không có dữ liệu dùng `.empty-state` kèm lời nhắn tiếng Việt. | Đạt | Sau khi hủy hết lịch của `Phòng Sen`, chọn `Phòng Sen` trên "Lịch theo phòng" -> hiện hộp `.empty-state` với lời nhắn `"Phòng này hiện chưa có lịch đặt nào."` (`evidence/02-room-empty.png`). |
| 9 | Màn "Lịch theo phòng" chọn phòng, hiện người đặt + tiêu đề + ngày giờ, chỉ xem (không sửa, không hủy). | Đạt | Chọn lần lượt `Phòng Sen`, `Phòng Trúc`, `Phòng Mai` -> thấy rõ `Người đặt: Nam` / `Người đặt: Hà`, tiêu đề, ngày giờ; không có nút Đổi giờ hay Hủy lịch. |
| 10 | Không thay đổi hành vi của ba màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) và API hiện có. | Đạt | Mở lại cả 3 màn cũ: `Phòng họp` hiện đủ 3 phòng và bấm `Đặt phòng này` hoạt động; `Đặt phòng` tạo lịch mới thành công; `Lịch của tôi` đổi giờ và hủy lịch bình thường (`evidence/03-old-screens.png`). |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc toàn bộ mã nguồn hiện có (`server/` và `src/`), rồi soạn tệp `AGENTS.md` tối đa 15 dòng cho dự án đặt phòng họp, trong đó mỗi dòng đều kiểm chứng được và bổ sung quy ước cho màn mới 'Lịch theo phòng' (chỉ hiện lịch chưa hủy, xếp ngày rồi giờ, phòng trống có lời nhắn, giao diện/ngày giờ giống màn cũ, chỉ xem không sửa/hủy)." | Đã tạo `AGENTS.md` gồm 11 dòng (<= 15 dòng), súc tích, không lặp lại chi tiết code đã rõ, mỗi gạch đều kiểm chứng trực tiếp được. | Đếm số dòng `AGENTS.md` (11/15 dòng), kiểm tra từng gạch xem có câu mơ hồ nào không. |
| 2 *(hội thoại mới)* | "Dựng màn mới 'Lịch theo phòng' cho lễ tân theo đúng các quy ước trong `AGENTS.md`." | Đã bổ sung lọc `roomId` cho `GET /api/bookings` trong `server/index.js`, tạo `src/RoomSchedule.jsx` và gắn tab `Lịch theo phòng` vào `src/main.jsx`. | Chạy `npm run build` sạch; chạy server + Vite mở trình duyệt kiểm tra đủ 10 gạch quy ước (chọn từng phòng, kiểm tra phòng trống, kiểm tra không có nút sửa/hủy, mở lại cả 3 màn cũ) và chụp ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Không thấy chỗ lệch sau khi đối chiếu đủ 10 quy ước trong `AGENTS.md`.
- **Phát hiện bằng cách nào:** Đã chạy `npm run build`, gọi API kiểm tra `GET /api/bookings?roomId=...`, thao tác trực tiếp trên màn "Lịch theo phòng" với cả phòng có lịch lẫn phòng trống (sau khi hủy lịch), và mở lại đủ 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`).
- **Đã xử lý và kiểm lại ra sao:** Không cần chỉnh sửa thêm; mọi quy ước đều đạt và ảnh bằng chứng đã được lưu trong `evidence/`.
