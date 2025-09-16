# User Story 8: Database;   
## Định nghĩa:  
* Trong Laravel, Database là nơi lưu trữ dữ liệu của ứng dụng. Laravel hỗ trợ nhiều hệ quản trị CSDL: MySQL, PostgreSQL, SQLite, SQL Server…  
* Laravel cung cấp API đơn giản để kết nối, truy vấn dữ liệu thông qua Query Builder hoặc Eloquent ORM.  
## Dùng để làm gì:
* Lưu thông tin người dùng, sản phẩm, bài viết…

* Truy xuất, cập nhật, xóa dữ liệu một cách có tổ chức.
### Ví Dụ: File cấu hình kết nối CSDL:`config/database.php`  
 php```
// .env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=root
DB_PASSWORD=
```

 

