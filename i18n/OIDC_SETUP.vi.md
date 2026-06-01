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

---

## Phụ lục: Cách lấy thông tin OIDC từ Google (Miễn phí)

Nếu bạn muốn sử dụng tài khoản Google để đăng nhập vào 9Router, hãy làm theo các bước sau để lấy Issuer URL, Client ID và Client Secret.

### 1. Tạo dự án và cấu hình Google Cloud Console

1. Truy cập vào [Google Cloud Console](https://console.cloud.google.com/).
2. Đăng nhập bằng tài khoản Google của bạn.
3. Ở góc trên bên trái, nhấp vào danh sách thả xuống chọn dự án và nhấp vào **New Project (Dự án mới)**. Đặt tên cho dự án (ví dụ: `9router-auth`) và nhấp vào **Create (Tạo)**.
4. Sau khi dự án được tạo, hãy chọn dự án đó để bắt đầu cấu hình.

### 2. Cấu hình Màn hình đồng ý OAuth (OAuth consent screen)

Trước khi tạo thông tin xác thực, bạn cần thiết lập màn hình đồng ý:
1. Trong menu điều hướng bên trái, chọn **APIs & Services (API và Dịch vụ)** > **OAuth consent screen (Màn hình đồng ý OAuth)**.
2. Chọn **User Type (Loại người dùng)** là **External (Bên ngoài)** (hoặc Internal nếu bạn dùng Google Workspace cho doanh nghiệp). Nhấp vào **Create (Tạo)**.
3. Điền các thông tin bắt buộc:
   * **App name (Tên ứng dụng):** `9Router Dashboard`
   * **User support email (Email hỗ trợ người dùng):** Chọn email của bạn.
   * Cuộn xuống dưới cùng và nhập email của bạn vào phần **Developer contact information (Thông tin liên hệ của nhà phát triển)**.
4. Nhấp vào **Save and Continue (Lưu và tiếp tục)**.
5. Trong bước **Scopes (Phạm vi)**, bạn không cần thêm gì đặc biệt. Nhấp vào **Save and Continue**.
6. Trong bước **Test users (Người dùng thử nghiệm)** (chỉ hiện ra nếu bạn chọn loại External), hãy **Add users (Thêm người dùng)** và nhập các email Google mà bạn muốn cho phép đăng nhập vào dashboard. Sau đó nhấp **Save and Continue**.

### 3. Tạo Client ID và Client Secret

1. Vẫn trong menu điều hướng, chọn **Credentials (Thông tin xác thực)**.
2. Nhấp vào nút **+ CREATE CREDENTIALS (+ TẠO THÔNG TIN XÁC THỰC)** ở trên cùng và chọn **OAuth client ID (ID ứng dụng khách OAuth)**.
3. Ở mục **Application type (Loại ứng dụng)**, chọn **Web application (Ứng dụng web)**.
4. Đặt tên (ví dụ: `9Router Web Client`).
5. Ở phần **Authorized redirect URIs (URI chuyển hướng được ủy quyền)**, nhấp vào **ADD URI (THÊM URI)**.
   * Dán **Redirect URI** từ giao diện cài đặt của 9Router vào đây. (Ví dụ: `http://localhost:20128/api/auth/oidc/callback` hoặc `http://<IP_CỦA_BẠN>:20128/api/auth/oidc/callback`).
6. Nhấp vào **Create (Tạo)**.
7. Một bảng pop-up sẽ hiện ra chứa **Client ID** và **Client secret**. Hãy copy và dán chúng vào mục tương ứng trong cài đặt 9Router.

### 4. Điền thông tin vào 9Router

Quay lại bảng điều khiển cài đặt 9Router và điền:
* **Issuer URL:** `https://accounts.google.com`
* **Client ID:** *(Dán mã vừa lấy ở trên)*
* **Client Secret:** *(Dán mã vừa lấy ở trên)*
* **Scopes:** `openid profile email` (giữ nguyên)
* **Login Button Label:** `Sign in with Google` (hoặc tên tùy thích)

Sau đó nhấn **Test connection** và **Save auth mode**!
