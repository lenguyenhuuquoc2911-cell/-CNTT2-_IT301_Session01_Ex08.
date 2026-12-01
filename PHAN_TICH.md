# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size (áp dụng khi n_orders >= 0 và size > 0).

- Thử với 6 đơn (size = 3): (6 + 3 - 1) // 3 = 8 // 3 = 2
- Thử với 7 đơn (size = 3): (7 + 3 - 1) // 3 = 9 // 3 = 3
- Thử với 0 đơn (size = 3): (0 + 3 - 1) // 3 = 2 // 3 = 0

## 2. start của trang 1 và công thức đúng

- Với trang 1 (page = 1, size = 3), code cũ tính start = 1 * 3 = 3.
- Trong newest_first, đơn mới nhất (DH8007) nằm ở vị trí đầu tiên (index 0), nên bắt đầu cắt từ 3 bị bỏ qua mất 3 đơn mới nhất.
- Sửa lại công thức: start = (page - 1) * size (khi page = 1 thì start = 0).

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Vì hàm chưa kiểm tra giá trị của page, nên khi truyền page = 0, phép tính start = 0 * 3 = 0 vẫn chạy và cắt newest_first[0:3], làm hiện ra 3 đơn mới nhất.
- Trước khi lấy đơn cần kiểm tra: nếu page < 1 hoặc size <= 0, hoặc vị trí bắt đầu vượt quá số đơn đang có (page lớn hơn tổng số trang) thì trả về luôn list rỗng [].

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có 50.000 đơn, phép cắt orders[::-1] tạo ra một list mới chứa thêm 50.000 phần tử.
- Bộ nhớ phụ của hàm get_page hiện tại là O(n) (với n là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- List orders dài n, xếp từ cũ (index 0) đến mới (index n - 1). Đơn mới nhất của trang page nằm ở vị trí: start = len(orders) - 1 - (page - 1) * size.
- Chạy tay với trang 2 (n = 7, page = 2, size = 3):
  start = 7 - 1 - (2 - 1) * 3 = 3. Duyệt lùi tối đa 3 phần tử từ index 3 về index 1.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trang 2 thu được: ['DH8004', 'DH8003', 'DH8002'].

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |