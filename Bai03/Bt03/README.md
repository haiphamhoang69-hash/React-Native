ĐỒNG HỒ STORE – ỨNG DỤNG NHẬN DIỆN KÍCH THƯỚC MÀN HÌNH

1. Giới thiệu

ĐỒNG HỒ STORE là ứng dụng giới thiệu các sản phẩm đồng hồ được xây dựng bằng React Native và Expo.

Ứng dụng sử dụng API useWindowDimensions để nhận diện kích thước màn hình và tự động điều chỉnh giao diện phù hợp với từng thiết bị.

2. Chức năng chính
Hiển thị chiều rộng và chiều cao vùng hiển thị.
Xác định hướng màn hình ngang hoặc dọc.
Hiển thị danh sách gồm 6 sản phẩm đồng hồ.
Tự động điều chỉnh số cột theo kích thước màn hình:
Màn hình hẹp: 1 cột.
Màn hình rộng từ 600px: 2 cột.
Màn hình rộng từ 900px: 3 cột.
Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
Tách mỗi thẻ sản phẩm thành Component riêng bằng WatchCard.
Hiển thị hình ảnh sản phẩm thông qua đường dẫn URL trực tuyến.
3. Công nghệ sử dụng
React Native.
Expo.
JavaScript.
FlatList.
StyleSheet.
useWindowDimensions.
Image.
4. Cấu trúc chương trình
App: Component chính của ứng dụng.
WatchCard: Component hiển thị thông tin và hình ảnh từng đồng hồ.
watches: Mảng dữ liệu chứa thông tin 6 sản phẩm.
FlatList: Hiển thị danh sách sản phẩm.
useWindowDimensions: Theo dõi chiều rộng và chiều cao màn hình.
5. Hình ảnh giao diện


<img width="333" height="638" alt="image" src="https://github.com/user-attachments/assets/dc2b1509-bf9c-42b5-8e5e-5379a76f9a09" />


6. Liên kết chạy ứng dụng

Expo Snack: https://snack.expo.dev/@phamhoanghai/screenapp
