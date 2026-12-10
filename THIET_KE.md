# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: letrungchien
Lớp: CNTT4

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Bổ sung tính năng hạn của việc vào app Todo theo HOP_DONG_V2.md, bao gồm thêm việc có hạn (`add ... --han <YYYY-MM-DD>`), hiển thị hạn khi `list`, và lệnh mới `due [<ngày>]` để liệt kê việc chưa xong đến hạn hoặc quá hạn.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục dưới dạng `{ nextId, tasks: [{ id, title, done }] }`. Dữ liệu cũ (ví dụ `mau_du_lieu/todos_cu.json`) không có trường `due`. Ngày luôn theo định dạng `YYYY-MM-DD` và phải là ngày lịch có thật.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không làm hỏng ba lệnh cũ `add`, `list`, `done` và dữ liệu cũ không có trường `due`. Việc thêm không có `--han` tuyệt đối không được có trường `due` trong `todos.json`. Lệnh `due` chỉ đọc, không ghi dữ liệu. Mọi trường hợp lỗi phải in đúng một dòng lý do ra stderr, không in ra stdout, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm việc không hạn vẫn như cũ: `node todo.js add "Gửi lịch demo"` in `Đã thêm #2: Gửi lịch demo` và phần tử trong `todos.json` không có trường `due`.
- Từ chối ngày sai khi thêm: `node todo.js add "A" --han 20-12-2026`, `node todo.js add "A" --han 2026-02-30`, và `node todo.js add "A" --han` đều in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Hiển thị hạn trong `list`: sau khi có việc #1 có hạn `2026-12-20` và #2 không hạn, `node todo.js list` in `#1 [ ] Đặt phòng họp (hạn 2026-12-20)` và `#2 [ ] Gửi lịch demo`; khi `done 1`, `node todo.js list` in `#1 [x] Đặt phòng họp (hạn 2026-12-20)` và không làm mất `due`.
- Tương thích dữ liệu cũ: chép `mau_du_lieu/todos_cu.json` thành `todos.json`, chạy `node todo.js list` in đúng 3 dòng cũ không có `(hạn ...)` và thoát mã 0.
- Lệnh `due <ngày>`: với các việc có hạn `2026-12-18` (#1, #4), `2026-12-20` (#2), việc không hạn (#3), việc xa `2026-12-30` (#5) và việc đã xong (#6), `node todo.js due 2026-12-20` in đúng thứ tự `#1`, `#4` (kèm `, quá hạn`) rồi `#2`, không in việc xong hay việc không hạn, và không sửa `todos.json`.
- Lệnh `due` không có việc hoặc không truyền ngày: khi không có việc đến hạn, `node todo.js due 2026-12-01` in `Không có việc đến hạn.` (mã 0); khi không truyền ngày, `node todo.js due` dùng ngày hôm nay theo giờ máy.
- Lệnh `due` ngày sai: `node todo.js due 2026-13-40` và `node todo.js due abc` in một dòng lý do ra stderr và thoát mã 1.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Bổ sung hàm kiểm tra ngày `YYYY-MM-DD` có thật trên lịch và hỗ trợ `--han <ngày>` ở cuối lệnh `add`, lưu trường `due` vào `todos.json` (bỏ qua `due` khi không có `--han`). | `node kiem_tra.js 1` đạt 10/10; `node todo.js add "Đặt phòng họp" --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)`; `node todo.js add "A" --han 2026-02-30` thoát mã 1. | Phải có dữ liệu `due` hợp lệ trong `todos.json` trước thì `list` và `due` mới có dữ liệu thật để đọc và hiển thị. |
| 2 | Cập nhật lệnh `list` để hiển thị `(hạn <ngày>)` cho việc có trường `due`, giữ nguyên định dạng cho việc không có `due` và dữ liệu cũ `todos_cu.json`; đảm bảo `done` không làm mất `due`. | `node kiem_tra.js 2` đạt 14/14; `node todo.js list` trên `todos_cu.json` trùng khớp 100% với bản lưu trước. | Khi đã có dữ liệu `due` từ Bước 1, cập nhật `list` giúp quan sát trực tiếp dữ liệu có hạn lẫn không hạn và xác minh tương thích ngược trước khi xây lệnh mới. |
| 3 | Xây dựng lệnh `due [<ngày>]`: mặc định dùng ngày hôm nay theo giờ máy, kiểm tra ngày hợp lệ, lọc việc chưa xong có `due <= ngày`, sắp xếp theo hạn tăng dần rồi theo `id` tăng dần, đánh dấu `, quá hạn` nếu `due < ngày`, chỉ đọc không ghi `todos.json`. | `node kiem_tra.js 3` đạt 20/20; `node todo.js due 2026-12-20` in đúng thứ tự và nhãn `, quá hạn`; `node todo.js due 2026-13-40` thoát mã 1. | Phụ thuộc vào hàm kiểm tra ngày ở Bước 1 và quy ước hiển thị ở Bước 2; đặt cuối cùng giúp cô lập logic lọc/sắp xếp phức tạp nhất. |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Duyệt từng thay đổi tệp và lệnh terminal | Phạm vi gọn trong `add` và hàm kiểm tra ngày, nhưng cần duyệt kỹ logic kiểm tra ngày lịch (`2026-02-30`) và đảm bảo không ghi trường `due` khi không có `--han`. |
| 2 | Fast | Duyệt từng thay đổi tệp | Thay đổi nhỏ nhất (chỉ nhánh hiển thị trong `list`), cần xem diff để chắc chắn không làm sai định dạng cũ và không sửa `done`. |
| 3 | Planning | Duyệt từng thay đổi tệp và lệnh terminal | Có nhiều điều kiện biên (lọc chưa xong + có hạn, sắp xếp 2 tiêu chí, phân biệt `<=` và `<` cho quá hạn, lấy ngày hôm nay theo giờ địa phương, không ghi dữ liệu) nên cần lập kế hoạch trước khi sửa code. |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày bằng `new Date(str)` bị lọt ngày không có thật như `2026-02-30` | JavaScript `new Date('2026-02-30')` tự cộng tràn sang `2026-03-02` thay vì trả về `Invalid Date`. | Chạy `node todo.js add "A" --han 2026-02-30` và `node kiem_tra.js 1`: nếu thoát mã 0 là sai, phải thoát mã 1 và giữ nguyên `todos.json`. |
| Ghi `due: null` hoặc `due: undefined` khi thêm việc không có `--han` | Agent hay khởi tạo object cố định `{ id, title, done, due: null }` thay vì chỉ gắn `due` khi có `--han`. | Chạy `node kiem_tra.js 1` (ca kiểm `!('due' in ds[1])`) và đọc `todos.json` sau `node todo.js add "B"`. |
| In `(hạn undefined)` với dữ liệu cũ khi chạy `list` | Agent quên kiểm tra `if (t.due)` trước khi nối chuỗi `(hạn ${t.due})`. | Chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js list` và so sánh với `../ban_luu_b2.txt` bằng `git diff --no-index`. |
| Lấy ngày hôm nay trong `due` bằng `new Date().toISOString().slice(0, 10)` bị lệch múi giờ | `toISOString()` dùng giờ UTC, ở múi giờ Việt Nam (UTC+7) khung 00:00–06:59 sáng sẽ bị lệch về ngày hôm qua so với `homNay()` trong `kiem_tra.js`. | Xem `git diff` ở hàm lấy ngày hôm nay và chạy `node todo.js due` (cùng `node kiem_tra.js 3` ca `due không đưa ngày`). |
| Cho phép thêm việc tên rỗng khi chỉ gõ `--han <ngày>` (ví dụ `node todo.js add --han 2026-12-20`) | Nếu tách `--han` không kiểm tra phần tên đứng trước sau khi `trim()`, có thể lưu việc có `title: ""`. | Chạy thử `node todo.js add --han 2026-12-20` ở Chặng 5: phải in một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`. |
