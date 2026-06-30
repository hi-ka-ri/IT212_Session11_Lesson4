# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Đóng vai một Senior Java QA Automation Engineer có hơn 10 năm kinh nghiệm kiểm thử hệ thống E-commerce.

## Nhiệm vụ

Tự động sinh dữ liệu kiểm thử và mã nguồn Unit Test cho chức năng đăng nhập.

## Ngữ cảnh

Hệ thống hiện có class:

UserAuthentication

với phương thức:

login(String username, String password)

Hiện chưa có Database Test nên cần sử dụng Mock Data.

Bạn không có source code của hàm login().

Hãy tự giả định logic hợp lý theo tên hàm và các kịch bản kiểm thử dưới đây.

## Logic giả định

- Nếu username và password đúng → Login thành công.
- Sai password → Login thất bại.
- User bị khóa → Login thất bại.
- Username chứa chuỗi SQL Injection → Login thất bại.
- Password rỗng → Login thất bại.

## Yêu cầu

Sinh đồng thời:

### Phần 1

Một file JSON gồm đúng 5 user đại diện cho:

1. Đăng nhập thành công.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. SQL Injection.
5. Password rỗng.

Mỗi user gồm các trường:

- username
- password
- accountLocked
- expectedResult

### Phần 2

Sinh mã nguồn Java sử dụng:

- Java 17
- JUnit 5

Yêu cầu:

- Đọc dữ liệu từ JSON.
- Duyệt toàn bộ dữ liệu test.
- Gọi phương thức:

login(username,password)

- So sánh với expectedResult.
- Sử dụng Assertions của JUnit 5.
- Có comment ngắn cho các bước chính.
- Không cần kết nối Database.
- Có thể giả định UserAuthentication đã tồn tại.

## Định dạng đầu ra

1. Mock Data (JSON)
2. Mã nguồn Java (JUnit 5)

Không giải thích thêm ngoài hai phần trên.
```

---

# 2. Mock Data (JSON)

```json
[
  {
    "username": "admin",
    "password": "Admin@123",
    "accountLocked": false,
    "expectedResult": true
  },
  {
    "username": "admin",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": false
  },
  {
    "username": "lockedUser",
    "password": "Locked@123",
    "accountLocked": true,
    "expectedResult": false
  },
  {
    "username": "' OR '1'='1",
    "password": "password",
    "accountLocked": false,
    "expectedResult": false
  },
  {
    "username": "emptyPasswordUser",
    "password": "",
    "accountLocked": false,
    "expectedResult": false
  }
]
```

---

# 3. Mã nguồn JUnit 5 (Java)

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

class UserAuthenticationTest {

    private UserAuthentication authentication;
    private List<TestUser> testUsers;

    @BeforeEach
    void setUp() throws Exception {

        // Khởi tạo đối tượng cần kiểm thử
        authentication = new UserAuthentication();

        // Đọc dữ liệu Mock từ file JSON
        ObjectMapper mapper = new ObjectMapper();
        testUsers = mapper.readValue(
                new File("src/test/resources/users.json"),
                new TypeReference<List<TestUser>>() {}
        );
    }

    @Test
    void testLoginFromJsonData() {

        // Duyệt toàn bộ dữ liệu kiểm thử
        for (TestUser user : testUsers) {

            boolean actualResult =
                    authentication.login(user.getUsername(), user.getPassword());

            Assertions.assertEquals(
                    user.isExpectedResult(),
                    actualResult,
                    "Test failed for username: " + user.getUsername()
            );
        }
    }
}

class TestUser {

    private String username;
    private String password;
    private boolean accountLocked;
    private boolean expectedResult;

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public boolean isAccountLocked() {
        return accountLocked;
    }

    public void setAccountLocked(boolean accountLocked) {
        this.accountLocked = accountLocked;
    }

    public boolean isExpectedResult() {
        return expectedResult;
    }

    public void setExpectedResult(boolean expectedResult) {
        this.expectedResult = expectedResult;
    }
}
```

---

# Kết luận

Mega-Prompt trên đáp ứng đầy đủ **5 thành phần của Prompt chuẩn**:

- **Role:** Senior Java QA Automation Engineer.
- **Task:** Sinh Mock Data và Unit Test.
- **Context:** Chức năng `login()` chưa có Database Test và không cung cấp source code.
- **Constraint:** Java 17, JUnit 5, 5 kịch bản kiểm thử, đọc dữ liệu JSON, không kết nối Database.
- **Output Format:** Trả về đúng hai phần gồm **Mock Data (JSON)** và **mã nguồn JUnit 5 (Java)**, phù hợp để sử dụng trong quá trình kiểm thử tự động.