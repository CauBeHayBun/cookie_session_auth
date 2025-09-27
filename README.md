cookie_session_auth
# Cookie Session Authentication

Dự án này sử dụng **Session + Cookie** để quản lý trạng thái đăng nhập.

---

## Cách chạy
```bash
cd cookie_session_auth
npm install
node cookie_auth.js


Server chạy tại http://localhost:3000

Test bằng Postman
1. Register

Method: POST

URL: http://localhost:3000/register

Body (x-www-form-urlencoded):

username: admin

password: 12345

2. Login

Method: POST

URL: http://localhost:3000/login

Body (x-www-form-urlencoded):

username: admin

password: 12345

3. Profile

Method: GET

URL: http://localhost:3000/profile

Headers: gửi kèm cookie connect.sid từ login

4. Logout

Method: GET

URL: http://localhost:3000/logout

5. Database

Kiểm tra trong MongoDB Compass

Database: sessionAuth (tuỳ config)

Collection: users