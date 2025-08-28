# 🚀 BeeStay

Đây là README để hướng dẫn cài đặt và chạy dự án trên máy cục bộ.

## 🔧 Hướng Dẫn Cài Đặt

### Yêu Cầu Chung

- [JDK (Java Development Kit)](https://www.oracle.com/java/technologies/downloads/) (phiên bản 21)
- [Node.js](https://nodejs.org/) (phiên bản >= 22.x) và Yarn
- [Git](https://git-scm.com/)

**Lưu ý**: Dự án này sử dụng Maven Wrapper, bạn không cần cài đặt Apache Maven riêng.

---

### 1. Tải Dự Án Về Máy
```bash
git clone [https://github.com/PQThinh-052005/BeeStay.git](https://github.com/PQThinh-052005/BeeStay.git)
cd BeeStay
```

---

### 📥 Cài Đặt Backend (Java)

1.  **Đi đến thư mục backend:**
    ```bash
    cd backend-java # Thay bằng tên thư mục backend thực tế của bạn
    ```

2.  **Cấu hình file môi trường:**
    -   Trong thư mục `src/main/resources`, hãy tạo một bản sao của file `application.yml.example` (nếu có) và đổi tên thành `application.yml`.
    -   Mở file `application.yml` và điền các thông tin bắt buộc sau:
    ```yaml
    # Ví dụ các trường cần điền trong application.yml
    spring:
      datasource:
        url: # Ví dụ: jdbc:sqlserver://localhost:1433;databaseName=BeeStayDB;encrypt=true;trustServerCertificate=true
        username: # Tên đăng nhập DB
        password: # Mật khẩu DB

      data:
        redis:
          host: # Địa chỉ host Redis
          port: # Cổng Redis

      mail:
        username: # Email của bạn
        password: # Mật khẩu ứng dụng email

    security:
      authentication:
        jwt:
          base64-secret: # Chuỗi bí mật tự tạo
          token-validity-in-seconds: 86400 # Thời gian token hết hạn

    cloudinary:
      cloud-name: # Tên cloud của Cloudinary
      api-key: # API key
      api-secret: # API secret

    PAYOS_CLIENT_ID: # Client ID của PayOS
    PAYOS_API_KEY: # API key của PayOS
    PAYOS_CHECKSUM_KEY: # Checksum key của PayOS
    ```

4.  **Build dự án:**
    -   Trên Windows: `mvnw.cmd clean install`

5.  **Chạy server backend:**
    -   Trên Windows: `mvnw.cmd spring-boot:run`

    Server sẽ khởi động tại `http://localhost:8080`.

---

### 🖥️ Cài Đặt Frontend (Vue.js)

1.  **Mở terminal mới**, đi đến thư mục frontend:
    ```bash
    cd frontend-vue # Thay bằng tên thư mục frontend thực tế của bạn
    ```

2.  **Cài đặt các gói phụ thuộc:**
    ```bash
    yarn install
    ```

3.  **Cấu hình file môi trường:**
    -   Tạo một file mới tên là `.env` trong thư mục gốc của frontend.
    -   Thêm các dòng sau và thay đổi giá trị cho phù hợp:
    ```
    # Địa chỉ API của backend
    VITE_API_BASE_URL=http://localhost:8080/api
    VITE_API_BASE_URL_NOAPI=http://localhost:8080

    # URL cơ sở cho hình ảnh từ Cloudinary
    VITE_CLOUDINARY_IMG_URL=[https://res.cloudinary.com/your-cloud-name/image/upload/](https://res.cloudinary.com/your-cloud-name/image/upload/)
    ```

4.  **Chạy ứng dụng frontend:**
    ```bash
    yarn dev
    ```
    Ứng dụng sẽ có thể truy cập tại `http://localhost:5173`.
