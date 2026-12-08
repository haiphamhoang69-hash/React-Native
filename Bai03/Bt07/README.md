BÀI 7: XÂY DỰNG ỨNG DỤNG NHẬT KÝ HÀNH TRÌNH GPS
1. Giới thiệu ứng dụng

Ứng dụng Nhật ký hành trình GPS được xây dựng bằng React Native trên nền tảng Expo Snack.

Ứng dụng cho phép người dùng xác định vị trí hiện tại thông qua GPS, theo dõi quá trình di chuyển, tính toán quãng đường và lưu lại lịch sử hành trình trên thiết bị.

2. Các chức năng chính
Yêu cầu quyền truy cập vị trí thiết bị.
Hiển thị tọa độ GPS hiện tại (vĩ độ, kinh độ).
Hiển thị độ chính xác và thời gian ghi nhận vị trí.
Cho phép bắt đầu và kết thúc hành trình.
Theo dõi sự thay đổi vị trí khi ứng dụng đang hoạt động.
Tính tổng quãng đường di chuyển dựa trên tọa độ GPS.
Lưu lịch sử hành trình trên thiết bị.
Sao chép thông tin hành trình để chia sẻ.
Xử lý trường hợp người dùng từ chối cấp quyền vị trí.
Hiển thị trạng thái hoạt động của ứng dụng thông qua AppState.
3. Công nghệ và API sử dụng
Công nghệ / API	Chức năng
React Native	Xây dựng giao diện
Expo Snack	Phát triển và chạy ứng dụng
expo-location	Truy cập và theo dõi GPS
AsyncStorage	Lưu lịch sử hành trình
AppState	Theo dõi trạng thái ứng dụng
expo-clipboard	Sao chép thông tin
Alert	Hiển thị thông báo
4. Giao diện ứng dụng
Ảnh 1: Màn hình chính


<img width="300" height="645" alt="image" src="https://github.com/user-attachments/assets/57722d8d-d010-4a9c-944e-22cff23e8b62" />


Ảnh 2: Hiển thị vị trí GPS


<img width="285" height="224" alt="image" src="https://github.com/user-attachments/assets/307d137f-397d-4ebf-b507-afd95fe27fc4" />


Ảnh 3: Điều khiển hành trình


<img width="299" height="262" alt="image" src="https://github.com/user-attachments/assets/c364a907-b7fe-467c-aa36-9e3c6d5895b4" />


Ảnh 4: Lịch sử hành trình


<img width="285" height="555" alt="image" src="https://github.com/user-attachments/assets/ade81f0b-ced6-44c4-8872-141e4ba88ae4" />


Lưu ý: Thay các ảnh minh họa bằng ảnh chụp thực tế từ ứng dụng. Đặt ảnh trong thư mục screenshots.
5. Link chạy ứng dụng Expo Snack

Link Expo Snack: https://snack.expo.dev/@phamhoanghai/gpsapp

6. Kết luận

Thông qua bài thực hành, sinh viên đã vận dụng các API của Expo và React Native để xây dựng ứng dụng nhật ký hành trình GPS.

Ứng dụng giúp tìm hiểu cách truy cập vị trí thiết bị, theo dõi tọa độ, tính toán quãng đường, lưu trữ dữ liệu và xử lý quyền truy cập của người dùng.
