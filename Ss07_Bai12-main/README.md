# Gói bài tập Session 07: Spec-driven development

Cần Node.js 22.13 trở lên và Antigravity IDE. Không cần công cụ trả phí.

| Thư mục | Dùng cho |
|---|---|
| starter-booking-app | Bài 01, 02, 06, 07, 08, 10, 12 đến 15 (có sẵn AGENTS.md) |
| ex03/app, ex05/app, ex09/app, ex11/app | Dự án riêng của Bài 03, 05, 09, 11 |
| ex01, ex02, ex04, ex06, ex07, ex08, ex10, ex12, ex14 | Tài liệu đầu vào của bài cùng số |
| templates/ai-log.md | Mẫu nhật ký giao việc cho mọi bài |

## Chạy một dự án

Mở đúng thư mục dự án (ví dụ ex03/app) trong Antigravity, rồi:

```text
npm install
npm run server
npm run dev
```

Hai lệnh cuối chạy ở hai cửa sổ terminal. Web ở http://localhost:5190. Chỉ chạy một dự án tại một thời điểm.

- Xem dữ liệu lịch đặt phòng: `npm run show:bookings`.
- Muốn dữ liệu về ban đầu: tắt server, xóa tệp server/data.db, chạy lại.

Muốn làm trên bản nháp thì chép cả thư mục dự án sang chỗ khác rồi mở bản chép.
Không đưa khóa API, mật khẩu hay tệp cấu hình MCP lên GitHub.
