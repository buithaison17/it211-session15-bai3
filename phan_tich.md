# Phần 1 - Phân tích logic

## Tại sao khi truy cập `/products` vẫn xem được danh sách sản phẩm mà không cần đăng nhập?

Nguyên nhân là ứng dụng Spring Boot hiện tại chưa tích hợp Spring Security. Trong project không có dependency:

```xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Do đó, ứng dụng không có bất kỳ cơ chế xác thực (Authentication) hoặc phân quyền (Authorization) nào được áp dụng.

## Phân tích nguyên nhân gốc rễ

Hiện tại endpoint `/products` được khai báo như sau:

```java

@GetMapping("/products")
public List<String> getAllProducts() {
    return Arrays.asList(
            "Laptop Thinkpad",
            "Mouse Logitech",
            "Keyboard Akko"
    );
}
```

Khi client gửi request:

```http
GET /products
```

Spring MVC sẽ chuyển request trực tiếp đến phương thức `getAllProducts()` trong `ProductController`.

Vì không có Spring Security nên:

- Không có Security Filter Chain được tạo.
- Không có bước kiểm tra đăng nhập.
- Không có bước xác thực người dùng.
- Không có bước kiểm tra quyền truy cập.
- Controller được thực thi ngay lập tức.

Kết quả là server trả về danh sách sản phẩm cho mọi người dùng, kể cả người chưa đăng nhập.

## Luồng xử lý hiện tại

```text
Client Request
       |
       v
DispatcherServlet
       |
       v
ProductController
       |
       v
Response
```

Request không đi qua bất kỳ lớp bảo mật nào trước khi tới Controller.

## Rủi ro bảo mật

Việc không có cơ chế xác thực dẫn đến nhiều nguy cơ:

- Bất kỳ ai biết URL đều có thể truy cập dữ liệu.
- Dữ liệu sản phẩm nội bộ có thể bị lộ.
- Không thể kiểm soát người dùng nào được phép xem thông tin.
- Dễ bị khai thác bởi các công cụ quét API tự động.

## Kết luận

Nguyên nhân gốc rễ là ứng dụng chưa tích hợp Spring Security nên không tồn tại cơ chế Authentication và Authorization.
Mọi request đến `/products` được xử lý trực tiếp bởi `ProductController`, dẫn đến việc bất kỳ người dùng nào cũng có thể
xem danh sách sản phẩm mà không cần đăng nhập.