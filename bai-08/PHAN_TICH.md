# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size. Với 7 đơn và size 3: 7 // 3 = 2 nên mã cũ thiếu một trang; công thức mới cho (7 + 2) // 3 = 3.

## 2. start của trang 1 và công thức đúng

Mã cũ tính start = page * size, trang 1 được start = 3 nên bỏ qua 3 đơn mới nhất. Đơn mới nhất nằm ở vị trí 0 của newest_first, trang 1 phải bắt đầu từ vị trí 0. Công thức đúng: start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trang 0 có start = 0 nên lấy đúng 3 đơn mới nhất, tức là hiện đơn của trang 1. Cần kiểm tra page >= 1 và page <= số trang tối đa trước khi lấy đơn; trang không tồn tại thì trả về list rỗng.

## 4. Bộ nhớ phụ của orders[::-1]

Lát cắt orders[::-1] tạo list mới với khách có 50.000 đơn là thêm 50.000 phần tử. Bộ nhớ phụ của get_page trước khi sửa là O(n) vì tạo bản sao cả danh sách.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Đơn mới nhất của trang page nằm ở vị trí n_orders - 1 - (page - 1) * size trong orders (danh sách gốc xếp từ cũ đến mới). Với 7 đơn, size 3, trang 2: đơn mới nhất của trang ở vị trí 7 - 1 - (2 - 1) * 3 = 3.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n + size) | O(n) |
| Sau khi sửa | O(size) | O(size) |

get_page sau khi sửa chỉ tạo list đúng size phần tử của trang đang xem, không tạo bản sao cả danh sách n đơn.
