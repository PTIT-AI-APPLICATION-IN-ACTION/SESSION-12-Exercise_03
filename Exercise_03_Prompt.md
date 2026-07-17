# BÀI TẬP 03 - FILE PROMPT: Sinh Mã Nguồn API Spring Boot Từ SRS

**Họ và tên:** Phan Trung Kiên
**Mã sinh viên:** N24DTCN048

> 📌 **Ghi chú:** File này ghi lại toàn bộ chuỗi Prompt đã sử dụng theo trình tự thời gian,
> bao gồm cả các lần **yêu cầu AI sửa code / thêm tính năng** (iterative prompting).

---

## 🔵 PROMPT 1: Yêu cầu ban đầu – Sinh code cơ bản

```text
Hãy đóng vai một Senior Backend Developer có kinh nghiệm Java/Spring Boot.
Dựa trên SRS hệ thống eKYC của ABC Bank, hãy sinh mã nguồn API đăng ký mở tài khoản.

Input: fullName, phone, email, citizenId.
Output: accountId, accountNumber, status (PENDING/ACTIVE).

Sinh đầy đủ: Entity, DTO Request/Response, Repository, Service, Controller.
Sử dụng Java 17, Spring Boot 3.x, Lombok.
```

> ⬇️ **AI trả về code phiên bản 1 (V1)** – Code chạy được nhưng CÒN NHIỀU THIẾU SÓT.

---

## 🟡 PROMPT 2: Ép sửa lần 1 – Yêu cầu thêm Data Validation

```text
Code trên thiếu validation hoàn toàn. Tôi cần bạn sửa lại:

1. Thêm @NotBlank, @Email, @Size cho các trường trong Request DTO.
2. Số điện thoại phải validate đúng 10 số, đầu số Việt Nam (03/05/07/08/09).
3. Tạo Custom Annotation @CitizenId để validate số CCCD phải đúng 12 chữ số.
4. Phải có message lỗi tiếng Việt cho từng annotation.

Sinh lại AccountRegistrationRequest.java, và tạo thêm 2 file mới:
- CitizenId.java (Custom Annotation)
- CitizenIdValidator.java (Logic kiểm tra)
```

> ⬇️ **AI trả về code phiên bản 2 (V2)** – Đã có validation nhưng CHƯA CÓ JavaDoc.

---

## 🟠 PROMPT 3: Ép sửa lần 2 – Yêu cầu thêm JavaDoc & Comment tiếng Việt

```text
Code vẫn chưa đạt yêu cầu. Hãy bổ sung:

1. PHẢI có JavaDoc chuẩn (@param, @return, @throws) cho TẤT CẢ class và method public.
2. PHẢI có comment tiếng Việt giải thích logic trong các đoạn xử lý nghiệp vụ quan trọng
   (đặc biệt trong Service: kiểm tra trùng lặp, sinh số tài khoản).
3. Thêm @author LuNhutDinh vào mọi class.

Sinh lại toàn bộ AccountServiceImpl.java và AccountController.java đã bổ sung JavaDoc.
```

> ⬇️ **AI trả về code phiên bản 3 (V3)** – Đã có JavaDoc và comment tiếng Việt.

---

## 🔴 PROMPT 4: Ép sửa lần 3 – Yêu cầu bổ sung kiểm tra trùng lặp & Business Logic

```text
Service đang thiếu logic kiểm tra trùng lặp. Sửa lại AccountServiceImpl:

1. Trước khi tạo tài khoản, phải kiểm tra: citizenId đã tồn tại chưa? phone đã tồn tại chưa?
   email đã tồn tại chưa?
2. Nếu trùng → ném IllegalArgumentException với message cụ thể nêu rõ trường nào bị trùng.
3. Thêm method existsByCitizenId(), existsByPhone(), existsByEmail() vào AccountRepository.
4. Số tài khoản phải sinh 13 chữ số: 3 số mã chi nhánh (100) + 10 số ngẫu nhiên.

Sinh lại AccountRepository.java và AccountServiceImpl.java.
```

> ⬇️ **AI trả về code phiên bản 4 (V4)** – Đã hoàn chỉnh logic nghiệp vụ.

---

## 🟣 PROMPT 5 (BONUS): Yêu cầu sinh sơ đồ kiến trúc

```text
Cuối cùng, hãy sinh mã Mermaid mô tả sơ đồ kiến trúc hệ thống (Architecture Diagram):
Client (Mobile App) → Controller → Service → Repository → Database (PostgreSQL)

Phải thể hiện rõ: Presentation Layer, Business Layer, Data Access Layer.
Bao gồm: DTO transformation, Validation, Business Logic, Database Query.
```

> ⬇️ **AI trả về Mermaid diagram hoàn chỉnh.**

---

## 📊 Tóm tắt quá trình Iterative Prompting

| Lần   | Prompt   | Vấn đề phát hiện                               | Yêu cầu sửa                              |
| ----- | -------- | ---------------------------------------------- | ---------------------------------------- |
| V1    | Prompt 1 | Code chạy được nhưng không có validation       | Sinh code cơ bản ban đầu                 |
| V2    | Prompt 2 | Thiếu @NotBlank, @Email, custom validation     | Thêm Bean Validation + Custom @CitizenId |
| V3    | Prompt 3 | Không có JavaDoc, không có comment             | Bổ sung JavaDoc + Comment tiếng Việt     |
| V4    | Prompt 4 | Thiếu kiểm tra trùng lặp, thiếu business logic | Thêm check duplicate + sinh số TK        |
| Bonus | Prompt 5 | Không có sơ đồ kiến trúc                       | Sinh Mermaid Architecture Diagram        |
