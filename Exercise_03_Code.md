# BÀI TẬP 03: Mã Nguồn API Spring Boot – Quá Trình Ép AI Sửa Code

**Họ và tên:** Phan Trung Kiên
**Mã sinh viên:** N24DTCN048

> 📌 File này ghi lại **toàn bộ quá trình tiến hóa code** qua 4 phiên bản,
> mỗi phiên bản là kết quả sau khi ép AI sửa/thêm tính năng.

---

# ═══════════════════════════════════════════════

# 🔵 PHIÊN BẢN 1 (V1): Code Ban Đầu – Chạy Được Nhưng Còn Thô

# ═══════════════════════════════════════════════

> **Prompt 1:** _"Sinh code Spring Boot cơ bản: Entity, DTO, Repository, Service, Controller"_
> **Kết quả:** Code chạy được nhưng ❌ Không có validation, ❌ Không có JavaDoc, ❌ Không có kiểm tra trùng lặp.

## V1 – AccountRegistrationRequest.java (CHƯA CÓ VALIDATION)

```java
// ❌ V1: Request DTO hoàn toàn không có validation → Mọi dữ liệu rác đều lọt qua
package com.abcbank.ekyc.dto;

import lombok.*;

public class AccountRegistrationRequest {
    private String fullName;    // ❌ Không kiểm tra null/rỗng
    private String phone;       // ❌ Không kiểm tra format đầu số VN
    private String email;       // ❌ Không kiểm tra format email
    private String citizenId;   // ❌ Không kiểm tra đúng 12 số

    // Getter/Setter bằng Lombok
}
```

## V1 – AccountServiceImpl.java (LOGIC ĐƠN GIẢN, KHÔNG CHECK TRÙNG)

```java
// ❌ V1: Service không kiểm tra trùng lặp, không log, không JavaDoc
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.*;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.Random;

@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // ❌ Không kiểm tra citizenId trùng → Có thể mở 2 tài khoản cùng CCCD!
        // ❌ Không kiểm tra phone trùng
        // ❌ Không kiểm tra email trùng

        String accountNumber = String.valueOf(1000000000000L + new Random().nextLong(9000000000000L));

        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(accountNumber)
                .status(AccountStatus.PENDING)
                .build();

        Account saved = accountRepository.save(account);

        return AccountRegistrationResponse.builder()
                .accountId(saved.getAccountId())
                .accountNumber(saved.getAccountNumber())
                .status(saved.getStatus())
                .build();
    }
}
```

## V1 – AccountController.java (KHÔNG CÓ @Valid)

```java
// ❌ V1: Controller không dùng @Valid → Validation hoàn toàn bị bypass
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.*;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> register(
            @RequestBody AccountRegistrationRequest request) {  // ❌ Thiếu @Valid!
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(accountService.registerAccount(request));
    }
}
```

---

# ═══════════════════════════════════════════════

# 🟡 PHIÊN BẢN 2 (V2): Sau Khi Ép Thêm Validation

# ═══════════════════════════════════════════════

> **Prompt 2:** _"Code thiếu validation. Thêm @NotBlank, @Email, @Pattern cho phone, tạo custom @CitizenId annotation."_
> **Cải thiện:** ✅ Có Bean Validation, ✅ Custom @CitizenId. Nhưng ❌ Vẫn chưa có JavaDoc.

## V2 – CitizenId.java (MỚI – Custom Validation Annotation)

```java
// ✅ V2: Tạo Custom Annotation kiểm tra CCCD 12 chữ số
package com.abcbank.ekyc.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = CitizenIdValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface CitizenId {
    String message() default "Số CCCD phải gồm đúng 12 chữ số";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

## V2 – CitizenIdValidator.java (MỚI – Logic kiểm tra)

```java
// ✅ V2: Validator kiểm tra chuỗi phải chính xác 12 chữ số
package com.abcbank.ekyc.validation;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class CitizenIdValidator implements ConstraintValidator<CitizenId, String> {

    private static final String CITIZEN_ID_PATTERN = "^\\d{12}$";

    @Override
    public boolean isValid(String citizenId, ConstraintValidatorContext context) {
        if (citizenId == null || citizenId.isBlank()) {
            return true; // @NotBlank sẽ kiểm tra null/rỗng
        }
        return citizenId.matches(CITIZEN_ID_PATTERN);
    }
}
```

## V2 – AccountRegistrationRequest.java (ĐÃ CÓ VALIDATION)

```java
// ✅ V2: Request DTO đã có đầy đủ Bean Validation
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.validation.CitizenId;
import jakarta.validation.constraints.*;
import lombok.*;

@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class AccountRegistrationRequest {

    @NotBlank(message = "Họ tên không được để trống")
    @Size(min = 2, max = 100, message = "Họ tên phải từ 2 đến 100 ký tự")
    @Pattern(regexp = "^[a-zA-ZÀ-ỹ\\s]+$", message = "Họ tên chỉ được chứa chữ cái và khoảng trắng")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(03|05|07|08|09)\\d{8}$",
            message = "Số điện thoại phải gồm 10 số và bắt đầu bằng 03, 05, 07, 08 hoặc 09")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Email không đúng định dạng")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    @CitizenId  // ✅ Custom annotation
    private String citizenId;
}
```

## V2 – AccountController.java (ĐÃ THÊM @Valid)

```java
// ✅ V2: Controller đã thêm @Valid để kích hoạt Bean Validation
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.*;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> register(
            @Valid @RequestBody AccountRegistrationRequest request) {  // ✅ Đã có @Valid
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(accountService.registerAccount(request));
    }
}
```

---

# ═══════════════════════════════════════════════

# 🟠 PHIÊN BẢN 3 (V3): Sau Khi Ép Thêm JavaDoc & Comment Tiếng Việt

# ═══════════════════════════════════════════════

> **Prompt 3:** _"Chưa đạt yêu cầu. Phải có JavaDoc chuẩn cho tất cả class/method, comment tiếng Việt trong logic nghiệp vụ."_
> **Cải thiện:** ✅ JavaDoc đầy đủ, ✅ Comment tiếng Việt. Nhưng ❌ Service vẫn chưa check trùng.

## V3 – AccountServiceImpl.java (ĐÃ CÓ JAVADOC, CHƯA CHECK TRÙNG)

```java
// ✅ V3: Đã có JavaDoc + Comment tiếng Việt, nhưng ❌ vẫn chưa kiểm tra trùng lặp
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.*;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Random;

/**
 * Triển khai nghiệp vụ đăng ký tài khoản eKYC.
 * Xử lý logic: Tạo tài khoản mới → Sinh số tài khoản → Lưu vào CSDL.
 *
 * @author LuNhutDinh
 */
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    /**
     * Đăng ký mở tài khoản ngân hàng mới qua luồng eKYC.
     *
     * @param request DTO chứa thông tin đăng ký (fullName, phone, email, citizenId)
     * @return DTO chứa kết quả đăng ký (accountId, accountNumber, status)
     */
    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // ❌ VẪN CHƯA CÓ: Kiểm tra trùng lặp citizenId/phone/email

        // Sinh số tài khoản 13 chữ số
        String accountNumber = generateAccountNumber();

        // Tạo Entity Account từ dữ liệu request
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(accountNumber)
                .status(AccountStatus.PENDING) // Trạng thái mặc định: chờ xác thực
                .build();

        // Lưu vào CSDL PostgreSQL
        Account savedAccount = accountRepository.save(account);

        // Chuyển đổi Entity sang Response DTO
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .message("Đăng ký thành công!")
                .createdAt(savedAccount.getCreatedAt())
                .build();
    }

    /**
     * Sinh số tài khoản ngân hàng gồm 13 chữ số.
     * Cấu trúc: [3 số mã chi nhánh] + [10 số ngẫu nhiên]
     *
     * @return Chuỗi 13 chữ số đại diện cho số tài khoản
     */
    private String generateAccountNumber() {
        Random random = new Random();
        // Mã chi nhánh mặc định: 100 (Hội sở ABC Bank)
        StringBuilder sb = new StringBuilder("100");
        for (int i = 0; i < 10; i++) {
            sb.append(random.nextInt(10));
        }
        return sb.toString();
    }
}
```

---

# ═══════════════════════════════════════════════

# 🔴 PHIÊN BẢN 4 (V4 – FINAL): Sau Khi Ép Thêm Business Logic

# ═══════════════════════════════════════════════

> **Prompt 4:** _"Service vẫn thiếu! Phải kiểm tra trùng citizenId/phone/email trước khi tạo tài khoản. Thêm existsBy vào Repository."_
> **Cải thiện:** ✅ Hoàn chỉnh – có Validation, JavaDoc, Comment, Business Logic đầy đủ.

## V4 – Cấu trúc dự án hoàn chỉnh

```text
ekyc-api/
├── pom.xml
└── src/main/java/com/abcbank/ekyc/
    ├── EkycApplication.java
    ├── controller/
    │   └── AccountController.java
    ├── dto/
    │   ├── AccountRegistrationRequest.java
    │   └── AccountRegistrationResponse.java
    ├── entity/
    │   └── Account.java
    ├── enums/
    │   └── AccountStatus.java
    ├── repository/
    │   └── AccountRepository.java
    ├── service/
    │   ├── AccountService.java
    │   └── impl/
    │       └── AccountServiceImpl.java
    └── validation/
        ├── CitizenId.java
        └── CitizenIdValidator.java
```

## V4 – pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.abcbank</groupId>
    <artifactId>ekyc-api</artifactId>
    <version>1.0.0</version>
    <name>ABC Bank eKYC API</name>
    <description>API cho hệ thống eKYC mở tài khoản trực tuyến - ABC Bank</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

## V4 – AccountStatus.java (Enum)

```java
// File: src/main/java/com/abcbank/ekyc/enums/AccountStatus.java
package com.abcbank.ekyc.enums;

/**
 * Enum định nghĩa các trạng thái của tài khoản trong luồng eKYC.
 *
 * @author LuNhutDinh
 */
public enum AccountStatus {
    /** Tài khoản đang chờ xác thực eKYC hoàn tất */
    PENDING,
    /** Tài khoản đã kích hoạt thành công, sẵn sàng sử dụng */
    ACTIVE,
    /** Tài khoản bị từ chối do xác thực thất bại */
    REJECTED,
    /** Tài khoản bị đình chỉ do nghi vấn gian lận */
    SUSPENDED
}
```

## V4 – Account.java (Entity)

```java
// File: src/main/java/com/abcbank/ekyc/entity/Account.java
package com.abcbank.ekyc.entity;

import com.abcbank.ekyc.enums.AccountStatus;
import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDateTime;
import java.util.UUID;

/**
 * Entity đại diện cho bảng "accounts" trong PostgreSQL.
 * Lưu trữ thông tin tài khoản khách hàng được tạo qua luồng eKYC.
 *
 * @author LuNhutDinh
 */
@Entity
@Table(name = "accounts", indexes = {
        @Index(name = "idx_citizen_id", columnList = "citizenId", unique = true),
        @Index(name = "idx_phone", columnList = "phone", unique = true),
        @Index(name = "idx_email", columnList = "email", unique = true),
        @Index(name = "idx_account_number", columnList = "accountNumber", unique = true)
})
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    @Column(name = "account_id", updatable = false, nullable = false)
    private UUID accountId;

    /** Số tài khoản ngân hàng 13 chữ số */
    @Column(name = "account_number", unique = true, nullable = false, length = 13)
    private String accountNumber;

    /** Họ và tên đầy đủ của khách hàng */
    @Column(name = "full_name", nullable = false, length = 100)
    private String fullName;

    /** Số điện thoại di động (10 số, đầu số VN) */
    @Column(name = "phone", unique = true, nullable = false, length = 10)
    private String phone;

    /** Địa chỉ email */
    @Column(name = "email", unique = true, nullable = false, length = 150)
    private String email;

    /** Số Căn Cước Công Dân (12 chữ số) */
    @Column(name = "citizen_id", unique = true, nullable = false, length = 12)
    private String citizenId;

    /** Trạng thái tài khoản */
    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    @Builder.Default
    private AccountStatus status = AccountStatus.PENDING;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

## V4 – AccountRegistrationRequest.java (Request DTO – Final)

```java
// File: src/main/java/com/abcbank/ekyc/dto/AccountRegistrationRequest.java
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.validation.CitizenId;
import jakarta.validation.constraints.*;
import lombok.*;

/**
 * DTO chứa dữ liệu đầu vào cho API Đăng ký mở tài khoản.
 * Tất cả trường được validate bằng Bean Validation (JSR 380).
 *
 * @author LuNhutDinh
 */
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class AccountRegistrationRequest {

    /** Họ và tên đầy đủ (2-100 ký tự, chỉ chữ cái + khoảng trắng) */
    @NotBlank(message = "Họ tên không được để trống")
    @Size(min = 2, max = 100, message = "Họ tên phải từ 2 đến 100 ký tự")
    @Pattern(regexp = "^[a-zA-ZÀ-ỹ\\s]+$", message = "Họ tên chỉ được chứa chữ cái và khoảng trắng")
    private String fullName;

    /** Số điện thoại di động VN (10 chữ số, đầu số hợp lệ) */
    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(03|05|07|08|09)\\d{8}$",
            message = "Số điện thoại phải gồm 10 số và bắt đầu bằng 03, 05, 07, 08 hoặc 09")
    private String phone;

    /** Địa chỉ email */
    @NotBlank(message = "Email không được để trống")
    @Email(message = "Email không đúng định dạng")
    private String email;

    /** Số CCCD (12 chữ số) */
    @NotBlank(message = "Số CCCD không được để trống")
    @CitizenId
    private String citizenId;
}
```

## V4 – AccountRegistrationResponse.java (Response DTO)

```java
// File: src/main/java/com/abcbank/ekyc/dto/AccountRegistrationResponse.java
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.enums.AccountStatus;
import lombok.*;
import java.time.LocalDateTime;
import java.util.UUID;

/**
 * DTO chứa kết quả trả về cho API Đăng ký mở tài khoản.
 *
 * @author LuNhutDinh
 */
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class AccountRegistrationResponse {

    /** ID tài khoản dạng UUID */
    private UUID accountId;

    /** Số tài khoản ngân hàng 13 chữ số */
    private String accountNumber;

    /** Trạng thái tài khoản (PENDING hoặc ACTIVE) */
    private AccountStatus status;

    /** Thông báo kết quả */
    private String message;

    /** Thời gian tạo */
    private LocalDateTime createdAt;
}
```

## V4 – AccountRepository.java (ĐÃ THÊM existsBy)

```java
// File: src/main/java/com/abcbank/ekyc/repository/AccountRepository.java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.UUID;

/**
 * Repository cho Entity {@link Account}.
 * Cung cấp các phương thức truy vấn CSDL bảng "accounts".
 *
 * @author LuNhutDinh
 */
@Repository
public interface AccountRepository extends JpaRepository<Account, UUID> {

    /**
     * Kiểm tra CCCD đã tồn tại chưa.
     * @param citizenId Số CCCD 12 chữ số
     * @return true nếu đã tồn tại
     */
    boolean existsByCitizenId(String citizenId);

    /**
     * Kiểm tra SĐT đã được đăng ký chưa.
     * @param phone Số điện thoại 10 chữ số
     * @return true nếu đã tồn tại
     */
    boolean existsByPhone(String phone);

    /**
     * Kiểm tra email đã được đăng ký chưa.
     * @param email Địa chỉ email
     * @return true nếu đã tồn tại
     */
    boolean existsByEmail(String email);
}
```

## V4 – AccountService.java (Interface)

```java
// File: src/main/java/com/abcbank/ekyc/service/AccountService.java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;

/**
 * Interface nghiệp vụ Tài khoản ngân hàng.
 * Tuân thủ nguyên lý Dependency Inversion (SOLID - D).
 *
 * @author LuNhutDinh
 */
public interface AccountService {

    /**
     * Đăng ký mở tài khoản mới qua eKYC.
     *
     * @param request DTO chứa thông tin đăng ký
     * @return DTO chứa kết quả (accountId, accountNumber, status)
     * @throws IllegalArgumentException nếu dữ liệu đã tồn tại
     */
    AccountRegistrationResponse registerAccount(AccountRegistrationRequest request);
}
```

## V4 – AccountServiceImpl.java (HOÀN CHỈNH – FINAL)

```java
// File: src/main/java/com/abcbank/ekyc/service/impl/AccountServiceImpl.java
// ✅ V4 FINAL: Đầy đủ Validation + JavaDoc + Comment + Business Logic
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Random;

/**
 * Triển khai nghiệp vụ đăng ký tài khoản eKYC.
 * Xử lý logic: Kiểm tra trùng lặp → Sinh số tài khoản → Lưu vào CSDL.
 *
 * @author LuNhutDinh
 */
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    /**
     * {@inheritDoc}
     * <p>Luồng xử lý:</p>
     * <ol>
     *     <li>Kiểm tra trùng lặp CCCD, SĐT, Email.</li>
     *     <li>Sinh số tài khoản 13 chữ số.</li>
     *     <li>Tạo Entity và lưu vào PostgreSQL.</li>
     *     <li>Trả về Response DTO.</li>
     * </ol>
     */
    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // ✅ Bước 1: Kiểm tra trùng lặp Số CCCD (thêm ở V4)
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException(
                    "Số CCCD " + request.getCitizenId() + " đã được đăng ký trong hệ thống.");
        }

        // ✅ Bước 2: Kiểm tra trùng lặp Số điện thoại (thêm ở V4)
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new IllegalArgumentException(
                    "Số điện thoại " + request.getPhone() + " đã được đăng ký trong hệ thống.");
        }

        // ✅ Bước 3: Kiểm tra trùng lặp Email (thêm ở V4)
        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException(
                    "Email " + request.getEmail() + " đã được đăng ký trong hệ thống.");
        }

        // Bước 4: Sinh số tài khoản 13 chữ số (3 mã chi nhánh + 10 ngẫu nhiên)
        String accountNumber = generateAccountNumber();

        // Bước 5: Tạo Entity Account và lưu vào CSDL
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(accountNumber)
                .status(AccountStatus.PENDING) // Trạng thái mặc định: PENDING
                .build();

        Account savedAccount = accountRepository.save(account);

        // Bước 6: Chuyển đổi Entity → Response DTO và trả về
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .message("Đăng ký thành công! Tài khoản đang chờ xác thực eKYC.")
                .createdAt(savedAccount.getCreatedAt())
                .build();
    }

    /**
     * Sinh số tài khoản 13 chữ số.
     * Cấu trúc: [100 - mã chi nhánh] + [10 số ngẫu nhiên]
     *
     * @return Chuỗi 13 chữ số (VD: 1001234567890)
     */
    private String generateAccountNumber() {
        Random random = new Random();
        // Mã chi nhánh mặc định: 100 (Hội sở ABC Bank)
        StringBuilder sb = new StringBuilder("100");
        // Sinh 10 chữ số ngẫu nhiên
        for (int i = 0; i < 10; i++) {
            sb.append(random.nextInt(10));
        }
        return sb.toString();
    }
}
```

## V4 – AccountController.java (FINAL)

```java
// File: src/main/java/com/abcbank/ekyc/controller/AccountController.java
// ✅ V4 FINAL: Có @Valid, JavaDoc đầy đủ
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * REST Controller xử lý API Tài khoản ngân hàng.
 * Base URL: /api/v1/accounts
 *
 * @author LuNhutDinh
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    /**
     * API Đăng ký mở tài khoản mới qua eKYC.
     * Endpoint: POST /api/v1/accounts/register
     *
     * @param request Body chứa thông tin đăng ký (fullName, phone, email, citizenId)
     * @return ResponseEntity chứa thông tin tài khoản (201 Created)
     */
    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> registerAccount(
            @Valid @RequestBody AccountRegistrationRequest request) {

        // Gọi Service Layer xử lý nghiệp vụ đăng ký
        AccountRegistrationResponse response = accountService.registerAccount(request);

        // Trả về HTTP 201 Created
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```

## V4 – EkycApplication.java (Main Class)

```java
// File: src/main/java/com/abcbank/ekyc/EkycApplication.java
package com.abcbank.ekyc;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Entry Point của ứng dụng Spring Boot – eKYC API (ABC Bank).
 *
 * @author LuNhutDinh
 */
@SpringBootApplication
public class EkycApplication {
    public static void main(String[] args) {
        SpringApplication.run(EkycApplication.class, args);
    }
}
```

---

# ═══════════════════════════════════════════════

# 🟣 BONUS: Sơ Đồ Kiến Trúc Hệ Thống (Mermaid)

# ═══════════════════════════════════════════════

> **Prompt 5:** _"Sinh mã Mermaid Architecture Diagram: Client → Controller → Service → Repository → Database"_

```mermaid
flowchart LR
    subgraph Client["📱 Client Layer"]
        MA["Mobile App<br/>(iOS/Android)"]
    end

    subgraph Presentation["🎯 Presentation Layer"]
        CT["AccountController<br/>@RestController"]
        VL["@Valid<br/>Bean Validation"]
    end

    subgraph Business["⚙️ Business Layer"]
        SI["AccountService<br/>(Interface)"]
        SM["AccountServiceImpl<br/>@Service"]
        BL["Business Logic:<br/>1. Check trùng lặp<br/>2. Sinh Account Number<br/>3. Tạo Entity"]
    end

    subgraph DataAccess["💾 Data Access Layer"]
        RP["AccountRepository<br/>extends JpaRepository"]
        EN["Account Entity<br/>@Entity"]
    end

    subgraph Database["🗄️ Database"]
        PG[("PostgreSQL<br/>Table: accounts")]
    end

    MA -->|"POST /api/v1/accounts/register<br/>JSON Request Body"| CT
    CT -->|"@Valid → Validate DTO"| VL
    VL -->|"Request DTO"| SI
    SI -->|"DI (Injection)"| SM
    SM -->|"Business Rules"| BL
    BL -->|"Entity"| RP
    RP -->|"JPA/Hibernate SQL"| EN
    EN -->|"INSERT INTO accounts"| PG
    PG -->|"Saved Entity"| RP
    RP -->|"Account Entity"| SM
    SM -->|"Response DTO"| CT
    CT -->|"HTTP 201 Created<br/>JSON Response"| MA

    style Client fill:#e3f2fd,stroke:#1565c0
    style Presentation fill:#fff3e0,stroke:#e65100
    style Business fill:#e8f5e9,stroke:#2e7d32
    style DataAccess fill:#fce4ec,stroke:#c62828
    style Database fill:#f3e5f5,stroke:#6a1b9a
```

---

# 📊 BẢNG TỔNG KẾT: Quá Trình Tiến Hóa Code Qua 4 Phiên Bản

| Tính năng                        | V1 🔵     | V2 🟡     | V3 🟠     | V4 🔴 (Final) |
| -------------------------------- | --------- | --------- | --------- | ------------- |
| Entity + DTO + Repository        | ✅        | ✅        | ✅        | ✅            |
| Controller với @PostMapping      | ✅        | ✅        | ✅        | ✅            |
| **@Valid trên Controller**       | ❌        | ✅        | ✅        | ✅            |
| **@NotBlank, @Email, @Size**     | ❌        | ✅        | ✅        | ✅            |
| **Custom @CitizenId Annotation** | ❌        | ✅        | ✅        | ✅            |
| **@Pattern cho SĐT đầu số VN**   | ❌        | ✅        | ✅        | ✅            |
| **JavaDoc cho class/method**     | ❌        | ❌        | ✅        | ✅            |
| **Comment tiếng Việt**           | ❌        | ❌        | ✅        | ✅            |
| **Kiểm tra trùng citizenId**     | ❌        | ❌        | ❌        | ✅            |
| **Kiểm tra trùng phone**         | ❌        | ❌        | ❌        | ✅            |
| **Kiểm tra trùng email**         | ❌        | ❌        | ❌        | ✅            |
| **Sinh số TK 13 chữ số**         | ⚠️ sơ sài | ⚠️ sơ sài | ⚠️ sơ sài | ✅ chuẩn      |
| **Architecture Diagram**         | ❌        | ❌        | ❌        | ✅ (Bonus)    |

> **Kết luận:** Qua 4 lần ép AI sửa code, sản phẩm đã tiến hóa từ một API thô sơ (V1) thành
> một hệ thống hoàn chỉnh với Data Validation, JavaDoc, Business Logic và Architecture Diagram (V4).
