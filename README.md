# Xboard API 文档

本文档全面介绍了 Xboard 系统中所有可用的 API 端点，并按访问级别进行组织。

## API 基础 URL

- **V1 API**: `/api/v1/`
- **V2 API**: `/api/v2/`

## 认证方式

- **访客 (Guest)**: 无需认证
- **用户 (User)**: 需要用户认证 (user 中间件)
- **管理员 (Admin)**: 需要管理员权限 (admin 中间件)
- **客户端 (Client)**: 需要客户端认证 (client 中间件)
- **服务器 (Server)**: 需要服务器认证 (server 中间件)

---

## 🌐 访客 API (公开 - 无需认证)

### 套餐 (Plans)

#### GET `/api/v1/guest/plan/fetch`

- **目的**: 获取所有可供公开查看的订阅套餐
- **返回**: 包含定价、功能和限制的可用套餐列表

**返回数据示例**:
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "name": "自用套餐",
      "month_price": 5.99,
      "quarter_price": 15.99,
      "year_price": 59.99,
      "transfer_enable": 10737418240,
      "device_limit": 3,
      "speed_limit": 100,
      "show": true,
      "sell": true
    }
  ]
}
```

### 配置 (Configuration)

#### GET `/api/v1/guest/comm/config`

- **目的**: 获取公共配置设置
- **返回**: 公共应用配置

**返回数据示例**:
```json
{
  "status": "success",
  "data": {
    "tos_url": "https://example.com/terms",
    "is_email_verify": true,
    "is_invite_force": false,
    "email_whitelist_suffix": ["gmail.com", "qq.com"],
    "is_captcha": true,
    "captcha_type": "recaptcha",
    "recaptcha_site_key": "6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI",
    "app_description": "Xboard VPN 服务",
    "app_url": "https://xboard.example.com"
  }
}
```

### 支付 Webhooks

#### GET/POST `/api/v1/guest/payment/notify/{method}/{uuid}`

- **目的**: 处理支付提供商的通知回调
- **返回**: 支付处理结果

**返回数据示例**:
```json
{
  "status": "success",
  "message": "支付处理成功",
  "data": {
    "order_id": "ORD12345",
    "amount": 9.99,
    "payment_status": "paid"
  }
}
```

### Telegram Webhooks

#### POST `/api/v1/guest/telegram/webhook`

- **目的**: 处理 Telegram 机器人 webhook 事件
- **返回**: 事件处理结果

**返回数据示例**:
```json
{
  "status": "success",
  "message": "命令已处理",
  "data": {
    "command": "/start",
    "user_id": 123456789,
    "response": "欢迎使用 Xboard 服务"
  }
}
```

### 用户注册

#### POST `/api/v1/passport/auth/register`

- **目的**: 新用户注册

**请求参数**:
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "invite_code": "INVITE123"
}
```

**返回数据示例**:
```json
{
  "status": "success",
  "data": {
    "id": 123,
    "email": "user@example.com",
    "created_at": "2023-01-01 00:00:00"
  }
}
```

### 用户登录

#### POST `/api/v1/passport/auth/login`

- **目的**: 用户登录认证

**请求参数**:
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**返回数据示例**:
```json
{
  "status": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 3600,
    "user": {
      "id": 123,
      "email": "user@example.com",
      "balance": 0.00
    }
  }
}
```

---

## 🔐 认证 API (Passport)

### V1 认证

#### POST `/api/v1/passport/auth/register`

- **目的**: 用户注册
- **请求参数**: email, password
- **返回**: 注册成功/失败状态

#### POST `/api/v1/passport/auth/login`

- **目的**: 用户登录
- **请求参数**: email, password
- **返回**: JWT 令牌和用户信息

**返回数据示例**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 123,
    "email": "user@example.com"
  }
}
```

---

## 👤 用户 API (已认证用户)

### 用户信息

#### GET `/api/v1/user/info`

- **目的**: 获取当前用户的完整资料信息
- **返回**: 用户详细资料

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| email | string | 用户邮箱 |
| transfer_enable | integer | 总流量额度(字节) |
| last_login_at | string | 最后登录时间 |
| created_at | string | 账户创建时间 |
| banned | integer | 是否封禁 |
| remind_expire | integer | 到期提醒 |
| remind_traffic | integer | 流量提醒 |
| expired_at | string | 套餐到期时间 |
| balance | number | 账户余额 |
| commission_balance | number | 佣金余额 |
| plan_id | integer | 当前套餐ID |
| discount | mixed | 折扣信息 |
| commission_rate | integer | 佣金比例 |
| telegram_id | integer | Telegram ID |
| uuid | string | 用户唯一标识 |
| avatar_url | string | 头像URL |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "email": "user@example.com",
    "transfer_enable": 107374182400,
    "last_login_at": "2023-06-15 14:30:00",
    "created_at": "2023-01-01 00:00:00",
    "banned": 0,
    "remind_expire": 1,
    "remind_traffic": 1,
    "expired_at": "2024-01-01 00:00:00",
    "balance": 15.5,
    "commission_balance": 5.0,
    "plan_id": 1,
    "discount": null,
    "commission_rate": 10,
    "telegram_id": 123456789,
    "uuid": "d4e5f6a7-b8c9-d0e1-f2a3-b4c5d6e7f8a9",
    "avatar_url": "https://cdn.v2ex.com/gravatar/..."
  }
}
```

### 订阅信息

#### GET `/api/v1/user/getSubscribe`

- **目的**: 获取用户的完整订阅信息
- **返回**: 订阅详情和配置

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| plan_id | integer | 套餐ID |
| token | string | 订阅令牌 |
| expired_at | string | 套餐到期时间 |
| u | integer | 已上传流量(字节) |
| d | integer | 已下载流量(字节) |
| transfer_enable | integer | 总流量(字节) |
| email | string | 用户邮箱 |
| uuid | string | 用户UUID |
| device_limit | integer | 设备限制数 |
| speed_limit | integer | 速度限制(Mbps) |
| next_reset_at | string | 下次流量重置时间 |
| plan | object | 套餐信息 |
| subscribe_url | string | 订阅链接 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "plan_id": 1,
    "token": "d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9",
    "expired_at": "2024-01-01 00:00:00",
    "u": 5368709120,
    "d": 16106127360,
    "transfer_enable": 107374182400,
    "email": "user@example.com",
    "uuid": "d4e5f6a7-b8c9-d0e1-f2a3-b4c5d6e7f8a9",
    "device_limit": 5,
    "speed_limit": 100,
    "next_reset_at": "2023-07-01 00:00:00",
    "plan": {
      "id": 1,
      "name": "高级套餐",
      "content": "每月100GB流量"
    },
    "subscribe_url": "https://example.com/subscribe?token=..."
  }
}
```

### 订单创建

#### POST `/api/v1/user/order/save`

- **目的**: 创建新订单

**请求参数**:
| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| plan_id | integer | 是 | 套餐ID |
| payment_method | string | 是 | 支付方式 |
| coupon_code | string | 否 | 优惠券代码 |

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| order_id | string | 订单ID |
| trade_no | string | 支付流水号 |
| payment_url | string | 支付链接 |
| amount | number | 支付金额 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "order_id": "ORD20230615001",
    "trade_no": "20230615123456789",
    "payment_url": "https://payment.example.com/pay?trade_no=20230615123456789",
    "amount": 9.99
  }
}
```

---

## 📱 客户端 API (客户端认证)

### 订阅配置

#### GET `/api/v1/client/subscribe`

- **目的**: 获取客户端订阅配置
- **返回**: VPN 客户端配置

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| version | string | 配置版本 |
| servers | array | 服务器列表 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "version": "20230615",
    "servers": [
      {
        "id": 1,
        "name": "香港节点",
        "address": "hk.example.com",
        "port": 443,
        "protocol": "vmess",
        "settings": {
          "uuid": "d4e5f6a7-b8c9-d0e1-f2a3-b4c5d6e7f8a9",
          "alterId": 0,
          "security": "auto"
        }
      }
    ]
  }
}
```

---

## 🖥️ 服务器 API (服务器认证)

### 服务器配置

#### GET `/api/v1/server/UniProxy/config`

- **目的**: 获取服务器通用配置
- **返回**: 服务器全局配置

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| server_id | integer | 服务器ID |
| server_name | string | 服务器名称 |
| server_type | string | 服务器类型 |
| rate | number | 流量倍率 |
| host | string | 主机地址 |
| port | integer | 服务端口 |
| security | string | 安全设置 |
| alpn | string | ALPN设置 |
| is_obfs | boolean | 是否开启混淆 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "server_id": 101,
    "server_name": "香港节点",
    "server_type": "v2ray",
    "rate": 1.0,
    "host": "hk.example.com",
    "port": 443,
    "security": "tls",
    "alpn": "h2,http/1.1",
    "is_obfs": false
  }
}
```

### 用户数据

#### GET `/api/v1/server/UniProxy/user`

- **目的**: 获取服务器上的用户数据
- **返回**: 用户列表及其配置

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| user_id | integer | 用户ID |
| uuid | string | 用户UUID |
| email | string | 用户邮箱 |
| transfer_enable | integer | 总流量 |
| u | integer | 已上传 |
| d | integer | 已下载 |
| expired_at | string | 套餐到期时间 |
| speed_limit | integer | 速度限制 |
| device_limit | integer | 设备限制 |

**示例返回**:
```json
{
  "status": "success",
  "data": [
    {
      "user_id": 123,
      "uuid": "d4e5f6a7-b8c9-d0e1-f2a3-b4c5d6e7f8a9",
      "email": "user@example.com",
      "transfer_enable": 107374182400,
      "u": 5368709120,
      "d": 16106127360,
      "expired_at": "2024-01-01 00:00:00",
      "speed_limit": 100,
      "device_limit": 5
    }
  ]
}
```

---

## 👨‍💼 管理员 API (管理员认证)

### 系统配置

#### GET `/api/v2/{admin_path}/config/fetch`

- **目的**: 获取完整的系统配置
- **返回**: 所有系统设置

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| system | object | 系统设置 |
| email | object | 邮件设置 |
| security | object | 安全设置 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "system": {
      "app_name": "Xboard VPN",
      "app_url": "https://xboard.example.com",
      "app_description": "专业的VPN服务平台"
    },
    "email": {
      "host": "smtp.example.com",
      "port": 587,
      "username": "support@example.com",
      "password": "********",
      "encryption": "tls"
    },
    "security": {
      "secure_path": "admin123",
      "recaptcha_site_key": "6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI",
      "recaptcha_secret_key": "6LeIxAcTAAAAAGG-vFI1TnRWxMZNFuojJ4WifJWe"
    }
  }
}
```

### 用户管理

#### GET `/api/v2/{admin_path}/user/fetch`

- **目的**: 获取用户列表（支持分页和过滤）
- **请求参数**: page, page_size, search
- **返回**: 分页的用户列表

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| data | array | 用户数据列表 |
| total | integer | 总用户数 |
| current_page | integer | 当前页码 |
| page_size | integer | 每页数量 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "data": [
      {
        "id": 123,
        "email": "user@example.com",
        "balance": 15.5,
        "commission_balance": 5.0,
        "plan_id": 1,
        "expired_at": "2024-01-01 00:00:00",
        "banned": 0
      }
    ],
    "total": 150,
    "current_page": 1,
    "page_size": 20
  }
}
```

### 订单管理

#### GET `/api/v2/{admin_path}/order/fetch`

- **目的**: 获取订单列表（支持分页和过滤）
- **请求参数**: page, page_size, status
- **返回**: 分页的订单列表

**返回数据结构**:
| 字段 | 类型 | 说明 |
|------|------|------|
| data | array | 订单数据列表 |
| total | integer | 总订单数 |
| current_page | integer | 当前页码 |
| page_size | integer | 每页数量 |

**示例返回**:
```json
{
  "status": "success",
  "data": {
    "data": [
      {
        "id": "ORD20230615001",
        "trade_no": "20230615123456789",
        "user_id": 123,
        "plan_id": 1,
        "amount": 9.99,
        "status": "paid",
        "created_at": "2023-06-15 10:30:00"
      }
    ],
    "total": 250,
    "current_page": 1,
    "page_size": 20
  }
}
```








