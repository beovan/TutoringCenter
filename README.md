# TutoringCenter

Ứng dụng quản lý trung tâm dạy thêm, xây dựng bằng Streamlit. Hỗ trợ quản lý lớp, học sinh, lịch học, điểm danh, học phí, bài tập, ghi chú và tài khoản giáo viên.

## Chức năng

- Dashboard tổng quan và thống kê học phí.
- Quản lý lớp học, hồ sơ học sinh, lịch học và điểm danh.
- Theo dõi học phí, bài tập, điểm số và ghi chú học sinh.
- Phân quyền Admin và Giáo viên; Admin quản lý tài khoản và sao lưu dữ liệu.
- Chạy local với SQLite hoặc dùng PostgreSQL khi triển khai cloud.

## Ảnh chụp chức năng

Ảnh giao diện được lưu tại [`docs/screenshots/`](docs/screenshots/).

### Tổng quan

![Dashboard tổng quan](docs/screenshots/dashboard.jpg)

### Quản lý lớp và học sinh

![Quản lý lớp học](docs/screenshots/classes.jpg)

![Quản lý học sinh](docs/screenshots/students.jpg)

### Lịch học và điểm danh

![Lịch học](docs/screenshots/schedule.jpg)

![Điểm danh](docs/screenshots/attendance.jpg)

### Học phí và bài tập

![Quản lý học phí](docs/screenshots/fees.jpg)

![Bài tập và kiểm tra](docs/screenshots/assignments.jpg)

### Ghi chú, tài khoản và sao lưu

![Ghi chú học sinh](docs/screenshots/notes.jpg)

![Quản lý tài khoản](docs/screenshots/accounts.jpg)

![Sao lưu và đồng bộ dữ liệu](docs/screenshots/backup.jpg)

## Chạy trên máy tính local

### Cài đặt và mở ứng dụng

1. Cài Python 3 từ [python.org](https://www.python.org/downloads/) và bật **Add Python to PATH**.
2. Chạy `CAI_DAT_VA_CHAY.bat` để cài thư viện và khởi động ứng dụng.
3. Mở `http://localhost:8501` nếu trình duyệt không tự bật.

Từ lần sau, chạy `CHAY_APP.bat`.

### Đăng nhập lần đầu

Khi tạo database local lần đầu, ứng dụng sinh mật khẩu ngẫu nhiên cho tài khoản `admin` và lưu mật khẩu trong `data/admin_initial_password.txt`. Đăng nhập bằng mật khẩu đó rồi đổi mật khẩu trong **Quản lý tài khoản**. Không chia sẻ file mật khẩu này.

Để tạo tài khoản giáo viên, đăng nhập bằng Admin và mở **Quản lý tài khoản**.

## Dữ liệu và sao lưu

- Database local nằm tại `data/tutoring.db`; thư mục này không được đưa lên Git.
- Các bản backup local nằm trong `data/backups/`.
- Có thể chạy `SAO_LUU_DATA.bat` hoặc dùng trang **Sao lưu & Cloud** trong ứng dụng.
- Khi triển khai cloud, cấu hình PostgreSQL qua `DATABASE_URL`; SQLite trên filesystem của dịch vụ có thể mất dữ liệu khi redeploy.

## Bảo mật

- Mật khẩu được băm bằng PBKDF2-SHA256 với salt riêng; hash SHA-256 cũ được nâng cấp sau lần đăng nhập đúng.
- Mật khẩu mới cần ít nhất 12 ký tự.
- Trên cloud, cần cấu hình `ADMIN_INITIAL_PASSWORD` dài ít nhất 12 ký tự làm secret trước lần chạy đầu tiên.
- Không commit `.env`, `data/`, `.streamlit/secrets.toml`, connection string hoặc bất kỳ mật khẩu nào.

## Tài liệu

- [Hướng dẫn cài đặt và sử dụng local](HUONG_DAN.md)
- [Hướng dẫn đăng nhập cho người dùng](HUONG_DAN_DANG_NHAP.md)
- [Build và triển khai cloud](DEPLOY_CLOUD.md)

## Công nghệ

- Python, Streamlit
- SQLite local hoặc PostgreSQL cloud
- Pandas, Plotly, Openpyxl

Danh sách thư viện: `requirements.txt`.
