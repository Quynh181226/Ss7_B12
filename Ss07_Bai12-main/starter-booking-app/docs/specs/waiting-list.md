# Spec: Tính năng Xếp hàng chờ phòng họp (Waiting List) — Phương án B (Đầy đủ)

> **Tài liệu nguồn:** [ex12/docs/messages.md](../../../ex12/docs/messages.md)
> **Người quyết định cuối:** Chị Linh
> **Phạm vi đã chọn:** Phương án B (Đầy đủ — ước lượng 8–9 tasks, 8–9 files)

---

## 1. Mục tiêu & Bối cảnh

Khi phòng họp đã có người đặt trong khung giờ mong muốn, nhân viên cần có cách đăng ký **xếp hàng chờ** để nhận cơ hội đặt phòng khi có người hủy hoặc đổi lịch.

Từ các tin nhắn góp ý của 4 người (Chị Linh, Hà, Nam, Lễ tân), tài liệu này chốt phương án xử lý các ý kiến mâu thuẫn, xác định rõ phần **làm** và phần **không làm**, làm cơ sở lập kế hoạch triển khai trên `starter-booking-app`.

---

## 2. Quyết định gỡ mâu thuẫn & Điểm mờ

| Chủ đề | Quyết định chốt | Lý do |
|---|---|---|
| Tự động đặt vs. Chỉ báo | **Chỉ báo trên web + giữ lượt tạm thời để người dùng tự bấm đặt** (không tự tạo booking) | Tránh giữ phòng oan khi người chờ đã hết nhu cầu (theo góp ý của Nam), vẫn đảm bảo ưu tiên cho người đứng đầu hàng. |
| Thứ tự hàng chờ (FIFO vs. VIP) | **Ưu tiên VIP (`is_vip = 1`) lên trước; cùng nhóm thì ai đăng ký trước được trước (FIFO)** | Đáp ứng yêu cầu Phương án B đã chọn; vẫn giữ công bằng theo thời gian đăng ký trong cùng hạng. |
| Nhắc lịch trước giờ họp 15 phút | **Không làm** | Là tính năng khác trá hình (nhắc lịch họp), không thuộc bài toán xếp hàng chờ và vi phạm quy tắc không gửi email thật. |
| Khung giờ trống một phần | **Báo khi trống trọn vẹn HOẶC trống ít nhất một nửa thời lượng khung giờ chờ** | Đáp ứng yêu cầu Phương án B; hiển thị rõ khoảng giờ trống thực tế để người chờ cân nhắc có đặt hay không. |
| Giới hạn số chỗ chờ | **Tối đa 3 lượt chờ đang hoạt động (`waiting` / `notified`) cho mỗi `owner`** | Cụ thể hóa yêu cầu "tối đa vài chỗ" của Chị Linh, tránh đăng ký tràn lan. |
| Kênh thông báo | **Chỉ hiển thị trên giao diện web** | Tuân thủ quy tắc nghiệp vụ: không gửi email hay tin nhắn thật. |

---

## 3. Phạm vi thực hiện

### 3.1. Phần LÀM (In Scope)

1. **Đăng ký chờ từ màn hình Đặt phòng (`BookingForm.jsx`):**
   - Khi người dùng bấm đặt phòng và nhận lỗi trùng giờ (`409 Conflict`), hiển thị nút **"Đăng ký chờ"** (và tùy chọn đánh dấu **Khách VIP** nếu cần).
   - Kiểm tra giới hạn tối đa **3 lượt chờ** đang hoạt động (`status IN ('waiting', 'notified')`) cho mỗi `owner`. Nếu vượt quá, báo lỗi rõ ràng bằng tiếng Việt.
2. **Lưu trữ hàng chờ (`server/db.js`):**
   - Thêm bảng `waitlist` vào SQLite (`data.db`) gồm: `id`, `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`, `is_vip`, `status` (`waiting` | `notified` | `booked` | `expired` | `cancelled`), `available_start`, `available_end`, `notified_at`, `expires_at`, `created_at`, `cancelled_at`.
   - Giữ nguyên nguyên tắc không xóa dòng lịch sử (`cancelled_at` khi hủy).
3. **Sắp xếp & Kích hoạt thông báo khi có chỗ trống (`server/index.js`):**
   - Thứ tự ưu tiên: `is_vip DESC, created_at ASC, id ASC`.
   - Khi có booking bị hủy (`PATCH /api/bookings/:id/cancel`) hoặc đổi lịch (`PATCH /api/bookings/:id/reschedule`), hệ thống tìm các khoảng trống mới phát sinh trên `(room_id, date)` và đối chiếu với danh sách `waiting`:
     - **Khớp trọn vẹn:** khoảng trống bao phủ toàn bộ `[start_time, end_time]` của lượt chờ.
     - **Khớp một nửa giờ trở lên:** khoảng giao giữa khoảng trống và `[start_time, end_time]` có độ dài ≥ `0.5 * (end_time - start_time)`.
   - Chuyển lượt chờ có thứ tự cao nhất sang trạng thái `notified`, ghi nhận `available_start`, `available_end`, `notified_at`, và `expires_at` (giữ lượt trong **15 phút**).
4. **Xem thông báo, tự bấm đặt & chuyển lượt (`MyBookings.jsx`):**
   - Hiển thị danh sách lượt chờ của `owner` dưới dạng **thẻ** (không dùng bảng, đúng `AGENTS.md`).
   - Với lượt có trạng thái `notified`: hiển thị nổi bật khoảng giờ đang trống (trọn vẹn hoặc một phần) và hạn giữ lượt, kèm nút **"Đặt ngay"** (màu `#b3121b`, bo góc 8px) để người dùng tự xác nhận tạo booking và nút **"Bỏ qua"** để nhường lượt ngay cho người kế tiếp.
   - Nếu quá hạn `expires_at` mà người dùng chưa đặt, hệ thống tự chuyển lượt sang `expired` và thông báo cho người kế tiếp trong hàng chờ.
   - Cho phép **"Hủy chờ"** bất kỳ lúc nào (phải hỏi xác nhận trước khi hủy theo `AGENTS.md`).
5. **Màn hình quản lý hàng chờ cho Lễ tân (`Waitlist.jsx`):**
   - Thêm tab **"Hàng chờ"** trên thanh điều hướng (`main.jsx`) cho phép lễ tân xem toàn bộ các lượt đang chờ / đang giữ lượt theo phòng và ngày, tạo lượt chờ hộ (có chọn VIP), hoặc chuyển/hủy lượt khi cần.
   - Cập nhật `server/show-bookings.js` để hỗ trợ in thêm thống kê/danh sách chờ khi kiểm tra dữ liệu.

### 3.2. Phần KHÔNG LÀM (Out of Scope)

- **Không** gửi email, SMS, Zalo hoặc bất kỳ tin nhắn thật nào ra ngoài ứng dụng.
- **Không** làm tính năng gửi nhắc nhở trước giờ họp 15 phút.
- **Không** tự động tạo booking chính thức khi chưa có thao tác xác nhận của người chờ.
- **Không** xây dựng hệ thống tài khoản/đăng nhập/phân quyền (vẫn dùng tên `owner` như dữ liệu hiện có).
- **Không** thay đổi quy ước UI hiện tại (vẫn dùng tiếng Việt, trình bày dạng thẻ, ngày dạng `Thứ Hai, 14/12`, API/DB giữ `YYYY-MM-DD`).

---

## 4. Ràng buộc & Lưu ý rủi ro

- **Quy ước giao diện & dữ liệu (`AGENTS.md`):**
  - Chữ trên UI và thông báo lỗi bằng tiếng Việt; tên biến, hàm, file bằng tiếng Anh.
  - Nút chính màu `#b3121b`, bo góc `8px`.
  - Danh sách trình bày bằng thẻ (`card`), không dùng `<table>`.
  - Hủy lượt chờ phải có bước xác nhận; không `DELETE` khỏi DB.
- **Lưu ý tiến độ (Rủi ro phạm vi):**
  - Đề bài yêu cầu bản đầu làm được trong **một buổi** và dùng **dữ liệu hiện có**. Vì Phương án B bổ sung thêm thuộc tính VIP, cơ chế giữ lượt/hết hạn chuyển lượt, khớp một phần thời gian và màn hình lễ tân (ước lượng **8–9 tasks**, **8–9 files**), khối lượng này **có rủi ro vượt quá một buổi**. Nếu cần thu gọn để kịp trong 1 buổi, có thể tách VIP, khớp nửa giờ và màn hình lễ tân sang bản v2.

---

## 5. Tiêu chí nghiệm thu (Acceptance Criteria)

1. Khi đặt phòng bị trùng giờ (`409`), người dùng đăng ký chờ được và thấy lượt chờ trong mục của mình; vượt quá 3 lượt đang hoạt động thì bị từ chối với thông báo tiếng Việt rõ ràng.
2. Khi một booking bị hủy hoặc đổi giờ làm trống trọn vẹn hoặc ≥ 50% khung giờ chờ, lượt ưu tiên cao nhất (VIP trước, cùng hạng thì FIFO) chuyển sang `notified` và hiện thông báo trên web kèm khung giờ trống.
3. Người được báo có thể bấm **"Đặt ngay"** để tạo booking chính thức, hoặc **"Bỏ qua"** (hoặc hết hạn 15 phút) để hệ thống chuyển lượt cho người tiếp theo.
4. Người dùng có thể hủy lượt chờ sau khi xác nhận; dữ liệu trong DB chỉ cập nhật `cancelled_at` và `status = 'cancelled'`.
5. Lễ tân xem được toàn bộ hàng chờ ở tab **"Hàng chờ"**; không có bất kỳ email hay tin nhắn thật nào được gửi đi.
