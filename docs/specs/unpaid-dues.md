# Spec: lệnh in người chưa nộp quỹ tháng (`unpaid`)

Ngày: 17/12/2026 · Người viết: agent (sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in ra màn hình danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau mà không phải tự dò sổ tay.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu chỉ đọc từ `data/ledger.json` và `data/members.json` hiện có (mức quỹ `MONTHLY_DUES` là 100.000 đ/người/tháng). Mỗi tiêu chí ghi rõ lệnh, từng dòng in ra đúng từng chữ và mã thoát:

1. Tháng có người chưa nộp hoặc nộp thiếu (cộng dồn nhiều khoản nộp trong tháng và so tên không phân biệt hoa thường hay khoảng trắng hai đầu như Bình, không trừ khoản chi số âm của Linh, bỏ qua An có trạng thái đã rời nhóm, giữ đúng thứ tự và cách viết tên trong danh sách thành viên): `node src/app.js unpaid 2026-11` → in 3 dòng `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi thành viên đang trong nhóm đều đã nộp đủ mức 100.000 đ (khoản chi số âm của Linh không trừ vào tiền đã nộp): `node src/app.js unpaid 2026-10` → in 1 dòng `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp dương nào trong sổ quỹ (không in nhầm cả nhóm, không chuyển khoản nộp dư của tháng trước sang): `node src/app.js unpaid 2026-12` → in 1 dòng `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Thiếu đối số tháng khi gọi lệnh: `node src/app.js unpaid` → báo lỗi ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. Tháng vượt ngoài khoảng từ 01 đến 12: `node src/app.js unpaid 2026-13` → báo lỗi ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Tháng gõ sai khuôn YYYY-MM: `node src/app.js unpaid 11/2026` → báo lỗi ra stderr `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
7. Phần cũ và sổ quỹ thật không bị ảnh hưởng: `node src/app.js total 2026-11` vẫn in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, `npm test` qua hết toàn bộ bài test, và `git status --short data/` không in dòng nào → mã thoát 0.

## Ngoài phạm vi
- Tự động gửi tin nhắn nhắc nộp quỹ cho thành viên.
- Ghi thêm hoặc chỉnh sửa dữ liệu trong sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư của tháng này sang bù cho tháng sau.
- Tính nghĩa vụ nộp quỹ theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét trường `active` tại thời điểm chạy lệnh).
- Làm giao diện web cho sổ quỹ.

## Ràng buộc (từ AGENTS.md)
CommonJS (`require`, `module.exports`); phần tính toán của lệnh mới đặt trong tệp riêng ở `src/`, `src/app.js` chỉ đọc đối số, gọi hàm, in kết quả và đặt mã thoát; tái sử dụng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn; lỗi in bằng `console.error` với mã thoát 1; không sửa `data/`; không cài thêm gói npm; không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `node src/app.js unpaid <YYYY-MM>` chỉ đọc và in ra màn hình. Nhỏ gọn, phục vụ trực tiếp việc chị Linh nhắn nhắc.
- Bỏ: ghép chung vào lệnh `total`. Làm dài báo cáo thu chi trong khi mục đích dùng khác nhau.
- Bỏ: tự động gửi tin nhắn nhắc. Phải cấu hình tài khoản nhắn tin, chị Linh không yêu cầu.

## Để người làm tự chọn
Tên tệp mới trong `src/` và tên hàm tính danh sách dòng in cho lệnh `unpaid`.
