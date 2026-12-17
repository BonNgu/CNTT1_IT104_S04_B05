# Phiếu ghi kết quả kiểm

Họ tên: Tự bổ sung
Lớp: Tự bổ sung
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Chromium 150.0.7871.250 (Windows 10 64-bit, môi trường kiểm thử)

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa xác minh được: validator.w3.org trả 403 và validator.nu trả 502 trong môi trường kiểm thử. |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Họ tên |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Mật khẩu |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///D:/dat-mua`; trình duyệt báo tệp không nằm trong thư mục tin cậy. |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | Địa chỉ có các trường biểu mẫu trong query string, gồm `mat_khau`; có lộ mật khẩu trong URL. |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner, navigation, main, complementary, contentinfo. |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả hai bề rộng. |

Một điều tôi phải sửa sau khi kiểm (nếu có): Không có mục nào cần sửa sau khi chạy script; các thuộc tính xác thực đều đạt.
