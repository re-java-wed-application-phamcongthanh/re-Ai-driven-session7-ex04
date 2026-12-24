# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy đọc hai tệp `docs/team-answers.md` và `docs/specs/booking-window.md`, duyệt kỹ `booking-window.md` đối chiếu với `team-answers.md`, liệt kê mọi chỗ bỏ ngỏ, tự thêm, đổi điều đã chốt hoặc còn thiếu. Không sửa tệp. | Agent liệt kê 4 nhóm: 4 chỗ đổi điều đã chốt (1 tháng vs 14 ngày, màn quản trị, ngày biên thứ 14, lịch cũ hủy/giữ), 6 chỗ bỏ ngỏ/mơ hồ, 3 chỗ tự thêm (đổi giờ, hạn mức theo người/duyệt ngoại lệ, màn quản trị), và 4 chỗ thiếu (máy chủ từ chối, lời báo có ngày xa nhất, hôm nay đặt được, tiêu chí nghiệm thu). | Đối chiếu với bảng 8 mục tự lập trước đó; ghi nhận thêm ý agent tìm ra về `hạn mức theo người; duyệt ngoại lệ` và thiếu câu rõ ràng cho `Hôm nay đặt được`. |
| 2 | Sửa `docs/specs/booking-window.md` dựa trên `docs/team-answers.md` và các quyết định đã chốt (đổi giờ không kiểm giới hạn 14 ngày; giữ không làm hạn mức theo người và duyệt ngoại lệ). Không viết code. | Agent cập nhật toàn bộ 5 mục của `docs/specs/booking-window.md` rõ ràng, bỏ hết câu nói hai đường, bổ sung kiểm tra phía máy chủ và 6 tiêu chí nghiệm thu cụ thể. | Đọc lại từng dòng `docs/specs/booking-window.md` so với 6 gạch đầu dòng trong `docs/team-answers.md` và xác nhận không có thay đổi code nào. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ (`reschedule`) một lịch đã có khi ngày không đổi | Không kiểm giới hạn 14 ngày | Ngày đặt không thay đổi và nhất quán với quy tắc giữ nguyên các lịch cũ đã đặt xa hơn 14 ngày. |
| Phạm vi `hạn mức theo người; duyệt ngoại lệ` | Giữ trong mục `Không làm` | Giới hạn rõ phạm vi chỉ làm quy tắc 14 ngày chung, tránh phát sinh thêm màn/luồng phân quyền không có trong yêu cầu. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không có chỗ lệch sau khi sửa spec; trong lần duyệt ở hội thoại mới, agent liệt kê `Không làm: hạn mức theo người; duyệt ngoại lệ.` là chỗ tự thêm ngoài `team-answers.md`.
- Phát hiện bằng cách nào: So sánh danh sách của agent với 6 gạch đầu dòng trong `docs/team-answers.md`.
- Đã xử lý và kiểm lại ra sao: Tự chốt giữ 2 mục này ở phần `Không làm` để khóa phạm vi rõ ràng, ghi rõ lý do vào `answers.md` và `ai-log.md`, sau đó đọc lại toàn bộ `docs/specs/booking-window.md`.
