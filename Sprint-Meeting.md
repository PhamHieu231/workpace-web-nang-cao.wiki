### User Story 4: Route

## 2.1 Routes
Routing là quá trình ánh xạ HTTP Request tới đoạn code xử lý.

Các file định nghĩa route:
web.php: cho giao diện web (có session, CSRF).

api.php: cho API (stateless, thường dùng cho mobile/app).

Ví dụ
```

// Route cơ bản
Route::get('/', function () {
    return "Xin chào Laravel!";
});
// Route trả về View
Route::get('/user', function () {
return view('user');
});
```
Route trong ứng dụng Web
Thiết lập đường dẫn (ví dụ: https://example.com/home) để Controller lấy và/hoặc xử lý dữ liệu (Model), rồi gửi ra View.

Thiết lập đường dẫn để thực hiện yêu cầu từ View (dữ liệu người dùng) tới Controller, để thực hiện logic nghiệp vụ.



// Ví dụ route
```Route::get('/listMusic', 'App\Http\Controllers\MusicController@listMusic');```

### User Story 5: Controllers
## 2.2 Controllers
Controller (Bộ điều khiển) là lớp trung gian giữa HTTP Request và Response.

Chức năng:
Nhận dữ liệu từ Router (URL, tham số, form…).

Gọi Model/Service để xử lý (truy vấn DB, logic nghiệp vụ, xác thực).

Trả về Response: View (HTML), JSON, Redirect, File…

Nguyên tắc: Controller nên “mảnh mai” (mỏng), không viết HTML và không chứa quá nhiều nghiệp vụ.

Ví dụ Controller

```
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
```
### User Story 6: View
## 2.3 View (Giao diện hiển thị)
File Blade (.blade.php) chứa HTML + cú pháp Blade để hiển thị dữ liệu do Controller truyền sang.

View không truy vấn DB, chỉ nhận dữ liệu và render.

Luồng hoạt động chuẩn:


Browser → Router → Controller → (Model/Service) → View → HTML trả về

Ví dụ View (resources/views/user/profile.blade.php)

```
<!DOCTYPE html>
<html>
<head><title>Thông tin người dùng</title></head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
```
## 2.3 Database Migration
Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).
Seeder: sinh dữ liệu mẫu (user, product...).

Các lệnh Artisan:

```
php artisan migrate           # chạy tất cả migration
php artisan db:seed           # thêm dữ liệu mẫu
php artisan migrate:refresh   # reset lại DB và migrate
```
Ví dụ Migration

```
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}
public function down() {
Schema::dropIfExists('users');
}
```
### 2.4 Eloquent ORM
Eloquent là ORM trong Laravel – ánh xạ mỗi bảng DB thành một Model.

Tạo model bằng Artisan:

```
php artisan make:model Course
```
Ví dụ thao tác Eloquent

```
// Lấy tất cả bản ghi
$courses = Course::all();
// Tìm theo ID
$course = Course::find(1);
// Thêm bản ghi
Course::create(['name' => 'Laravel cơ bản']);
// Cập nhật
$course->update(['name' => 'Laravel nâng cao']);
// Xóa
$course->delete();
```
Tóm tắt
Thành phần | Vai trò -- | -- Routing | Điều hướng request tới controller hoặc view Controller | Xử lý logic nghiệp vụ View (Blade) | Hiển thị giao diện động Migration | Quản lý cấu trúc CSDL Eloquent ORM | Thao tác với CSDL bằng cú pháp PHP
