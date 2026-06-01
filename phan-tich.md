# Phân tích dự án IT211_Session15_Bai02

## Tổng quan
- **Framework**: Spring Boot 4.0.6 với Java 17
- **Mục đích**: Ứng dụng web REST API có bảo mật Spring Security

## Cấu trúc thư mục
```
src/
├── main/
│   ├── java/com/example/it211_session15_bai02/
│   │   ├── It211Session15Bai02Application.java    -- Entry point
│   │   └── config/
│   │       └── SecurityConfig.java                -- Cấu hình bảo mật
│   └── resources/
│       └── application.properties                 -- Cấu hình ứng dụng
└── test/
    └── java/com/example/it211_session15_bai02/
        └── It211Session15Bai02ApplicationTests.java
```

## Phân tích SecurityConfig (`src/main/java/.../config/SecurityConfig.java`)

### 1. CSRF Protection
- Dùng `CookieCsrfTokenRepository.withHttpOnlyFalse()` — lưu CSRF token trong cookie, cho phép JavaScript đọc được (HttpOnly=false).
- Bỏ qua CSRF cho đường dẫn `/api/auth/**` (đăng ký/đăng nhập không cần CSRF token).

### 2. Session Management
- `SessionCreationPolicy.STATELESS` — không tạo session phía server (phù hợp với REST API, client tự quản lý token).

### 3. Authorization
- `/api/auth/register`, `/api/auth/login` — cho phép truy cập không cần xác thực.
- `/api/**` — yêu cầu xác thực.
- Các request còn lại — cho phép tất cả.

### 4. Authentication
- Tắt form login và HTTP Basic — ứng dụng dùng cơ chế xác thực riêng (JWT token hoặc tương tự).

## Ghi chú
- Chưa có filter JWT, controller, service, repository — đây là cấu trúc khởi tạo ban đầu.
- Phần xác thực thực tế cần được bổ sung (JWT filter, UserDetailsService, v.v.).
