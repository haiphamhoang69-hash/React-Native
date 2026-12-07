Bài tập 5: Ứng dụng giám sát trạng thái thiết bị

Họ và tên: Phạm Hoàng Hải

Môn học: Sử dụng các API (Application Programming Interface)

1. Giới thiệu

Ứng dụng giám sát trạng thái thiết bị được xây dựng bằng React Native và Expo Snack. Ứng dụng giúp theo dõi trạng thái hoạt động của ứng dụng, trạng thái kết nối mạng và lịch sử các sự kiện gần nhất.

2. Link ứng dụng Expo Snack

https://snack.expo.dev/@phamhoanghai/devicestateapp

3. Hình ảnh ứng dụng

Giao diện chính


<img width="323" height="633" alt="image" src="https://github.com/user-attachments/assets/1c0e0238-f021-40c9-a8d6-e83d8f89e62c" />


Trạng thái kết nối mạng


<img width="293" height="174" alt="image" src="https://github.com/user-attachments/assets/335daafe-b3e8-449f-85f9-d0fe79683a8b" />


Lịch sử sự kiện


<img width="294" height="445" alt="image" src="https://github.com/user-attachments/assets/5314d6b3-eaa2-44e0-a974-e04f9dfcde7b" />


4. Chức năng chính
Hiển thị trạng thái hoạt động hiện tại của ứng dụng.
Hiển thị trạng thái kết nối mạng và loại kết nối.
Sử dụng màu xanh khi có mạng, màu đỏ khi mất mạng.
Ghi nhận thời điểm ứng dụng chuyển sang Background và quay lại Foreground.
Hiển thị lịch sử 5 sự kiện gần nhất.
Tự động cập nhật thông tin và hủy Listener khi Component bị unmount.
5. Công nghệ sử dụng
React Native
Expo Snack
JavaScript
AppState API
NetInfo API
