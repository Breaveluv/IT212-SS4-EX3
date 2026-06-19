# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu (Cấu trúc 5 thành phần)

> **[Vai trò]**
> Hãy đóng vai trò là một chuyên gia gỡ lỗi Java chuyên nghiệp (Java Debugger Expert) có tư duy sâu sắc về lập trình hướng đối tượng (OOP).
> 
> **[Ngữ cảnh]**
> Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng (`UserManager`) và gặp lỗi sập chương trình. 
> 
> Dưới đây là mã nguồn của lớp gây lỗi:
> ```java
> import java.util.List;
>  
> public class UserManager {
>     private List<String> users; 
>    
>     public void addUser(String user) {
>         users.add(user); 
>     }
> }
> ```
> 
> Và đây là dấu vết lỗi hiển thị trên màn hình console (Stack Trace):
> ```text
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
>  at UserManager.addUser(UserManager.java:7)
>  at Main.main(Main.java:6)
> ```
> 
> **[Mục tiêu]**
> Bạn hãy phân tích dấu vết lỗi trên, giải thích rõ nguyên nhân gốc rễ (Root Cause) và hướng dẫn cách khắc phục triệt để lỗi này.
> 
> **[Ràng buộc]**
> 1. Giải thích ngắn gọn, đi thẳng vào bản chất của lỗi giải phóng vùng nhớ.
> 2. Đề xuất cách sửa chữa an toàn nhất bằng cách khởi tạo danh sách bằng `ArrayList`.
> 3. Giải pháp sửa đổi **không được phá vỡ tính bao đóng (Encapsulation)** của OOP (không chuyển đổi phạm vi truy cập của biến `users` thành public, không để lộ trực tiếp cơ chế quản lý danh sách ra bên ngoài một cách tùy tiện).
> 
> **[Định dạng đầu ra]**
> Trình bày phần giải thích nguyên nhân bằng tiếng Việt, sau đó cung cấp đoạn mã nguồn lớp `UserManager` sau khi đã sửa đổi hoàn chỉnh bên trong khối mã Markdown.

---

## 2. Kết quả xử lý từ Prompt tối ưu (Phân tích & Mã nguồn an toàn)

### 📌 Nguyên nhân gốc rễ (Root Cause)
Ngoại lệ `java.lang.NullPointerException` xảy ra tại dòng số 7 (`users.add(user);`) do thuộc tính `users` mới chỉ được khai báo dưới dạng một biến tham chiếu (Reference Variable) thuộc kiểu Interface `List<String>`, nhưng **chưa được khởi tạo** bộ nhớ bằng một đối tượng cụ thể. 

Do đó, giá trị mặc định của `users` lúc này là `null`. Khi phương thức `addUser` cố gắng gọi hành động `.add()`, JVM không tìm thấy thực thể (instance) nào trong bộ nhớ Heap để thực thi lệnh và lập tức ném ra ngoại lệ gây sập chương trình.

### 📌 Giải pháp sửa đổi đảm bảo tính bao đóng (Encapsulation)
Để khắc phục lỗi này, chúng ta cần khởi tạo thực thể cụ thể (ví dụ: `ArrayList`) cho thuộc tính `users`. Để giữ vững tính bao đóng của OOP:
* Ta giữ nguyên phạm vi truy cập `private` cho thuộc tính `users`.
* Tiến hành khởi tạo danh sách bên trong **Hàm khởi tạo (Constructor)** của lớp `UserManager`. Việc này đảm bảo rằng bất cứ khi nào một đối tượng `UserManager` được tạo ra, danh sách người dùng luôn sẵn sàng và không bao giờ rơi vào trạng thái `null`.

### 📌 Mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

/**
 * Lớp UserManager đã được tối ưu, sửa lỗi NullPointerException.
 * Đảm bảo tính bao đóng (Encapsulation) trong lập trình hướng đối tượng.
 */
public class UserManager {
    // Thuộc tính private ngăn chặn việc truy cập hoặc sửa đổi trái phép từ bên ngoài
    private List<String> users; 

    /**
     * Constructor của UserManager.
     * Khởi tạo danh sách bằng một triển khai cụ thể là ArrayList nhằm tránh lỗi Null.
     */
    public UserManager() {
        this.users = new ArrayList<>(); 
    }
   
    /**
     * Phương thức thêm người dùng mới.
     * @param user Tên người dùng cần thêm vào hệ thống
     */
    public void addUser(String user) {
        // Áp dụng kỹ thuật Defensive Programming để kiểm tra tính hợp lệ của dữ liệu đầu vào
        if (user != null && !user.trim().isEmpty()) {
            this.users.add(user); 
        } else {
            System.err.println("Cảnh báo: Không thể thêm người dùng hợp lệ (Null hoặc Rỗng).");
        }
    }

    /**
     * Phương thức bảo vệ dữ liệu bên trong.
     * Trả về một bản sao không thể chỉnh sửa (Unmodifiable List) để duy trì tính bao đóng tuyệt đối.
     */
    public List<String> getUsers() {
        return List.copyOf(this.users); 
    }
}