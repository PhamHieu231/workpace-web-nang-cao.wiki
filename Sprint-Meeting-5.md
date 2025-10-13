### User Story 10: Authentication
## Mô tả
Authentication (Xác thực) trong Laravel là quá trình xác minh danh tính người dùng, thường thông qua việc kiểm tra tên đăng nhập/email và mật khẩu.
Laravel cung cấp hệ thống xác thực mạnh mẽ, dễ tùy biến, giúp lập trình viên nhanh chóng triển khai tính năng đăng nhập, đăng ký và bảo mật.

Các thành phần chính trong Authentication của Laravel
Thành phần | Vai trò -- | -- Guards | Xác định cách người dùng được xác thực cho mỗi request (ví dụ: web, API). Providers | Quy định cách lấy thông tin người dùng từ database. Middleware auth | Kiểm tra xem người dùng đã đăng nhập hay chưa trước khi cho phép truy cập route.
Cách triển khai cơ bản
Cài đặt Laravel Breeze (hoặc Jetstream, Fortify) để có hệ thống xác thực mặc định:



composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
php artisan migrate

Cấu hình route đăng ký và đăng nhập tự động được tạo tại:

/register – đăng ký người dùng mới

/login – đăng nhập người dùng

/logout – đăng xuất

Kiểm tra người dùng đăng nhập:


```
use Illuminate\Support\Facades\Auth;
if (Auth::check()) {
$user = Auth::user();
// Người dùng đã đăng nhập
} else {
// Chưa đăng nhập
}
```
Bảo vệ route bằng middleware:


```
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('auth');
```
### User Story 11: CRUD
Mô tả
CRUD là viết tắt của Create, Read, Update, Delete — bốn thao tác cơ bản nhất khi làm việc với dữ liệu.
Trong Laravel, các thao tác CRUD được thực hiện dễ dàng thông qua Eloquent ORM.

Các thao tác cơ bản
1. Create – Thêm dữ liệu

```
$book = new Book();
$book->bookID = 'B001';
$book->bookName = 'Lập Trình Laravel Cơ Bản';
$book->NXB = 'NXB Giáo Dục';
$book->save();
```
Hoặc sử dụng phương thức create():


```
Book::create([
    'bookID' => 'B002',
    'bookName' => 'Khóa học Laravel nâng cao',
    'NXB' => 'NXB Trẻ'
]);
```
2. Read – Đọc dữ liệu

```
$books = Book::all(); // Lấy toàn bộ sách
$book = Book::find(1); // Tìm sách theo ID
```
3. Update – Cập nhật dữ liệu

```
$book = Book::find(1);
$book->bookName = 'Lập Trình Laravel Toàn Tập';
$book->save();
```
Hoặc:


```
Book::where('bookID', 'B001')->update(['NXB' => 'NXB Khoa Học']);
```
4. Delete – Xóa dữ liệu

```
$book = Book::find(1);
$book->delete();
```
Hoặc:


```
Book::destroy(1);
```
Ví dụ Controller CRUD tổng hợp

```
use App\Models\Book;
use Illuminate\Http\Request;
class BookController extends Controller
{
// READ
public function index() {
$books = Book::all();
return view('books.index', compact('books'));
}
</span><span><span class="hljs-comment">// CREATE</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">store</span></span><span>(</span><span><span class="hljs-params">Request <span class="hljs-variable">$request</span></span></span><span>) {
    </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">create</span></span><span>(</span><span><span class="hljs-variable">$request</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">all</span></span><span>());
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">redirect</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">back</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">with</span></span><span>(</span><span><span class="hljs-string">'success'</span></span><span>, </span><span><span class="hljs-string">'Book created successfully!'</span></span><span>);
}

</span><span><span class="hljs-comment">// UPDATE</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">update</span></span><span>(</span><span><span class="hljs-params">Request <span class="hljs-variable">$request</span></span></span><span>, </span><span><span class="hljs-variable">$id</span></span><span>) {
    </span><span><span class="hljs-variable">$book</span></span><span> = </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">find</span></span><span>(</span><span><span class="hljs-variable">$id</span></span><span>);
    </span><span><span class="hljs-variable">$book</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">update</span></span><span>(</span><span><span class="hljs-variable">$request</span></span><span>-&gt;</span><span><span class="hljs-title function_ invoke__">all</span></span><span>());
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">redirect</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">back</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">with</span></span><span>(</span><span><span class="hljs-string">'success'</span></span><span>, </span><span><span class="hljs-string">'Book updated successfully!'</span></span><span>);
}

</span><span><span class="hljs-comment">// DELETE</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">destroy</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-variable">$id</span></span></span><span>) {
    </span><span><span class="hljs-title class_">Book</span></span><span>::</span><span><span class="hljs-title function_ invoke__">destroy</span></span><span>(</span><span><span class="hljs-variable">$id</span></span><span>);
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-title function_ invoke__">redirect</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">back</span></span><span>()-&gt;</span><span><span class="hljs-title function_ invoke__">with</span></span><span>(</span><span><span class="hljs-string">'success'</span></span><span>, </span><span><span class="hljs-string">'Book deleted successfully!'</span></span><span>);
}

    
  

}
```
