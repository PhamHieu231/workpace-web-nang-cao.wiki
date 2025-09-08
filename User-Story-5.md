### 1. Route là gì trong laravel?
Khái niệm: Trong Laravel, Route (tuyến đường) là cơ chế để xác định đường đi của một yêu cầu từ trình duyệt đến phần xử lý trong ứng dụng. Khi người dùng nhập một URL (ví dụ: http://example.com/home ), Laravel sẽ dựa vào Route để quyết định và trả về nội dung gì.

Chức năng chính:

+ Ánh xạ (ánh xạ) giữa URL và xử lý logic (Closure, Controller, View).
+ Giúp tổ chức code gọn gàng, dễ bảo trì.
+ Hỗ trợ nhiều phương thức HTTP: GET, POST, PUT, DELETE,…

### 2. Code sample về Route trong Laravel.
a) Route cơ bản sử dụng Illuminate\Support\Facades\Route;

Định nghĩa một tuyến GET Route::get('/', function () { return "Xin chào, đây là trang chủ!"; });
+ Giải thích:
Route::get('/', ...)nghĩa là: Khi người dùng truy cập URL truy cập / bằng phương thức GET, thì Laravel sẽ chạy đoạn code trong Closure và trả về chuỗi "Xin chào, đây là trang chủ!".

b) Route trả về view Route::get('/welcome', function () { return view('welcome'); });

+ Giải thích:
Khi truy cập /welcome, Laravel sẽ tải file Resources/views/welcome.blade.php.

c) Route có tham số Route::get('/user/{id}', function ($id) { return "Thông tin người dùng có ID: " . $id; });

+ Giải thích:
{id} là tham số động.

Nếu bạn truy cập http://example.com/user/5 , kết quả trả về sẽ là:

Người dùng thông tin có ID: 5

### 3. Nhận xét (nhận xét)

+ Cú pháp gọn gàng, dễ đọc, dễ viết.