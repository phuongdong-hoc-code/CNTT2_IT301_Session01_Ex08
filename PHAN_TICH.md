# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên:
- Với `n_orders > 0` và `size > 0`: `(n_orders + size - 1) // size` (hoặc `n_orders // size + (1 if n_orders % size != 0 else 0)`). Nếu `n_orders <= 0` hoặc `size <= 0` thì kết quả là `0`.
- Kiểm tra:
  - `6` đơn, `size = 3`: `(6 + 3 - 1) // 3 = 8 // 3 = 2`.
  - `7` đơn, `size = 3`: `(7 + 3 - 1) // 3 = 9 // 3 = 3`.
  - `0` đơn, `size = 3`: `0`.

## 2. start của trang 1 và công thức đúng
- Với `page = 1` và `size = 3`, mã hiện tại tính `start = 1 * 3 = 3`.
- Đơn mới nhất nằm ở vị trí `0` trong `newest_first` (đã bỏ qua 3 phần tử đầu tiên của `newest_first` là `DH8007`, `DH8006`, `DH8005` nên trang 1 bị lệch sang `DH8004`).
- Công thức đúng cho vị trí bắt đầu (tính từ 0) phải dùng `page - 1`: `start = (page - 1) * size` (với trang 1 thì `start = 0`).

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
- Khi truyền `page = 0`, `start = 0 * 3 = 0`, lát cắt `newest_first[0:3]` lấy đúng 3 phần tử đầu tiên (ba đơn mới nhất) thay vì coi trang 0 là không hợp lệ.
- Điều kiện cần kiểm tra trước khi lấy đơn: `page < 1` hoặc `page > total_pages(len(orders), size)` hoặc `size <= 0` thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]
- Với khách có `50.000` đơn, `orders[::-1]` tạo ra một danh sách mới chứa đủ `50.000` phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)` (với `n` là tổng số đơn của khách).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
- Trong danh sách `orders` (xếp từ cũ đến mới, độ dài `n`), đơn mới nhất của trang `page` nằm ở vị trí: `n - 1 - (page - 1) * size`.
- Chạy tay với `orders` có 7 đơn (`index` từ `0` đến `6`), `page = 2`, `size = 3`: vị trí bắt đầu là `7 - 1 - (2 - 1) * 3 = 3` (`DH8004`), duyệt lùi `3` bước đến vị trí `1` (`DH8002`):

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `DH8004` |
| 2 | 2 | `DH8003` |
| 3 | 1 | `DH8002` |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
