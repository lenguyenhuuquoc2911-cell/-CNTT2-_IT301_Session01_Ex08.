# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: `(n_orders + size - 1) // size` (với `n_orders >= 0`, `size > 0`).

- Kiểm tra với 6 đơn (`size = 3`): `(6 + 3 - 1) // 3 = 8 // 3 = 2`
- Kiểm tra với 7 đơn (`size = 3`): `(7 + 3 - 1) // 3 = 9 // 3 = 3`
- Kiểm tra với 0 đơn (`size = 3`): `(0 + 3 - 1) // 3 = 2 // 3 = 0`

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- Đơn mới nhất (`DH8007`) nằm ở vị trí (chỉ số) `0` trong `newest_first`.
- Sửa công thức: `start = (page - 1) * size` (khi `page = 1` thì `start = 0`).

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Trang 0 hiện ra ba đơn mới nhất vì hàm không kiểm tra tính hợp lệ của `page`. Khi `page = 0`, công thức cũ tính `start = 0 * 3 = 0` và lấy lát cắt `newest_first[0:3]`.
- Điều kiện cần kiểm tra trước khi lấy đơn: nếu `page < 1` hoặc `size <= 0` hoặc vị trí bắt đầu vượt quá phạm vi danh sách (`start_idx < 0`, tương đương `page > total_pages(len(orders), size)`) thì trả về ngay list rỗng `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách hàng có 50.000 đơn, lát cắt `orders[::-1]` tạo thêm một list mới gồm **50.000 phần tử**.
- Bộ nhớ phụ của `get_page` hiện tại là **O(n)** (với `n` là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Danh sách `orders` dài `n`, lưu từ cũ (`0`) đến mới (`n - 1`). Đơn mới nhất của trang `page` nằm ở vị trí:
  `start_idx = len(orders) - 1 - (page - 1) * size`
- Duyệt lùi từ `start_idx` về `end_idx = max(0, start_idx - size + 1)`.
- Chạy tay với trang 2 (`n = 7`, `page = 2`, `size = 3`):
  `start_idx = 7 - 1 - (2 - 1) * 3 = 3`, `end_idx = max(0, 3 - 3 + 1) = 1`.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trang 2: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |