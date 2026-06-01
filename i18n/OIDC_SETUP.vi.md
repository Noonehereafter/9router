# Hướng dẫn thiết lập đăng nhập bằng OIDC cho 9Router

Tính năng đăng nhập bằng OIDC (OpenID Connect) cho phép bạn sử dụng các nhà cung cấp định danh (như Authentik, Keycloak, Auth0, Google, v.v.) để đăng nhập vào bảng điều khiển (dashboard) thay vì sử dụng mật khẩu mặc định.

Lưu ý: Đăng nhập bằng OIDC chỉ áp dụng cho quyền truy cập vào bảng điều khiển (dashboard). Truy cập vào các API mô hình AI vẫn yêu cầu sử dụng API key.

## Các bước thiết lập

Trong giao diện Settings (Cài đặt) của 9Router, hãy làm theo các bước sau:

### 1. Chọn Chế độ xác thực (Auth Mode)

Bạn có 3 lựa chọn cho chế độ đăng nhập:
*   **Password only (Chỉ dùng mật khẩu):** Giữ nguyên cách đăng nhập bằng mật khẩu truyền thống. Tắt OIDC.
*   **OIDC only (Chỉ dùng OIDC):** Bắt buộc sử dụng OIDC để truy cập dashboard. (Lưu ý: Đảm bảo bạn đã cấu hình đúng OIDC trước khi chọn tùy chọn này để tránh bị khóa ngoài).
*   **Both (Cả hai):** Cho phép người dùng chọn đăng nhập bằng mật khẩu hoặc OIDC. Đây là lựa chọn an toàn nhất khi mới bắt đầu thiết lập.

### 2. Cấu hình thông tin nhà cung cấp OIDC

Bạn cần lấy các thông tin này từ nhà cung cấp OIDC (IdP) của bạn và điền vào form:

*   **Issuer URL (URL của nhà cung cấp):** Đường dẫn gốc (base URL) của nhà cung cấp OIDC.
    *   *Ví dụ:* `https://auth.example.com/application/o/9router/`
    *   *Lưu ý:* 9Router sẽ tự động lấy cấu hình từ `<Issuer URL>/.well-known/openid-configuration`. Đảm bảo URL này là chính xác.
*   **Client ID:** ID ứng dụng được cấp bởi nhà cung cấp OIDC của bạn.
    *   *Ví dụ:* `9router-dashboard`
*   **Client Secret:** Khóa bí mật (secret key) của ứng dụng được cấp cùng với Client ID.
    *   *Lưu ý:* Khi lưu xong, trường này sẽ bị ẩn. Nếu muốn giữ nguyên secret cũ, hãy để trống trường này.
*   **Scopes (Phạm vi truy cập):** Các thông tin mà 9Router yêu cầu từ nhà cung cấp OIDC.
    *   *Mặc định:* `openid profile email` (Nên giữ nguyên trừ khi nhà cung cấp của bạn yêu cầu khác).
*   **Login Button Label (Nhãn nút đăng nhập):** Chữ sẽ hiển thị trên nút đăng nhập ngoài màn hình chính.
    *   *Mặc định:* `Sign in with OIDC` (Bạn có thể đổi thành "Đăng nhập với Google", "Đăng nhập nội bộ", v.v.)
*   **Redirect URI (URI chuyển hướng):** Đây là URL mà nhà cung cấp OIDC sẽ trả người dùng về sau khi xác thực thành công.
    *   Bạn **phải copy chính xác URL này** và dán vào cấu hình "Allowed Callback URLs" (hoặc Redirect URIs) trên bảng điều khiển của nhà cung cấp OIDC.
    *   *Ví dụ:* `http://140.245.35.29:20128/api/auth/oidc/callback`

### 3. Lưu và Kiểm tra

1.  Nhấn nút **Test connection (Kiểm tra kết nối)** để 9Router thử giao tiếp với nhà cung cấp OIDC. Quá trình này sẽ xác minh Issuer URL và Client ID/Secret.
2.  Sau khi kiểm tra thành công, nhấn **Save auth mode (Lưu chế độ xác thực)** để áp dụng thay đổi.
3.  Đăng xuất và thử đăng nhập lại bằng nút OIDC mới xuất hiện.
