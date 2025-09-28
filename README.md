# Token Authentication API

## Giới thiệu
Đây là project thực hành **Authentication với JSON Web Token (JWT)** trong Node.js và MongoDB.  
Ứng dụng triển khai các chức năng cơ bản:
- Đăng ký (Register)
- Đăng nhập (Login)
- Lấy token sau khi login
- Truy cập Profile bằng token

---

## Cài đặt & Chạy

### 1. Clone project
```bash
git clone https://github.com/Tiuquoai/token_auth.git
cd token_auth
```

### 2. Cài dependencies
```bash
npm install
```

### 3. Chạy server
```bash
node app.js
```
Server mặc định chạy tại: [http://localhost:3000](http://localhost:3000)

---

## Test API

### a. Register
- **URL:** `POST http://localhost:3000/api/auth/register`  
- **Body (JSON):**
```json
{
  "username": "demo",
  "email": "demo@example.com",
  "password": "123456"
}
```
- **Ảnh test:**  
![Register Form](public/results/5_register.png)  
![User in DB](public/results/5_register_user.png)

---

### b. Login
- **URL:** `POST http://localhost:3000/api/auth/login`  
- **Body (JSON):**
```json
{
  "username": "demo",
  "password": "123456"
}
```
- **Response:**  
```json
{
  "token": "<jwt-token>"
}
```
- **Ảnh test:**  
![Login](public/results/5_login.png)

---

### c. Profile (Protected)
- **URL:** `GET http://localhost:3000/api/auth/profile`  
- **Headers:**  
```
Authorization: Bearer <jwt-token>
```
- **Response:**  
```json
{
  "_id": "66fbf4b5e8f34f2c45b12345",
  "username": "demo",
  "email": "demo@example.com"
}
```
- **Ảnh test:**  
![Profile](public/results/5_profile.png)

---

## Cấu trúc thư mục
```
token_auth/
├── app.js
├── package.json
├── models/
│   └── user.js
├── routes/
│   └── auth.js
├── public/
│   └── results/
│       ├── 5_register.png
│       ├── 5_register_user.png
│       ├── 5_login.png
│       └── 5_profile.png
└── README.md
```

---

## Author
- Name: **Tiuquoai**
- GitHub: [Tiuquoai](https://github.com/Tiuquoai)
