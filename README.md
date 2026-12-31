# Danh sách sản phẩm

Trang danh sách sản phẩm dùng HTML, CSS, JavaScript thuần và Bootstrap 5. Dữ liệu lấy từ [DummyJSON](https://dummyjson.com/products).

## Chức năng

- Hiển thị sản phẩm dạng lưới, tự co giãn theo màn hình.
- Phân trang, mỗi trang 12 sản phẩm.
- Sắp xếp: mặc định, giá thấp đến cao, giá cao đến thấp, giảm giá nhiều.
- Có trạng thái đang tải và thông báo lỗi kèm nút thử lại.
- Trang và kiểu sắp xếp được lưu trên URL, ví dụ `?page=2&sort=price-asc`.

## Cách hoạt động

API thực hiện phân trang và sắp xếp trên toàn bộ sản phẩm:

| Lựa chọn | Tham số gửi lên API |
| --- | --- |
| Phân trang | `limit=12&skip=(trang - 1) * 12` |
| Giá thấp đến cao | `sortBy=price&order=asc` |
| Giá cao đến thấp | `sortBy=price&order=desc` |
| Giảm giá nhiều | `sortBy=discountPercentage&order=desc` |

`price` được coi là giá bán. Giá gốc (gạch ngang) được tính từ `price` và `discountPercentage`.

## Chạy thử

Mở `index.html` bằng trình duyệt. Cần có kết nối mạng.
