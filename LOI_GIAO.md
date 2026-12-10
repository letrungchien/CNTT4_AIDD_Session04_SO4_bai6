# Lời giao cho từng bước

Họ tên: letrungchien
Lớp: CNTT4

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Cập nhật lệnh `add` trong `todo.js` để hỗ trợ tùy chọn `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày có thật trên lịch và lưu trường `due` vào `todos.json`.

Bối cảnh: App Todo chạy bằng Node 22 với tệp chính `todo.js`, đang có ba lệnh `add`, `list`, `done` và dữ liệu lưu trong `todos.json` dạng `{ nextId, tasks: [{ id, title, done }] }`. Hiện chưa có tính năng hạn.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Chỉ xử lý phần `add` và kiểm tra ngày (chưa đổi `list`, chưa thêm lệnh `due`). Khi không có `--han`, hành vi và đầu ra của `add` giữ y như cũ và phần tử trong `todos.json` không được có trường `due`. Ngày sai định dạng, ngày không có thật trên lịch (như `2026-02-30`), hoặc thiếu giá trị sau `--han` phải in đúng một dòng lý do ra stderr, không in ra stdout, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Tên nhiều từ không cần dấu nháy: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)`.
- Thêm việc không hạn giữ nguyên: `node todo.js add "A"` in `Đã thêm #1: A` và đối tượng trong `todos.json` không có khóa `due`.
- Ngày sai hoặc thiếu giá trị sau `--han`: `node todo.js add "A" --han 20-12-2026`, `node todo.js add "A" --han 2026-02-30`, và `node todo.js add "A" --han` đều in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Lệnh cũ giữ nguyên: `node todo.js list` và `node todo.js done 1` hoạt động y như trước (kiểm bằng `node kiem_tra.js 1` đạt 10/10).
```

## Bước 2

```text
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên định dạng cho việc không có hạn và dữ liệu cũ.

Bối cảnh: Bước 1 đã hoàn thành: `todo.js` đã có hàm kiểm tra ngày `isValidDate` và lệnh `add` đã hỗ trợ `--han <YYYY-MM-DD>`, lưu trường `due` vào `todos.json` (việc không có `--han` không có trường `due`). Lệnh `list` hiện vẫn chỉ in `#<số> [ ] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Chỉ cập nhật phần hiển thị của `list` (chưa thêm lệnh `due`). Không được làm thay đổi cách `list` in dữ liệu cũ (`mau_du_lieu/todos_cu.json` không có trường `due`). Lệnh `done` không được làm mất trường `due` của việc đã có hạn.

Tiêu chí hoàn thành:
- Danh sách trộn việc có hạn và không hạn: sau `node todo.js add "A" --han 2026-12-20` và `node todo.js add "B"`, chạy `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc đã xong vẫn hiện hạn: sau `node todo.js done 1`, chạy `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và `todos.json` vẫn giữ `due: "2026-12-20"`.
- Tương thích dữ liệu cũ: chép `mau_du_lieu/todos_cu.json` thành `todos.json`, chạy `node todo.js list` in đúng 3 dòng cũ không có `(hạn ...)` và thoát mã 0.
- Danh sách rỗng giữ nguyên: khi chưa có `todos.json`, chạy `node todo.js list` in `Chưa có việc nào.` và chạy `node kiem_tra.js 2` đạt 14/14 tình huống.
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
