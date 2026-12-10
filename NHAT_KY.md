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

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...
