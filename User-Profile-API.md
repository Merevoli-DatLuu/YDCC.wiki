# user/me - Lấy thông tin người dùng hiện tại

## **HTTP/1.1 GET** ```/api/v1/user/me```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Verified User*: ```true```

### Parameter:

| Field             | Method | Type   | Description       | Required                                 |
|------------------ |--------|--------|-------------------|----------------------------------------- |

### Success 200:

| Field    | Type   | Description          |
| -------- | ------ | -------------------- |
| username | string | Số CMND/CCCD/BHYT           |
| name     | string | Họ Tên |
| date_of_birth| string | Ngày sinh |
| email    | string | email |
| phone    | string | Số điện thoại |
| picture  | string| Hình đại diện|
| date_joined| string | Ngày tạo tài khoản |
| last_login| string | Lần đăng nhập cuối |

### Example:

```
{
    "username": "0129283742",
    "name": "Lưu Thành Đạt",
    "date_of_birth": "2000-02-17",
    "email": "datluu.1702@gmail.com",
    "phone": "0776583337",
    "picture": null,
    "date_joined": "2021-08-21T09:19:42.521094Z",
    "last_login": "2021-08-21T10:28:46.335107Z"
}
```
