### Auhthention là gì ?**
- Laravel cung cấp Authentication giúp bảo mật hệ thống mạnh mẽ. Nó dùng để xác người dùng trước khi vào hệ thống. Cụ thể là các chức năng đăng ký, đăng nhập, CRUD (Create, read, update and delete). Nếu như ai đó chưa đăng nhập thì sẽ không thực hiện được CRUD.
###  Guard  là gì ? 
các bạn cứ hiểu như là một cách cung cấp logic được dùng để xác thực người dùng. Trong Laravel, thường hay dùng session guard hoặc token guard. Session guard duy trì trạng thái người dùng trong mỗi lần request bằng cookie. Còn Token guard xác thực người dùng bằng cách kiểm tra token hợp lệ trong mỗi lần request.

Vì vậy, như bạn thấy, guard xác định logic của việc xác thực, và không cần thiết để luôn xác thực bằng cách lấy các thông tin hợp lệ từ phía back-end. Bạn có thể triển khai một guard mà chỉ cần kiểm tra sự có mặt của một thông tin cụ thể trong headers của request và xác thực người dùng dựa trên điều đó.
Authentication sẽ giúp xác thực người dùng. Laravel cung cấp Authentication có sẵn, tuy nhiên để hiểu hơn cách thức vận hành bạn nên đọc qua bài này.
###  Migration là gì ?
--Migration trong Laravel giống như một control database có tác dụng quản lý cũng như lưu trữ lại cấu trúc của database giúp cho việc sửa đổi database trở lên dễ dàng hơn. -Điều kiện để sử dụng Migations: Phải có kết nối với database.

 + lệnh khởi chạy -> php artisan migration ( lên tìm hiểu về phương thức tinker nhé các bro ),__
### Middleware là gì ?
Middleware là những đoạn mã trung gian nằm giữa các request và response. Nó nhận các request, thi hành các mệnh lệnh tương ứng trên request đó. Sau khi hoàn thành nó response (trả về) hoặc chuyển kết quả ủy thác cho một Middleware khác trong hàng đợi.

+ lệnh khởi chạy -> php artisan make:middleware [MiddlewareName]_


