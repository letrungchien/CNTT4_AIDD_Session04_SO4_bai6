# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: letrungchien
- Lớp: CNTT4
- Ngày làm: 2026-12-10

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast; duyệt từng thay đổi tệp và lệnh terminal (theo `THIET_KE.md`)

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | `10/10 tình huống đạt.` (hỏng: không có) |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (`M todo.js`; `1 file changed, 25 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js add "A" --han 2026-02-30`, `node todo.js add "A" --han` | `Đã thêm #4: Nộp báo cáo (hạn 2026-12-20)`; `Ngày không hợp lệ: "2026-02-30".` (mã 1); `Thiếu hoặc sai vị trí ngày sau --han.` (mã 1) |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không có khác biệt (diff trống, exit 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: hàm `isValidDate` kiểm tra ngày có thật bằng `Date.UTC` (chặn được `2026-02-30`), `add` chỉ gắn trường `due` khi có `--han` | Giữ | `node kiem_tra.js 1` đạt 10/10, chạy thật đúng hợp đồng và bản lưu dữ liệu cũ giữ nguyên. |
| Chỉ thay đổi duy nhất tệp `todo.js`, không sửa `list` hay thêm `due` ở bước này | Giữ | Đúng phạm vi Bước 1 trong `LOI_GIAO.md`. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast; duyệt từng thay đổi tệp (theo `THIET_KE.md`)

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | `14/14 tình huống đạt.` (hỏng: không có) |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (`M todo.js`; `1 file changed, 2 insertions(+), 1 deletion(-)`) |
| Chạy thật | `node todo.js add "Nộp báo cáo" --han 2026-12-20`, `node todo.js done 4`, `node todo.js list` | `#1..#3` giữ nguyên định dạng cũ, `#4 [x] Nộp báo cáo (hạn 2026-12-20)` hiện đúng hạn kể cả sau `done` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không có khác biệt (diff trống, exit 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: chỉ gắn ` (hạn ${t.due})` khi `t.due` tồn tại nên dữ liệu cũ không in `undefined` và `done` giữ nguyên trường `due` | Giữ | `node kiem_tra.js 2` đạt 14/14, diff cực gọn (`+2/-1`), bản lưu dữ liệu cũ trùng khớp hoàn toàn. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning; duyệt từng thay đổi tệp và lệnh terminal (theo `THIET_KE.md`)

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | `20/20 tình huống đạt.` (hỏng: không có) |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (`M todo.js`; `1 file changed, 26 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js due 2026-12-20`, `node todo.js due 2026-12-01`, `node todo.js due 2026-13-40` | `#4 [ ] Nộp báo cáo (hạn 2026-12-18, quá hạn)` và `#5 [ ] Họp nhóm (hạn 2026-12-20)`; `Không có việc đến hạn.`; `Ngày không hợp lệ: "2026-13-40".` (mã 1) |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không có khác biệt (diff trống, exit 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: `due` dùng `todayLocal()` theo giờ địa phương, lọc `!t.done && t.due && t.due <= target`, sắp xếp theo `due` rồi `id`, đánh dấu `, quá hạn` khi `t.due < target`, không ghi dữ liệu | Giữ | `node kiem_tra.js 3` đạt 20/20, các lệnh chạy thật đúng hợp đồng và bản lưu dữ liệu cũ giữ nguyên. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
