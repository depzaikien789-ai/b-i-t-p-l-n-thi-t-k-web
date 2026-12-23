# TechGear Store – Bài tập lớn A3 FIT4014

## 1. Giới thiệu
Website giới thiệu cửa hàng phụ kiện máy tính, gồm trang chủ, khu vực cam kết, danh sách 4 sản phẩm và biểu mẫu đặt hàng minh họa.

## 2. Công nghệ
- HTML5: cấu trúc và nội dung trang.
- CSS3: bố cục, màu sắc, thẻ sản phẩm và responsive.
- Không sử dụng framework JavaScript hoặc cơ sở dữ liệu trong phiên bản hiện tại.

## 3. Cấu trúc thư mục
```text
TechGear-Store/
├── index.html
├── hero-workspace.webp
├── assets/
│   └── css/
│       └── style.css
├── README.md
└── AI_LOG.md
```

## 4. Cách chạy
1. Giải nén toàn bộ thư mục dự án.
2. Giữ nguyên cấu trúc thư mục và tên tệp.
3. Mở `index.html` bằng Chrome, Edge hoặc Firefox.
4. Cần kết nối Internet để tải các ảnh sản phẩm đang tham chiếu từ Unsplash. Ảnh banner `hero-workspace.webp` được lưu cục bộ.

## 5. Các chức năng hiện có
- Điều hướng đến Trang chủ, Sản phẩm, Cam kết và Đặt hàng nhanh.
- Hiển thị 4 sản phẩm với mô tả và giá.
- Liên kết nút đặt mua tới khu vực biểu mẫu.
- Biểu mẫu kiểm tra trường bắt buộc và định dạng số điện thoại 10 chữ số ở phía trình duyệt.
- Bố cục CSS thay đổi ở breakpoint 800px và 480px.

## 6. Giới hạn đã biết
- Biểu mẫu hiện dùng `method="get"` và `action="#order"`; chưa kết nối máy chủ, email, cơ sở dữ liệu hoặc cổng thanh toán. Không nhập thông tin cá nhân thật khi demo.
- Các ảnh sản phẩm tải từ Unsplash; ảnh có thể không hiển thị khi mất kết nối hoặc nguồn ảnh thay đổi.
- Nội dung địa chỉ, hotline, giá, cam kết bảo hành/giao hàng là nội dung trình bày trong bản demo; cần xác minh trước khi sử dụng thương mại.
- Chưa có URL GitHub repository, GitHub Pages hoặc mã commit được cung cấp trong bộ hồ sơ này.

## 7. Triển khai GitHub Pages
Tạo repository, tải toàn bộ tệp và thư mục ở trên lên nhánh xuất bản; vào **Settings → Pages**, chọn nhánh và thư mục chứa `index.html`. Sau khi GitHub cung cấp URL, mở URL trên trình duyệt và lưu ảnh chụp trang Pages, URL và mã commit làm minh chứng. Không ghi URL hoặc commit dự kiến như kết quả đã triển khai.

## 8. Hồ sơ liên quan
- `AI_LOG.md`: khai báo phạm vi hỗ trợ của công cụ AI.
- Báo cáo A3: mô tả thiết kế, kiểm thử cục bộ, giới hạn và phụ lục minh chứng.
