### User Story 7: Database Model
Mô tả
Database model (mô hình cơ sở dữ liệu) là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu.

Các thành phần chính
Thành phần | Mô tả -- | -- Bảng (Table) | Lưu trữ dữ liệu theo hàng và cột. Thuộc tính (Attribute) | Các cột trong bảng – đại diện cho thông tin chi tiết. Thực thể (Entity) | Một đối tượng cụ thể trong code (VD: Sách, Sinh viên, Sản phẩm...). Quan hệ (Relationship) | Mô tả mối liên kết giữa các thực thể.
Code: Model Book

```
<?php
use Illuminate</span>Database</span>Eloquent</span>Model;
class Book extends Model
{
protected $fillable = [
'bookID',
'bookName',
'NXB',
];
}
```
### User Story 8: Migration
Mô tả
Migration là quá trình định nghĩa cấu trúc của cơ sở dữ liệu bằng code PHP thay vì thao tác trực tiếp trong DBMS.
Nó giúp bạn dễ dàng chia sẻ, version control và tái tạo lại database khi triển khai.

Tạo file migration

``` 
php artisan make:migration create_books_table
```
Code: Migration create_books_table.php

```
<?php
use Illuminate</span>Database</span>Migrations</span>Migration;
use Illuminate</span>Database</span>Schema</span>Blueprint;
use Illuminate</span>Support</span>Facades</span>Schema;
return new class extends Migration
{
public function up(): void
{
Schema::create('books', function (Blueprint $table) {
$table->id();
$table->timestamps();
$table->string('bookID');
$table->string('bookName');
$table->string('NXB');
});
}
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-function"><span class="hljs-keyword">function</span></span></span><span> </span><span><span class="hljs-title">down</span></span><span>(</span><span><span class="hljs-params"></span></span><span>): </span><span><span class="hljs-title">void</span></span><span>
{
    </span><span><span class="hljs-title class_">Schema</span></span><span>::</span><span><span class="hljs-title function_ invoke__">dropIfExists</span></span><span>(</span><span><span class="hljs-string">'books'</span></span><span>);
}
};
```

### User Story 9: ORM (Eloquent ORM)
Mô tả
ORM (Object-Relational Mapping) là kỹ thuật cho phép bạn thao tác với cơ sở dữ liệu bằng đối tượng trong code, thay vì viết các câu lệnh SQL thủ công.
Laravel cung cấp công cụ ORM tên là Eloquent giúp việc truy vấn, thêm, sửa, xóa dữ liệu trở nên đơn giản và trực quan hơn.

Thực hiện
Bước 1: Tạo key ứng dụng


```
php artisan key:generate
```
Bước 2: Chạy migration


```
php artisan migrate
```
Bước 3: Chạy seeder (tạo dữ liệu mẫu)


```
php artisan db:seed
```
Review: Hiển thị dữ liệu
Controller

```
public function book()
{
    // Read trong CRUD
    $books = Book::all();
    return view('books', compact('books'));
}
```
View

```
<div>
    {{ $books }}
    <p>===========================================</p>
@foreach($books as $book)
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">class</span></span><span>=</span><span><span class="hljs-string">"row"</span></span><span>&gt;{{ $book-&gt;bookID }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">class</span></span><span>=</span><span><span class="hljs-string">"row"</span></span><span>&gt;{{ $book-&gt;bookName }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">div</span></span></span><span> </span><span><span class="hljs-attr">class</span></span><span>=</span><span><span class="hljs-string">"row"</span></span><span>&gt;{{ $book-&gt;NXB }}</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">div</span></span></span><span>&gt;
@endforeach

    
  

</div>
```
Route

```
Route::get('/book', 'App\Http\Controllers\ThuVienController@book');

```