# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho phép đặt phòng từ hôm nay đến tối đa **14 ngày kể từ hôm nay** (**tính cả ngày thứ 14**); chặn cả trên giao diện và máy chủ; hiện lời báo tiếng Việt ghi rõ ngày xa nhất còn đặt được khi vượt giới hạn.
- Không làm: màn quản trị để đổi số ngày; hạn mức theo người; duyệt ngoại lệ.

## Hành vi
- Cho phép đặt phòng cho **hôm nay** và các ngày tiếp theo cho đến hết **ngày thứ 14 kể từ hôm nay** (`today + 14 ngày`).
- Từ chối các yêu cầu đặt phòng có ngày **trước hôm nay** (ngày đã qua) hoặc **từ ngày thứ 15 trở đi** (quá 14 ngày).
- **Máy chủ (`POST /api/bookings`)** phải kiểm tra và từ chối (HTTP `400`) mọi yêu cầu không hợp lệ, không chỉ chặn trên màn hình.
- Lời báo lỗi khi đặt quá xa phải viết bằng tiếng Việt và **ghi rõ ngày xa nhất còn đặt được** (dạng `DD/MM/YYYY`, ví dụ: `Chỉ được đặt trước tối đa 14 ngày (xa nhất là DD/MM/YYYY).`).
- Lời báo lỗi khi đặt ngày đã qua phải viết bằng tiếng Việt rõ ràng (ví dụ: `Không thể đặt phòng cho ngày đã qua.`).
- **Lịch đã đặt từ trước luôn được giữ nguyên**, kể cả khi ngày đặt xa hơn 14 ngày kể từ hôm nay.

## Trường hợp biên
- **Ngày hôm nay (ngày 0):** đặt được bình thường.
- **Ngày thứ 14 (`today + 14 ngày`):** đặt được (tính cả ngày thứ 14).
- **Ngày thứ 15 (`today + 15 ngày`) trở đi:** bị từ chối ở cả màn hình và máy chủ, kèm lời báo ghi rõ ngày xa nhất còn đặt được.
- **Ngày đã qua (`< today`):** bị từ chối ở cả màn hình và máy chủ.
- **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`):** không kiểm tra giới hạn 14 ngày vì ngày không đổi, nhất quán với quy tắc giữ nguyên lịch đã đặt từ trước.
- **Phạm vi kiểm tra:** áp dụng ở cả màn Đặt phòng (client) và API máy chủ (`POST /api/bookings`).

## Tiêu chí nghiệm thu
1. Đặt phòng cho ngày hôm nay thành công (HTTP `201`).
2. Đặt phòng cho ngày thứ 14 kể từ hôm nay thành công (HTTP `201`).
3. Đặt phòng cho ngày thứ 15 kể từ hôm nay bị từ chối trên giao diện và tại `POST /api/bookings` (HTTP `400`), lời báo ghi rõ ngày xa nhất còn đặt được.
4. Đặt phòng cho ngày hôm qua bị từ chối trên giao diện và tại `POST /api/bookings` (HTTP `400`).
5. Gọi trực tiếp `POST /api/bookings` bỏ qua giao diện với ngày quá 14 ngày hoặc ngày đã qua vẫn bị máy chủ từ chối (HTTP `400`).
6. Các lịch đã đặt từ trước có ngày xa hơn 14 ngày vẫn còn nguyên trong cơ sở dữ liệu và hiển thị bình thường.
