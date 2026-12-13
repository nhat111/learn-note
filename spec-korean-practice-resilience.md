# Spec: korean-practice, nhánh `feat/resilience`

> 11/12/2026. Bù phần **System Design** trong [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) mục 5.1 bằng code thật: timeout, retry, circuit breaker, bulkhead, idempotency, chạy nhiều instance.
> Làm sau [spec JPA](spec-korean-practice-jpa.md) (cần bảng `roleplay_session`) và [spec security](spec-korean-practice-security.md) (cần principal cho rate limit).

> **Quy định khi mở PR trên korean-practice** (thêm 13/12): merge vào `master` là lên production ngay, nên mỗi PR làm theo mục "Review guide for every PR" trong `CLAUDE.md` của korean-practice:
> - Cuối mô tả PR có mục **"Hướng dẫn review"** (tiếng Việt): Tóm tắt · Giả định của test · Đọc file nào · Rủi ro · Kiểm tra sau khi merge · Câu hỏi tự kiểm tra (đáp án trong `<details>`).
> - Đụng auth, CORS, secret của backend hoặc cách lưu tiến độ (`ProgressStore`, đồng bộ) thì rủi ro là **`cao`**, ghi ngay dòng đầu mô tả PR.
> - CI **Backend tests** là check bắt buộc trên `master` (bật 13/12): CI đỏ thì không merge, sửa cho xanh chứ không bỏ qua test.

---

## 0. Hiện trạng và một lỗi thiết kế có sẵn

| Thứ | Hiện tại |
|---|---|
| Gọi Claude | `AiConfig.claude()`: `AnthropicOkHttpClient` với `.timeout(AI_TIMEOUT = 90s)` và `.maxRetries(2)` |
| Frontend | `client.ts` chờ AI tối đa **120 s** |
| Tomcat | `threads.max: 20` |
| Lỗi AI | `AiProviderException` → 502 `ai_failed`; `AiDisabledException` → 503 `ai_disabled`. Frontend bắt `ApiError` và quay về nội dung tĩnh |
| Instance | 1 (Render free) |

**Lỗi có sẵn cần kiểm chứng đầu tiên:** nếu timeout 90 s là **cho mỗi lần thử** thì 1 lời gọi có thể kéo tới 3 × 90 = 270 s, quá xa mốc 120 s của frontend.
Khi đó frontend báo lỗi, người dùng bấm gửi lại, trong khi server vẫn đang gọi Claude (và vẫn tính tiền). **Đây đúng là câu chuyện "app báo timeout nhưng server vẫn chạy"** ở [du-an-cong-ty.md](du-an-cong-ty.md) mục 9, nhưng lần này mình tự tái hiện và tự sửa được.

- [ ] Đọc tài liệu/code SDK để xác định `timeout` là cho mỗi lần thử hay toàn bộ. Ghi nguồn vào PR
- [ ] Tái hiện bằng `FakeHttpServer` (đã có trong test): server giả trả 529 hai lần rồi treo; đo tổng thời gian

---

## 1. Spec 5 dòng

```
Mục tiêu:   Lời gọi AI luôn kết thúc trước khi client bỏ cuộc; khi Claude hỏng thì fail nhanh, không kéo sập
            phần còn lại (progress sync); gửi lại cùng một lượt không bị tính tiền 2 lần.
Ràng buộc:  Tổng thời gian (kể cả retry) < 100 s. Không đổi response của API hiện có, chỉ thêm mã lỗi mới.
            Không thêm hạ tầng trả tiền.
Không làm:  Không tách microservice. Không thêm message queue.
Xong khi:   4 PR merge; có số đo cho từng tình huống ở mục 6; docker compose 2 instance chạy được.
Kiểm tra:   Test với FakeHttpServer cho từng tình huống lỗi; trả lời 10 câu ở mục 7.
```

---

## 1b. Chức năng người dùng thấy: **AI ổn định, không tốn tiền oan**

| PR | Người dùng thấy gì |
|---|---|
| PR 1 (timeout budget) | Chat AI không còn treo tới vài phút rồi mới báo lỗi; luôn có câu trả lời hoặc thông báo trước khi frontend bỏ cuộc (120 s) |
| PR 2 (circuit breaker + bulkhead) | Claude đang hỏng: báo **ngay** "AI tạm thời không dùng được, thử lại sau 1 phút" thay vì chờ. Đang có nhiều người dùng AI: "AI đang bận". Đồng bộ tiến độ vẫn chạy trong lúc đó |
| PR 3 (idempotency) | Mạng chập chờn, bấm gửi lại: không bị 2 câu trả lời trùng, không bị tính tiền 2 lần |
| PR 4 (2 instance) | Không thấy gì: bài tập hạ tầng, để có số và câu chuyện System Design |

**Frontend** (`src/api/client.ts`, `src/i18n/vi.ts`, `src/pages/AiRoleplayPage.tsx`):
- PR 2: kind mới `ai_unavailable`, `ai_busy`; đọc `Retry-After` để ghi số giây trong câu báo. Nút gửi khoá lại tới khi hết `Retry-After`.
- PR 3: `sendRoleplayTurn` (từ spec JPA PR 2) sinh `crypto.randomUUID()` **một lần cho mỗi tin nhắn**, gửi trong header `Idempotency-Key`; bấm "Gửi lại" sau lỗi mạng/timeout thì **dùng lại** key cũ, gõ tin mới thì sinh key mới. Nhận `in_progress` (409): chờ `Retry-After` rồi tự gửi lại 1 lần.
- Tự kiểm: tắt mạng trong DevTools ngay sau khi bấm gửi, bật lại, bấm "Gửi lại". DB chỉ có 1 cặp turn, log backend chỉ 1 lần gọi Claude.

Phần frontend dùng chung cho mọi PR có mã lỗi mới (làm 1 lần ở PR đầu tiên cần tới):
- `src/api/client.ts`: thêm giá trị vào `ApiErrorKind`, map `code` → kind trong `request()` (cạnh dòng `ai_disabled`/`ai_failed`).
- `src/i18n/vi.ts`: thêm câu tiếng Việt vào `vi.backend.errors`. TypeScript sẽ báo lỗi nếu thiếu, vì `apiErrorMessage` tra theo `kind`.
- Luật CLAUDE.md: chữ trên UI bằng tiếng Việt; mọi lời gọi đi qua `client.ts`; **không có backend thì màn hình vẫn chạy như cũ**.

---

## 2. PR 1: ngân sách thời gian (timeout budget) + retry đúng chỗ

- Thêm `resilience4j-spring-boot3` + `spring-boot-starter-aop` (annotation của Resilience4j chạy qua proxy: lại là SP12).
- Chuyển retry ra khỏi SDK: `.maxRetries(0)`, retry bằng Resilience4j để thấy và cấu hình được.
- Ngân sách:
  ```yaml
  app.ai.request-timeout: PT40S          # mỗi lần thử
  resilience4j.retry.instances.ai:
    max-attempts: 2                      # 1 lần chính + 1 lần thử lại
    wait-duration: 2s
    enable-exponential-backoff: true
    retry-exceptions: [ <lỗi mạng, 429, 5xx, 529> ]
    ignore-exceptions: [ <400, refusal, max_tokens> ]   # thử lại cũng vô ích
  resilience4j.timelimiter.instances.ai.timeout-duration: 95s   # chặn tổng
  ```
  2 × 40 s + 2 s < 95 s < 120 s của frontend. Ghi phép tính này vào comment trong `application.yml`.
- Phân loại lỗi trong `ClaudeProvider`: tách `AiProviderException` thành loại **retryable** và **không retryable** (hoặc thêm field). Refusal và `max_tokens` **không** được retry.

Việc phải tự làm:
- [ ] Vì sao retry ngay lập tức (không backoff) khi server đang quá tải lại làm nó tệ hơn? Jitter để làm gì?
- [ ] `POST /api/roleplay` có idempotent không? Retry ở phía server có an toàn không? (Có: lời gọi Claude không đổi state. Nhưng tốn tiền gấp đôi.) Đối chiếu B11
- [ ] `TimeLimiter` của Resilience4j cần `CompletableFuture`: vì sao? Code đang đồng bộ thì làm thế nào? (J25)

## 3. PR 2: circuit breaker + bulkhead

```yaml
resilience4j.circuitbreaker.instances.ai:
  sliding-window-type: COUNT_BASED
  sliding-window-size: 10
  minimum-number-of-calls: 5
  failure-rate-threshold: 50
  slow-call-duration-threshold: 60s
  slow-call-rate-threshold: 80
  wait-duration-in-open-state: 60s
  permitted-number-of-calls-in-half-open-state: 2
resilience4j.bulkhead.instances.ai:
  max-concurrent-calls: 5
  max-wait-duration: 0
```

- Circuit **mở**: trả ngay **503** `{"error":"ai_unavailable","message":"..."}` + `Retry-After: 60`, không gọi Claude. Frontend đã có đường lùi về nội dung tĩnh khi nhận lỗi.
- **Bulkhead** 5 lời gọi AI đồng thời: Tomcat chỉ có 20 thread. Không có bulkhead thì 20 request AI chậm chiếm hết thread, `GET /api/progress` và `/api/health` cũng treo theo. Vượt bulkhead: 503 `ai_busy`.
- `/api/health` thêm `aiCircuit: CLOSED|OPEN|HALF_OPEN` (chỉ thêm field).

Việc phải tự làm:
- [ ] Test: server giả lỗi 5 lần liên tiếp → lần 6 trả `ai_unavailable` trong < 50 ms và server giả **không** nhận request
- [ ] Test bulkhead: server giả treo 10 s, bắn 25 request AI + 5 `GET /api/progress` cùng lúc. Trước PR: progress có bị treo không, mất bao lâu? Sau PR: bao lâu? Ghi số
- [ ] Thứ tự decorator: Retry bọc CircuitBreaker hay ngược lại? Mặc định Resilience4j xếp thế nào (`Retry(CircuitBreaker(RateLimiter(TimeLimiter(Bulkhead(fn)))))`)? Vì sao thứ tự đó hợp lý?

## 4. PR 3: idempotency key cho lượt roleplay

Áp cho `POST /api/roleplay/sessions/{id}/turns` (endpoint mới trong spec JPA, có lưu DB).

- Client gửi header `Idempotency-Key: <uuid>` (tuỳ chọn, không có thì xử lý như cũ).
- Bảng mới (Flyway `V3__idempotency.sql`):
  ```sql
  CREATE TABLE idempotency_record (
      key          VARCHAR(64) PRIMARY KEY,
      request_hash VARCHAR(64) NOT NULL,      -- SHA-256 của (sessionId + message)
      status       VARCHAR(16) NOT NULL CHECK (status IN ('IN_PROGRESS','DONE')),
      response     JSONB,
      created_at   TIMESTAMPTZ NOT NULL
  );
  ```
- Luồng:
  1. `INSERT ... status='IN_PROGRESS'` (tx ngắn). Trùng khoá chính → đọc bản ghi:
     - `DONE` + cùng hash → trả lại `response` đã lưu, **không gọi Claude**
     - `DONE` + khác hash → 422 `idempotency_mismatch`
     - `IN_PROGRESS` → 409 `in_progress` + `Retry-After`
  2. Gọi AI (không có tx, như spec JPA mục 3.4)
  3. Lưu turns + cập nhật bản ghi thành `DONE` + `response` **trong cùng 1 transaction**
  4. AI lỗi → xoá bản ghi `IN_PROGRESS` để client thử lại được
- Dọn bản ghi > 24 giờ bằng `@Scheduled` (SP38). Nhiều instance cùng chạy job thì sao? (ShedLock hoặc chấp nhận vì `DELETE` idempotent; ghi lựa chọn)

Việc phải tự làm:
- [ ] Vì sao bước 1 dùng `INSERT` + bắt lỗi trùng khoá mà không `SELECT` trước rồi mới `INSERT`? (race giữa 2 request; S6, S7)
- [ ] Server chết giữa bước 2 và 3: bản ghi kẹt `IN_PROGRESS` mãi. Xử lý thế nào? (thời hạn cho `IN_PROGRESS`)
- [ ] So với dự án công ty: Q3 (app Android gửi lại khi mạng yếu) và câu chuyện `slip_no` sinh mới mỗi lần gọi ở mục 9. Nếu dự án công ty có idempotency key thì lỗi đó có xảy ra không?

## 5. PR 4: chạy 2 instance (docker compose) và xem cái gì hỏng

`backend/compose.yaml` (chỉ cho local):
```
postgres:16   ·   app1, app2 (cùng image, SPRING_PROFILES_ACTIVE=db, mem_limit 512m)   ·   nginx (round-robin, :8080)
```

Thử lần lượt, ghi kết quả vào bảng trong PR:

| # | Thử | Kỳ vọng hỏng | Kết quả thật | Sửa / chấp nhận |
|---|---|---|---|---|
| 1 | Profile **không** có `db` (file store), PUT progress rồi GET nhiều lần | Mỗi instance một file, GET lúc có lúc 404 | `___` | Dùng profile `db` (state ra khỏi app: stateless) |
| 2 | Rate limit 5/phút, bắn 10 request | Lọt 10 vì mỗi instance đếm riêng | `___` | Chấp nhận (ghi trade-off) hoặc bucket trong Postgres (`bucket4j-postgresql`) |
| 3 | Circuit breaker: tắt server giả | Mỗi instance tự mở circuit riêng | `___` | Chấp nhận: đúng hành vi mong muốn, giải thích vì sao |
| 4 | 2 request cùng `Idempotency-Key` vào 2 instance | DB chặn được nhờ khoá chính | `___` | — |
| 5 | Job dọn `@Scheduled` | Chạy 2 lần | `___` | ShedLock / chấp nhận |
| 6 | `docker stop app1` giữa lúc đang gọi AI | Request đó lỗi; `shutdown: graceful` có giúp không? | `___` | `spring.lifecycle.timeout-per-shutdown-phase` |
| 7 | JWT (spec security) | Cả 2 instance kiểm được vì cùng `APP_JWT_SECRET` | `___` | — |

Bảng này là **câu trả lời có số liệu** cho câu "hệ thống scale lên nhiều instance thì sao" và câu tình huống 3 trong [phong-van-java-sql.md](phong-van-java-sql.md).

## 6. Quan sát được (đi kèm từng PR)

- Actuator + Micrometer: `resilience4j.circuitbreaker.state`, `resilience4j.retry.calls`, `resilience4j.bulkhead.available.concurrent.calls`, `http.server.requests` (p95). Chỉ `ADMIN` xem được `/actuator/**` (spec security).
- Log mỗi lời gọi AI: `traceId` (MDC), số lần thử, thời gian, kết quả. Có số token thì log luôn (cần `ClaudeProvider` trả thêm `usage`).
- Sau mỗi PR, ghi 1 dòng số đo vào bảng:

| Tình huống | Trước | Sau |
|---|---|---|
| Thời gian tối đa 1 lời gọi AI khi Claude lỗi liên tục | `___` s | `___` s |
| Thời gian phản hồi khi circuit mở | `___` | `___` ms |
| `GET /api/progress` khi 25 lời gọi AI đang treo | `___` | `___` ms |
| Số lần gọi Claude khi client gửi lại cùng 1 lượt 3 lần | `___` | `___` |

## 7. Câu hỏi tự kiểm tra trước khi merge

1. Timeout, retry, circuit breaker, bulkhead: mỗi cái chống lỗi gì?
2. Tổng thời gian tối đa của 1 lời gọi AI bây giờ là bao nhiêu? Tính ra từ config.
3. Khi nào **không** được retry?
4. 3 trạng thái của circuit breaker và điều kiện chuyển trạng thái.
5. Vì sao bulkhead lại bảo vệ được API không liên quan tới AI?
6. Idempotency key: lưu ở đâu, sống bao lâu, 2 request trùng đến cùng lúc thì sao?
7. App stateless nghĩa là gì? Trong app này còn state nào nằm trong bộ nhớ?
8. Thứ gì đúng khi chạy 1 instance nhưng sai khi chạy 2? (bảng mục 5)
9. Nếu tách thành `tutor-service` và `progress-service` thì cái gì thay đổi: xác thực, transaction, deploy, debug? Vì sao **chưa** nên tách?
10. Liên hệ dự án công ty: nếu làm lại API xác nhận huỷ, đặt timeout, idempotency key và retry ở đâu?

## 8. Kể khi phỏng vấn

> "Em phát hiện lời gọi AI có thể kéo tới ~270 giây vì SDK tự retry 2 lần với timeout 90 giây mỗi lần, trong khi client chỉ chờ 120 giây: client báo lỗi mà server vẫn chạy và vẫn tính tiền, giống hệt sự cố em gặp ở dự án công ty. Em đặt lại ngân sách thời gian, chuyển retry ra Resilience4j và chỉ retry lỗi tạm thời, thêm circuit breaker để fail nhanh trong `___` ms, bulkhead để API khác không bị treo theo (từ `___` s xuống `___` ms), và idempotency key để gửi lại không bị gọi AI lần hai. Cuối cùng em chạy 2 instance bằng docker compose để kiểm những chỗ chỉ đúng khi chạy 1 instance."

## 9. Thứ tự làm

| Ngày | Việc |
|---|---|
| 24/12 | Kiểm chứng lỗi timeout (mục 0), PR 1 |
| 25/12 | PR 2 (circuit breaker, bulkhead) + số đo |
| 26/12 | PR 3 (idempotency) |
| 27/12 | PR 4 (compose 2 instance, bảng mục 5), trả lời mục 7, vẽ HLD cho [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) mục 5.1 dựa trên những gì vừa làm |
