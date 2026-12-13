# JD Tech Lead Java Developer (FPT Software Đà Nẵng): đối chiếu với note đã có

> Cập nhật 11/12/2026. Bản gốc do Copilot tổng hợp từ tin tuyển dụng TopCV và ITviec; file này đã review lại và **map từng yêu cầu của JD vào câu hỏi đã có trong repo**.
> Thông tin tuyển dụng (hạn nộp, lương, số lượng) chưa kiểm lại được trên trang gốc: mở lại TopCV/ITviec trước khi nộp.

Cách dùng: mỗi yêu cầu của JD ở mục 3 trỏ tới mã câu đã có (`J`, `SP` trong [cau-hoi-java-spring-reviewed.md](cau-hoi-java-spring-reviewed.md); `Q` trong [du-an-cong-ty.md](du-an-cong-ty.md); `A`, `B`, `S`, `C` trong [phong-van-java-sql.md](phong-van-java-sql.md)). Chỗ nào **chưa có note** thì làm ở mục 5.

---

## 1. Review bản Copilot: cần sửa gì

| # | Vấn đề trong bản Copilot | Đã xử lý ở file này |
|---|---|---|
| 1 | Link TopCV/ITviec bị hỏng: chỗ URL lại là tiêu đề trang; link LinkedIn bị cắt (`75…`) | Bỏ link hỏng. Tự dán lại URL thật vào mục 2 |
| 2 | Mục 6 "Đối chiếu background" ghi nhiều thứ là "chưa xác nhận" (leadership, AI tools, performance) trong khi repo đã có bằng chứng: câu chuyện N+1, câu chuyện timeout + `MERGE` + stored procedure, khách Hàn, dùng Claude Code hằng ngày | Viết lại ở mục 4 dựa trên note thật |
| 3 | Lương: TopCV $1,500–2,500, ITviec $500–1,200. Mức ITviec thấp bất thường cho Tech Lead 5 năm, có thể là tin cũ hoặc ghi sai | Giữ là "cần hỏi HR", không dùng làm căn cứ deal |
| 4 | Roadmap 4 tuần không biết plan 6 tuần đến 5/12 đã xong; ôn lại từ đầu sẽ trùng | Roadmap mới (mục 6) chỉ ôn lại câu đã có và dồn thời gian vào chỗ trống |
| 5 | Nice-to-have "khách Nhật": bản Copilot chỉ ghi là thiếu | Kinh nghiệm khách Hàn (Shinsegae, Q25–Q28) là bằng chứng tương đương về làm việc với khách nước ngoài, quy trình waterfall, BrSE. Nên kể chủ động |
| 6 | Nội dung kỹ thuật (`@Transactional`, N+1, case API chậm) **đúng**, nhưng là bản rút gọn của câu đã có (SP12, SP27–SP31, Q8–Q12, SP40) | Trỏ về câu gốc, không chép lại |
| 7 | Thiếu hẳn: Microservices, resilience (circuit breaker, retry), distributed transaction thực hành, OAuth2, estimation, code review | Đưa vào mục 5 (phần còn trống) |

## 2. Thông tin tuyển dụng (theo bản Copilot, chưa kiểm lại)

| Hạng mục | Chi tiết |
|---|---|
| Công ty / vị trí | FPT Software, Tech Lead Java Developer (hands-on) |
| Địa điểm | FPT Complex, Nam Kỳ Khởi Nghĩa, Ngũ Hành Sơn, Đà Nẵng. Full-time tại văn phòng, T2–T6 08:00–17:00 |
| Kinh nghiệm | Từ 5 năm Java/Java Web |
| Số lượng | 2 |
| Hạn nộp (TopCV) | 31/03/2027 |
| Lương | Không thống nhất giữa hai trang (xem mục 1, dòng 3). **Hỏi HR** |
| Nguồn | TopCV: `___` · ITviec: `___` · LinkedIn: `___` (dán URL thật) |

**Must-have:** Java/Spring Boot/Spring Security/REST/JPA-Hibernate/Microservices/Oracle/Performance Tuning; System Design; leadership, coaching; làm việc với khách và stakeholder; đọc viết tài liệu tiếng Anh; dùng AI coding tools (Copilot, Claude Code…).
**Nice-to-have:** từng làm Team/Tech Lead; khách Nhật; xử lý sự cố phức tạp, tối ưu hiệu năng.

---

## 3. Mapping JD → note đã có

Trạng thái: ✅ đã có note và có câu chuyện thật · 🟡 có lý thuyết, thiếu case thật hoặc thiếu chiều sâu · ❌ chưa có note.

| Yêu cầu JD | Câu đã có | Câu chuyện thật để kể | Trạng thái |
|---|---|---|---|
| **Java core** (collections, concurrency, JVM, GC) | J12–J16, J21–J29; A7–A11 | — | ✅ |
| **Spring Boot** (DI, bean lifecycle, auto-config, AOP, Actuator) | SP1–SP18, SP44; B3, B5, B6 | — | ✅ |
| **`@Transactional`** (proxy, rollback, propagation, isolation) | SP12, SP27–SP31, SP43; C2, C4, C6; Q4; phần review "Rollback", "Self-invocation" | Timeout story: SP tự `COMMIT` nên `@Transactional` không rollback được ([du-an-cong-ty.md](du-an-cong-ty.md) mục 9) | ✅ |
| **REST API** (thiết kế, lỗi, versioning, phân trang, idempotent) | SP19–SP26; Q3, Q23; B7, B8; code mẫu A, D trong phần review | Q3: app Android retry khi mạng yếu | ✅ |
| **Spring Security** (filter chain, JWT, RBAC, CORS/CSRF) | SP32–SP35; B2, B3, A10 | Q24: dự án dùng `___` | 🟡 thiếu OAuth2 và code `SecurityFilterChain` tự viết |
| **JPA/Hibernate** (persistence context, dirty checking, lazy, N+1, lock) | C1, C5, C6, C7; Q15 (vì sao MyBatis mà không JPA) | N+1 thật nhưng trên **MyBatis** (Q8–Q12): kể được, rồi nói cách sửa tương đương trên JPA (C5) | 🟡 chưa hands-on JPA |
| **Microservices** | — | — | ❌ |
| **Oracle** (index, execution plan, `MERGE`, lock, phân trang) | Q19–Q22; Q2 (`FOR UPDATE NOWAIT`); SP29 | `MERGE` trong SP gây chậm 1/3 số lần (mục 9) | ✅ |
| **Performance tuning** (SQL, pool, thread, JVM) | SP36, SP40; Q11, Q12; S2, S19, S20; J29 | N+1 (số trước/sau còn `___`); timeout story | 🟡 điền số thật |
| **System Design** (scalable, HA, cache, consistency) | SP39 (cache); S12 (lost update); "Câu tình huống trộn" 3–4 trong phong-van-java-sql.md | — | ❌ chưa có bài thiết kế hoàn chỉnh |
| **Distributed transaction / consistency** | SP10 (`@TransactionalEventListener`); Q5 (gọi hệ thống ngoài) | Timeout story: client báo lỗi nhưng server đã commit, đúng bài "payment thành công nhưng order lỗi" | 🟡 thiếu Saga/outbox |
| **Code review, best practices** | [vibe-coding-hieu-qua.md](vibe-coding-hieu-qua.md) mục 2, 4; câu xoáy "review code người khác" (du-an-cong-ty.md mục 8) | Review PR trong korean-practice, crypto-signal | 🟡 thiếu checklist review cho team |
| **Estimation, planning, xử lý đổi yêu cầu** | Q25, Q26, Q27 | Change request với khách Hàn: `___` | 🟡 |
| **Mentoring, leadership** | — | — | ❌ |
| **Làm việc với khách, stakeholder** | Q25–Q28 | Khách Hàn qua BrSE/comtor | ✅ (dùng thay cho "khách Nhật") |
| **Tài liệu tiếng Anh** | — | — | ❌ chưa có bài luyện |
| **AI-assisted development** | [plan-den-5-12.md](luu-tru/plan-den-5-12.md), [vibe-coding-hieu-qua.md](vibe-coding-hieu-qua.md); A1–B12 (korean-practice gọi Claude API) | Dùng Claude Code theo quy trình spec → plan → test → review; bộ eval tuần 3 | ✅ điểm mạnh nhất so với ứng viên khác |
| **Bảo mật dữ liệu khi dùng AI** | phần review "String", "Ví dụ dự án"; NDA ở đầu du-an-cong-ty.md | — | 🟡 chuẩn bị 1 câu trả lời (mục 5.5) |

**Kết luận:** nền Java/Spring/Oracle và câu chuyện dự án đã đủ. Ba lỗ hổng lớn đúng với trọng tâm "Tech Lead": **System Design + Microservices**, **Leadership stories**, **JPA hands-on**. Đổ thời gian vào ba chỗ này, không ôn lại Java core từ đầu.

---

## 4. Background thật (thay mục 6 của bản Copilot)

| Requirement | Bằng chứng trong repo | Nói thế nào khi phỏng vấn |
|---|---|---|
| Java, Spring, REST, Oracle | Dự án bán lẻ Shinsegae: Spring + MyBatis + Oracle, API cho Android | Pitch 2 phút (du-an-cong-ty.md mục 1) |
| Troubleshooting | N+1 (mục 3), timeout + `MERGE` + SP + `slip_no` (mục 9) | Theo khung Vấn đề → Nguyên nhân → Cách tìm → Cách sửa → Số đo |
| JPA/Hibernate | Chỉ lý thuyết (C1–C7) | Nói thật: production dùng MyBatis; hiểu ORM qua side project / bài tự viết (mục 5.2) và biết khi nào chọn cái nào (Q15, C1) |
| Microservices | Chưa có | Nói thật; trình bày được khi nào **không** nên tách service (mục 5.1) |
| Leadership | Team 3 dev; chưa có title lead | Kể hoạt động lead không cần title (mục 5.3) |
| Khách nước ngoài | Khách Hàn, TOPIK 3 | Dùng thay cho "khách Nhật" |
| AI tools | Claude Code hằng ngày, 2 side project gọi Claude API | Kể quy trình + cách kiểm chứng đầu ra AI (mục 5.5) |

Chỗ `___` trong du-an-cong-ty.md (số liệu N+1, phiên bản Spring/Java/Oracle, thời gian tham gia) **vẫn là việc ưu tiên số 1**: phỏng vấn Tech Lead sẽ hỏi số.

---

## 5. Phần còn trống: cần làm thêm

### 5.1. System Design + Microservices ❌

Bài luyện (giả định, không phải dự án FPT): **Order Management cho chuỗi bán lẻ**, 100.000 users, 10.000 đơn/ngày. Dựa trên chính nghiệp vụ huỷ đơn mình đã làm, nên kể được tự nhiên hơn.

Khung trả lời 45 phút:
1. **Làm rõ yêu cầu** (5'): số đơn lúc cao điểm, đọc/ghi tỉ lệ bao nhiêu, cần realtime tồn kho không, SLA.
2. **Ước lượng**: 10.000 đơn/ngày ≈ 0,1 đơn/giây trung bình, cao điểm ×10–×20 vẫn nhỏ. → **Modular monolith** là đủ; nói rõ vì sao chưa tách microservices (chi phí vận hành, distributed transaction, team nhỏ).
3. **Khi nào tách**: team > 2–3 nhóm cùng sửa một codebase, một phần cần scale riêng (ví dụ search), hoặc deploy độc lập là bắt buộc.
4. **Data**: `orders`, `order_items`, `inventory`; index; trạng thái đơn là state machine; update có điều kiện (Q2) hoặc `@Version` (C7).
5. **Idempotency**: idempotency key cho API tạo đơn và hoàn tiền (Q3, B11).
6. **Payment thành công nhưng cập nhật đơn lỗi**: outbox (ghi event cùng transaction với đơn, job gửi đi) + đối soát cuối ngày (SP38). Saga khi đã tách service. Liên hệ timeout story mục 9.
7. **Resilience**: timeout < retry budget, retry chỉ với lời gọi idempotent, circuit breaker (Resilience4j), bulkhead.
8. **Scale + HA**: nhiều instance stateless sau load balancer, session/JWT (SP33), cache đọc (SP39), Oracle RAC hoặc Data Guard, connection pool (SP36).
9. **Observability**: log có MDC/traceId (SP18), metrics Actuator/Micrometer (SP17), alert.

Việc cần làm:
- [ ] Vẽ HLD cho bài trên (giấy hoặc draw.io), tự nói trong 30 phút
- [ ] Bài thứ hai: **thiết kế lại luồng xác nhận huỷ** nếu tách thành Order / Payment / Inventory service: Saga hay outbox, chỗ nào cần idempotent
- [ ] Viết 1 trang: Monolith vs Microservices, 5 dấu hiệu nên tách và 5 cái giá phải trả
- [ ] Đọc Resilience4j (circuit breaker, retry, timeout), viết 1 ví dụ nhỏ trong korean-practice cho lời gọi Claude (nối tiếp tuần 4 của plan cũ: fallback `NoAiProvider`)

### 5.2. JPA/Hibernate hands-on 🟡

- [ ] Làm theo [spec-korean-practice-jpa.md](spec-korean-practice-jpa.md) (thay cho module `Order` – `OrderItem` tự dựng), bật `spring.jpa.show-sql`/`hibernate.generate_statistics`
- [ ] Tự tạo N+1 rồi sửa bằng `JOIN FETCH`, `@EntityGraph`, `default_batch_fetch_size`, DTO projection; ghi số query trước/sau (so với C5)
- [ ] Thử `JOIN FETCH` + `Pageable` với collection, đọc cảnh báo "firstResult/maxResults specified with collection fetch; applying in memory" trong log, hiểu vì sao phải phân trang id trước
- [ ] Ôn thêm câu chưa có trong repo: entity lifecycle (transient/managed/detached/removed), persistence context và dirty checking, `save()` vs `persist()`/`merge()`, `LazyInitializationException` và Open Session In View

### 5.3. Leadership stories ❌

Chưa có title lead thì kể **hành vi lead**. Chuẩn bị 3–5 câu chuyện theo STAR, mỗi câu dưới 2 phút:

| Chủ đề | Gợi ý lấy từ đâu | Câu chuyện của mình |
|---|---|---|
| Quyết định kỹ thuật có trade-off | Cách sửa N+1: JOIN + `resultMap` hay `IN` + `<foreach>` (Q9) | `___` |
| Xử lý sự cố phức tạp, dẫn dắt điều tra | Timeout story mục 9 | `___` |
| Review code / nâng chất lượng team | Câu xoáy "review code người khác"; quy trình review trong vibe-coding-hieu-qua.md | `___` |
| Hướng dẫn người khác | Giải thích cho đồng nghiệp hoặc người mới về MyBatis, SP, quy trình | `___` |
| Deadline không khả thi / đổi yêu cầu | Q26 (change request với khách Hàn) | `___` |
| Bất đồng kỹ thuật | Ví dụ: có nên bỏ `@Transactional` quanh SP không (mục 9, phần đã sửa lại) | `___` |

Khung cho câu tình huống (bản Copilot đúng, giữ lại):
- Dev liên tục code kém: phản hồi bằng ví dụ cụ thể → thống nhất checklist → pair programming → theo dõi cải thiện.
- Deadline khách không khả thi: làm rõ scope → phân tích impact → estimate → trình bày rủi ro → đề xuất giao theo giai đoạn.
- Estimate khi nhiều ẩn số: tách phần biết và chưa biết, spike có timebox cho phần chưa biết, đưa khoảng (best/likely/worst) thay vì một con số.

- [ ] Viết **checklist code review** 10 dòng cho team (correctness, transaction boundary, SQL/N+1, bảo mật input, log, test)

### 5.4. Tài liệu tiếng Anh ❌

- [ ] Viết lại câu chuyện N+1 và timeout bằng tiếng Anh (bản ngắn, như một incident report: Summary / Impact / Root cause / Fix / Follow-up)
- [ ] Viết 1 ADR (Architecture Decision Record) tiếng Anh cho quyết định ở 5.1 (modular monolith hay microservices)
- [ ] Tập trả lời 3 câu kỹ thuật bằng tiếng Anh: `@Transactional`, N+1, troubleshoot API chậm

### 5.5. AI-assisted development ✅ (chuẩn bị câu trả lời)

Câu trả lời mẫu cho "Bạn dùng AI tool thế nào?" (nối với plan-den-5-12.md):
1. **Quy trình**: viết spec 5 dòng → plan mode → test case bằng lời trước → AI implement → mình review + chạy test → `/code-review`.
2. **Kiểm chứng**: không merge khi chưa trả lời được câu hỏi tự kiểm tra; bộ eval đo bằng con số (A = `___` %, B = `___` %).
3. **Ví dụ cụ thể**: `___` (một lần AI sai và mình bắt được nhờ test/review).
4. **Bảo mật**: không đưa code hoặc dữ liệu khách lên tool chưa được công ty duyệt; dùng bản enterprise/được phép; không dán log có dữ liệu cá nhân.
5. **Với team** (góc Tech Lead): đặt luật chung trong `CLAUDE.md`/`AGENTS.md`, review code AI viết như code người viết, không để AI sửa test cho xanh.

---

## 6. Roadmap 4 tuần (14/12/2026 → 10/1/2027)

> Bản tuần tự, dễ theo hơn: [lo-trinh.md](lo-trinh.md). Bảng dưới chỉ để xem theo tuần.

Mỗi ngày ~20 phút ôn câu cũ, còn lại là **code thật trên korean-practice** theo 4 spec. Lý thuyết của mục 5 làm đan vào, dựa trên chính những gì vừa code.

| Tuần | Trọng tâm | Ôn lại (câu đã có) | Thực hành (spec) | Viết / nói (mục 5) |
|---|---|---|---|---|
| 1 (14–20/12) | JPA + `@Transactional` | SP12, SP27–SP31, C2–C7, Q8–Q12 | [spec JPA](spec-korean-practice-jpa.md): progress + roleplay sang Postgres, bảng N+1 | Điền hết `___` trong du-an-cong-ty.md |
| 2 (21–27/12) | Security + System Design | SP32–SP35, SP10, SP36, SP38, Q2, Q3, Q5, B11 | [spec security](spec-korean-practice-security.md) (21–23/12), [spec resilience](spec-korean-practice-resilience.md) (24–27/12) | 5.1: HLD + trang Monolith vs Microservices, dựa trên bảng "2 instance" |
| 3 (28/12–3/1) | Performance + Oracle | Q19–Q22, SP29, SP40, J28, J29, S20 | [spec performance](spec-korean-practice-performance.md): k6, thread/heap dump, dựng lại N+1 và `MERGE` trên Oracle | 5.4: incident report + ADR tiếng Anh |
| 4 (4–10/1) | Leadership + mock | Q25–Q28, câu xoáy mục 8 | Tự review các PR theo checklist, mô tả PR bằng tiếng Anh | 5.3: 5 câu chuyện STAR; 5.5; 2 buổi mock |

Mốc xong:
- [ ] Không còn `___` trong du-an-cong-ty.md
- [ ] Nói được 2 bài system design trong 30 phút, có trade-off
- [ ] Có số query trước/sau khi sửa N+1 trên JPA
- [ ] 5 câu chuyện leadership, mỗi câu dưới 2 phút
- [ ] 2 incident report + 1 ADR bằng tiếng Anh
- [ ] Đã hỏi recruiter các câu ở mục 8

---

## 7. 15 câu phỏng vấn gợi ý → câu trả lời ở đâu

| # | Câu hỏi | Trả lời ở |
|---|---|---|
| 1 | Spring Boot Auto Configuration hoạt động thế nào? | SP15, SP14 |
| 2 | Pitfall của `@Transactional`? | SP12, SP28, SP30, SP31, C2; mục 9 du-an-cong-ty.md |
| 3 | Hibernate N+1 là gì, xử lý thế nào? | C5 + Q8–Q12 (bản MyBatis); 5.2 |
| 4 | Spring Security xử lý JWT thế nào? | SP32, SP33; **thiếu code** → 5.2/tuần 1 |
| 5 | Design a scalable Order Management System | 5.1 |
| 6 | Khi nào chọn Microservices thay Monolith? | 5.1 (bước 2–3) |
| 7 | Distributed transactions xử lý thế nào? | 5.1 (bước 6), SP10, Q5 |
| 8 | Thiết kế REST API idempotent? | Q3, B11, SP21 |
| 9 | Thiết kế High Availability? | 5.1 (bước 8); "Câu tình huống trộn" 3 |
| 10 | Troubleshoot API chậm? | SP40, Q12, S20; timeout story |
| 11 | Oracle Index hoạt động thế nào? | Q22, S2 |
| 12 | Tìm memory leak trong Java? | J29, J28 |
| 13 | Review code hiệu quả thế nào? | 5.3 (checklist), vibe-coding-hieu-qua.md mục 2 |
| 14 | Bất đồng technical solution trong team? | 5.3 |
| 15 | Estimate feature nhiều ẩn số? | 5.3, Q26 |

## 8. Câu nên hỏi recruiter

- Tuyển mới hay thay người? Domain dự án? Khách hàng nước nào?
- Quy mô team, Tech Lead code bao nhiêu % thời gian?
- Monolith hay Microservices, có dùng JPA hay MyBatis? (biết để chọn câu chuyện phù hợp)
- Level nội bộ và **khoảng lương chính xác** (hai trang đang ghi khác nhau)
- Quy trình và ngôn ngữ phỏng vấn (có vòng tiếng Anh, có system design không)
- Kỳ vọng 3 tháng đầu, KPI kỹ thuật
- Công ty cho dùng AI tool nào với code khách hàng?
