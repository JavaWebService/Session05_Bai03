# Bài tập 3: Code REST API với Spring Data JPA - GET & POST

## 1. Mục tiêu

Xây dựng REST API quản lý sản phẩm `Product` với database H2 in-memory, sử dụng Spring Boot, Spring Web, Spring Data JPA và Validation.

API hoàn thành các chức năng:

- Lấy danh sách sản phẩm.
- Lấy chi tiết sản phẩm theo id.
- Thêm sản phẩm mới.
- Kiểm tra dữ liệu đầu vào khi thêm sản phẩm.
- Trả về `404 Not Found` khi id không tồn tại.
- Trả về `400 Bad Request` khi dữ liệu POST không hợp lệ.

---

## 2. Công nghệ sử dụng

- Java 17
- Spring Boot 3.3.5
- Spring Web
- Spring Data JPA
- H2 Database
- Jakarta Validation
- Maven

---

## 3. Cấu trúc project

```text
product-api
├── pom.xml
├── README.md
└── src
    └── main
        ├── java
        │   └── com
        │       └── example
        │           └── productapi
        │               ├── ProductApiApplication.java
        │               ├── controller
        │               │   └── ProductController.java
        │               ├── entity
        │               │   └── Product.java
        │               ├── exception
        │               │   ├── ErrorResponse.java
        │               │   └── GlobalExceptionHandler.java
        │               ├── repository
        │               │   └── ProductRepository.java
        │               └── service
        │                   └── ProductService.java
        └── resources
            └── application.properties
```

---

## 4. Entity Product

Product gồm các thuộc tính:

| Thuộc tính | Kiểu dữ liệu | Ghi chú |
|---|---|---|
| id | Long | Tự tăng bằng `@GeneratedValue` |
| name | String | Không được để trống |
| price | Double | Phải lớn hơn 0 |

---

## 5. Cách chạy project

Mở terminal trong thư mục project và chạy:

```bash
mvn spring-boot:run
```

Sau khi chạy thành công, ứng dụng hoạt động tại:

```text
http://localhost:8080
```

H2 Console:

```text
http://localhost:8080/h2-console
```

Thông tin đăng nhập H2:

```text
JDBC URL: jdbc:h2:mem:productdb
User Name: sa
Password: để trống
```

---

## 6. Danh sách API

### 6.1. Lấy danh sách sản phẩm

**Method:** `GET`

**URL:**

```text
http://localhost:8080/products
```

**Kết quả ban đầu:**

```json
[]
```

**Status:** `200 OK`

---

### 6.2. Thêm sản phẩm mới

**Method:** `POST`

**URL:**

```text
http://localhost:8080/products
```

**Headers:**

```text
Content-Type: application/json
```

**Body hợp lệ:**

```json
{
  "name": "Laptop Dell",
  "price": 15000000
}
```

**Kết quả:**

```json
{
  "id": 1,
  "name": "Laptop Dell",
  "price": 15000000.0
}
```

**Status:** `201 Created`

---

### 6.3. Lấy chi tiết sản phẩm theo id

**Method:** `GET`

**URL:**

```text
http://localhost:8080/products/1
```

**Kết quả:**

```json
{
  "id": 1,
  "name": "Laptop Dell",
  "price": 15000000.0
}
```

**Status:** `200 OK`

---

### 6.4. Lấy sản phẩm với id không tồn tại

**Method:** `GET`

**URL:**

```text
http://localhost:8080/products/999
```

**Status:** `404 Not Found`

---

## 7. Kiểm tra validate bằng Postman

### Trường hợp name rỗng

**POST** `http://localhost:8080/products`

```json
{
  "name": "",
  "price": 10000
}
```

**Status:** `400 Bad Request`

Ví dụ response:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Dữ liệu gửi lên không hợp lệ",
  "path": "/products",
  "validationErrors": {
    "name": "Tên sản phẩm không được để trống"
  }
}
```

---

### Trường hợp price bằng 0 hoặc âm

**POST** `http://localhost:8080/products`

```json
{
  "name": "Chuột máy tính",
  "price": 0
}
```

**Status:** `400 Bad Request`

Ví dụ response:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Dữ liệu gửi lên không hợp lệ",
  "path": "/products",
  "validationErrors": {
    "price": "Giá sản phẩm phải lớn hơn 0"
  }
}
```

---

## 8. Checklist đúng yêu cầu đề bài

- [x] Tạo Spring Boot project với Spring Web.
- [x] Sử dụng Spring Data JPA.
- [x] Sử dụng H2 Database.
- [x] Có entity `Product` gồm `id`, `name`, `price`.
- [x] Có `ProductRepository extends JpaRepository<Product, Long>`.
- [x] Có `ProductService`.
- [x] Có `ProductController`.
- [x] `GET /products` trả về danh sách sản phẩm, status `200 OK`.
- [x] `GET /products/{id}` trả về sản phẩm nếu tồn tại, status `200 OK`.
- [x] `GET /products/{id}` trả về `404 Not Found` nếu không tồn tại.
- [x] `POST /products` thêm sản phẩm mới, status `201 Created`.
- [x] Validate `name` không được rỗng.
- [x] Validate `price > 0`.
- [x] Dữ liệu sai trả về `400 Bad Request`.
