# Tổng kết

Họ tên: letrungchien
Lớp: CNTT4

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

- Bộ kiểm tra ban đầu (Chặng 0): `7/20 tình huống đạt.`
- Bộ kiểm tra cuối cùng (sau Bước 3): `20/20 tình huống đạt.`

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han <ngày>` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` ra stderr, thoát mã 1, giữ nguyên `todos.json` | Giữ — đúng hợp đồng `HOP_DONG.md` (tên việc không được rỗng) và không ghi dữ liệu rác. |
| Ngày 29/02 năm không nhuận và năm nhuận | `node todo.js add "Năm thường" --han 2026-02-29` và `node todo.js add "Năm nhuận" --han 2028-02-29` | Năm 2026 báo `Ngày không hợp lệ: "2026-02-29".` (mã 1); năm 2028 in `Đã thêm #4: Năm nhuận (hạn 2028-02-29)` (mã 0) | Giữ — `isValidDate` kiểm tra lịch chính xác theo năm nhuận/thường bằng `Date.UTC`. |
| Chạy `due` trên dữ liệu cũ không có trường `due` | Chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js due 2026-12-31` | In `Không có việc đến hạn.`, thoát mã 0 | Giữ — tương thích ngược hoàn toàn với dữ liệu cũ, không sập khi thiếu trường `due`. |
| Phân biệt việc quá hạn (hôm qua), đúng hạn hôm nay (`2026-12-10`) và việc quá hạn đã xong | Thêm #4 hạn `2026-12-09`, #5 hạn `2026-12-10`, #6 hạn `2026-12-09` rồi `done 6`, chạy `node todo.js due` | In `#4 [ ] Hôm qua (hạn 2026-12-09, quá hạn)` và `#5 [ ] Hôm nay (hạn 2026-12-10)`, loại bỏ #6, thoát mã 0 | Giữ — đúng quy tắc `due <= ngày` để lọc và `due < ngày` để gắn `, quá hạn`, không dùng UTC gây lệch ngày. |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày bằng `new Date(str)` bị lọt `2026-02-30` | Không xảy ra (đã phòng ngừa trong khung Bước 1) | `node todo.js add "A" --han 2026-02-30` thoát mã 1 (`Ngày không hợp lệ: "2026-02-30".`); `node kiem_tra.js 1` đạt 10/10. |
| Ghi `due: null` khi không có `--han` | Không xảy ra (đã nêu rõ ràng buộc trong `LOI_GIAO.md` Bước 1) | `node kiem_tra.js 1` đạt ca `Lưu trường due trong todos.json; việc không hạn không có due`. |
| In `(hạn undefined)` với dữ liệu cũ khi chạy `list` | Không xảy ra | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` trống (exit 0) và `node kiem_tra.js 2` đạt 14/14. |
| Lấy ngày hôm nay bằng `toISOString()` bị lệch múi giờ | Không xảy ra | Xem `git diff` thấy dùng `todayLocal()` theo `getFullYear()/getMonth()/getDate()`, `node todo.js due` và `node kiem_tra.js 3` đều đạt. |
| Cho phép thêm việc tên rỗng khi chỉ truyền `--han <ngày>` | Không xảy ra | Chạy thử `node todo.js add --han 2026-12-20` trả về `Tên việc không được rỗng.` (mã 1). |

Rủi ro không đoán trước: (1) Ở Chặng 3a khi viết khung Bước 2 trong `LOI_GIAO.md`, gạch tiêu chí thứ 4 chỉ nêu `node kiem_tra.js 2` mà không có lệnh `node todo.js ...` nên `node kiem_khung.js LOI_GIAO.md 3 6 2` báo `HỎNG` — phải sửa lại trước khi commit `Yêu cầu bước 2`; (2) Trên Windows PowerShell 5.1, toán tử chuyển hướng `>` mặc định ghi UTF-16LE khiến `git diff --no-index` coi bản lưu là tệp nhị phân, nên phải ghi bản lưu bằng UTF-8 không BOM để so sánh diff văn bản chính xác.

## 4. Một lần "đã xong" nhưng chưa đúng

Ở Chặng 3a (Bước 2), sau khi viết xong khung yêu cầu Bước 2 vào `LOI_GIAO.md`, em tưởng đã đủ hình thức và chuẩn bị commit. Tuy nhiên khi chạy công cụ kiểm tra hình thức `node kiem_khung.js LOI_GIAO.md 3 6 2`, công cụ báo `HỎNG` ở mục "Mỗi gạch tiêu chí có một lệnh dạng `node todo.js ...` trong dấu backtick" vì gạch thứ 4 chỉ viết `node kiem_tra.js 2` mà không có lệnh `node todo.js ...` cụ thể. Nếu chỉ đọc lướt bằng mắt hoặc tin là đã xong mà bỏ qua bước chạy `kiem_khung.js`, lỗi này sẽ bị lọt vào commit `Yêu cầu bước 2` (và theo quy tắc đã commit khung rồi thì không sửa lại). Nhờ chạy kiểm chứng ngay trước khi commit, em đã bổ sung lệnh `node todo.js list` cho ca danh sách rỗng và đạt toàn bộ kiểm tra.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Luôn chạy `node kiem_khung.js` ngay sau khi viết mỗi khung và đảm bảo mọi gạch tiêu chí đều bắt đầu bằng một tình huống kèm lệnh `node todo.js ...` cụ thể để tránh lỗi hình thức như ở Bước 2.
2. Ghi rõ trong khung Bước 1 cả tình huống dữ liệu thừa sau `--han <ngày>` (ví dụ `--han 2026-12-20 extra`) và tên việc rỗng kèm `--han` thay vì đợi đến Chặng 5 mới thử phá.
3. Chuẩn hóa sẵn cách lưu bản lưu `ban_luu_bK.txt` / `ban_sau_bK.txt` bằng UTF-8 ngay từ đầu trên Windows để lệnh `git diff --no-index` luôn hiển thị diff văn bản sạch, không gặp lỗi mã hóa UTF-16 của PowerShell.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```
a68afce Bước 3: lệnh due
34cbda7 Yêu cầu bước 3
a17ecf8 Bước 2: list hiện hạn
8390e4c Yêu cầu bước 2
e2e411c Bước 1: add có hạn
863d930 Yêu cầu bước 1
3722128 Thiết kế: hạn của việc
351e1fd Điểm xuất phát
(Tiếp theo là commit thứ 9: "Tổng kết")

20/20 tình huống đạt.
```
