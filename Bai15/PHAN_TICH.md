# Duyệt mã mảng động lưu đơn giao ghép

## 1. Kết quả kiểm thử

Mỗi kết quả ghi giá trị trả về hoặc lỗi, rồi đến nội dung mảng.

| Ca | Thao tác | Tính tay | Mã AI | Sau khi sửa |
|---|---|---|---|---|
| 1 | Thêm lô mã `'0'`–`'9'` vào [A] | `None`, [A, 0, …, 9] | `IndexError`, [A, 0] | `None`, [A, 0, …, 9] |
| 2 | Thêm [A, B, C] vào [] | `None`, [A, B, C] | `IndexError`, [A, B] | `None`, [A, B, C] |
| 3 | Tìm X trong [] | `ValueError`, [] | −1, [] | `ValueError`, [] |
| 4 | Tìm A trong [A, B, A] | 0, [A, B, A] | 0, [A, B, A] | 0, [A, B, A] |
| 5 | Xóa X trong [X, X] | 2, [] | 1, [X] | 2, [] |
| 6 | Xóa X trong [A, X, X] | 2, [A] | 1, [A, X] | 2, [A] |
| 7 | Xóa X trong [] | 0, [] | 0, [] | 0, [] |
| 8 | Xóa X trong 40.000 đơn xen kẽ X và A | 20.000, còn 20.000 mã A | 20.000, còn 20.000 mã A | 20.000, còn 20.000 mã A |

Hai cách xóa đã sửa cho cùng kết quả. Các ô trống ở đuôi đều là `None`. Cả 3 test gốc đều đạt và kịch bản in đúng 3 dòng mẫu.

## 2. Lỗi và chạy tay

- **Lô đơn lớn.** `_resize(2 * self._capacity)` chỉ tăng sức chứa từ 1 lên 2, nên mảng rỗng nhận [A, B, C] bị lỗi ở lần ghi thứ ba.
- **Mã không tồn tại.** Khi tìm X trong mảng rỗng, vòng lặp không chạy và `return -1` trả sai đặc tả. Hàm cần phát sinh `ValueError`.

| Thao tác | j | `_size` | `_capacity` | `_data` |
|---|---:|---:|---:|---|
| Mảng rỗng trước khi thêm lô | — | 0 | 1 | [None] |
| Thêm lô, sau khi tăng sức chứa | — | 0 | 2 | [None, None] |
| Ghi A | 0 | 1 | 2 | [A, None] |
| Ghi B | 1 | 2 | 2 | [A, B] |
| Ghi C gặp `IndexError` | 2 | 2 | 2 | [A, B] |
| Tìm X trong mảng rỗng, trả −1 | — | 0 | 1 | [None] |

## 3. Chi phí của `remove_all`

Ở lần xóa thứ `i` (tính từ 0), `pop(j)` dịch `n - i - j - 1` tham chiếu. Với `m` lần xóa, số lượt dịch lớn nhất là `m(2n - m - 1)/2` khi mọi đơn cần xóa nằm ở đầu. Thời gian xấu nhất là O(n + mn), tức O(n²) khi `m` tỉ lệ với `n`.

Với 40.000 đơn xen kẽ, lần xóa thứ `i` diễn ra tại `j = i`. Số tham chiếu dịch là `39999 + 39997 + … + 1 = 400000000` cho cả hai bản dùng `pop`. Trên CPython 3.12.2, Windows x64, mã AI mất 28,09 giây và bản đã sửa mất 34,02 giây. Phép đo chỉ tính thao tác xóa.

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần | Quyết định và lý do |
|---|---|
| Kiểm tra sức chứa, ghi theo thứ tự, tìm từ đầu | Giữ để bảo toàn thứ tự lô và trả đúng vị trí đầu tiên. |
| Cấp phát gấp đôi | Sửa thành `max(số ô cần, 2 * sức chứa)` để đủ chỗ cho cả lô. |
| `return -1` | Bỏ và thay bằng `ValueError` theo đặc tả. |
| Nhận định xóa bằng `pop` là O(n) | Bỏ vì mỗi lần xóa có thể phải dịch nhiều phần tử. |

## 5. Cách xóa thứ hai

`remove_all_fast` duyệt từng mã một lần và dồn các mã cần giữ về đầu theo thứ tự. Sau đó đặt phần đuôi về `None`, cập nhật kích thước và trả số đơn đã xóa.

```text
ghi = 0
với mỗi vị trí đọc trong vùng đang dùng:
    nếu mã đọc khác mã cần xóa:
        nếu đọc khác ghi: chuyển mã từ đọc về ghi
        tăng ghi
đặt các ô từ ghi đến kích thước cũ − 1 về None
đã_xóa = kích thước cũ − ghi
cập nhật kích thước = ghi
trả đã_xóa
```

| Tiêu chí | Bản dùng `pop` | `remove_all_fast` |
|---|---|---|
| Thời gian xấu nhất | O(n + mn) | O(n) |
| Bộ nhớ phụ | O(1) | O(1) |
| Đo với 40.000 đơn | 34,02 giây | 2,76 mili giây |
| Dễ đọc | Tái sử dụng `pop` | Hai chỉ số và một vòng dọn đuôi |
| Quy mô phù hợp | Chuyến 5 đơn | Chuyến nhỏ và lô 200.000 đơn. Ca 200.000 đơn mất 15,10 mili giây. |

Chọn `remove_all_fast` để xử lý theo lô vì mỗi mã giữ lại chỉ cần dời tối đa một lần.
