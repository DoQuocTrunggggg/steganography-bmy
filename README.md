# Tài liệu cho DCT-BMY Steganography

## Giới thiệu
DCT-BMY Steganography là một phương pháp giấu thông tin trong hình ảnh bằng cách sử dụng biến đổi cosin rời rạc (DCT). Phương pháp này cho phép nhúng thông tin mà không làm giảm chất lượng hình ảnh một cách đáng kể.

## Nguyên lý hoạt động
Phương pháp này hoạt động theo các bước sau:
1. **Chọn ảnh gốc**: Chọn hình ảnh mà bạn muốn nhúng thông tin.
2. **Chuyển đổi sang miền tần số**: Sử dụng DCT để chuyển đổi ảnh sang miền tần số.
3. **Nhúng thông tin**: Chèn thông tin vào các hệ số DCT đã chuyển đổi.
4. **Chuyển đổi ngược lại**: Sử dụng biến đổi ngược để lấy lại hình ảnh đã sửa đổi.

## Cách sử dụng
1. **Cài đặt**: Đảm bảo rằng bạn đã cài đặt tất cả các thư viện cần thiết.
2. **Tải ảnh và thông tin**: Tải những gì cần giấu vào hình ảnh.
3. **Chạy chương trình**: Thực hiện lệnh để thực hiện quá trình nhúng thông tin.

## Ví dụ
```python
# Ví dụ mã nguồn
# Import thư viện cần thiết
import cv2
import numpy as np

# Đọc hình ảnh
image = cv2.imread('image.png')

# Gọi hàm nhúng thông tin
stego_image = embed_data(image, 'secret.txt')

# Lưu ảnh
cv2.imwrite('stego_image.png', stego_image)  
```

## Kết luận
DCT-BMY Steganography cung cấp một cách hiệu quả để giấu thông tin trong hình ảnh mà không làm giảm chất lượng hình ảnh nhiều. Phương pháp này có thể được áp dụng cho nhiều mục đích khác nhau, từ bảo mật thông tin đến truyền thông.

## Liên hệ
Nếu bạn có bất kỳ câu hỏi nào, hãy liên hệ với tác giả qua email: doquoctrunggggg@gmail.com

## Ngày tạo
2026-03-22 16:12:05