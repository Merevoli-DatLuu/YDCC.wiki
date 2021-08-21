# user/login - Đăng nhập tài khoản người sử dụng

## **HTTP/1.1 POST** ```/api/v1/user/login```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```
* *Require Verified User*: ```true```

### Parameter:

| Field       | Method | Type   | Description       | Required    |
|------------ |--------|--------|-------------------|------------ |
| username    | POST   | string | Số CMND/CCCD/BHYT     | *           |
| password    | POST   | string | Mật khẩu          | *           |

### Success 200:

| Field    | Type   | Description                  |
| -------- | ------ | ---------------------------- |
| access_token | string | Access token                   |
| refresh_token | string | Refresh token|
| user| json   | thông tin người dùng vừa đăng nhập|

### Example:

**Request**
```json
POST http://127.0.0.1:8000/api/v1/user/login HTTP/1.1
content-type: application/json

{
    "username": "0129283742",
    "password": "dat123!@#"
}
```

```
{
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjI5NTQ0OTU3LCJqdGkiOiJmMTRlYzhjNDAzMWY0YjliOTY4NmZkMzllMTM0OGZkYyIsInVzZXJfaWQiOjJ9.SuRgWQGBbFi3pDt0hx7jaqbvgS74t8EK6cKUaM6Ccgg",
    "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYyOTYyNzc1NywianRpIjoiOGEzOGU1OGY2MjQ3NDZjNmE3ZTAyMjMxMTM1MzU5NjEiLCJ1c2VyX2lkIjoyfQ.6LjpzgiYKWxtwJs1zFhZbUNnHDGQvvPM-fJrqtYroKQ",
    "user": {
        "pk": 2,
        "username": "0129283742"
  }
}
```