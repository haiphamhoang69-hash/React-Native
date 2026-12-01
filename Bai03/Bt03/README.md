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

7. Kết quả đạt được
Xây dựng thành công ứng dụng giới thiệu sản phẩm đồng hồ với tên cửa hàng ĐỒNG HỒ STORE.

Hiển thị chính xác chiều rộng và chiều cao vùng hiển thị của thiết bị.

Nhận diện được hướng màn hình ngang và dọc.

Hiển thị đầy đủ 6 sản phẩm đồng hồ cùng hình ảnh, tên, giá và thông tin sản phẩm.

Tự động thay đổi bố cục từ 1 cột sang 2 hoặc 3 cột tùy theo kích thước màn hình.

Giao diện tự động cập nhật khi người dùng xoay màn hình hoặc thay đổi kích thước cửa sổ.

Tách thành công Component WatchCard, giúp tái sử dụng giao diện và quản lý mã nguồn dễ dàng hơn.
