# user/change_password - Thay đổi mật khẩu tài khoản

## **HTTP/1.1 POST** ```/api/v1/user/change_password```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Verified User*: ```true```

### Parameter:

| Field             | Method | Type   | Description       | Required                                 |
|------------------ |--------|--------|-------------------|----------------------------------------- |
| old_password      | POST   | string | Mật khẩu cũ       | *                                        |
| new_password1     | POST   | string | Mật khẩu mới      | * độ dài > 8 và phải có kí tự chữ và số  |
| new_password2     | POST   | string | Mật khẩu xác nhận | * và phải trừng với new_password         |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| detail   | string | Thông báo khi thành công         |

### Example:

**Request**
```
POST http://127.0.0.1:8000/api/v1/user/change-password HTTP/1.1
content-type: application/json
Authorization: Bearer {{access_token}}

{
    "old_password": "dat123!@#",
    "new_password1": "dat123456!@#",
    "new_password2": "dat123456!@#"
}
```

**Response (Success)
```
{
    "detail": "New password has been saved."
}
```

**Request**
```
POST http://127.0.0.1:8000/api/v1/user/change-password HTTP/1.1
content-type: application/json
Authorization: Bearer {{access_token}}

{
    "old_password": "dat1124",
    "new_password1": "dat1234",
    "new_password2": "dat123456!@#"
}
```

**Response (Fail)
```
{
  "old_password": [
    "Your old password was entered incorrectly. Please enter it again."
  ],
  "new_password1": [
    "Password length at least 8 characters "
  ]
}
```
