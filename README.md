[README_nha-thuoc-an-duc-6.md](https://github.com/user-attachments/files/36547025/README_nha-thuoc-an-duc-6.md)
# Website Nhà Thuốc An Đức 6

Website thông tin và kiến thức sức khỏe cho Nhà Thuốc An Đức 6 (TP. Hồ Chí Minh). Người dùng có thể tra cứu thông tin sản phẩm, đọc bài viết kiến thức, tra từ điển y khoa và khám phá sơ đồ giải phẫu cơ thể người có điểm tương tác.

**Demo:** https://nha-thuoc-an-duc-6.pages.dev

![Giao diện trang chủ](docs/screenshot-home.png)

<!-- Thay docs/screenshot-home.png bằng ảnh chụp thật của trang chủ. Nên thêm ảnh sơ đồ giải phẫu và chế độ tối. -->

## Tính năng

- **Sơ đồ giải phẫu cơ thể tương tác:** bấm vào các điểm trên hình để xem thông tin tham khảo về từng hệ cơ quan (hô hấp, tuần hoàn, tiêu hóa, thần kinh, cơ xương).
- **Tra cứu sản phẩm:** cửa sổ thông tin chi tiết gồm thành phần, công dụng, cách sử dụng và đối tượng sử dụng.
- **Từ điển y khoa:** trang riêng để tra cứu thuật ngữ.
- **Bài viết kiến thức:** nội dung sức khỏe dễ hiểu, kèm hình minh họa.
- **Giao diện sáng/tối:** nút chuyển chế độ ở thanh điều hướng.
- **Nhiều trang:** trang chủ, giới thiệu, bách khoa, liên hệ, chính sách bảo mật.
- **Bản đồ nhúng:** Google Maps chỉ đường tới nhà thuốc.
- **Lưu ý minh bạch:** thông tin trên web chỉ mang tính tham khảo, không thay thế tư vấn của bác sĩ hoặc dược sĩ.

## Công nghệ sử dụng

- HTML, CSS, JavaScript thuần (không dùng framework)
- Hình ảnh định dạng WebP để tải nhanh
- Triển khai trên Cloudflare Pages

## Chạy dự án trên máy

```bash
git clone https://github.com/ahtuniga/nha-thuoc-an-duc-6.git
cd nha-thuoc-an-duc-6
```

Mở file `index.html` bằng trình duyệt, hoặc chạy một server tĩnh:

```bash
npx serve .
```

Sau đó truy cập địa chỉ hiển thị trong terminal (thường là http://localhost:3000).

## Cấu trúc thư mục

```
nha-thuoc-an-duc-6/
├── index.html               # Trang chủ
├── gioi_thieu.html          # Giới thiệu
├── bach_khoa.html           # Từ điển y khoa
├── lien_he.html             # Liên hệ
├── chinh_sach_bao_mat.html  # Chính sách bảo mật
└── images/                  # Hình ảnh (WebP)
```

<!-- Thêm các file CSS, JS và dữ liệu sản phẩm theo cấu trúc thật trong repo của bạn. -->

## Triển khai

Website được triển khai trên Cloudflare Pages, kết nối trực tiếp với repo GitHub này. Mỗi lần đẩy mã mới lên nhánh chính, Cloudflare sẽ tự động build và cập nhật trang.

<!-- Nếu bạn triển khai theo cách khác, hãy sửa lại đoạn này. -->

## Điều tôi học được

- Xây dựng nội dung tương tác (điểm bấm trên sơ đồ, cửa sổ thông tin) bằng JavaScript.
- Thiết kế website nhiều trang với giao diện sáng/tối.
- Tối ưu hình ảnh và triển khai website lên Cloudflare Pages.

## Tác giả

**Lê Anh Tú** — Sinh viên Công nghệ thông tin (chuyên ngành AI), Đại học Văn Lang

- GitHub: [@ahtuniga](https://github.com/ahtuniga)
- Email: leanhtucnttk27@gmail.com
