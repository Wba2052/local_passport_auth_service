# Local Passport Auth Service

Dự án này minh họa cách xác thực người dùng trong Node.js bằng **Passport Local Strategy.**
Chức năng chính gồm: **đăng ký, đăng nhập, lưu session thông qua cookie, xem trang cá nhân (profile) và đăng xuất.**

## 1. Cài đặt môi trường

Cài đặt các thư viện cần thiết:

```bash
npm install
```

---

## 2. Chạy chương trình

Chạy chương trình:

```bash
node app.js
```

Chương trình mặc định chạy tại:http://localhost:3000

---

## 3. Test API với Postman

### 3.1. Đăng ký tài khoản (Register)

- **Method**: `POST /auth/register`
- **URL**: http://localhost:3000/auth/register
- **Body (JSON)**:

```json
{
  "username": "phutran123",
  "password": "12345"
}
```

- **Kết quả mong đợi sau khi TEST**:

  - Response: `User registered successfully`
  - Trong MongoDB collection `users` có thêm user mới

- **Hình ảnh minh họa kết quả sau khi test:**
  ![1](public/results/img1.png)
  ![2](public/results/img2.png)

### 3.2. Đăng nhập tài khoản (Login)

- **Method**: `POST /auth/login`
- **URL**: http://localhost:3000/auth/login
- **Body (JSON)**:

```json
{
  "username": "phutran123",
  "password": "12345"
}
```

- **Kết quả mong đợi sau khi TEST**:

  - Response: `Logged in successfully`
  - Trong Postman tab **Cookies** có session cookie (`connect.sid`)

  - **Hình ảnh minh họa kết quả sau khi test:**
    ![3](public/results/img3.png)
    ![4](public/results/img4.png)

### 3.3. Trang cá nhân (Profile)

- **Method**: `GET /auth/profile`
- **URL**: http://localhost:3000/auth/profile
- **Yêu cầu**: đã đăng nhập tài khoản (login) và session còn hợp lệ
- **Kết quả mong đợi sau khi TEST**:

  - Response: `Profile data`

  - Hiển thị thông tin user đang đăng nhập như hình bên dưới:
    ![5](public/results/img5.png)

---

### 3.4. Đăng xuất tài khoản (Logout)

- **Method**: `GET /auth/logout`
- **URL**: http://localhost:3000/auth/logout
- **Kết quả mong đợi**:

  - Response: `Logged out`
  - nhưng cookie còn nhưng session đã bị xóa trên server
  - và Trong MongoDB, Cookie vẫn còn document trước đó
  - **Hình ảnh minh họa kết quả sau khi test:**

    ![6](public/results/img6.png)
    ![7](public/results/img7.png)
