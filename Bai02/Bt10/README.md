Bài tập 10. Ứng dụng giỏ hàng mini với Redux

1. Giới thiệu

PHH MÌ CAY là ứng dụng đặt món ăn trực tuyến được xây dựng bằng React Native và Expo Snack.

Ứng dụng cho phép người dùng xem thực đơn mì cay Hàn Quốc, lựa chọn món ăn, xem chi tiết sản phẩm, thêm món vào giỏ hàng và thực hiện thanh toán giả lập.

2. Công nghệ sử dụng
React Native
JavaScript
Expo Snack
Redux – quản lý trạng thái giỏ hàng
React Hooks: useState, useEffect
React Native StyleSheet
3. Các chức năng chính
Hiển thị danh sách ít nhất 8 sản phẩm.
Xem chi tiết từng món ăn.
Lựa chọn cấp độ cay từ 1 đến 7.
Thêm món ăn vào giỏ hàng.
Tăng và giảm số lượng sản phẩm.
Xóa sản phẩm khỏi giỏ hàng.
Hiển thị số lượng món trên biểu tượng giỏ hàng.
Tự động tính tổng số lượng và tổng tiền.
Thanh toán giả lập và thông báo đặt hàng thành công.
4. Các Component bắt buộc
Component	Chức năng
ProductCard	Hiển thị sản phẩm
ProductDetail	Hiển thị chi tiết món ăn
CartItem	Hiển thị món trong giỏ hàng
CartBadge	Hiển thị số lượng giỏ hàng
CartSummary	Tính tổng tiền và thanh toán
5.Hình ảnh

Trang chủ

<img width="338" height="637" alt="image" src="https://github.com/user-attachments/assets/e5ca7c1b-4bcb-40bd-97f7-3674a25cc9e1" />

Trang Giỏ hàng

<img width="329" height="622" alt="image" src="https://github.com/user-attachments/assets/71d96f21-b877-4061-a449-ef655b3bf959" />

Trang thanh toán

<img width="331" height="612" alt="image" src="https://github.com/user-attachments/assets/98fc62dd-2694-47ce-9a48-93bd1da305f8" />


6. Link chạy ứng dụng
Expo Snack: https://snack.expo.dev/@phamhoanghai/shoppingapp
7. Kết quả đạt được

Sau khi hoàn thành, ứng dụng PHH MÌ CAY có thể thực hiện các thao tác mua hàng cơ bản, quản lý giỏ hàng bằng Redux và hiển thị thông báo đặt hàng thành công.
