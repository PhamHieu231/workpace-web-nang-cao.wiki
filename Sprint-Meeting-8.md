### User story 14: Restful API Request Post
## Phương thức POST
Được dùng để gửi dữ liệu lên server nhằm tạo mới một tài nguyên. Dữ liệu cần tạo được gửi trong phần body của request, thường ở định dạng JSON.
```
public function postBook(Request $request)
{
    // form value
    // body http form value

    $bookID = $request->input('id');
    $bookName = $request->input('bookName');
    $bookCode = $request->input('bookCode');
    $bookAuthor = $request->input('bookAuthor');

    Book::create([
        "bookName" => $bookName,
        "bookCode" => $bookCode,
        "bookAuthor" => $bookAuthor
    ]);

    return response()->json(
        [
            'Post success ' => true,
            "bookName" => $bookName,
            "bookCode" => $bookCode,
            "bookAuthor" => $bookAuthor
        ]
    );
}
```