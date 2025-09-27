# local_passport_auth_service

Đây là project thực hành xác thực người dùng sử dụng Passport.js với Node.js.

---

## Hướng dẫn test với POSTMAN

1. **Đăng ký tài khoản**
   - **Method:** POST
   - **URL:**  
     ```
     http://localhost:3000/auth/register
     ```
   - **Body:** (raw, JSON)
     ```json
     {
       "username": "testuser",
       "password": "123456"
     }
     ```
   - **Nhấn Send** để đăng ký tài khoản.
   - **Chụp màn hình và lưu tên:**  
     `public/results/register.png`

2. **Đăng nhập**
   - **Method:** POST
   - **URL:**  
     ```
     http://localhost:3000/auth/login
     ```
   - **Body:** (raw, JSON)
     ```json
     {
       "username": "testuser",
       "password": "123456"
     }
     ```
   - **Nhấn Send** để đăng nhập.
   - **Chụp màn hình và lưu tên:**  
     `public/results/login.png`

---

## Dữ liệu test

- Username: `testuser`
- Password: `123456`

---

## Tên file ảnh test & thư mục lưu

- Ảnh đăng ký: `public/results/register.png`
- Ảnh đăng nhập: `public/results/login.png`

---

## Chèn ảnh minh họa vào README

```markdown
### Đăng ký tài khoản
![register](public/results/register.png)

### Đăng nhập
![login](public/results/login.png)