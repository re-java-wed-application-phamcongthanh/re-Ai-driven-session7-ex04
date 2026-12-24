# Kết quả rà soát và sửa Spec — S07 Bài 04

## 1. Bảng chỗ hở tự lập trước khi hỏi agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | Đổi điều đã chốt + Thiếu | Sửa thành tối đa **14 ngày kể từ hôm nay**, lời báo tiếng Việt phải **ghi rõ ngày xa nhất còn đặt được**. |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | Tự thêm + Đổi điều đã chốt | Bỏ gợi ý này; đưa **màn quản trị** vào mục `Không làm` đúng theo `team-answers.md`. |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | Thiếu + Bỏ ngỏ | Nêu rõ **cả giao diện và máy chủ (`POST /api/bookings`)** đều từ chối (HTTP `400`), ghi cụ thể thông báo cho từng trường hợp (quá xa phải có ngày xa nhất; ngày đã qua báo không đặt được). |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ (nói hai đường) + Đổi điều đã chốt | Chốt dứt khoát: **Lịch đã đặt từ trước luôn được giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ (nói hai đường) + Đổi điều đã chốt | Chốt dứt khoát: **Hôm nay đặt được, tính cả ngày thứ 14** (`today + 14 ngày`), từ ngày thứ 15 và ngày đã qua bị từ chối. |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm / Chưa có trong `team-answers.md` | Tự chốt **đồng ý giữ quy tắc này**: đổi giờ chỉ đổi khung giờ trong ngày nên không kiểm giới hạn 14 ngày, nhất quán với việc giữ nguyên lịch cũ > 14 ngày. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` | Thiếu + Đổi điều đã chốt | Bổ sung **kiểm tra bắt buộc ở máy chủ (`POST /api/bookings`)**, không chỉ chặn trên màn hình. |
| 8 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ (mơ hồ) + Thiếu | Thay bằng các tiêu chí nghiệm thu cụ thể cho: hôm nay, ngày thứ 14, ngày thứ 15, ngày đã qua, gọi API trực tiếp trả HTTP `400` có ngày xa nhất, và giữ nguyên lịch cũ > 14 ngày. |

## 2. Kết quả nhờ agent duyệt ở hội thoại mới
- **Chỗ agent tìm thêm được:** Agent phát hiện thêm dòng `Không làm: hạn mức theo người; duyệt ngoại lệ.` cũng là phần spec tự thêm ngoài `team-answers.md`, và chỉ ra spec thiếu hẳn câu xác nhận *"Hôm nay đặt được"* trong mục Hành vi / Trường hợp biên.
- **Chỗ agent bỏ sót hoặc báo nhầm:** Agent không bỏ sót mục nào trong 8 chỗ đã rà; tuy nhiên agent xếp dòng `Không làm: hạn mức theo người; duyệt ngoại lệ.` vào nhóm tự thêm cần xem xét — thực tế giữ 2 giới hạn phạm vi này là hợp lý để tránh phình scope.

## 3. Các chỗ chưa có câu trả lời đã tự chốt và lý do
- **Đổi giờ (`reschedule`) khi ngày không đổi:** Tự chốt **không kiểm giới hạn 14 ngày**, vì `team-answers.md` đã chốt giữ nguyên các lịch cũ xa hơn 14 ngày; nếu chặn đổi giờ trên lịch cũ thì vô tình làm hỏng thao tác trên lịch đã được giữ nguyên.
- **Không làm hạn mức theo người và duyệt ngoại lệ:** Tự chốt **giữ nguyên trong mục Không làm**, vì bài toán hiện tại chỉ giới hạn khoảng ngày đặt trước chung cho toàn hệ thống, tránh phát sinh thêm nghiệp vụ phân quyền.

## 4. Kiểm tra lại sau khi sửa spec
- Đã sửa `docs/specs/booking-window.md` đúng theo toàn bộ `docs/team-answers.md` và các quyết định tự chốt.
- Không có code nào được viết hay chỉnh sửa (đúng yêu cầu đề bài).
