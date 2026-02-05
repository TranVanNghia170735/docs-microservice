## Vấn đề đặt ra

Trong hệ thống microservices, các dịch vụ thường xuyên phải gọi lẫn nhau. Ví dụ: `order-service` cần lấy thông tin người dùng từ `user-service`. Nhưng tại sao lại phải làm như vậy?

### Vì sao order-service cần thông tin từ user-service?

Giả sử bạn có đơn hàng với dữ liệu lưu trữ như sau:

```json
{
  "orderId": 1,
  "userId": 1001,
  "product": "Điện thoại",
  "price": 12000000
}
```

Trong bảng `orders` chỉ có `userId`, nhưng khi trả kết quả về cho client (ví dụ frontend), bạn lại muốn thấy cả thông tin người đặt hàng:

```json
{
  "orderId": 1,
  "product": "Điện thoại",
  "price": 12000000,
  "user": {
    "id": 1001,
    "name": "Nguyen Van A",
    "email": "a@example.com"
  }
}
```

➡ Tức là order-service phải gọi sang user-service để lấy dữ liệu user tương ứng.

Nếu bạn làm kiểu monolith, bạn có thể query bảng `users` trực tiếp. Nhưng trong microservices, mỗi service quản lý database riêng, nên phải gọi qua HTTP.

### Vấn đề khi không dùng OpenFeign

Nếu không dùng OpenFeign, bạn buộc phải dùng:

* `RestTemplate`
    
* Xử lý URL thủ công
    
* Tạo HttpEntity, HttpHeaders, ResponseEntity...
    
* Deserialize JSON thủ công
    

Việc này khiến code phức tạp, khó test, và không nhất quán giữa các service.

Spring Cloud cung cấp một thư viện rất tiện lợi: **OpenFeign** – giúp bạn gọi service khác như gọi một phương thức Java thông thường, không cần xử lý request/response thủ công.

---

## Mục tiêu

* Gọi từ `order-service` đến `user-service` thông qua Eureka.
    
* Không cần hardcode URL.
    
* Viết mã gọi service như gọi hàm.
    

---

## Các bước tích hợp OpenFeign vào order-service

### Bước 1: Thêm dependency vào `order-service`

Trong file `build.gradle`:

```plaintext
implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
```

Đừng quên BOM:

```plaintext
dependencyManagement {
  imports {
    mavenBom "org.springframework.cloud:spring-cloud-dependencies:2023.0.1"
  }
}
```

---

### Bước 2: Bật OpenFeign trong main class

Trong file [`OrderServiceApplication.java`](http://OrderServiceApplication.java):

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

Annotation `@EnableFeignClients` cho phép Spring quét các interface Feign và tự tạo các bean gọi service tương ứng.

---

### Bước 3: Tạo interface để gọi `user-service`

File [`UserClient.java`](http://UserClient.java)

```java
@FeignClient(name = "user-service")
public interface UserClient {

    @GetMapping("/api/users/{id}")
    UserDto getUserById(@PathVariable("id") Long id);
}
```

Bạn chỉ cần chỉ định `@FeignClient(name = "user-service")`, phần còn lại sẽ được Spring tự động làm:

* Tìm `user-service` trong Eureka
    
* Gửi HTTP request tới `/api/users/{id}`
    
* Parse JSON response thành `UserDto`
    

---

### Bước 4: Tạo DTO trung gian để nhận dữ liệu ( cả user-service và order-service)

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class UserDto {
    private Long id;
    private String name;
    private String email;
}
```

Lưu ý: `UserDto` không cần phải giống hệt entity `User`, chỉ cần có đủ dữ liệu cần dùng.

**Ở UserController thêm:**

```java

@GetMapping("/{id}")
public UserDto getUserById(@PathVariable Long id) {
    User user = userRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("User not found"));
    return new UserDto(user.getId(), user.getName(), user.getEmail());
}
```

---

### Bước 5: Gọi Feign Client trong controller

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderRepository orderRepository;
    private final UserClient userClient;

    @GetMapping("/{id}")
    public OrderResponse getOrderById(@PathVariable Long id) {
        Order order = orderRepository.findById(id).orElseThrow();

        // Gọi user-service bằng Feign
        UserDto user = userClient.getUserById(order.getUserId());

        return new OrderResponse(order.getId(), order.getProduct(), order.getPrice(), user);
    }
}
```

---

### Bước 6: Tạo class gộp kết quả trả về

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class OrderResponse {
    private Long orderId;
    private String product;
    private Double price;
    private UserDto user;
}
```

---

## Kiểm tra hoạt động thực tế

[http://localhost:8080/api/users](http://localhost:8080/api/users)

[http://localhost:8080/api/users/1](http://localhost:8080/api/users/1)

Trước tiên, bạn cần chạy đủ 3 service:

1. `discovery-server`
    
2. `user-service`
    
3. `order-service`
    

Sau đó thử request:

```bash
curl http://localhost:8080/api/orders/1
```

Nếu thành công, bạn sẽ thấy:

* `order-service` lấy đơn hàng từ DB nội bộ
    
* Sau đó gọi sang `user-service` để lấy thông tin người dùng tương ứng
    
* Kết quả được gộp và trả về
    

---

## Kết luận

* OpenFeign là cách viết mã gọi REST API cực kỳ gọn gàng, dễ hiểu.
    
* Không cần viết RestTemplate hay WebClient thủ công.
    
* Spring sẽ tự quản lý việc đăng ký client, gọi mạng, parse kết quả.
    
* Kết hợp với Eureka, bạn không cần quan tâm IP/port service đích.
    
* Đây là cách gọi service → service phổ biến trong hệ thống microservices hiện đại.
    

---

**Note:** Bạn có thể thêm `@RequestHeader`, `@PostMapping`, `@RequestBody` vào interface Feign để xử lý các loại request phức tạp hơn.