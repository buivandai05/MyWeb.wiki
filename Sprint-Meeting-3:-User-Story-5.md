### Product Blcklog:  
## User Story 5:Route;  
* Route là nơi định nghĩa "đường đi" khi người dùng gõ URL → Laravel sẽ biết phải gọi Controller nào, hoặc trả về View nào.  
## Ví dụ:  
*File định nghĩa: routes/web.php (cho web) hoặc routes/api.php (cho API).  

*Khi bạn vào một đường link trên trình duyệt, request sẽ chạy qua Router trước.  

```Route::get('/hello', function () {
    return 'Xin chào Laravel!';
}); ```
Nghĩa là: khi người dùng truy cập http://localhost:8000/hello, sẽ nhận được chữ “Xin chào Laravel!”.  
