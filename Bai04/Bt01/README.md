Bài tập 1. Ứng dụng cài đặt cá nhân (My Settings)

📖 1. Giới thiệu

My Settings là ứng dụng cài đặt cá nhân được xây dựng bằng React Native và Expo Snack.

Ứng dụng cho phép người dùng quản lý thông tin cá nhân, tùy chỉnh giao diện và lưu trữ các thiết lập trên thiết bị bằng AsyncStorage.

Dữ liệu được tự động khôi phục khi mở lại ứng dụng.

🎯 2. Các chức năng chính
Nhập và lưu họ tên.
Nhập và lưu email.
Lựa chọn ngôn ngữ.
Thay đổi kích thước chữ.
Chuyển đổi giao diện sáng và tối.
Bật/tắt thông báo bằng Switch.
Lưu cấu hình bằng AsyncStorage.
Tự động tải lại cấu hình khi mở ứng dụng.
Hiển thị thông tin cá nhân đã lưu.
Khôi phục cài đặt mặc định.
Hiển thị hộp thoại xác nhận trước khi khôi phục.
Khi đồng ý khôi phục, toàn bộ thông tin trở về trạng thái ban đầu.
🛠️ 3. Công nghệ sử dụng
Công nghệ	Công dụng
React Native	Xây dựng giao diện
Expo Snack	Môi trường phát triển
JavaScript	Ngôn ngữ lập trình
AsyncStorage	Lưu trữ dữ liệu
React Hooks	Quản lý trạng thái
Switch	Bật/tắt thông báo và giao diện

📱 4. Giao diện ứng dụng
Ảnh 1: Giao diện chính




!Giao diện chính

Ảnh 2: Thông tin cá nhân
📸 Chèn ảnh phần nhập họ tên và email tại đây.

!Thông tin cá nhân

Ảnh 3: Cài đặt ngôn ngữ và cỡ chữ
📸 Chèn ảnh tại đây.

!Ngôn ngữ và cỡ chữ

Ảnh 4: Giao diện sáng và tối
📸 Chèn ảnh tại đây.

!Giao diện sáng tối

Ảnh 5: Thông tin đã lưu
📸 Chèn ảnh thông tin hiển thị bên dưới nút khôi phục tại đây.

!Thông tin đã lưu

Ảnh 6: Hộp thoại xác nhận khôi phục
📸 Chèn ảnh hộp thoại Đồng ý / Không tại đây.

!Khôi phục mặc định

💾 5. Cơ chế lưu trữ dữ liệu

Ứng dụng sử dụng thư viện AsyncStorage để lưu cấu hình cá nhân.

Dữ liệu được lưu dưới dạng JSON, bao gồm:

fullName: Họ và tên.
email: Email.
language: Ngôn ngữ.
fontSize: Cỡ chữ.
darkMode: Chế độ sáng/tối.
notifications: Trạng thái thông báo.

Khi khởi động ứng dụng, chương trình đọc dữ liệu từ AsyncStorage và hiển thị lại các thiết lập trước đó.

🔄 6. Chức năng khôi phục mặc định

Khi người dùng nhấn nút Khôi phục cài đặt mặc định, ứng dụng hiển thị hộp thoại xác nhận.

Không: Đóng hộp thoại và giữ nguyên dữ liệu.
Đồng ý: Xóa cấu hình cũ và đưa toàn bộ cài đặt về trạng thái ban đầu.

🚀 7. Link chạy ứng dụng

Expo Snack:

https://snack.expo.dev/@phamhoanghai/settingsapp


👨‍🎓 8. Kết luận

Ứng dụng My Settings đã xây dựng các chức năng quản lý thông tin cá nhân và tùy chỉnh cài đặt cơ bản.

Thông qua bài thực hành, sinh viên hiểu được cách sử dụng AsyncStorage để lưu trữ dữ liệu trên thiết bị di động, quản lý trạng thái bằng React Hooks và xây dựng giao diện bằng React Native.

Ứng dụng đáp ứng các yêu cầu cơ bản của bài thực hành số 1.
