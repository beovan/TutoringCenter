# Build và triển khai

Tài liệu này chỉ mô tả cấu hình build và chạy dịch vụ. Hướng dẫn người dùng cuối nằm trong `HUONG_DAN_DANG_NHAP.md`.

## Yêu cầu

- Repository đã được đẩy lên GitHub.
- Một PostgreSQL database dùng được từ dịch vụ host (ví dụ Neon).
- Không commit `.env`, connection string, hoặc file chứa mật khẩu.

## Render

Tạo Web Service từ repository và đặt:

- Runtime: Python 3
- Build command: `pip install -r requirements.txt`
- Start command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0 --server.headless true`

Thêm Environment Variables trong phần cấu hình dịch vụ:

- `DATABASE_URL`: connection string PostgreSQL, giữ `sslmode=require` nếu nhà cung cấp yêu cầu SSL.
- `ADMIN_INITIAL_PASSWORD`: mật khẩu admin khởi tạo dài ít nhất 12 ký tự, tạo ngẫu nhiên và lưu trong secret manager.

`ADMIN_INITIAL_PASSWORD` chỉ được dùng khi database chưa có admin. Không đưa giá trị bí mật vào repo hoặc log. App sẽ tạo schema khi khởi động. Database cloud bắt buộc cho deploy; SQLite trên filesystem của máy chủ không đảm bảo dữ liệu tồn tại qua lần redeploy.

## Streamlit Community Cloud

Chọn repository, nhánh và `app.py` làm main file. Trong App settings → Secrets, khai báo TOML:

```toml
DATABASE_URL = "postgresql://..."
ADMIN_INITIAL_PASSWORD = "<secret-ngau-nhien-it-nhat-12-ky-tu>"
```

Không commit file secrets. Thêm `DATABASE_URL` và `ADMIN_INITIAL_PASSWORD` vào Secrets trước lần khởi chạy đầu tiên để app tạo admin an toàn.

## Build local để kiểm tra cú pháp

```powershell
python -m pip install -r requirements.txt
python -m compileall -q app.py pages utils
```

## Trước khi phát hành

- Kiểm tra `DATABASE_URL` đang trỏ đúng database môi trường deploy.
- Đặt secret khởi tạo admin trước lần chạy đầu, rồi đổi mật khẩu trong ứng dụng sau khi vào hệ thống.
- Đảm bảo `.env`, `data/`, và `.streamlit/secrets.toml` không nằm trong commit.
- Sao lưu database trước khi nâng phiên bản.
