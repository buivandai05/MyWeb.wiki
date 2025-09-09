### Product Blcklog:  
## User Story 5:Route;  
* Route là nơi định nghĩa "đường đi" khi người dùng gõ URL → Laravel sẽ biết phải gọi Controller nào, hoặc trả về View nào.  
# Ví dụ:  
* File định nghĩa: routes/web.php (cho web) hoặc routes/api.php (cho API).  

* Khi bạn vào một đường link trên trình duyệt, request sẽ chạy qua Router trước.  

```Route::get('/hello', function () {
    return 'Xin chào Laravel!';
}); ```


Nghĩa là: khi người dùng truy cập http://localhost:8000/hello, sẽ nhận được chữ “Xin chào Laravel!”.  

## User Story 6:Controller;  
* Controller giống như "người quản lý logic". Nó nhận dữ liệu từ Router, xử lý, rồi quyết định trả về View hay dữ liệu JSON.  
# Ví dụ:  
* Controllers thường nằm ở app/Http/Controllers/.  

* Dùng lệnh tạo Controller:  
` php artisan make:controller UserController

```
namespace App\Http\Controllers;

use App\Models\User;

class UserController extends Controller
{
    public function show($id)
    {
        $user = User::find($id); // Lấy dữ liệu từ DB
        return view('user.profile', ['user' => $user]); 
    }
}
```
Controller này nhận ID từ URL, tìm User trong database, rồi gửi dữ liệu đó cho View user.profile.  
## User Story 7:View  
* View là nơi hiển thị dữ liệu cho người dùng. Trong Laravel, View thường viết bằng Blade template  
# Ví Dụ:  
* Views được lưu ở: resources/views/.

* Blade hỗ trợ cú pháp ngắn gọn ({{ }}, @if, @foreach, ...)

```
<!DOCTYPE html>
<html>
<head>
    <title>Thông tin người dùng</title>
</head>
<body>
    <h1>Xin chào, {{ $user->name }}</h1>
    <p>Email: {{ $user->email }}</p>
</body>
</html>
```
View này nhận biến $user từ Controller và hiển thị ra giao diện.
