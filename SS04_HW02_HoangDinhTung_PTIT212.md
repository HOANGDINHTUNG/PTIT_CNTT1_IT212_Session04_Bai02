### BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

**1. Nội dung Prompt sau khi tối ưu (Ứng dụng nòng cốt 5 thành phần):**

> **[Role - Vai trò]** Hãy đóng vai là một Chuyên gia gỡ lỗi Java (Senior Java Debugger) giàu kinh nghiệm xử lý lỗi biên dịch và Runtime Exception.
>
> **[Goal - Mục tiêu]** Nhiệm vụ của bạn là giải nghĩa dấu vết lỗi (Stack Trace) và sửa lỗi sập chương trình cho class `UserManager` dưới đây.
>
> **[Context - Ngữ cảnh bối cảnh]** Khi tôi chạy thử nghiệm để thêm user mới, chương trình văng lỗi.
> Đây là mã nguồn hiện tại của tôi:
>
> ```java
> import java.util.List;
> public class UserManager {
>     private List<String> users;
>
>     public void addUser(String user) {
>         users.add(user);
>     }
> }
> ```
>
> Đây là Stack Trace báo lỗi từ Console:
> `Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null`
> `at UserManager.addUser(UserManager.java:7)`
> `at Main.main(Main.java:6)`
>
> **[Constraint - Ràng buộc giải quyết]**
>
> 1. Phân tích nguyên nhân gốc rễ (Root Cause) vì sao lỗi này lại xảy ra dựa vào Stack Trace.
> 2. Đưa ra mã code sửa chữa an toàn: Hãy khởi tạo đối tượng danh sách này bằng `ArrayList`.
> 3. Tuyệt đối được không phá vỡ tính bao đóng (Encapsulation) của OOP (nghĩa là biến `users` vẫn phải duy trì access modifier là `private`).
>
> **[Format - Trình bày đầu ra]** Hãy trình bày phần phân tích nguyên nhân bằng các gạch đầu dòng ngắn gọn. Kết quả sửa lỗi xin trả ra dưới dạng một khối mã nguồn (code block) Java hoàn chỉnh.

---

**2. Phản hồi mổ phỏng từ AI (Nguyên nhân & Code sửa bảo mật OOP):**

**Phân tích nguyên nhân gốc rễ (Root Cause):**

- Lỗi `NullPointerException` (NPE) phát sinh do biến đối tượng `users` thuộc kiểu tập hợp (`List<String>`) mới chỉ được khai báo vùng nhớ tĩnh chứ **chưa được khởi tạo** bằng bất cứ đối tượng thực thể sinh động nào (chưa có từ khóa `new`).
- Do hệ thống ngầm định gán giá trị `null` cho các đối tượng chưa khởi tạo, khi dòng số 7 `users.add(user)` được chạy, JVM đã cố gắng chọc vào một thứ rỗng tuếch để nhét dữ liệu, dẫn đến phát sinh ngoại lệ như Stack Trace thông báo.

**Đoạn mã mã nguồn Java đã sửa (Đáp ứng chuẩn Encapsulation):**

```java
import java.util.List;
import java.util.ArrayList;

public class UserManager {
    // Ràng buộc 1: Vẫn giữ nguyên tính bao đóng (private) của quy tắc OOP.
    // Ràng buộc 2: Khởi tạo danh sách tại dòng khai báo hoặc trong Constructor để ngăn ngừa NPE từ trứng nước.
    private List<String> users = new ArrayList<>();

    // Cách 2: Hoặc khởi tạo thông qua Constructor (Khuyên dùng với dự án tiêm phụ thuộc DI):
    /*
    public UserManager() {
        this.users = new ArrayList<>();
    }
    */

    public void addUser(String user) {
        // Dữ liệu rào cản thông minh (Phòng hờ dữ liệu chuyền vào là Null)
        if (user != null && !user.trim().isEmpty()) {
            users.add(user);
        }
    }

    // Có thể bổ sung (Optional): Hàm lấy danh sách một cách an toàn để che giấu tham chiếu thật
    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
```
