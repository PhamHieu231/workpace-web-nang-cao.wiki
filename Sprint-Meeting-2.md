## 1.6 Laravel
### Laravel là framework mã nguồn mở hoạt động theo mô hình MVC (Model – View – Controller).

Tính năng nổi bật:
Eloquent ORM: làm việc với CSDL trực quan.

Blade Template: tạo giao diện động.

Artisan CLI: công cụ dòng lệnh hỗ trợ phát triển.

Routing: quản lý URL.

Middleware: xử lý request/response trung gian.

Authentication & Authorization: tích hợp sẵn.

Migration: quản lý thay đổi cấu trúc CSDL.

Bảo mật: chống XSS, CSRF,...

## 1.7 Cài đặt môi trường phát triển Laravel
Cài đặt PHP (>= 8.0):
Link tải: https://windows.php.net/download/

Thêm C:\php vào PATH.

Kiểm tra:



``` php -v```

Cài đặt Composer:
Link tải: https://getcomposer.org/download/

Thêm vào PATH.

Kiểm tra:


```
composer --version
```
## 1.8 Cấu trúc dự án Laravel
Thư mục | Chức năng -- | -- app/ | Chứa logic chính (Http, Models, Providers). bootstrap/ | Khởi động & tối ưu hiệu năng. config/ | Cấu hình ứng dụng. database/ | Migrations, seeders, factories. public/ | index.php, assets (CSS, JS, hình ảnh). resources/ | Blade templates, CSS, JS. routes/ | Định nghĩa route (web, api, console). storage/ | Chứa logs, cache, file upload. tests/ | Chứa test case (php artisan test). vendor/ | Thư viện từ Composer.
### Phân tích Project Framework
Trong dự án thực tế:

PHP: xử lý nghiệp vụ phía server.

Laravel: mang lại bộ công cụ tổ chức code khoa học.

Mô hình MVC:
Model: quản lý & tương tác với CSDL.

View: giao diện người dùng (Blade).

Controller: điều phối dữ liệu giữa Model & View.

Lợi ích:
Cấu trúc rõ ràng, dễ bảo trì và mở rộng.

Bảo mật cao.

Tăng tốc độ phát triển nhờ công cụ tích hợp sẵn.

