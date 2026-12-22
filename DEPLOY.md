# Triển khai lên GitHub và GitHub Pages

## 1. Tạo repository

1. Đăng nhập GitHub.
2. Chọn **New repository**.
3. Đặt tên gợi ý: `so-tay-nghiep-vu-quan-ly-sau-cai-nghien-ma-tuy`.
4. Chọn **Public**.
5. Không chọn thêm README nếu đang tải bộ mã nguồn đã có README.
6. Tạo repository.

Tên repository không nên chứa dấu hoặc khoảng trắng; tiêu đề hiển thị trên website đã được đặt đầy đủ tiếng Việt.

## 2. Đưa mã nguồn lên GitHub

### Cách đơn giản bằng giao diện web
1. Giải nén gói ZIP.
2. Mở repository vừa tạo.
3. Chọn **Add file → Upload files**.
4. Kéo toàn bộ tệp/thư mục bên trong thư mục dự án lên GitHub.
5. Chọn **Commit changes**.

### Cách dùng Git
```bash
git init
git add .
git commit -m "Khoi tao so tay nghiep vu"
git branch -M main
git remote add origin https://github.com/<TEN-TAI-KHOAN>/<TEN-REPOSITORY>.git
git push -u origin main
```

## 3. Bật GitHub Pages bằng GitHub Actions

1. Vào **Settings → Pages**.
2. Ở mục **Build and deployment**, chọn **GitHub Actions**.
3. Tạo workflow `.github/workflows/pages.yml` (đã có trong gói này).
4. Vào tab **Actions**, chờ workflow chạy thành công.
5. Địa chỉ website sẽ có dạng:
   `https://<TEN-TAI-KHOAN>.github.io/<TEN-REPOSITORY>/`

## 4. Cập nhật nội dung

- Sửa file `.md` tương ứng.
- Commit thay đổi lên nhánh `main`.
- GitHub Actions tự dựng lại website.
- Kiểm tra trang đã xuất bản và liên kết.

## 5. Bảo mật repository Public

**Không tải lên:**
- Họ tên, ngày sinh, địa chỉ, số điện thoại người sau cai nghiện.
- Danh sách quản lý, quyết định cá nhân, giấy tờ tùy thân.
- Hồ sơ bệnh án, kết quả HIV/xét nghiệm ma túy, bệnh tâm thần.
- Ảnh chụp hồ sơ hoặc màn hình phần mềm quản lý.
- Thông tin có thể nhận diện cá nhân dù đã che một phần.

Chỉ công khai nội dung hướng dẫn chung, biểu mẫu trống, quy trình đã được phê duyệt công khai và đường dẫn nguồn chính thống.
