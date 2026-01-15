# 🎓 Hệ Thống Quản Lý Sinh Viên UEH (UEH Student Management System)

> **Mô tả dự án**: Phần mềm quản lý sinh viên toàn diện, hỗ trợ hai phân hệ người dùng riêng biệt (Admin & Sinh viên), tích hợp các chức năng quản lý hồ sơ, theo dõi kết quả học tập và báo cáo thống kê trực quan. Dự án được xây dựng trên nền tảng **JavaFX** với giao diện hiện đại, thân thiện.

---

## 📸 Giao diện & Tính năng Chính

### 1. Phân hệ Admin 🛠️
Dành cho người quản trị hệ thống, giảng viên hoặc cán bộ phòng đào tạo.

*   **Dashboard Tổng quan**: Màn hình "Welcome" với các lối tắt truy cập nhanh.
*   **Quản lý Sinh viên (CRUD)**:
    *   Xem danh sách sinh viên với đầy đủ thông tin (MSSV, Họ tên, Khóa, Ngành, Email...).
    *   **Thêm mới, Cập nhật, Xóa** hồ sơ sinh viên.
    *   **Tìm kiếm & Lọc** dữ liệu nhanh chóng.
*   **Thống kê & Báo cáo 📊**:
    *   Biểu đồ trực quan về phân bố **GPA** (Xuất sắc, Giỏi, Khá...).
    *   Biểu đồ **Điểm rèn luyện**.
    *   Vinh danh sinh viên tiêu biểu (GPA/ĐRL cao nhất).
*   **Tiện ích**: Xuất dữ liệu ra file **Excel** để lưu trữ và in ấn.

### 2. Phân hệ Sinh viên 👨‍🎓
Dành cho sinh viên đăng nhập để tra cứu thông tin cá nhân.

*   **Thông tin cá nhân (My Profile)**: Xem chi tiết hồ sơ cá nhân (Ngày sinh, CCCD, Quê quán, Dân tộc...).
*   **Kết quả học tập**: Tra cứu GPA tích lũy, số tín chỉ/kỳ đã học, và điểm rèn luyện hiện tại.
*   **Danh sách lớp**: Xem thông tin danh sách sinh viên cùng khóa/lớp.

### 3. Bảo mật & Xác thực 🔐
*   Cơ chế đăng nhập phân quyền (Admin/Student).
*   Bảo mật thông tin người dùng.

---

## 🛠️ Công Nghệ Sử Dụng

*   **Ngôn ngữ**: Java (JDK 17+)
*   **GUI Framework**: JavaFX (Giao diện người dùng hiện đại, Responsive).
*   **Cơ sở dữ liệu**: MySQL (Lưu trữ thông tin sinh viên, điểm số).
*   **Thư viện hỗ trợ**:
    *   `Apache POI`: Xuất/Nhập file Excel.
    *   `JDBC`: Kết nối cơ sở dữ liệu.
    *   `JavaMail`: (Tùy chọn) Gửi thông báo email.

---

## 🔄 Luồng Hoạt Động (User Flow)

Dưới đây là sơ đồ luồng hoạt động cơ bản của hệ thống:

```mermaid
graph TD
    A[Khởi động Ứng dụng] --> B(Màn hình Đăng nhập)
    B -->|Nhập Username/Pass| C{Kiểm tra Role}
    
    C -->|Admin| D[Admin Dashboard]
    C -->|Sinh viên| E[Student Portal]
    C -->|Sai thông tin| B
    
    %% Nhanh Admin
    D --> D1[Quản lý Sinh viên]
    D1 --> D1a[Thêm/Sửa/Xóa/Tìm kiếm]
    D --> D2[Thống kê Báo cáo]
    D2 --> D2a[Xem Biểu đồ GPA/ĐRL]
    D --> D3[Xuất Excel]
    D --> D4[Đăng xuất]
    D4 --> B

    %% Nhanh Sinh vien
    E --> E1[Thông tin cá nhân]
    E --> E2[Danh sách sinh viên]
    E --> E3[Kết quả học tập]
    E --> E4[Đăng xuất]
    E4 --> B
```

---

## 📂 Cấu Trúc Dự Án (Tham khảo)

```
Project-Root
├── src/
│   ├── main/
│   │   ├── java/ueh/ueh19/
│   │   │   ├── controllers/      # Xử lý logic giao diện
│   │   │   ├── models/           # Các lớp đối tượng (Student, Grade...)
│   │   │   ├── services/         # Logic kết nối CSDL, xử lý nghiệp vụ
│   │   │   └── App.java          # Main entry point
│   │   └── resources/
│   │       ├── fxml/             # Các file giao diện .fxml
│   │       ├── styles/           # CSS cho JavaFX
│   │       └── images/           # Assets
├── pom.xml                       # Quản lý dependencies (Maven)
└── README.md                     # Tài liệu này
```

---

## 🚀 Hướng Dẫn Cài Đặt

1.  **Clone dự án** về máy.
2.  **Cài đặt Database**:
    *   Chạy script SQL trong thư mục `database/` (nếu có) để tạo cấu trúc bảng MySQL.
    *   Cấu hình thông tin kết nối trong file config (DB URL, User, Pass).
3.  **Build & Run**:
    *   Dùng IDE (IntelliJ/NetBeans/Eclipse) mở project dưới dạng **Maven Project**.
    *   Chạy file `App.java`.

---

© 2025 UEH Student Management System Team.
