# Spec: korean-practice, nhánh `feat/jpa-persistence`

> 11/12/2026. Mục tiêu học: bù phần **JPA/Hibernate hands-on** trong [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) (mục 5.2), trên code thật của `korean-practice/backend`.
> Quy tắc như plan cũ: **bro tự viết code**, AI chỉ giải thích khái niệm và review. Mỗi phase là 1 PR.

> **Quy định khi mở PR trên korean-practice** (thêm 13/12): merge vào `master` là lên production ngay, nên mỗi PR làm theo mục "Review guide for every PR" trong `CLAUDE.md` của korean-practice:
> - Cuối mô tả PR có mục **"Hướng dẫn review"** (tiếng Việt): Tóm tắt · Giả định của test · Đọc file nào · Rủi ro · Kiểm tra sau khi merge · Câu hỏi tự kiểm tra (đáp án trong `<details>`).
> - Đụng auth, CORS, secret của backend hoặc cách lưu tiến độ (`ProgressStore`, đồng bộ) thì rủi ro là **`cao`**, ghi ngay dòng đầu mô tả PR.
> - CI **Backend tests** là check bắt buộc trên `master` (bật 13/12): CI đỏ thì không merge, sửa cho xanh chứ không bỏ qua test.

---

## 0. Hiện trạng (đọc từ code ngày 11/12)

| Thứ | Hiện tại | Hệ quả |
|---|---|---|
| Stack | Spring Boot 3.5.16, Java 21, chỉ có `starter-web` + `validation`. Chưa có JPA hay DB | Thêm JPA sẽ làm thay đổi cách khởi động (DataSource auto-config) |
| `ProgressStore` | 1 file JSON (`PROGRESS_FILE`), `synchronized`, ghi qua file tạm rồi move | Trên Render free tier **mất dữ liệu khi redeploy/restart** (comment trong `application.yml` đã ghi). 2 máy sync cùng lúc thì ghi sau đè ghi trước, không ai biết |
| `GET/PUT /api/progress` | Snapshot là JSON **opaque** (object `kp:progress:v1` của frontend). CLAUDE.md: *backend không được đổi hình dạng* | Lưu nguyên cục, không tách bảng |
| `POST /api/roleplay` | Stateless: client gửi cả `history` (tối đa 40 lượt) mỗi lần | Chưa lưu lịch sử hội thoại ở đâu cả |
| Lỗi | `{error, message}`, frontend switch theo `error` (`ai_disabled`, `ai_failed`, `bad_request`) | Mã lỗi mới phải theo đúng dạng này |
| Test | `ApiIntegrationTest` (`@SpringBootTest` + MockMvc, `@TempDir` cho file progress), không cần API key | Test cũ phải tiếp tục chạy **không cần Docker, không cần DB** |
| Ràng buộc dự án | Frontend luôn chạy được khi không có backend; backend chỉ "thêm vào" | DB cũng phải là tuỳ chọn: không cấu hình DB thì backend vẫn chạy như cũ |

---

## 1. Spec 5 dòng

```
Mục tiêu:   Lưu progress và lịch sử roleplay vào Postgres bằng Spring Data JPA, để dữ liệu sống qua redeploy
            và để tự tay gặp + sửa N+1, lazy loading, optimistic lock.
Ràng buộc:  DB là tuỳ chọn (profile `db`); không bật thì chạy file store như cũ. Không đổi request/response
            hiện có. Progress vẫn là JSON opaque. Flyway quản lý schema, Hibernate chỉ `validate`.
            Không gọi AI bên trong transaction.
Không làm:  Không sửa frontend ngoài phần ghi ở mục 1b. Không thêm tài khoản/đăng nhập (để nhánh Spring Security). Không tách bảng
            từ JSON progress. Không dùng H2 cho test.
Xong khi:   Phase A + B merge, `./mvnw test` xanh cả khi có và không có Docker, chạy được trên Render với Neon.
Kiểm tra:   Test integration với Testcontainers; test đếm số câu SQL; checklist ở mục 6 trả lời được không cần mở code.
```

---

## 1b. Chức năng người dùng thấy (mỗi PR = backend + một mẩu frontend)

| PR | Tên chức năng | Người dùng thấy gì |
|---|---|---|
| PR 1 (Phase A) | **Đồng bộ tiến độ an toàn** | Ở **Cài đặt**: tiến độ đã tải lên không mất khi Render redeploy. Hai máy cùng tải lên thì máy sau được hỏi thay vì âm thầm ghi đè |
| PR 2 (Phase B) | **Lịch sử hội thoại AI** | Ở **Luyện hội thoại AI**: danh sách các cuộc hội thoại cũ, bấm vào xem lại và nói tiếp |

**Frontend PR 1** (`src/api/client.ts`, `src/pages/SettingsPage.tsx`, `src/i18n/vi.ts`):
- `RemoteProgress` thêm `version?: number`. Lưu `version` lần cuối tải lên/tải về vào localStorage (cạnh cài đặt backend trong `src/storage/backend.ts`).
- `putRemoteProgress(progress, version?)` gửi kèm `version`. Kind mới `conflict` (409).
- Gặp `conflict`: hiện "Máy khác vừa cập nhật tiến độ lúc {giờ}. Tải bản đó về hay ghi đè bằng bản trên máy này?" với 2 nút. Ghi đè = gửi lại **không có** `version`.
- Backend cũ (chưa có `version`) vẫn phải chạy: không có field thì không gửi.

**Frontend PR 2** (`src/api/client.ts`, `src/pages/AiRoleplayPage.tsx`, `src/i18n/vi.ts`):
- Thêm `createRoleplaySession`, `sendRoleplayTurn`, `listRoleplaySessions`, `getRoleplaySession` trong `client.ts`.
- Màn hình chọn kịch bản thêm khối **"Hội thoại trước đây"**: 20 cuộc gần nhất (kịch bản, số lượt, câu cuối, thời gian), nút "Xem thêm" dùng `page`.
- Bấm vào 1 cuộc: nạp turns vào `lines`, nói tiếp bằng `sendRoleplayTurn` (backend tự lấy history, frontend không gửi `history` nữa).
- Backend chưa có các endpoint này (404) hoặc offline: ẩn khối lịch sử, chat vẫn dùng `POST /api/roleplay` như cũ.
- Đây là chỗ bài N+1 ở mục 3.5 có ý nghĩa thật: API danh sách chính là API màn hình này gọi.

Phần frontend dùng chung cho mọi PR có mã lỗi mới (làm 1 lần ở PR đầu tiên cần tới):
- `src/api/client.ts`: thêm giá trị vào `ApiErrorKind`, map `code` → kind trong `request()` (cạnh dòng `ai_disabled`/`ai_failed`).
- `src/i18n/vi.ts`: thêm câu tiếng Việt vào `vi.backend.errors`. TypeScript sẽ báo lỗi nếu thiếu, vì `apiErrorMessage` tra theo `kind`.
- Luật CLAUDE.md: chữ trên UI bằng tiếng Việt; mọi lời gọi đi qua `client.ts`; **không có backend thì màn hình vẫn chạy như cũ**.

---

## 2. Phase A: chuyển progress sang DB (PR 1)

### 2.1. Thiết kế

- Tách `ProgressStore` thành **interface** + 2 implementation:
  - `FileProgressStore` (code hiện tại, đổi tên), `@Profile("!db")`
  - `JpaProgressStore`, `@Profile("db")`
- `application.yml` mặc định **tắt** auto-config DB:
  ```yaml
  spring:
    autoconfigure:
      exclude:
        - org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
        - org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
        - org.springframework.boot.autoconfigure.flyway.FlywayAutoConfiguration
  ```
  `application-db.yml` bật lại (`spring.autoconfigure.exclude: []`), khai báo datasource, `jpa.hibernate.ddl-auto: validate`, `jpa.open-in-view: false`, Hikari `maximum-pool-size: 3`.
  > Tự kiểm: chạy thử xem profile override list `exclude` có đúng như mong đợi không. Nếu không, đổi sang `@ConditionalOnProperty` + cấu hình tay, và ghi lại vì sao.
- Dependency thêm: `spring-boot-starter-data-jpa`, `org.postgresql:postgresql` (runtime), `flyway-core` + `flyway-database-postgresql`, test: `spring-boot-testcontainers`, `org.testcontainers:postgresql`, `org.testcontainers:junit-jupiter`.

### 2.2. Schema (Flyway `V1__progress.sql`)

```sql
CREATE TABLE progress_snapshot (
    id          SMALLINT    PRIMARY KEY CHECK (id = 1),   -- app 1 người dùng: đúng 1 dòng
    progress    JSONB       NOT NULL,
    version     BIGINT      NOT NULL,
    updated_at  TIMESTAMPTZ NOT NULL
);
```

### 2.3. Entity

```java
@Entity
@Table(name = "progress_snapshot")
class ProgressSnapshotEntity {
    @Id Short id;                                  // luôn = 1
    @JdbcTypeCode(SqlTypes.JSON) JsonNode progress; // kiểm chứng: Hibernate 6 map JsonNode ↔ JSONB được không
    @Version long version;
    Instant updatedAt;
}
```

### 2.4. Hành vi API

| Request | Hiện tại | Sau Phase A |
|---|---|---|
| `GET /api/progress` khi chưa có dữ liệu | 404 | 404 (giữ nguyên) |
| `GET /api/progress` | `{progress, updatedAt}` | `{progress, updatedAt, version}` (thêm field, frontend cũ bỏ qua được) |
| `PUT /api/progress` không có `version` | ghi đè | ghi đè (giữ nguyên, last write wins) |
| `PUT /api/progress` có `version` khác với DB | — | **409** `{"error":"conflict", ...}` |
| Body > `app.progress.max-bytes` | như cũ | như cũ |

Field `version` trong PUT là **tuỳ chọn** để frontend cũ không hỏng (đúng nguyên tắc SP24 / Q23: chỉ thêm, không đổi).

### 2.5. Việc phải tự tay làm và ghi lại

- [ ] Đọc log SQL khi `save()` một entity có `@Id` gán tay: Hibernate chạy `SELECT` trước rồi mới `INSERT`/`UPDATE`. Vì sao? (`isNew()`, `persist` vs `merge`). Liên quan C1
- [ ] Bắt `ObjectOptimisticLockingFailureException` ở đâu và đổi sang 409: service hay `ApiExceptionHandler`?
- [ ] Hai request PUT cùng lúc, cùng `version`: viết test chứng minh đúng 1 cái thắng, 1 cái 409
- [ ] Ghi vào [phong-van-java-sql.md](phong-van-java-sql.md) bảng ⚠️ nếu câu C7 trả lời chưa trôi

---

## 3. Phase B: lưu lịch sử roleplay (PR 2, phần luyện N+1)

### 3.1. Schema (`V2__roleplay.sql`)

```sql
CREATE TABLE roleplay_session (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    scenario    VARCHAR(500),
    created_at  TIMESTAMPTZ NOT NULL,
    updated_at  TIMESTAMPTZ NOT NULL,
    version     BIGINT      NOT NULL
);

CREATE TABLE roleplay_turn (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    session_id  BIGINT      NOT NULL REFERENCES roleplay_session(id) ON DELETE CASCADE,
    seq         INT         NOT NULL,
    role        VARCHAR(10) NOT NULL CHECK (role IN ('client', 'user')),
    text        VARCHAR(1000) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL,
    UNIQUE (session_id, seq)
);
-- Không cần thêm index (session_id): UNIQUE (session_id, seq) đã tạo index bắt đầu bằng session_id. Tự giải thích vì sao (S2).
```

### 3.2. Entity

- `RoleplaySession` `@OneToMany(mappedBy = "session", cascade = ALL, orphanRemoval = true) @OrderBy("seq") List<RoleplayTurn> turns`
- `RoleplayTurn` `@ManyToOne(fetch = LAZY) RoleplaySession session`
  > `@ManyToOne` mặc định là **EAGER**. Phải ghi `LAZY` rõ ràng. Tự kiểm bằng log SQL.
- Helper `session.addTurn(role, text)` giữ đồng bộ 2 chiều và tự tăng `seq`.

### 3.3. API mới (không đụng `POST /api/roleplay` hiện có)

| Endpoint | Làm gì |
|---|---|
| `POST /api/roleplay/sessions` `{scenario}` | Tạo session, trả `{id}` |
| `POST /api/roleplay/sessions/{id}/turns` `{message}` | Lấy history **từ DB** → gọi AI → lưu lượt user + lượt client. Trả `RoleplayResponse` như cũ |
| `GET /api/roleplay/sessions?page=0&size=20` | Danh sách: `id, scenario, turnCount, lastText, updatedAt`, mới nhất trước |
| `GET /api/roleplay/sessions/{id}` | Chi tiết session + toàn bộ turns |
| Session không tồn tại | 404 `{"error":"not_found", ...}` |

### 3.4. Ranh giới transaction (điểm quan trọng nhất, nối với SP30 và timeout story)

Lời gọi AI mất tới 90 giây (`AI_TIMEOUT`). **Không được** bọc nó trong `@Transactional`: giữ connection 90 giây trong khi pool chỉ có 3.

```
turns(id, message):
  1. tx ngắn (readOnly):  đọc session + turns → dựng history (DTO, không trả entity ra ngoài)
  2. KHÔNG có tx:         gọi tutor.roleplay(...)  (≤ 90 s)
  3. tx ngắn:             load lại session, addTurn(user), addTurn(client), save; @Version chặn 2 request ghi chồng
```

- [ ] Vì sao bước 1 và 3 phải ở **bean khác** (hoặc dùng `TransactionTemplate`) chứ không phải 2 method `@Transactional` gọi nhau trong cùng class? (SP12, self-invocation)
- [ ] AI lỗi ở bước 2 thì DB không có gì thay đổi. Bước 3 lỗi (409) thì đã tốn tiền gọi AI: chấp nhận hay xử lý? Ghi quyết định vào PR

### 3.5. Bài tập N+1 (làm theo thứ tự, ghi số vào bảng)

Seed 50 session × 10 turn trong test.

| # | Cách viết `GET /api/roleplay/sessions` | Số câu SQL | Ghi chú |
|---|---|---|---|
| 1 | `findAll(pageable)` rồi `session.getTurns().size()` trong vòng lặp | `___` | Kỳ vọng 1 + N |
| 2 | `@EntityGraph(attributePaths = "turns")` + `Pageable` | `___` | Đọc cảnh báo "firstResult/maxResults specified with collection fetch; applying in memory". Vì sao nguy hiểm? |
| 3 | `default_batch_fetch_size: 50` | `___` | So với `<foreach>` IN ở Q9 dự án công ty |
| 4 | DTO projection: `select new ...SessionSummary(s.id, s.scenario, count(t), max(t.createdAt)) ... group by` | `___` | Cách nên dùng cho màn danh sách |
| 5 | Phân trang 2 bước: lấy page id trước, rồi `JOIN FETCH ... where s.id in :ids` | `___` | Cách dùng khi thật sự cần cả entity con |

- [ ] Viết test **khẳng định số câu SQL** (Hibernate `Statistics.getPrepareStatementCount()` hoặc datasource-proxy), để N+1 không quay lại khi ai đó sửa code
- [ ] Bật `open-in-view: true` rồi `false`, gọi `getTurns()` ngoài transaction: thấy `LazyInitializationException` ở trường hợp nào? Vì sao Spring Boot cảnh báo về OSIV?

---

## 4. Test

| Test | Chạy khi | Kiểm gì |
|---|---|---|
| `ApiIntegrationTest` (có sẵn) | Luôn luôn, không profile `db` | File store vẫn chạy y như cũ |
| `ProgressJpaIT` | `@Testcontainers(disabledWithoutDocker = true)`, profile `db`, `PostgreSQLContainer("postgres:16")` + `@ServiceConnection` | Round-trip, 404, 409 khi sai version, JSON giữ nguyên từng byte về nội dung |
| `RoleplaySessionIT` | như trên | Tạo session, thêm turn với `FakeAiProvider` (không gọi Claude), danh sách, 404, **số câu SQL** |
| `@DataJpaTest` cho repository | như trên, `@AutoConfigureTestDatabase(replace = NONE)` | Query DTO projection, `@EntityGraph` |

Flyway chạy migration trong mọi test có DB, `ddl-auto: validate` bắt lệch giữa entity và schema.

---

## 5. Deploy (Render + Neon, như crypto-signal)

- Env mới trên Render: `SPRING_PROFILES_ACTIVE=db`, `SPRING_DATASOURCE_URL=jdbc:postgresql://<host>/<db>?sslmode=require`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` (đều `sync: false` trong `render.yaml`).
  > Neon/Supabase đưa URL dạng `postgres://user:pass@host/db`, **không** phải JDBC URL. Phải tách ra.
- Pool: `maximum-pool-size: 3` (512 MB RAM, DB free tier giới hạn connection). Liên quan S19, SP36.
- Dockerfile: bước CDS training chạy **không** có profile `db` nên archive không chứa class Hibernate. Đo thời gian khởi động trước/sau khi bật `db` (hiện tại ghi ~2,2 s) và ghi số vào PR.
- Cập nhật `backend/README.md` và mục Backend trong `CLAUDE.md` (package `progress`, profile `db`, lệnh test).

---

## 6. Câu hỏi tự kiểm tra trước khi merge

1. Vì sao `@ManyToOne` phải ghi `LAZY`? Mặc định là gì?
2. Persistence context là gì? Dirty checking xảy ra lúc nào, vì sao update không cần gọi `save()`?
3. `save()` với entity có id gán tay chạy những câu SQL nào? `persist` khác `merge` ra sao?
4. `@Version` sinh câu `UPDATE` nào? Ném exception gì, map sang HTTP gì?
5. Vì sao không gọi AI trong `@Transactional`? Nếu gọi thì pool 3 connection chịu được bao nhiêu request đồng thời?
6. 5 cách ở bảng 3.5: cách nào cho màn danh sách, cách nào cho màn chi tiết, vì sao?
7. `JOIN FETCH` + phân trang collection sai ở đâu?
8. Vì sao `ddl-auto: validate` + Flyway mà không `update`?
9. Vì sao test DB dùng Testcontainers mà không dùng H2? (C8)
10. Production dự án công ty dùng MyBatis: nếu được chọn lại thì phần nào dùng JPA, phần nào giữ MyBatis? (Q15, C1)

## 7. Kể khi phỏng vấn

Sau khi xong, thêm vào [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) mục 4 (dòng JPA/Hibernate):

> "Production em dùng MyBatis. Để nắm JPA, em chuyển phần lưu trữ của side project sang Spring Data JPA + Postgres: giữ DB là tuỳ chọn qua profile, Flyway quản lý schema, optimistic lock cho sync nhiều thiết bị. Em cố tình tạo N+1 ở API danh sách, đo được `___` câu SQL, rồi so 4 cách sửa; cuối cùng dùng DTO projection, còn `___` câu, và có test chặn N+1 quay lại. Em cũng tách lời gọi AI 90 giây ra khỏi transaction để không giữ connection."

## 8. Thứ tự làm (khớp tuần 1 roadmap mới)

| Ngày | Việc |
|---|---|
| 14–15/12 | Phase A: interface + profile + Flyway V1 + entity, test file store vẫn xanh |
| 16–17/12 | Phase A: `JpaProgressStore`, 409, Testcontainers IT. Mở PR 1, tự review theo mục 6 câu 2–4, 8–9 |
| 18–19/12 | Phase B: schema V2, entity, API tạo session + thêm turn, ranh giới transaction |
| 20/12 | Phase B: bảng N+1 (5 cách), test đếm SQL. Mở PR 2, trả lời câu 1, 5–7 |
| sau merge | Deploy Render + Neon, đo thời gian khởi động, điền mục 7 |
