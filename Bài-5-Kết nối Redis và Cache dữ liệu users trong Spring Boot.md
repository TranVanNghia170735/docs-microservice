Video: [https://youtu.be/bDQ86I5Z\_pY](https://youtu.be/bDQ86I5Z_pY)

## Redis là gì?

> **Redis** là một hệ thống lưu trữ dữ liệu **dạng key-value**, chạy **trong RAM**, cực kỳ nhanh.

Bạn có thể hình dung Redis giống như:

* Một **bảng HashMap** chạy trên server
    
* Nơi bạn có thể: **set**, **get**, **delete** dữ liệu cực nhanh
    
* Dùng chủ yếu để **cache**, **lưu tạm**, **giảm tải DB**
    

## Redis dùng để làm gì trong microservices?

### **1\. Cache dữ liệu để tăng tốc**

* Ví dụ `user-service` có API `/api/users`
    
* Mỗi lần gọi bạn đều truy vấn DB → chậm
    
* Giờ bạn cache kết quả đó vào Redis, lần sau chỉ cần `GET` từ Redis → nhanh hơn gấp nhiều lần
    

### **2\. Giảm tải cho service khác**

* Nếu `order-service` gọi `user-service` để lấy user
    
* Bạn có thể cache dữ liệu `user` trong Redis ở `order-service`
    
* Không cần gọi Feign liên tục
    

### **3\. Giữ phiên đăng nhập (session)**

* Redis có thể lưu thông tin user đã đăng nhập, access token v.v. (giống như Spring Session)
    

---

## Ưu điểm của Redis

* Chạy cực nhanh vì dùng RAM
    
* Cú pháp đơn giản
    
* Dễ tích hợp vào Spring Boot
    
* Có thể dùng cho cache, pub/sub, queue...
    

Redis là **1 phần không thể thiếu** trong hệ thống microservices lớn:

* Không thay thế DB chính, chỉ dùng như **bộ nhớ đệm**
    
* Dùng đúng chỗ → hệ thống **nhẹ hơn, nhanh hơn, scale dễ hơn**
    

---

## 🐳 Cài Redis bằng Docker (cho local dev)

### Bước 1: Đảm bảo bạn đã cài Docker Desktop

* [Tải Docker Desktop](https://www.docker.com/products/docker-desktop/) (nếu chưa cài)
    
* Sau khi cài xong, mở terminal/cmd/powershell gõ:
    
    ```bash
    docker --version
    ```
    
    Để kiểm tra xem Docker đã hoạt động.
    

---

### Bước 2: Chạy Redis container

```bash
docker run --name redis-dev -p 6379:6379 -d redis
```

Giải thích:

| Tham số | Ý nghĩa |
| --- | --- |
| `--name redis-dev` | Đặt tên container là redis-dev |
| `-p 6379:6379` | Mở cổng 6379 (mặc định của Redis) |
| `-d redis` | Chạy image Redis chính thức ở chế độ nền |

---

### Bước 3: Kiểm tra Redis đã chạy chưa

```bash
docker ps
```

Bạn sẽ thấy dòng như:

```java
CONTAINER ID   IMAGE   COMMAND   ...   PORTS
xxxxxxx         redis   ...     0.0.0.0:6379->6379/tcp
```

---

### Bước 4: Kiểm tra kết nối Redis

Bạn có thể kiểm tra kết nối bằng:

```bash
docker exec -it redis-dev redis-cli
```

Sau đó gõ:

```java
ping
```

→ Redis sẽ trả về: `PONG`

---

### Stop và xóa container (nếu cần)

```bash
# Dừng container
docker stop redis-dev

# Xóa container
docker rm redis-dev
```

---

## Mục tiêu:

* Spring Boot kết nối Redis local (qua [`localhost:6379`](http://localhost:6379))
    
* Cache dữ liệu `GET /api/users`
    
* Demo lưu và lấy data bằng Redis tự động
    

## Bước 1: Thêm dependency vào `build.gradle`

```java
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
implementation 'org.springframework.boot:spring-boot-starter-cache'
```

---

## Bước 2: Cấu hình Redis trong `application.yml`

```yaml

  cache:
    type: redis

  data:
    redis:
      host: localhost
      port: 6379
```

> Spring Boot sẽ tự auto-config nếu bạn dùng Spring Cache với Redis

---

## Bước 3: Bật cache trong project

Trong class [`UserServiceApplication.java`](http://UserServiceApplication.java):

```java
@SpringBootApplication
@EnableCaching
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
```

---

## Bước 4: Cache trong Controller/Service

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;

    @Cacheable("allUsers")
    public List<User> getAllUsers() {
        System.out.println("⏳ Querying DB...");
        return userRepository.findAll();
    }
}
```

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    @GetMapping
    public List<User> getUsers() {
        return userService.getAllUsers();
    }

    @PostMapping
    @CacheEvict(value = "allUsers", allEntries = true)
    public User createUser(@RequestBody User user) {
        return userRepository.save(user);
    }
}
```

---

## Implements Serializable:

### 1\. Sửa class `User`:

```java

package com.example.userservice.model;

import jakarta.persistence.*;
import lombok.*;

import java.io.Serializable;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User implements Serializable {  // Bắt buộc
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
}
```

## Kết quả khi test

1. Gọi lần đầu: `GET` [`http://localhost:8081/api/users`  
    →](http://localhost:8081/api/users%EF%BF%BC%E2%86%92) In ra: `⏳ Querying DB...`
    
2. Gọi lại lần 2:  
    → Không in gì → dữ liệu được lấy từ Redis
    

## **Luồng hoạt động:**

1. **GET /api/users** lần đầu → Query DB → Cache kết quả
    
2. **GET /api/users** lần 2,3,4... → Lấy từ cache (nhanh)
    
3. **POST /api/users** (tạo user) → Xóa cache
    
4. **GET /api/users** lần tiếp → Query DB lại → Cache kết quả mới
    

---

# Test data trong redis cache

## Redis đang cache cái gì?

Redis lưu theo key: `allUsers`  
Bạn có thể dùng Redis CLI để xem:

```java
docker exec -it redis-dev redis-cli
keys *
```

---

# Nâng cao: Dùng JSON Redis serializer

## Nếu bạn muốn Redis lưu và **hiển thị dữ liệu dưới dạng JSON dễ đọc**, thì làm như sau:

---

## Cách chuyển sang JSON (dễ debug, dễ đọc)

### Bước 1: Tạo file [`RedisConfig.java`](http://RedisConfig.java)

```java

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.serializer.*;

@Configuration
@EnableCaching
public class RedisConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        return RedisCacheConfiguration.defaultCacheConfig()
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()
                )
            );
    }
}
```

---

### Bước 2: Khởi động lại `user-service`

### Bước 3: Xoá cache cũ (nếu muốn)

Trong Redis CLI:

```bash
FLUSHALL
```

---

### Bước 4: Gọi lại `GET /api/users`

Redis sẽ tạo lại key `allUsers::SimpleKey []`  
→ và bạn có thể:

```bash
GET "allUsers::SimpleKey []"
```

→ Kết quả sẽ là JSON:

Note: Nếu bạn thấy SimpleKey khó gõ và mất thời gian thì chúng ta có thể set key như thế này:

```java
 @Cacheable(value = "allUsers", key = "'all'")
    public List<User> getAllUsers() { ... }
```

---

## Tại sao làm vậy?

| Nếu dùng JDK serialize (mặc định) | Nếu dùng JSON serialize |
| --- | --- |
| Không đọc được | Đọc được bằng `GET` |
| Không tiện debug | Dễ debug |
| Bị lỗi nếu class không `Serializable` | Không cần `implements Serializable` |