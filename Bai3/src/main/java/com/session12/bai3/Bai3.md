Lợi ích của việc đưa các thông số này vào application.properties thay vì để trong 
code Java là
| Lợi ích                 | Giải thích                      |
| ------------------------| ------------------------------- |
| Dễ thay đổi             | Sửa 1 nơi là xong               |
| Tái sử dụng             | Dùng chung toàn hệ thống        |
| Hỗ trợ nhiều môi trường | dev / test / prod               |
| Bảo mật hơn             | không lộ config trong code      |
| Clean code              | tách config khỏi business logic |
