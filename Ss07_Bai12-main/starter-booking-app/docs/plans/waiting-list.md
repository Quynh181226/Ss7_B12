# Waiting List Implementation Plan (Phương án B — Đầy đủ)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng đầy đủ tính năng xếp hàng chờ phòng họp (ưu tiên VIP + FIFO, báo trống trọn vẹn hoặc ≥ 50% khung giờ, giữ lượt 15 phút & chuyển lượt trên web, màn hình lễ tân) trên `starter-booking-app` mà không gửi email/tin nhắn thật.

**Architecture:** Mở rộng SQLite (`server/db.js`) với bảng `waitlist` và các hàm dịch vụ thuần Node (`server/waitlist.js`) để tính khoảng trống, xếp hạng ưu tiên (`is_vip DESC, created_at ASC`), giữ lượt và chuyển lượt. Backend (`server/index.js`) cung cấp REST API cho hàng chờ và kích hoạt thông báo khi hủy/đổi lịch; Frontend React (`BookingForm.jsx`, `MyBookings.jsx`, `Waitlist.jsx`, `main.jsx`, `styles.css`) hiển thị thẻ thông báo và thao tác đặt/hủy bằng tiếng Việt.

**Tech Stack:** Node.js 22.13+ (`node:sqlite`, `node:http`, `node:test`), React 19, Vite 7.

**Spec:** [waiting-list.md](../specs/waiting-list.md)

## Global Constraints

- Chữ trên giao diện và lời báo lỗi viết bằng tiếng Việt; tên biến, hàm, file bằng tiếng Anh (`AGENTS.md`).
- Nút chính màu `#b3121b`, bo góc `8px` (`AGENTS.md`).
- Ngày hiển thị dạng `Thứ Hai, 14/12`; API và DB giữ `YYYY-MM-DD` (`AGENTS.md`).
- Danh sách trình bày bằng thẻ (`card`), không dùng bảng `<table>` (`AGENTS.md`).
- Không xóa dòng dữ liệu lịch sử: hủy ghi `cancelled_at` và phải hỏi xác nhận (`AGENTS.md`).
- Không gửi email hay tin nhắn thật; tối đa 3 lượt chờ đang hoạt động mỗi `owner`.
- Chưa được yêu cầu thì không commit (`AGENTS.md`).

## Review Focus

- **Quá hạn giữ lượt khi chưa có request mới:** Một lượt `notified` đã quá `expires_at` nhưng chưa kịp chuyển sang `expired` trước khi người khác gọi API → phải chạy hàm `expireAndPromoteWaitlist()` trước mọi thao tác đọc/ghi hàng chờ.
- **Đổi lịch làm trống một phần giờ:** Khi booking đổi từ `09:00–11:00` sang `10:00–11:00`, khoảng trống `09:00–10:00` (50% của `09:00–11:00`) phải kích hoạt lượt chờ nửa giờ, không bỏ sót `reschedule`.
- **Tranh chấp khi bấm "Đặt ngay":** Hai người hoặc một người đặt trực tiếp vừa đặt mất khoảng trống trước khi người `notified` bấm "Đặt ngay" → kiểm tra lại xung đột trên `bookings` trong transaction và trả `409` rõ ràng.
- **Giới hạn 3 lượt chờ tính cả trạng thái `notified`:** Người dùng có 2 `waiting` + 1 `notified` vẫn tính là 3 lượt đang hoạt động; chỉ `booked`, `expired`, `cancelled` mới giải phóng suất.
- **Dữ liệu `data.db` cũ chưa có bảng `waitlist`:** Server khởi động trên `data.db` có sẵn phải tự tạo bảng `waitlist` an toàn bằng `CREATE TABLE IF NOT EXISTS`.

---

## File Structure (8–9 files)

- Modify: `server/db.js` — thêm bảng `waitlist` vào schema khởi tạo SQLite.
- Create: `server/waitlist.js` — logic nghiệp vụ thuần (tính khoảng trống, khớp trọn vẹn/≥50%, ưu tiên VIP+FIFO, giữ lượt 15 phút, chuyển lượt).
- Modify: `server/index.js` — thêm endpoint `/api/waitlist`, `/api/waitlist/:id/cancel`, `/api/waitlist/:id/accept`, `/api/waitlist/:id/skip` và móc vào `cancel`/`reschedule` booking.
- Modify: `server/show-bookings.js` — in thêm danh sách lượt chờ hiện tại phục vụ kiểm tra CLI.
- Modify: `src/BookingForm.jsx` — hiển thị nút "Đăng ký chờ" và checkbox "Khách VIP" khi gặp lỗi trùng giờ `409`.
- Modify: `src/MyBookings.jsx` — hiển thị thẻ danh sách chờ của `owner`, thẻ thông báo chỗ trống kèm nút "Đặt ngay" / "Bỏ qua" / "Hủy chờ" (có xác nhận).
- Create: `src/Waitlist.jsx` — màn hình quản lý toàn bộ hàng chờ dành cho lễ tân (lọc theo phòng/ngày, thêm hộ VIP, hủy/chuyển lượt).
- Modify: `src/main.jsx` — thêm tab điều hướng "Hàng chờ" cho `Waitlist.jsx`.
- Modify: `src/styles.css` — bổ sung style thẻ chờ, badge VIP và banner có chỗ trống (giữ nút chính `#b3121b`, bo góc `8px`).

---

### Task 1: Schema bảng `waitlist` trong `server/db.js`

**Files:**
- Modify: `server/db.js`
- Test: `tests/waitlist-db.test.js`

**Interfaces:**
- Produces: Bảng `waitlist(id, room_id, owner, title, date, start_time, end_time, is_vip, status, available_start, available_end, notified_at, expires_at, created_at, cancelled_at)`.

- [ ] **Step 1: Write the failing test**

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {db} from '../server/db.js';

test('waitlist table exists with required columns', () => {
  const cols = db.prepare('PRAGMA table_info(waitlist)').all().map((c) => c.name);
  for (const name of ['id', 'room_id', 'owner', 'title', 'date', 'start_time', 'end_time', 'is_vip', 'status', 'available_start', 'available_end', 'notified_at', 'expires_at', 'created_at', 'cancelled_at']) {
    assert.ok(cols.includes(name), `Missing column ${name}`);
  }
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/waitlist-db.test.js`
Expected: FAIL because table `waitlist` has 0 columns.

- [ ] **Step 3: Add `CREATE TABLE IF NOT EXISTS waitlist` in `server/db.js`**

Thêm câu lệnh `CREATE TABLE IF NOT EXISTS waitlist (...)` với `is_vip INTEGER NOT NULL DEFAULT 0`, `status TEXT NOT NULL DEFAULT 'waiting'`, khóa ngoại `room_id REFERENCES rooms(id)`.

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test tests/waitlist-db.test.js`
Expected: PASS.

---

### Task 2: Logic xếp hàng, khớp nửa giờ & chuyển lượt trong `server/waitlist.js`

**Files:**
- Create: `server/waitlist.js`
- Test: `tests/waitlist-logic.test.js`

**Interfaces:**
- Consumes: `db` từ `server/db.js`.
- Produces:
  - `countActiveWaitlist(db, owner): number`
  - `findMatchingSlot(bookings, waitStart, waitEnd): {startTime, endTime, isPartial} | null`
  - `promoteNextWaitlist(db, roomId, date, nowIso): object | null`
  - `expireOverdueWaitlist(db, nowIso): number`

- [ ] **Step 1: Write the failing test**

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {findMatchingSlot} from '../server/waitlist.js';

test('findMatchingSlot returns full or >=50% available slot and rejects <50%', () => {
  const bookings = [{start_time: '10:00', end_time: '11:00'}];
  const half = findMatchingSlot(bookings, '09:00', '11:00');
  assert.deepEqual(half, {startTime: '09:00', endTime: '10:00', isPartial: true});

  const tooSmall = findMatchingSlot([{start_time: '09:20', end_time: '11:00'}], '09:00', '11:00');
  assert.equal(tooSmall, null);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/waitlist-logic.test.js`
Expected: FAIL with module not found `../server/waitlist.js`.

- [ ] **Step 3: Implement `server/waitlist.js`**

Cài đặt:
- Chuyển đổi `HH:MM` sang phút để tính khoảng trống trong `[waitStart, waitEnd]` trừ đi các `bookings` đang active (`cancelled_at IS NULL`).
- Chọn khoảng trống liên tục lớn nhất; đạt nếu `maxFree >= desiredDuration` (`isPartial: false`) hoặc `maxFree >= desiredDuration * 0.5` (`isPartial: true`).
- `promoteNextWaitlist`: gọi `expireOverdueWaitlist` trước, truy vấn ứng viên `status = 'waiting'` theo `ORDER BY is_vip DESC, created_at ASC, id ASC`, cập nhật ứng viên đầu tiên khớp giờ thành `status = 'notified'`, `expires_at = now + 15 phút`.

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test tests/waitlist-logic.test.js`
Expected: PASS.

---

### Task 3: API hàng chờ & tích hợp hủy/đổi lịch trong `server/index.js`

**Files:**
- Modify: `server/index.js`
- Test: `tests/waitlist-api.test.js`

**Interfaces:**
- Consumes: `countActiveWaitlist`, `promoteNextWaitlist`, `expireOverdueWaitlist` từ `server/waitlist.js`.
- Produces:
  - `GET /api/waitlist?owner=...`
  - `POST /api/waitlist` (kiểm tra đủ trường, `endTime > startTime`, kiểm tra giới hạn 3 lượt active)
  - `PATCH /api/waitlist/:id/cancel` (ghi `cancelled_at`, `status = 'cancelled'`)
  - `PATCH /api/waitlist/:id/accept` (tạo booking trong transaction với `available_start..available_end`, cập nhật `status = 'booked'`)
  - `PATCH /api/waitlist/:id/skip` (đánh dấu `expired` và gọi `promoteNextWaitlist`)

- [ ] **Step 1: Write the failing test**

Kiểm tra `POST /api/waitlist` trả `400` khi `owner` đã có 3 lượt chờ active, và kiểm tra khi `PATCH /api/bookings/:id/cancel` chạy thì người chờ VIP được ưu tiên lên `notified` trước người thường.

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test tests/waitlist-api.test.js`
Expected: FAIL with `404` on `/api/waitlist`.

- [ ] **Step 3: Implement endpoints & hooks in `server/index.js`**

Thêm các route `/api/waitlist*` và gọi `promoteNextWaitlist(db, roomId, date, nowIso)` sau khi `cancel` hoặc `reschedule` booking thành công.

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test tests/waitlist-api.test.js`
Expected: PASS.

---

### Task 4: Cập nhật `server/show-bookings.js`

**Files:**
- Modify: `server/show-bookings.js`

**Interfaces:**
- Consumes: `db` từ `server/db.js`.

- [ ] **Step 1: Inspect `server/show-bookings.js` and add waitlist printout**

In thêm danh sách `waitlist` (trạng thái, `is_vip`, khung giờ chờ, `available_start..available_end`) bên dưới bảng bookings khi chạy `npm run show:bookings`.

- [ ] **Step 2: Verify CLI output**

Run: `npm run show:bookings`
Expected: In ra danh sách phòng đặt và danh sách chờ không lỗi.

---

### Task 5: Đăng ký chờ từ `src/BookingForm.jsx`

**Files:**
- Modify: `src/BookingForm.jsx`

**Interfaces:**
- Consumes: `POST /api/bookings`, `POST /api/waitlist`.

- [ ] **Step 1: Update `BookingForm.jsx`**

- Thêm checkbox **"Khách VIP (ưu tiên hàng chờ)"** (hoặc hiện khi có xung đột).
- Khi `POST /api/bookings` trả `409`, hiển thị thông báo trùng giờ kèm nút **"Đăng ký chờ"** (class nút chính `#b3121b`, bo góc `8px`).
- Khi bấm **"Đăng ký chờ"**, gọi `POST /api/waitlist` với `roomId, owner, title, date, startTime, endTime, isVip` và hiển thị kết quả tiếng Việt (thành công hoặc lỗi vượt quá 3 lượt).

- [ ] **Step 2: Verify build**

Run: `npm run build`
Expected: Vite build thành công, không lỗi JSX.

---

### Task 6: Thẻ chờ & thao tác Đặt ngay / Bỏ qua / Hủy chờ trong `src/MyBookings.jsx`

**Files:**
- Modify: `src/MyBookings.jsx`

**Interfaces:**
- Consumes: `GET /api/waitlist?owner=...`, `PATCH /api/waitlist/:id/accept`, `PATCH /api/waitlist/:id/skip`, `PATCH /api/waitlist/:id/cancel`.

- [ ] **Step 1: Render waitlist cards in `MyBookings.jsx`**

- Tải song song `/api/bookings?owner=...` và `/api/waitlist?owner=...`.
- Trình bày bằng **thẻ** (`card`, không dùng `<table>`), ngày dạng `Thứ Hai, 14/12`.
- Nếu `status === 'notified'`: hiện rõ khung giờ trống (`availableStart - availableEnd`, ghi chú nếu trống một phần), hạn giữ lượt (`expiresAt`), nút **"Đặt ngay"** (`#b3121b`), nút **"Bỏ qua"**.
- Nút **"Hủy chờ"** phải có bước hỏi xác nhận trước khi gọi `PATCH /api/waitlist/:id/cancel`.

- [ ] **Step 2: Verify build**

Run: `npm run build`
Expected: Vite build thành công.

---

### Task 7: Màn hình quản lý hàng chờ cho Lễ tân (`src/Waitlist.jsx`) & điều hướng (`src/main.jsx`)

**Files:**
- Create: `src/Waitlist.jsx`
- Modify: `src/main.jsx`

**Interfaces:**
- Consumes: `GET /api/waitlist`, `GET /api/rooms`, `POST /api/waitlist`, `PATCH /api/waitlist/:id/skip`, `PATCH /api/waitlist/:id/cancel`.

- [ ] **Step 1: Create `src/Waitlist.jsx` and wire into `src/main.jsx`**

- Trong `src/main.jsx`, thêm `waitlist: 'Hàng chờ'` vào `TITLES` và thêm nút tab **"Hàng chờ"** trên `<nav className="app-nav">`.
- Trong `src/Waitlist.jsx`, hiển thị toàn bộ danh sách chờ dạng thẻ, có bộ lọc theo phòng/ngày, huy hiệu **VIP**, trạng thái (`Đang chờ`, `Có chỗ trống`, `Đã đặt`, `Hết hạn`, `Đã hủy`), và thao tác tạo lượt chờ hộ hoặc hủy/chuyển lượt (có xác nhận khi hủy).

- [ ] **Step 2: Verify build**

Run: `npm run build`
Expected: Vite build thành công.

---

### Task 8: Style thẻ chờ & kiểm tra tổng thể (`src/styles.css`)

**Files:**
- Modify: `src/styles.css`

- [ ] **Step 1: Add styles in `src/styles.css`**

Thêm style cho thẻ danh sách chờ, badge `VIP`, banner thông báo chỗ trống; đảm bảo nút chính dùng `#b3121b` và bo góc `8px` theo `AGENTS.md`.

- [ ] **Step 2: Run full verification**

Run: `node --test tests/*.test.js` và `npm run build`
Expected: Toàn bộ unit/API test PASS và `npm run build` thành công.

---

## Self-Review

- **Spec coverage:** Đầy đủ mọi mục trong [waiting-list.md](../specs/waiting-list.md) (đăng ký chờ khi 409, giới hạn 3 lượt, VIP + FIFO, khớp trọn vẹn & ≥ 50%, giữ lượt 15 phút + chuyển lượt, hủy có xác nhận, màn hình lễ tân, không email/SMS/nhắc 15 phút).
- **Step scan:** Mỗi task có file, interface, test và lệnh kiểm tra rõ ràng.
- **Type consistency:** Tên cột DB (`is_vip`, `available_start`, `available_end`, `expires_at`, `cancelled_at`) và JSON API (`isVip`, `availableStart`, `availableEnd`, `expiresAt`) nhất quán giữa các task.
