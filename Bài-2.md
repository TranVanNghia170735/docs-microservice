## Video: [https://youtu.be/1\_xxnED2boQ](https://youtu.be/1_xxnED2boQ)

Chúng ta sẽ tạo tiếp **microservice thứ hai:** `order-service`. Việc này giúp bạn hiểu thêm cách các service hoạt động độc lập nhưng có thể tương tác sau này qua API Gateway.

---

## Mục tiêu:

Tạo `order-service` với REST API để:

* Tạo đơn hàng
    
* Lấy danh sách đơn hàng
    

---

## Entity Order gồm:

* `id`: mã đơn
    
* `userId`: ID của người đặt (foreign key logic)
    
* `product`: tên sản phẩm
    
* `price`: giá sản phẩm
    

---

## Các bước

### 1\. Tạo project Spring Boot mới

#### Trên IntelliJ:

* File → New → Project → Spring Initializr
    
* **Group**: `com.example`
    
* **Artifact**: `order-service`
    
* Dependencies:
    
    * Spring Web
        
    * Spring Data JPA
        
    * H2 Database
        
    * Lombok  
        → Finish
        

---

### 2\. Tạo file entity [`Order.java`](http://Order.java)

```java
// src/main/java/com/example/orderservice/model/Order.java
package com.example.orderservice.model;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "orders")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long userId;
    private String product;
    private Double price;
}
```

---

### 3\. Repository [`OrderRepository.java`](http://OrderRepository.java)

```java
// src/main/java/com/example/orderservice/repository/OrderRepository.java
package com.example.orderservice.repository;

import com.example.orderservice.model.Order;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
```

---

### 4\. Controller [`OrderController.java`](http://OrderController.java)

```java
// src/main/java/com/example/orderservice/controller/OrderController.java
package com.example.orderservice.controller;

import com.example.orderservice.model.Order;
import com.example.orderservice.repository.OrderRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderRepository orderRepository;

    @PostMapping
    public Order createOrder(@RequestBody Order order) {
        return orderRepository.save(order);
    }

    @GetMapping
    public List<Order> getAllOrders() {
        return orderRepository.findAll();
    }
}
```

---

### 5\. Cấu hình `application.yml`

```yaml
# src/main/resources/application.yml
server:
  port: 8082

spring:
  datasource:
    url: jdbc:h2:mem:orderdb
    driverClassName: org.h2.Driver
    username: sa
    password:
  h2:
    console:
      enabled: true
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

---

### 6\. Test API

**POST /api/orders**

```json
{
  "userId": 1,
  "product": "Laptop Dell",
  "price": 24000.0
}
```

**GET /api/orders**  
➡️ Trả về danh sách đơn hàng

---

Done! Bạn đã có 2 microservice chạy độc lập:

* `user-service` chạy cổng `8081`
    
* `order-service` chạy cổng `8082`
    

---

# API Gateway

## Tại sao tạo **nhiều project riêng biệt**, không chung 1 project?

### Microservices là:

> Kiến trúc phần mềm trong đó mỗi **chức năng (service)** được tách thành **một ứng dụng độc lập**, chạy riêng, build riêng, deploy riêng.

---

### Ví dụ:

| Service | Trách nhiệm riêng | Cổng |
| --- | --- | --- |
| `user-service` | Quản lý người dùng | 8081 |
| `order-service` | Quản lý đơn hàng | 8082 |
| `api-gateway` | Làm "người gác cổng", route API | 8080 |

---

### Nếu bạn dồn hết vào 1 project:

* Không đúng **microservice**, mà là **monolith** (kiến trúc nguyên khối)
    
* Không thể **mở rộng riêng từng phần**
    
* Không thể **triển khai độc lập** từng service
    
* Không thể áp dụng **cân bằng tải**, **scale theo nhu cầu**
    

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1751028526634/2c6d11ef-3795-43df-b17d-114921138262.png align="center")

---

## Vậy tạo `API Gateway` để làm gì?

### Vấn đề:

Giờ bạn có:

* `/api/users` chạy ở [`localhost:8081`](http://localhost:8081)
    
* `/api/orders` chạy ở [`localhost:8082`](http://localhost:8082)
    

→ **Client (frontend, mobile, v.v.)** phải biết từng cổng → **rất tệ**

---

### Giải pháp: `API Gateway` (Spring Cloud Gateway)

#### Nó sẽ làm:

* Nhận tất cả request từ client tại **1 chỗ duy nhất**: [`localhost:8080`](http://localhost:8080)
    
* Tự route request nội bộ đến đúng service
    

### Ví dụ khi dùng API Gateway:

| Gửi tới client (bên ngoài) | Gateway sẽ route đến nội bộ |
| --- | --- |
| `GET /api/users` | Chuyển đến `user-service` tại port 8081 |
| `POST /api/orders` | Chuyển đến `order-service` tại port 8082 |

---

### Lợi ích của Gateway:

* **Ẩn toàn bộ hệ thống nội bộ** khỏi client
    
* **Thêm auth, logging, rate limit, trace** tại 1 điểm duy nhất
    
* Tích hợp dễ dàng **service discovery, load balancer**
    

---

## Tổng kết

| Bạn đang làm gì | Tại sao |
| --- | --- |
| 1 project riêng mỗi service | Tách biệt chức năng, đúng microservice |
| Có `API Gateway` | Route tập trung, đơn giản hóa API client |
| Dùng cổng khác nhau | Vì mỗi service là 1 app chạy độc lập |

---

👌 Ok, tiếp theo mình sẽ hướng dẫn bạn tạo **API Gateway** dùng Spring Cloud Gateway để **route từ** `/users` và `/orders` tới các service tương ứng.

---

## Mục tiêu

Tạo microservice mới: `api-gateway`, chạy cổng `8080`, dùng để:

* Nhận request HTTP tại `/api/users` → forward sang `user-service` (port 8081)
    
* Nhận request HTTP tại `/api/orders` → forward sang `order-service` (port 8082)
    

---

## Các bước tạo API Gateway:

---

### 1\. Tạo project Spring Boot mới trong IntelliJ

* File → New → Project → Spring Initializr
    
* **Group**: `com.example`
    
* **Artifact**: `api-gateway`
    
* Dependencies:
    
    * Spring Cloud Gateway
        
    * Spring Boot Actuator
        
    * (Không cần Web hay JPA)
        
* Finish
    

---

### 2\. Cấu hình `application.yml`

```yaml
# src/main/resources/application.yml
server:
  port: 8080

spring:
  application:
    name: api-gateway

  cloud:
    gateway:
      routes:
        - id: user-service
          uri: http://localhost:8081
          predicates:
            - Path=/api/users/**

        - id: order-service
          uri: http://localhost:8082
          predicates:
            - Path=/api/orders/**
```

---

### Add Spring Cloud Gateway

## 1\. Cập nhật `dependencies`:

Thêm dòng này vào `dependencies { ... }`:

```plaintext
implementation 'org.springframework.cloud:spring-cloud-starter-gateway'
```

---

## 2\. Thêm `Spring Cloud BOM` vào `dependencyManagement`:

Thêm **sau** `repositories { ... }`:

```plaintext
dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:2023.0.1"
    }
}
```

---

## `build.gradle` hoàn chỉnh:

```plaintext
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.3'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:2023.0.1"
    }
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.cloud:spring-cloud-starter-gateway'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

---

### 3\. Run API Gateway

* Run [`ApiGatewayApplication.java`](http://ApiGatewayApplication.java)
    
* Đảm bảo `user-service` và `order-service` cũng đang chạy
    

---

## Test Routing:

### 1\. Gửi POST tạo user:

```http
POST http://localhost:8080/api/users
Content-Type: application/json

{
  "name": "Nguyen Van A",
  "email": "a@example.com"
}
```

### 2\. Gửi GET đơn hàng:

```http
GET http://localhost:8080/api/orders
```

➡️ Gateway sẽ route các request đến đúng service nội bộ

---

## Ometeto. Bạn đã hoàn thành kiến trúc microservices cơ bản!

```plaintext
Browser / Frontend
    ↓
[API Gateway - 8080]
   ↙             ↘
[User Service]  [Order Service]
(8081)          (8082)
```

---