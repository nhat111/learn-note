# Lộ trình ôn Tech Lead Java: đi tuần tự từng bước

> **Chỉ cần mở file này.** Làm xong bước này mới sang bước sau.
> Mỗi bước có 4 dòng giống nhau: **Mục tiêu · Ôn · Làm · Xong khi**. Các file khác (spec, bộ câu hỏi) chỉ mở khi bước đó trỏ tới, giống tra từ điển.

Viết tắt chỗ để mở:
- **J1…, SP1…** → [cau-hoi-java-spring-reviewed.md](cau-hoi-java-spring-reviewed.md)
- **Q1…** → [du-an-cong-ty.md](du-an-cong-ty.md)
- **A1…, B1…, S1…, C1…** → [phong-van-java-sql.md](phong-van-java-sql.md)
- **[JPA], [SEC], [RES], [PERF]** → spec [JPA](spec-korean-practice-jpa.md), [Security](spec-korean-practice-security.md), [Resilience](spec-korean-practice-resilience.md), [Performance](spec-korean-practice-performance.md)

Cách học mỗi bước: tự trả lời câu **Ôn** thành tiếng → mở gợi ý → làm phần **Làm** trên korean-practice → kiểm **Xong khi** → tick ô ở bảng tiến độ cuối file.

**Code xong thì người dùng app thấy gì?** Mỗi PR làm cả backend lẫn một mẩu frontend nhỏ, để PR nào cũng là một chức năng hoàn chỉnh (chi tiết ở mục "Chức năng người dùng thấy" của từng spec):

| Bước | PR | Chức năng trên web học tiếng Hàn |
|---|---|---|
| 3 | JPA Phase A | **Đồng bộ tiến độ an toàn** (Cài đặt): không mất khi redeploy, 2 máy cùng sync thì được hỏi thay vì ghi đè |
| 3, 6 | JPA Phase B | **Lịch sử hội thoại AI** (Luyện hội thoại AI): xem lại và nói tiếp cuộc cũ. Bài N+1 nằm ở API danh sách này |
| 5 | Security PR 3 | **Giới hạn lượt dùng AI**: "Còn N lượt", hết lượt thì báo khi nào dùng lại |
| 5 | Security PR 0–2 | Không thấy gì: CI, refactor, JWT/role chỉ để học |
| 7 | Resilience PR 1–3 | **AI ổn định, không tốn tiền oan**: không treo, báo lỗi nhanh, gửi lại không bị tính 2 lần |
| 6, 8 | Performance | Không phải chức năng: đo đạc để có số kể khi phỏng vấn |

Thứ tự đi **từ dưới lên**: ngôn ngữ → framework → dữ liệu → API → bảo mật → tối ưu → kiến trúc → leadership. Security đứng sau REST vì phải có API rồi mới có cái để bảo vệ; tối ưu SQL đứng sau JPA vì phải có query rồi mới tối ưu được.

---

## Bước 0. Chuẩn bị (½ ngày)

- **Mục tiêu:** có chỗ để thực hành và có lưới an toàn.
- **Làm:**
  - Clone korean-practice, chạy `cd backend && ./mvnw test` cho xanh
  - Thêm CI chạy test backend trên mỗi PR ([SEC] mục 2)
  - Điền các chỗ `___` trong du-an-cong-ty.md (số liệu N+1, phiên bản, thời gian tham gia)
- **Xong khi:** CI xanh trên 1 PR thử; không còn `___` ở mục 1 và mục 3 của du-an-cong-ty.md.

## Bước 1. Java core (2 ngày)

- **Mục tiêu:** trả lời chắc các câu nền, không cần nghĩ lâu.
- **Ôn:** J1–J7, J11 (OOP, exception) · J12–J19 (collections, stream) · J21–J27 (concurrency) · J28–J31 (JVM, phiên bản) · A1–A11 (Java trong code korean-practice)
- **Làm:**
  - Đọc `ProgressStore`, giải thích `synchronized` bảo vệ được gì và không được gì (A7)
  - Viết 3 bài nhỏ có test: J18 (stream tổng tiền theo cửa hàng), J25 (`CompletableFuture` gọi song song 3 việc), J5 (test `equals/hashCode` sai thì `HashSet` hỏng thế nào)
- **Xong khi:** trả lời được mọi câu ⭐ từ J1 đến J31 không cần mở gợi ý, và câu 4, 6, 10 trong phần "Tự kiểm tra nhanh" cuối file câu hỏi.

## Bước 2. Spring Core + Spring Boot (2 ngày)

- **Mục tiêu:** hiểu Spring dựng app thế nào, vì sao annotation có lúc "không chạy".
- **Ôn:** SP1–SP9 (IoC, bean) · SP11–SP13 (AOP, proxy) · SP14–SP18 (Boot, auto-config, Actuator, log) · B5, B6
- **Làm:**
  - Đọc `AiConfig`: vẽ lại cách bean `AiProvider` được chọn
  - Tách `ProgressStore` thành interface + 2 bản, chọn bằng `@Profile` ([JPA] mục 2.1, chỉ phần interface, chưa cần DB)
  - Tự tạo lỗi self-invocation: gọi method `@Transactional`/`@Async` từ cùng class, viết test chứng minh nó không chạy (SP12)
- **Xong khi:** giải thích được auto-configuration và proxy bằng chính code vừa viết.

## Bước 3. Database: Transaction + JPA (4 ngày)

- **Mục tiêu:** dùng được JPA thật, hiểu transaction đến mức chỉ ra lỗi.
- **Ôn:** SP27–SP31 (transaction) · C1–C8 (JPA) · Q4, Q15 (MyBatis vs JPA ở công ty)
- **Làm:** [JPA] Phase A (mục 2) rồi Phase B phần schema + entity + transaction (mục 3.1, 3.2, 3.4)
  - Postgres + Flyway + `@Version`, test bằng Testcontainers
  - Gọi AI **ngoài** transaction
- **Xong khi:** trả lời [JPA] mục 6, câu 1–5 và 8–9.

## Bước 4. REST API (2 ngày)

- **Mục tiêu:** thiết kế API đúng chuẩn: status code, lỗi, phân trang, không làm hỏng client cũ, idempotent.
- **Ôn:** SP19–SP26 · B7, B8 · Q3, Q23 · SP22 (xử lý lỗi tập trung)
- **Làm:**
  - API roleplay session: tạo, thêm lượt, danh sách có phân trang, chi tiết, 404 ([JPA] mục 3.3)
  - PUT progress có `version` → 409 khi xung đột ([JPA] mục 2.4)
  - Idempotency key cho thêm lượt roleplay ([RES] mục 4)
- **Xong khi:** trả lời được "thiết kế REST API idempotent thế nào" bằng code vừa viết; mọi lỗi đều trả `{error, message}`.

## Bước 5. Spring Security (3 ngày)

- **Mục tiêu:** hiểu filter chain, JWT, phân quyền; tự viết được, không chép.
- **Ôn:** SP32–SP35 · B2, B3, A10
- **Làm:** [SEC] PR 1 → PR 2 → PR 3
  - `SecurityFilterChain` thay filter tự viết, test cũ vẫn xanh
  - JWT + role `LEARNER`/`ADMIN`
  - Rate limit 429
- **Xong khi:** in được danh sách filter theo thứ tự thật; trả lời [SEC] mục 6.

## Bước 6. Tối ưu SQL (N+1, index, Oracle) (4 ngày)

- **Mục tiêu:** có **số trước/sau** cho các lần tối ưu, đọc được execution plan.
- **Ôn:** Q8–Q12 (N+1 ở công ty) · Q19–Q22 (Oracle) · S2, S12, S17, S20 · SP29
- **Làm:**
  1. Bảng 5 cách sửa N+1 + test đếm số câu SQL ([JPA] mục 3.5)
  2. Load test + `EXPLAIN ANALYZE`, index, keyset pagination ([PERF] mục 3, P1, P2)
  3. Oracle Free: N+1, `IN` > 1000, `DBMS_XPLAN`, `MERGE` + khoá dòng ([PERF] mục 5, O1, O2)
- **Xong khi:** điền đủ dòng P1, P2, O1, O2 trong bảng [PERF] mục 7; kể lại câu chuyện N+1 và câu chuyện timeout có số.

## Bước 7. Chịu lỗi + System Design (4 ngày)

- **Mục tiêu:** trả lời "hệ thống scale/hỏng thì sao" bằng thứ mình đã làm.
- **Ôn:** SP10, SP36–SP39 · B11 · Q2, Q5 · câu tình huống trộn 3, 4 trong phong-van-java-sql.md
- **Làm:**
  1. Kiểm chứng lỗi timeout 90 s × 3 lần thử ([RES] mục 0)
  2. Timeout budget, retry, circuit breaker, bulkhead ([RES] PR 1, PR 2)
  3. Pool cạn khi gọi việc chậm trong transaction ([PERF] P3)
  4. Chạy 2 instance, điền bảng "cái gì hỏng" ([RES] PR 4)
  5. Vẽ HLD bài Order Management + 1 trang Monolith vs Microservices ([jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) mục 5.1)
- **Xong khi:** nói được 2 bài system design trong 30 phút, mỗi trade-off có ví dụ từ code của mình.

## Bước 8. JVM + hiệu năng ứng dụng (2 ngày)

- **Mục tiêu:** tìm được rò bộ nhớ, hiểu GC trong container nhỏ.
- **Ôn:** J28, J29, A11 · SP40
- **Làm:** [PERF] P4 (rò bộ nhớ, heap dump) và P5 (SerialGC vs G1)
- **Xong khi:** điền dòng P4, P5; trả lời [PERF] mục 6.

## Bước 9. Tech Lead: leadership, tiếng Anh, AI, mock (5 ngày)

- **Mục tiêu:** biến mọi thứ ở bước 1–8 thành câu chuyện kể được.
- **Ôn:** Q25–Q28 · câu xoáy mục 8 trong du-an-cong-ty.md
- **Làm** (theo [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md)):
  - 5 câu chuyện STAR (mục 5.3) và checklist review 10 dòng
  - 2 incident report + 1 ADR tiếng Anh (mục 5.4)
  - Câu trả lời "dùng AI tool thế nào" (mục 5.5)
  - 2 buổi mock (1 tiếng Việt, 1 tiếng Anh), đề là 15 câu ở mục 7
- **Xong khi:** mỗi câu chuyện dưới 2 phút, có số.

---

## Bảng tiến độ

| Bước | Nội dung | Số ngày | Bắt đầu | Xong | Ghi chú / chỗ còn mờ |
|---|---|---|---|---|---|
| 0 | Chuẩn bị | ½ | 13/12 | ⬜ | CI backend đã thêm 13/12 (`.github/workflows/backend.yml`, nhánh `claude/practical-fermat-xn7cli`, chờ merge + bật branch protection). Còn: 31 chỗ `___` trong du-an-cong-ty.md |
| 1 | Java core | 2 | | ⬜ | |
| 2 | Spring Core + Boot | 2 | | ⬜ | |
| 3 | Transaction + JPA | 4 | | ⬜ | |
| 4 | REST API | 2 | | ⬜ | |
| 5 | Spring Security | 3 | | ⬜ | |
| 6 | Tối ưu SQL + Oracle | 4 | | ⬜ | |
| 7 | Chịu lỗi + System Design | 4 | | ⬜ | |
| 8 | JVM + hiệu năng | 2 | | ⬜ | |
| 9 | Leadership + mock | 5 | | ⬜ | |

Tổng khoảng **28 ngày** (1–2 tiếng mỗi ngày thường, nhiều hơn vào cuối tuần). Thiếu thời gian thì giữ nguyên thứ tự, rút bớt phần **Làm** của bước 8 trước, rồi đến Oracle ở bước 6.

Câu nào trả lời chưa trôi thì ghi vào bảng ⚠️ cuối [phong-van-java-sql.md](phong-van-java-sql.md), ôn lại ở đầu bước kế tiếp.
