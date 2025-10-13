### User story 13: Restful API Request Get
RESTful API
Là kiểu thiết kế API cho phép giao tiếp giữa client (ví dụ: trình duyệt, ứng dụng di động) và server thông qua giao thức HTTP.

Phương thức GET Dùng để lấy dữ liệu (read-only).

Không làm thay đổi dữ liệu trên server.

Thường kèm theo query parameters hoặc path parameters.

public function bookStore(Request $request)
```    
{
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    }
```