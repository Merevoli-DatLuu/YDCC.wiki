# user/register - Đăng kí tài khoản người dùng mới

## **HTTP/1.1 POST** ```/api/v1/user/register```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```
* Sau khi đăng kí thành công sẽ tự động gửi mail qua email của người dùng để xác thực

### Parameter:

| Field       | Method | Type   | Description       | Required                                 |
|------------ |--------|--------|-------------------|----------------------------------------- |
| username    | POST   | string | Số CMND/CCCD/BHYT | *                                        |
| email       | POST   | string | email             | *                                        |
| password1   | POST   | string | Mật khẩu     | * độ dài > 8 và phải có kí tự chữ và số       |
| password2   | POST   | int    | Nhập lại mật khẩu              | * độ dài > 8 và phải có kí tự chữ và số  |
| name        | POST   | string | Họ tên          | *                                        |
| date_of_birth| POST   | string | Ngày sinh         | * theo format YYYY-MM-DD                 |
| phone       | POST   | string | Số điện thoại          | * và match ^(84|0[3|5|7|8|9])[0-9]{8}$   |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| detail   | string | Thông báo khi thành công         |

### Example:

**Request**
```json
POST http://127.0.0.1:8000/api/v1/user/register HTTP/1.1
content-type: application/json

{
    "username": "0129283742",
    "email": "datluu.1702@gmail.com",
    "password1": "dat123!@#",
    "password2": "dat123!@#",
    "name": "Lưu Thành Đạt",
    "date_of_birth": "2000-02-17",
    "phone": "0776583337"
}
```

## Response (Success)
```json
{
    "detail": "Verification e-mail sent."
}
```


**Request**
```json
POST http://127.0.0.1:8000/api/v1/user/register HTTP/1.1
content-type: application/json
```

## Response (Fail)
```json
{
    "username": [
        "This field is required."
    ],
    "email": [
        "This field is required."
    ],
    "password1": [
        "This field is required."
    ],
    "password2": [
        "This field is required."
    ],
    "name": [
        "This field is required."
    ],
    "date_of_birth": [
        "This field is required."
    ],
    "phone": [
        "This field is required."
    ]
}
```

