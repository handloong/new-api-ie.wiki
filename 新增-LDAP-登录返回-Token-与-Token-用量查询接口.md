
新增 LDAP 登录返回 Token 与 Token 用量查询接口

### 1. LDAP 登录并返回 Token

**接口地址**
`POST /api/user/ldap-login-return-token`

**请求示例**
```bash
curl --location --request POST 'http://127.0.0.1:3000/api/user/ldap-login-return-token' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "OA账号",
    "password": "OA密码"
}'
```

**返回示例**
```json
{
    "data": {
        "created": true,
        "display_name": "姓名",
        "email": "OA邮箱",
        "expired_time": -1,
        "group": "default",
        "name": "dsh",
        "remain_quota": 0,
        "token": "请求Token:  XoR19NxuhwbpEu43Ee4eynABh2qfnXQQETJhPSWXJI1DIrP",
        "token_id": 1,
        "unlimited_quota": true,
        "user_id": 2,
        "username": "OA工号"
    },
    "message": "",
    "success": true
}
```

---

### 2. 根据 Token 查询用量

**接口地址**
`GET /api/usage/token/`

**请求示例**
```bash
curl --location --request GET 'http://127.0.0.1:3000/api/usage/token/' \
--header 'Authorization: Bearer lXoR19NxuhwbpEu43Ee4eynABh2qfnXQQETJhPSWXJI1DIrP'
```

**返回示例**
```json
{
    "code": true,
    "data": {
        "expires_at": 0,
        "model_limits": {},
        "model_limits_enabled": false,
        "name": "dsh",
        "object": "token_usage",
        "subscriptions": [
            {
                "amount_available": 149877422,
                "amount_total": 150000000,
                "amount_used": 122578,
                "end_time": 1795139027,
                "plan_id": 1,
                "plan_title": "基础套餐",
                "start_time": 1792460627,
                "status": "active"
            }
        ],
        "total_available": -122578,
        "total_granted": 0,
        "total_used": 122578,
        "unlimited_quota": true,
        "user_quota": {
            "total_available": 0,
            "total_used": 122578
        }
    },
    "message": "ok"
}
```

---

### 注意事项
- 接口 1 返回的 `token` 字段包含 `"请求Token: "` 前缀，调用方需截取实际 Token 字符串。
- 接口 2 鉴权 Header 为 `Authorization: Bearer {token}`。
