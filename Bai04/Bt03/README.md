🎓 STUDENT MANAGER – ỨNG DỤNG QUẢN LÝ SINH VIÊN
1. Thông tin bài tập
Họ và tên: Phạm Hoàng Hải
Môn học: Cơ sở dữ liệu và lưu trữ trên thiết bị di động
Bài tập: Bài 04 – Bài tập 03
Tên ứng dụng: StudentApp
Công nghệ: React Native, Expo Snack
Cơ sở dữ liệu: expo-sqlite
2. Link ứng dụng Expo Snack

🔗 Link ứng dụng StudentApp:

👉 DÁN LINK EXPO SNACK CỦA BẠN VÀO ĐÂY

🔗 Link GitHub Bt03:

👉 DÁN LINK GITHUB REPOSITORY CỦA BẠN VÀO ĐÂY

3. Giới thiệu ứng dụng

Student Manager là ứng dụng quản lý sinh viên được xây dựng bằng React Native và Expo Snack.

Ứng dụng giúp người dùng quản lý lớp học, quản lý thông tin sinh viên, tìm kiếm, lọc, sắp xếp và thống kê điểm trung bình của từng lớp.

Ứng dụng hỗ trợ giao diện Android và Web.

4. Các chức năng chính
4.1. Quản lý sinh viên
Hiển thị danh sách sinh viên.
Thêm sinh viên mới.
Sửa thông tin sinh viên.
Xóa sinh viên.
Kiểm tra dữ liệu đầu vào.
Không cho phép trùng mã sinh viên.
Xác nhận trước khi xóa sinh viên.
4.2. Quản lý lớp học
Hiển thị danh sách lớp.
Thêm lớp học.
Sửa tên lớp.
Xóa lớp học.
Xác nhận trước khi xóa.
4.3. Tìm kiếm và sắp xếp
Tìm kiếm theo mã sinh viên.
Tìm kiếm theo họ tên.
Lọc sinh viên theo lớp.
Sắp xếp theo họ tên.
Sắp xếp theo điểm.
4.4. Thống kê
Tổng số lớp học.
Tổng số sinh viên.
Điểm trung bình toàn trường.
Số lượng sinh viên từng lớp.
Điểm trung bình từng lớp.
5. Cơ sở dữ liệu

Ứng dụng gồm hai bảng:

Bảng classes
Trường	Kiểu dữ liệu
id	INTEGER PRIMARY KEY
name	TEXT
Bảng students
Trường	Kiểu dữ liệu
id	INTEGER PRIMARY KEY
class_id	INTEGER
code	TEXT
fullname	TEXT
email	TEXT
phone	TEXT
score	REAL

Quan hệ: Một lớp học có nhiều sinh viên (One-to-Many).

6. Hình ảnh giao diện ứng dụng
Hình 1. Giao diện chính

!Giao diện chính

Hình 2. Danh sách sinh viên

!Danh sách sinh viên

Hình 3. Thêm sinh viên

!Thêm sinh viên

Hình 4. Sửa thông tin sinh viên

!Sửa sinh viên

Hình 5. Xác nhận xóa sinh viên

!Xác nhận xóa

Hình 6. Quản lý lớp học

!Quản lý lớp học

Hình 7. Thêm và sửa lớp học

!Thêm sửa lớp học

Hình 8. Thống kê sinh viên

!Thống kê

Hình 9. Giao diện ứng dụng trên Web

!Giao diện Web

7. Cấu trúc thư mục dự án
text
Bt03/
│
├── App.js
│
├── database/
│   └── database.js
│
├── components/
│   ├── StudentCard.js
│   └── ConfirmDelete.js
│
├── screens/
│   ├── StudentScreen.js
│   ├── ClassScreen.js
│   └── StatisticsScreen.js
│
├── images/
│   ├── home.png
│   ├── students.png
│   ├── add-student.png
│   ├── edit-student.png
│   ├── delete-student.png
│   ├── classes.png
│   ├── edit-class.png
│   ├── statistics.png
│   └── web.png
│
└── README.md

8. Kiểm thử ứng dụng
Có ít nhất 3 lớp học.
Có ít nhất 20 sinh viên.
Kiểm tra chức năng thêm, sửa, xóa.
Kiểm tra tìm kiếm sinh viên.
Kiểm tra lọc theo lớp.
Kiểm tra sắp xếp theo họ tên và điểm.
Kiểm tra thống kê số lượng và điểm trung bình.
Kiểm tra dữ liệu sau khi khởi động lại ứng dụng.
9. Kết luận

Qua bài thực hành, em đã xây dựng được ứng dụng Student Manager với các chức năng quản lý lớp học và sinh viên.

Bài thực hành giúp em hiểu thêm về React Native, Expo Snack, cơ sở dữ liệu SQLite, các câu lệnh SQL và cách xây dựng giao diện ứng dụng di động.

