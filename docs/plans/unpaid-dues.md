# Kế hoạch triển khai: lệnh in người chưa nộp quỹ tháng (`unpaid`)

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong mỗi task thì dừng để Nam đọc diff, không tự lưu lịch sử git.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` chỉ đọc dữ liệu và in ra màn hình các thành viên đang hoạt động chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc.

**Architecture:** Tách toàn bộ phần tính toán sang `src/dues.js` (xuất `unpaidMembers` và `unpaidLines`), tái sử dụng `MONTHLY_DUES`, `entriesOfMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn. `src/app.js` chỉ đọc đối số dòng lệnh, kiểm tháng bằng `parseMonth`, gọi hàm, in kết quả và đặt mã thoát.

**Tech Stack:** Node 22, CommonJS (`require`, `module.exports`), `node:test` (không cài thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Ràng buộc chung

- CommonJS; tái sử dụng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn, không viết lại hàm trùng.
- Lỗi đối số in ra stderr bằng `console.error`, đặt mã thoát `1`.
- Không sửa `data/`, không cài thêm gói npm, không sửa các bài test hiện có.
- `npm test` phải qua hết sau mỗi task; dừng lại sau từng task để người giao việc đọc diff.

---

### Task 1: Tính thành viên đang hoạt động còn thiếu quỹ trong `src/dues.js`

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js` (các mô-đun có sẵn, không phụ thuộc task nào đứng trước).
- Produces: `unpaidMembers(entries, members, month) -> Array<{ name: string, deficit: number }>` và `unpaidLines(entries, members, month) -> string[]` cho tháng có khoản nộp dương và có thành viên `active: true` nộp thiếu.

- [ ] **Step 1: Viết `unpaidMembers` và nhánh có người nộp thiếu của `unpaidLines` trong `src/dues.js`**

Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, chỉ lấy các khoản nộp dương (`e.amount > 0`; khoản chi số âm không trừ vào tiền đã nộp). Duyệt `members` theo đúng thứ tự trong `data/members.json`, chỉ giữ người có `member.active === true`. Cộng dồn các khoản nộp dương khớp tên qua `samePerson(e.name, member.name)`. Nếu tổng đã nộp nhỏ hơn `MONTHLY_DUES`, thêm `{ name: member.name, deficit: MONTHLY_DUES - paid }`. Khi danh sách thiếu khác rỗng, `unpaidLines` trả dòng đầu `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` cùng từng dòng `- ${item.name}: còn thiếu ${vnd(item.deficit)}`.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Kiểm tra trên dữ liệu mẫu và sổ thật tháng `2026-11`: gộp hai lần nộp của `"bình "` (50.000 đ) và `"Bình"` (50.000 đ) thành đủ 100.000 đ; bỏ qua khoản chi `-120000` của `Linh` (đã nộp 150.000 đ); bỏ qua `An` (`active: false`); giữ thứ tự và tên gốc `Nam` (thiếu `100.000 đ`), `Hà` (thiếu `50.000 đ`).

- [ ] **Step 3: Kiểm tra bằng bộ test**

Run: `npm test`
Expected: Toàn bộ bài test hiện có và bài test mới đều qua (0 thất bại), mã thoát 0.

- [ ] **Step 4: Dừng để Nam đọc diff**

---

### Task 2: Bổ sung trường hợp mọi người nộp đủ và tháng chưa có khoản nộp trong `src/dues.js`

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidMembers` và `unpaidLines` trong `src/dues.js` từ Task 1; `monthLabel` từ `src/month.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]` xử lý thêm tháng chưa có khoản nộp dương nào và tháng mọi thành viên `active: true` đã nộp đủ.

- [ ] **Step 1: Mở rộng `unpaidLines` trong `src/dues.js` cho hai trường hợp biên của tháng hợp lệ**

Sau khi lọc các khoản nộp dương (`e.amount > 0`) trong `entriesOfMonth(entries, month)`:
- Nếu không có khoản nộp dương nào (`payments.length === 0`), trả mảng 1 dòng `` [`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.`] ``.
- Nếu có ít nhất một khoản nộp dương và `unpaidMembers(entries, members, month)` rỗng, trả mảng 1 dòng `` [`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.`] ``.

- [ ] **Step 2: Bổ sung unit test cho hai nhánh biên trong `test/dues.test.js`**

Kiểm tra tháng `2026-10` (cả 4 thành viên `active: true` nộp đủ 100.000 đ, khoản chi `-80000` của `Linh` không làm thiếu quỹ), tháng `2026-12` (chưa có khoản nộp dương nào, tiền nộp dư 50.000 đ tháng 11 của `Linh` không chuyển sang), và trường hợp tháng chỉ có khoản chi âm nhưng không có khoản nộp dương.

- [ ] **Step 3: Kiểm tra bằng bộ test**

Run: `npm test`
Expected: Toàn bộ bài test trong thư mục test đều qua (0 thất bại), mã thoát 0.

- [ ] **Step 4: Dừng để Nam đọc diff**

---

### Task 3: Nối lệnh `unpaid` cho các tháng hợp lệ trong `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `src/dues.js` (Task 1 và Task 2); `parseMonth` từ `src/month.js`; `loadEntries`, `loadMembers` từ `src/ledger.js`.
- Produces: nhánh `command === 'unpaid'` trong `src/app.js` nhận `<YYYY-MM>` hợp lệ, in từng dòng kết quả ra stdout và trả mã thoát `0`.

- [ ] **Step 1: Nối nhánh `unpaid` cho tháng hợp lệ trong `src/app.js`**

Nhập `loadMembers` từ `./ledger` và `{ unpaidLines }` từ `./dues`. Trong `main(args)`, thêm nhánh `if (command === 'unpaid')`: đọc `month = parseMonth(monthText)`; khi `month` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` và `return 0`.

- [ ] **Step 2: Kiểm tra ba lệnh `unpaid` với tháng hợp lệ của spec**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát 0.

Run: `node src/app.js unpaid 2026-10`
Expected:
```text
Tháng 10/2026: mọi người đã nộp đủ.
```
Mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected:
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
Mã thoát 0.

- [ ] **Step 3: Dừng để Nam đọc diff**

---

### Task 4: Báo lỗi đối số thiếu hoặc sai dạng, thêm test CLI và kiểm hồi quy

**Files:**
- Modify: `src/app.js`
- Create: `test/unpaid-cli.test.js`

**Interfaces:**
- Consumes: nhánh `command === 'unpaid'` trong `src/app.js` từ Task 3; `parseMonth` từ `src/month.js`.
- Produces: xử lý lỗi thiếu tháng hoặc tháng sai dạng của lệnh `unpaid` (in `console.error`, mã thoát `1` giống khuôn lệnh `total`), tệp test tích hợp dòng lệnh `test/unpaid-cli.test.js`, giữ nguyên lệnh `total` và dữ liệu `data/`.

- [ ] **Step 1: Bổ sung kiểm lỗi đối số cho nhánh `unpaid` trong `src/app.js`**

Đầu nhánh `if (command === 'unpaid')`:
- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` rồi `return 1`.
- Nếu `!month`: gọi `console.error(\`Tháng không hợp lệ: \${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` rồi `return 1`.

- [ ] **Step 2: Viết test tích hợp dòng lệnh trong `test/unpaid-cli.test.js`**

Dùng `node:test`, `node:assert` và `child_process.spawnSync` gọi `node src/app.js` cho đủ 6 lệnh `unpaid` của spec (so khớp từng dòng stdout/stderr và mã thoát `0` hoặc `1`) và xác nhận nội dung `data/ledger.json`, `data/members.json` không thay đổi.

- [ ] **Step 3: Kiểm tra các lệnh báo lỗi và kiểm tra hồi quy phần cũ**

Run: `node src/app.js unpaid`
Expected:
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```
Mã thoát 1.

Run: `node src/app.js unpaid 2026-13`
Expected:
```text
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
```
Mã thoát 1.

Run: `node src/app.js unpaid 11/2026`
Expected:
```text
Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)
```
Mã thoát 1.

Run: `node src/app.js total 2026-11`
Expected:
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```
Mã thoát 0.

Run: `npm test`
Expected: Toàn bộ bài test cũ và mới đều qua (0 thất bại), mã thoát 0.

Run: `git status --short data/`
Expected: Không in dòng nào (dữ liệu trong thư mục data giữ nguyên), mã thoát 0.

- [ ] **Step 4: Dừng để Nam đọc diff**
