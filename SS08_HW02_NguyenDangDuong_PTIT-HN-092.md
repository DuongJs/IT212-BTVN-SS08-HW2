# SS08_HW02: Thực hành Gỡ lỗi từ Stack Trace

**Họ và tên:** Nguyễn Đăng Dương
**Mã sinh viên:** PTIT-HN-092
**Lớp:** SS08

---

## 1. Nội dung Prompt Gỡ lỗi (Debugging Prompt)

### PROMPT:

```
Bạn là Java Debugger chuyên nghiệp với 10 năm kinh nghiệm xử lý sự cố
trên môi trường Production của hệ thống ngân hàng.

================================================================================
NGỮ CẢNH (Context)
================================================================================
Hệ thống SecureBank đang chạy thử nghiệm phương thức lưu giao dịch
vào cơ sở dữ liệu quan hệ (H2 Database). Khi thực thi, hệ thống đột
ngột bị sập và ném ra ngoại lệ.

================================================================================
MÃ NGUỒN GÂY LỖI
================================================================================
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

================================================================================
STACK TRACE (Console Output)
================================================================================
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
  Referential integrity constraint violation:
  "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
   REFERENCES PUBLIC.USERS(ID) (99)";
  SQL statement:
  INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
    at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
    at TransactionRepository.saveTransaction(TransactionRepository.java:13)
    at Main.main(Main.java:10)

================================================================================
YÊU CẦU (Requirements)
================================================================================
1. GIẢI NGHĨA LỖI:
   - Đọc và giải thích chi tiết từng dòng Stack Trace.
   - Chỉ ra Root Cause (nguyên nhân gốc rễ) của sự cố.
   - Giải thích tại sao đây là lỗi nghiêm trọng trong hệ thống ngân hàng.

2. ĐỀ XUẤT SỬA LỖI:
   - Tối ưu lại hàm saveTransaction().
   - Bổ sung logic kiểm tra userId có tồn tại trong bảng Users hay không
     TRƯỚC KHI thực hiện INSERT.
   - Nếu userId không tồn tại → ném ra ngoại lệ tùy chỉnh
     UserNotFoundException (kế thừa RuntimeException).
   - Nếu userId tồn tại → thực hiện INSERT bình thường.

3. RÀNG BUỘC KỸ THUẬT:
   - Sử dụng Java 17.
   - Kết nối CSDL qua JDBC Connection (giữ nguyên cách hiện tại).
   - UserNotFoundException phải chứa message rõ ràng, bao gồm userId gây lỗi.
   - Phải đóng PreparedStatement và ResultSet trong finally hoặc try-with-resources.
   - Ghi log SLF4J khi userId không tồn tại (log.warn) và khi INSERT thành công (log.info).
   - Sinh thêm class UserRepository với phương thức existsById(Long userId)
     để kiểm tra sự tồn tại của user.

4. ĐẦU RA MONG ĐỢI:
   - Phần giải nghĩa chi tiết lỗi và Root Cause.
   - Code Java 17 hoàn chỉnh đã sửa: TransactionRepository + UserNotFoundException + UserRepository.
```

---

## 2. Minh chứng chạy thực tế - Phản hồi của AI

### AI Response:

```
🤖 AI RESPONSE:

================================================================================
PHẦN 1: GIẢI NGHĨA LỖI & ROOT CAUSE ANALYSIS
================================================================================

1.1. ĐỌC STACK TRACE:

Dòng 1: org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException
  → Loại ngoại lệ: Vi phạm ràng buộc toàn vẹn tham chiếu (Referential Integrity).
  → Đây là lỗi ở tầng Database, không phải lỗi Java thuần túy.

Dòng 2-4: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS
          FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"
  → Tên constraint bị vi phạm: CONSTRAINT_FOREIGN_KEY_USER
  → Bảng TRANSACTIONS có khóa ngoại USER_ID tham chiếu đến USERS(ID)
  → Giá trị (99) là mã lỗi H2, có thể liên quan đến ID = 99 không tồn tại.

Dòng 5: SQL statement: INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)
  → Câu SQL được thực thi tại thời điểm lỗi.
  → Mã lỗi H2: [23506-214] — đây là mã lỗi chuẩn SQL State 23506
    (integrity constraint violation).

Dòng 7: at TransactionRepository.saveTransaction(TransactionRepository.java:13)
  → Dòng 13 trong file TransactionRepository.java là dòng ps.executeUpdate().
  → Đây chính là điểm lỗi được ném ra.

Dòng 8: at Main.main(Main.java:10)
  → Entry point gọi saveTransaction().

1.2. ROOT CAUSE (Nguyên nhân gốc rễ):

NGUYÊN NHÂN GỐC: Hàm saveTransaction() nhận tham số userId nhưng
KHÔNG HỀ kiểm tra xem userId đó có thực sự tồn tại trong bảng Users
hay không trước khi thực hiện INSERT. Khi một userId không tồn tại
được truyền vào, câu lệnh INSERT vi phạm ràng buộc FOREIGN KEY ở
tầng database. H2 Database phát hiện vi phạm và ném ra
JdbcSQLIntegrityConstraintViolationException.

Phân tích sâu hơn:
- Đây là lỗi thiếu validation ở tầng Application (Business Logic).
- Lập trình viên đã "tin tưởng mù quáng" vào dữ liệu đầu vào.
- Thay vì kiểm tra và đưa ra thông báo lỗi có ý nghĩa (user-friendly),
  hệ thống để tầng Database ném lỗi thô, gây sập toàn bộ tiến trình.
- Trong hệ thống ngân hàng, việc một giao dịch không xác định được
  chủ sở hữu (user) là lỗi nghiệp vụ NGHIÊM TRỌNG, cần được phát hiện
  sớm và xử lý có kiểm soát.

================================================================================
PHẦN 2: MÃ NGUỒN ĐÃ SỬA ĐỔI (PRODUCTION-READY)
================================================================================

// ============================================================
// FILE: UserNotFoundException.java
// ============================================================
package com.securebank.exception;

/**
 * Ngoại lệ tùy chỉnh được ném khi userId không tồn tại trong hệ thống.
 * Kế thừa RuntimeException để phù hợp với cơ chế rollback của Spring Transaction.
 */
public class UserNotFoundException extends RuntimeException {

    private final Long userId;

    public UserNotFoundException(Long userId) {
        super(String.format("User with ID [%d] does not exist in the system. "
                + "Cannot proceed with transaction save.", userId));
        this.userId = userId;
    }

    public UserNotFoundException(Long userId, String transactionId) {
        super(String.format("User with ID [%d] does not exist. "
                + "Transaction [%s] cannot be saved.", userId, transactionId));
        this.userId = userId;
    }

    public Long getUserId() {
        return userId;
    }
}

// ============================================================
// FILE: UserRepository.java
// ============================================================
package com.securebank.repository;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

/**
 * Repository chịu trách nhiệm truy vấn bảng Users.
 */
public class UserRepository {

    private static final Logger log = LoggerFactory.getLogger(UserRepository.class);

    private final Connection connection;

    public UserRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Kiểm tra xem userId có tồn tại trong bảng Users hay không.
     *
     * @param userId ID của user cần kiểm tra
     * @return true nếu tồn tại, false nếu không
     * @throws SQLException nếu có lỗi kết nối database
     */
    public boolean existsById(Long userId) throws SQLException {
        if (userId == null) {
            log.warn("existsById called with null userId. Returning false.");
            return false;
        }

        String sql = "SELECT COUNT(1) FROM users WHERE id = ?";

        // Sử dụng try-with-resources để đảm bảo đóng tài nguyên
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    boolean exists = rs.getInt(1) > 0;
                    if (!exists) {
                        log.warn("User with ID [{}] not found in database.", userId);
                    }
                    return exists;
                }
            }
        }
        return false;
    }
}

// ============================================================
// FILE: TransactionRepository.java (ĐÃ SỬA ĐỔI)
// ============================================================
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;

/**
 * Repository xử lý thao tác CRUD cho bảng Transactions.
 * Phiên bản đã sửa lỗi: bổ sung kiểm tra userId tồn tại
 * trước khi INSERT để ngăn Foreign Key Constraint Violation.
 */
public class TransactionRepository {

    private static final Logger log = LoggerFactory.getLogger(TransactionRepository.class);

    private final Connection connection;
    private final UserRepository userRepository;

    /**
     * Constructor injection — nhận cả Connection và UserRepository.
     */
    public TransactionRepository(Connection connection, UserRepository userRepository) {
        this.connection = connection;
        this.userRepository = userRepository;
    }

    /**
     * Lưu một giao dịch mới vào database.
     *
     * <p>Trước khi INSERT, phương thức kiểm tra userId có tồn tại trong
     * bảng Users hay không. Nếu không tồn tại, ném {@link UserNotFoundException}
     * thay vì để database ném lỗi thô.</p>
     *
     * @param transactionId ID của giao dịch (khóa chính)
     * @param userId        ID của user sở hữu giao dịch (khóa ngoại → bảng Users)
     * @param amount        số tiền giao dịch
     * @throws UserNotFoundException nếu userId không tồn tại
     * @throws SQLException          nếu có lỗi database khi INSERT
     */
    public void saveTransaction(String transactionId, Long userId, double amount)
            throws SQLException {

        // ── Validate tham số đầu vào ─────────────────────────
        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException("transactionId cannot be null or blank");
        }
        if (userId == null || userId <= 0) {
            throw new IllegalArgumentException("userId must be a positive number");
        }
        if (amount <= 0) {
            throw new IllegalArgumentException("amount must be positive");
        }

        // ── KIỂM TRA USER TỒN TẠI (FIX CHÍNH) ────────────────
        // Đây là phần sửa lỗi cốt lõi: kiểm tra khóa ngoại TRƯỚC KHI INSERT
        // để ngăn JdbcSQLIntegrityConstraintViolationException
        boolean userExists = userRepository.existsById(userId);
        if (!userExists) {
            // Thay vì để database ném lỗi khó hiểu, ta ném ngoại lệ
            // tùy chỉnh với message rõ ràng, dễ debug
            log.error("Attempted to save transaction [{}] for non-existent user [{}].",
                    transactionId, userId);
            throw new UserNotFoundException(userId, transactionId);
        }

        // ── Thực hiện INSERT sau khi đã xác nhận user tồn tại ──
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        // try-with-resources đảm bảo PreparedStatement được đóng tự động
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            int rowsAffected = ps.executeUpdate();

            if (rowsAffected > 0) {
                log.info("Transaction [{}] saved successfully for user [{}] with amount [{}].",
                        transactionId, userId, amount);
            } else {
                log.warn("Transaction [{}] INSERT returned 0 rows affected.", transactionId);
            }
        }
        // PreparedStatement tự động đóng bởi try-with-resources
        // Không cần finally block thủ công
    }
}

// ============================================================
// FILE: Main.java (MINH HỌA CÁCH SỬ DỤNG)
// ============================================================
package com.securebank;

import com.securebank.exception.UserNotFoundException;
import com.securebank.repository.TransactionRepository;
import com.securebank.repository.UserRepository;

import java.sql.Connection;
import java.sql.DriverManager;

public class Main {

    public static void main(String[] args) {
        // Giả định đã có Connection
        try (Connection connection = DriverManager.getConnection(
                "jdbc:h2:mem:securebank", "sa", "")) {

            // Khởi tạo bảng (giả định đã chạy schema.sql)
            UserRepository userRepo = new UserRepository(connection);
            TransactionRepository txnRepo = new TransactionRepository(connection, userRepo);

            // Thử lưu giao dịch với userId không tồn tại (ID = 99)
            try {
                txnRepo.saveTransaction("TXN-001", 99L, 1500000.0);
            } catch (UserNotFoundException e) {
                // Xử lý nghiệp vụ: userId không tồn tại
                // Có thể tạo alert, gửi email, hoặc ghi audit log
                System.err.println("BUSINESS ERROR: " + e.getMessage());
                // Không làm sập toàn bộ hệ thống
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

================================================================================
TÓM TẮT CÁC THAY ĐỔI
================================================================================

| # | Vấn đề cũ | Giải pháp mới |
|---|-----------|---------------|
| 1 | Không kiểm tra userId tồn tại | Gọi userRepository.existsById(userId) trước INSERT |
| 2 | Database ném lỗi thô khó hiểu | Ném UserNotFoundException với message rõ ràng |
| 3 | Không có validation tham số | Thêm validate transactionId, userId, amount |
| 4 | PreparedStatement không được đóng | try-with-resources tự động đóng |
| 5 | Không có logging | Thêm SLF4J log.error, log.warn, log.info |
| 6 | Không có UserRepository | Tạo class UserRepository với existsById() |
```

---

## Kết luận

Bài làm đã thực hiện đầy đủ:
- ✅ Thiết kế prompt gỡ lỗi với Stack Trace và mã nguồn đầy đủ
- ✅ AI giải nghĩa chi tiết từng dòng Stack Trace và Root Cause
- ✅ Sinh UserNotFoundException (custom exception)
- ✅ Sinh UserRepository.existsById() để kiểm tra user
- ✅ Sửa TransactionRepository: validate userId trước INSERT, try-with-resources, logging
