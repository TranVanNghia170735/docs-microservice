## Mục tiêu

Sau bài này, bạn sẽ hiểu được:

1. Unit Test là gì, và vì sao phải viết.
    
2. JUnit dùng để làm gì.
    
3. Mockito làm gì, và khi nào cần mock.
    
4. 3 câu thần chú:
    
    * `when(...).thenReturn(...)`
        
    * `assertEquals(...)`
        
    * `verify(...)`
        

---

## 1️⃣ Unit Test là gì?

> **Unit Test** là việc kiểm thử từng “đơn vị nhỏ nhất” trong code (thường là 1 hàm hoặc 1 class).  
> Mục tiêu: Đảm bảo mỗi hàm **hoạt động đúng như mong đợi**, với các đầu vào (input) khác nhau, **mà không cần phụ thuộc vào cơ sở dữ liệu, API thật, hay server**.

Ví dụ:

Giả sử ta có hàm:

```java
UserService.getUserById(Long id)
```

Khi viết Unit Test, ta:

* **Không kết nối database thật**
    
* **Không cần chạy ứng dụng Spring Boot**
    
* **Chỉ kiểm tra logic bên trong hàm đó**
    

---

## 2️⃣ JUnit là gì?

> **JUnit** là framework testing phổ biến nhất cho Java.  
> Nó cung cấp các annotation như:
> 
> * `@Test` → đánh dấu một test case
>     
> * `@BeforeEach` → chạy trước mỗi test
>     
> * `@ExtendWith(MockitoExtension.class)` → kết hợp JUnit với Mockito
>     
> * Các hàm kiểm chứng như: `assertEquals()`, `assertThrows()`, v.v.
>     

---

## 3️⃣ Mockito là gì?

> **Mockito** giúp bạn tạo ra các “đối tượng giả” (mock objects) để test code mà **không phụ thuộc vào thật**.

Ví dụ:  
Thay vì kết nối DB thật, ta mock `UserRepository`,  
để kiểm tra logic trong `UserService` mà không cần database.

---

## 4️⃣ Ví dụ thực tế

* ### Xem video nhé ૮₍ ´•.̫ •\` ₎ა
    
    [https://youtu.be/29rGLS-aOB8](https://youtu.be/29rGLS-aOB8)
    

---

## 5️⃣ Giải thích chi tiết 3 “thần chú”

### `when(...).thenReturn(...)`

> Dùng để mô phỏng hành vi của **mock object** (ở đây là `userRepository`).

Ví dụ:

```java
when(userRepository.findAll()).thenReturn(List.of(mockUser));
```

Nghĩa là:  
“Khi service gọi `findAll()`, đừng đụng vào DB thật — mà hãy **trả về danh sách này**.”

—→ Nó là **GIVEN phase** (thiết lập dữ liệu và hành vi).

---

### `assertEquals(expected, actual)`

> Dùng để **kiểm tra kết quả thực tế có đúng như mong đợi hay không.**

```java
assertEquals(1, result.size());
assertEquals("Alice", result.get(0).getName());
```

* `1`, `"Alice"` → **expected**
    
* `result.size()`, `result.get(0).getName()` → **actual**
    

Nếu khác nhau → **test fail**  
→ nghĩa là logic trong service bị lỗi.

—→Đây là **THEN phase** (xác nhận đầu ra).

---

### `verify(mock, times(n))`

> Dùng để kiểm tra xem **mock có được gọi đúng cách hay không**.

```java
verify(userRepository, times(1)).findAll();
```

Nghĩa là:  
“Đảm bảo rằng `findAll()` được gọi đúng 1 lần.”  
Nếu gọi nhiều hơn hoặc không gọi → test fail.

—→ Đây là **AND phase** (xác nhận hành vi).

---

## 6️⃣ Biểu đồ luồng gọi

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1760584324454/f5e58ae5-13cf-43fd-b0c4-86dc0788ef9b.png align="center")

Giải thích luồng:

1. Test chạy → tạo mock `Repo`.
    
2. Khi `getAllUsers()` gọi `repo.findAll()` → mock trả về dữ liệu giả.
    
3. Test kiểm tra kết quả (`assertEquals`).
    
4. Cuối cùng, `verify()` đảm bảo `findAll()` thật sự được gọi.
    

---

## 7️⃣ Khi nào cần mỗi cái?

| Câu lệnh | Dùng khi | Kiểm tra cái gì |
| --- | --- | --- |
| `when(...).thenReturn(...)` | Muốn **mô phỏng** hành vi của dependency | Mock data trả về |
| `assertEquals(...)` | Muốn **so sánh kết quả đầu ra** | Logic đúng/sai |
| `verify(...)` | Muốn **xác nhận code có gọi đúng hàm phụ thuộc** | Hành vi (behavior) |

---

### 🎯 Mẹo nhớ nhanh cho người mới:

1. **Given → When → Then**  
    (Giống BDD – Behavior Driven Development)
    
    * **Given:** setup dữ liệu, giả lập hành vi mock
        
    * **When:** gọi method thật
        
    * **Then:** kiểm tra kết quả & verify
        
2. **1 test = 1 hành vi duy nhất**  
    Đừng gộp nhiều logic trong 1 test.
    
3. **Tên test phải mô tả được hành vi**  
    Ví dụ:
    
    * `testGetUserById_UserExists()`
        
    * `testGetUserById_UserNotFound_ShouldThrowException()`
        

## 8️⃣ Kết luận

* **JUnit**: khung kiểm thử.
    
* **Mockito**: giúp mô phỏng phụ thuộc.
    
* **Unit test**: chỉ test **1 logic duy nhất**, không chạm vào DB, network, hay hệ thống ngoài.
    
* **Ba bước vàng trong test:**
    
    1. **GIVEN** → `when(...)`
        
    2. **WHEN** → gọi hàm thật
        
    3. **THEN** → `assertEquals(...)` + `verify(...)`
        

---

# Nâng cao

Trong Mockito, bạn có thể sử dụng `thenAnswer` để thực hiện một hành động tùy chỉnh, ví dụ như tự động gán một `id` cho đối tượng `User` khi nó được lưu lại. Kỹ thuật này rất hữu ích khi bạn muốn mô phỏng một kho lưu trữ (repository) hoặc một dịch vụ cơ sở dữ liệu, nơi `id` thường được tạo tự động sau khi đối tượng được lưu.

## Sử dụng lambda với `thenAnswer()`

`thenAnswer()` cho phép bạn tạo ra phản hồi linh hoạt dựa trên các đối số thực tế được truyền vào phương thức được mock. Giao diện `Answer` là một giao diện chức năng, do đó có thể sử dụng lambda.

**Ví dụ:** Định nghĩa hành vi trả về một giá trị mới dựa trên đối số đầu vào.

**Trước Java 8:**

```java
import org.mockito.invocation.InvocationOnMock;
import org.mockito.stubbing.Answer;

when(mockedService.process(anyInt())).thenAnswer(new Answer<Integer>() {
    public Integer answer(InvocationOnMock invocation) {
        Integer argument = (Integer) invocation.getArguments()[0];
        return argument * 2;
    }
});
```

**Với lambda của Java 8:**

```java
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.Mockito.when;

//...
when(mockedService.process(anyInt())).thenAnswer(invocation -> {
    Integer argument = invocation.getArgument(0);
    return argument * 2;
});
```

`invocation.getArgument(0)`: là một phương thức trong Mockito dùng để lấy một đối số cụ thể đã được truyền vào phương thức của đối tượng giả (mock).

---