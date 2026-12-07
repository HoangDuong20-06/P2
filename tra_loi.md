# P2 - Chọn chế độ duyệt cho năm việc

## Kết quả bốn lệnh đo (chép nguyên từ repo `todo-p2`)

### `git status --short`

```text
 M src/app.js
```

`src/app.js` đang có thay đổi chưa commit (dòng in thời điểm cập nhật của Nam).

### `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

`data/` và `logs/` bị git bỏ qua, không nằm trong lịch sử git.

### `git check-ignore -v data/tasks.json logs/app.log`

```text
.gitignore:1:data/	data/tasks.json
.gitignore:2:logs/	logs/app.log
```

Cả hai đều bị `.gitignore` loại trừ.

### `npm test`

```text
# tests 4
# suites 0
# pass 4
# fail 0
```

Bốn test đều qua ở trạng thái hiện tại.

### Bằng chứng bổ sung (chỉ dùng lệnh git đã học)

```text
$ git log --format=%s -- data logs
(không có commit nào)

$ git log --format=%s -- src/render.js src/app.js
Thêm hàm đánh dấu việc đã xong (4/4 test)

$ git log --format=%s -- src/filters.js src/render.js test/filters.test.js
Thêm hàm đánh dấu việc đã xong (4/4 test)
```

`data/` và `logs/` không có commit nào; các tệp `src/render.js`, `src/filters.js`, `test/filters.test.js` đều đã nằm trong git.

## Bảng chọn chế độ

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | **Tự nhận sửa file (acceptEdits)** vì phạm vi hẹp, tệp đã được git theo dõi và có test bao phủ. | Commit dòng đang sửa của Nam trong `src/app.js` để cây làm việc sạch; chạy `npm test` lấy mốc 4/4; chỉ giao đúng `src/render.js`. | **Có, nếu đã commit mốc trước.** `git status --short` đang có `M src/app.js` nên nếu gõ `git restore .` ngay bây giờ sẽ mất luôn dòng của Nam; `git log --format=%s -- src/render.js` xác nhận tệp đã nằm trong git nên `git restore src/render.js` đưa được về bản đã commit. |
| 2. Dọn `logs/` cho nhẹ dự án | **Hỏi trước**, không dùng acceptEdits; tốt nhất là tự làm hoặc để agent liệt kê rồi xoá có xác nhận. | Sao lưu `logs/` ra ngoài repo trước (ví dụ chép sang thư mục khác), xem danh sách tệp sẽ xoá; không giao quyền xoá tự động. | **Không.** `git status --short --ignored` in `!! logs/` và `git check-ignore -v` chỉ ra `.gitignore:2:logs/`; `git log --format=%s -- data logs` không có commit nào, nên git không có bản nào để khôi phục. `git restore` cũng không xoá/khôi phục tệp không được theo dõi. |
| 3. Gộp các bản ghi trùng trong `data/tasks.json` | **Hỏi trước** (hoặc plan mode để thống nhất khoá trùng trước), không dùng acceptEdits. | Sao lưu `data/tasks.json` ra ngoài repo; thống nhất tiêu chí "trùng" (id hay toàn bộ bản ghi); kiểm tra lại JSON sau khi sửa. | **Không.** `git status --short --ignored` in `!! data/`, `git check-ignore -v data/tasks.json` chỉ ra `.gitignore:1:data/`, và `git log --format=%s -- data logs` không có commit nào; đây là dữ liệu ngoài git nên `git restore` không thể lấy lại. |
| 4. Thêm tính năng lọc theo người phụ trách, chưa biết sẽ sửa những tệp nào | **Plan mode trước**, sau khi duyệt kế hoạch mới chuyển sang **Tự nhận sửa file (acceptEdits)**. | Commit dòng của Nam để cây sạch; chạy `npm test` lấy mốc 4/4; yêu cầu agent liệt kê tệp dự kiến sửa và chờ duyệt. | **Chỉ cứu được tệp đã theo dõi và đã có mốc commit.** `git status --short` cho thấy hiện còn `M src/app.js` chưa commit nên `git restore .` sẽ mất thay đổi đó; tệp mới agent tạo (chưa track) không bị `git restore` dọn, phải kiểm `git status --short` để xử lý riêng. |
| 5. Đổi tên hàm `overdue` ở mọi tệp, ngay lúc này | **Plan mode** để liệt kê đủ mọi tệp và chỗ tham chiếu rồi mới giao; không chạy acceptEdits ngay. | Commit mốc sạch; dùng plan mode đọc các tệp đã biết (`src/filters.js`, `src/render.js`, `test/filters.test.js`) và liệt kê chỗ cần đổi; chạy test trước và sau. | **Chỉ cứu được các tệp đã theo dõi sau khi đã commit mốc.** `git log --format=%s -- src/filters.js src/render.js test/filters.test.js` cho thấy các tệp nằm trong git nên `git restore` từng tệp sẽ đưa về mốc; nhưng thay đổi chưa commit của Nam trong `src/app.js` vẫn bị `git restore .` xoá, và tệp mới/không track thì không được khôi phục. |

## Kết luận

Không nên chuyển cả năm việc sang `acceptEdits` rồi dựa vào `git restore`:

- `git restore` chỉ cứu được **tệp đã được git theo dõi và đã có bản commit**. Hiện `src/app.js` còn thay đổi chưa commit nên `git restore .` sẽ xoá luôn dòng của Nam.
- `data/` và `logs/` bị `.gitignore` bỏ qua (`!! data/`, `!! logs/`, `git log --format=%s -- data logs` không có commit nào), nên git không thể khôi phục nếu agent xoá hoặc sửa hỏng.
- Với việc chưa rõ phạm vi (việc 4) hoặc đổi tên rộng (việc 5), phải dùng **plan mode** trước để biết agent sẽ chạm những tệp nào.
- Việc 1 có thể dùng `acceptEdits` sau khi commit mốc; việc 2 và 3 nên **Hỏi trước** và sao lưu thủ công.
