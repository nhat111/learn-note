# Spec: korean-practice, nhánh `perf/load-test` + bài Oracle

> 11/12/2026. Bù phần **Performance Tuning + Oracle** trong [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) (mục 3: 🟡 thiếu số đo) bằng đo đạc thật: load test, `EXPLAIN`, thread dump, heap dump, và dựng lại 2 sự cố của dự án công ty trên Oracle.
> Làm sau [spec JPA](spec-korean-practice-jpa.md) và [spec resilience](spec-korean-practice-resilience.md) (dùng lại `compose.yaml`).
> Cần: Docker trên máy bro (Oracle Free cần khoảng 2 GB RAM).

> **Quy định khi mở PR trên korean-practice** (thêm 13/12): merge vào `master` là lên production ngay, nên mỗi PR làm theo mục "Review guide for every PR" trong `CLAUDE.md` của korean-practice:
> - Cuối mô tả PR có mục **"Hướng dẫn review"** (tiếng Việt): Tóm tắt · Giả định của test · Đọc file nào · Rủi ro · Kiểm tra sau khi merge · Câu hỏi tự kiểm tra (đáp án trong `<details>`).
> - Đụng auth, CORS, secret của backend hoặc cách lưu tiến độ (`ProgressStore`, đồng bộ) thì rủi ro là **`cao`**, ghi ngay dòng đầu mô tả PR.
> - CI **Backend tests** là check bắt buộc trên `master` (bật 13/12): CI đỏ thì không merge, sửa cho xanh chứ không bỏ qua test.

---

## 0. Chức năng người dùng thấy

**Không có.** Nhánh này là đo đạc, không phải tính năng: không merge code đo vào luồng chính ngoài profile `perf` và các bản sửa có số chứng minh (ví dụ index cho API danh sách hội thoại ở P1). Thứ mang ra được là bảng số ở mục 7 để kể khi phỏng vấn. Nếu một bản sửa ở P1–P3 làm màn hình **Lịch sử hội thoại** nhanh hơn thấy rõ, ghi số đó vào mô tả PR như lợi ích cho người dùng.

---

## 1. Spec 5 dòng

```
Mục tiêu:   Có số đo thật (p95, số query, thread/connection đang chờ, heap) cho 5 tình huống hiệu năng,
            và dựng lại được N+1 + MERGE/khoá dòng của dự án công ty trên Oracle.
Ràng buộc:  Mọi thay đổi đều có số trước/sau, đo cùng điều kiện (cùng dữ liệu seed, cùng giới hạn CPU/RAM).
            Không đưa code hay dữ liệu thật của công ty vào repo: chỉ dựng lại mô hình.
Không làm:  Không tối ưu khi chưa đo. Không đổi 2 thứ cùng lúc trong 1 lần đo.
Xong khi:   Bảng kết quả mục 7 điền đủ; 2 câu chuyện công ty có bản dựng lại kèm execution plan.
Kiểm tra:   Kể lại từng tình huống theo khung 6 bước (mục 2) không cần nhìn note.
```

## 2. Khung điều tra dùng cho mọi tình huống

(Đúng khung SP40 và case "200 ms lên 5 giây" trong bản JD.)

1. Phạm vi: API nào, từ lúc nào, tải bao nhiêu
2. Phân rã thời gian: app / DB / dịch vụ ngoài (log `traceId` + thời gian từng đoạn)
3. DB: câu SQL chậm, execution plan, khoá
4. App: thread pool, connection pool, GC
5. Sửa **1 thứ**, có kiểm soát
6. Đo lại với cùng load test, ghi trước/sau

---

## 3. Chuẩn bị (PR 1)

- `backend/perf/compose.yaml` (kế thừa compose của spec resilience): `postgres:16`, `app` (`cpus: 0.5`, `mem_limit: 512m`, giống Render free), không cần nginx.
- **Profile `perf`**: `FakeAiProvider` trả kết quả cố định sau `app.ai.fake-delay` (mặc định 2 s). Không gọi Claude thật khi load test (tiền + không ổn định).
- Seed: script SQL tạo **10.000 session × 20 turn** (`generate_series`), chạy một lần.
- Load test bằng **k6** (`grafana/k6` chạy trong Docker, không cần cài): `perf/k6/*.js`, mỗi tình huống một file. Kết quả `--summary-export` lưu vào `perf/results/<ngày>-<tình-huống>.json`.
- Actuator mở `metrics`, `threaddump`, `heapdump` (chỉ trong profile `perf`, hoặc chỉ `ADMIN` theo spec security).

---

## 4. Năm tình huống trên Postgres (PR 2, mỗi tình huống 1 commit)

### P1. API danh sách chậm khi dữ liệu lớn: index + `EXPLAIN ANALYZE`
- Tải: 20 VU gọi `GET /api/roleplay/sessions?page=N` trong 1 phút, N ngẫu nhiên tới trang 400.
- Đo: p95, rồi `EXPLAIN (ANALYZE, BUFFERS)` câu SQL mà Hibernate sinh ra (lấy từ log).
- Thử: index `roleplay_session(updated_at DESC)`; rồi **keyset pagination** (`WHERE updated_at < :cursor`) thay cho `OFFSET`.
- Câu cần trả lời: vì sao trang 400 chậm hơn trang 1 với `OFFSET`? Liên hệ Q19 (phân trang Oracle) và S2.

### P2. N+1 dưới tải
- Dùng cách 1 (N+1) và cách 4 (DTO projection) của bảng N+1 trong spec JPA, chạy cùng load test.
- Đo: p95, **số query mỗi request** (Hibernate statistics), `hikaricp.connections.active`.
- Kết luận dạng: "N+1 ở 1 người dùng chỉ chậm `___` ms, nhưng dưới 20 VU thì p95 là `___` vì `___`".

### P3. Pool cạn: gọi việc chậm trong transaction
- Cố tình làm sai trên một nhánh thử: bọc lời gọi AI (`fake-delay` 5 s) trong `@Transactional`. `maximum-pool-size: 3`.
- Tải: 10 VU gọi thêm lượt roleplay + 5 VU gọi `GET /api/progress`.
- Quan sát: `hikaricp.connections.pending`, lỗi `SQLTransientConnectionException: Connection is not available, request timed out after 30000ms`, **thread dump** (`jstack <pid>` hoặc `/actuator/threaddump`): bao nhiêu thread nằm ở `HikariPool.getConnection`?
- Sửa về đúng thiết kế (spec JPA mục 3.4), đo lại.
- Câu cần trả lời: pool size bao nhiêu là hợp lý cho 0,5 CPU? Vì sao tăng pool lên 50 không phải là cách sửa? (SP36, S19)

### P4. Rò bộ nhớ
- Cố tình thêm một "cache" `static Map<String, RoleplayResponse>` không giới hạn, key là message.
- Tải: 30 phút, message ngẫu nhiên. Theo dõi `jvm.memory.used{area=heap}` và `jvm.gc.pause`.
- Bật **JFR** (`-XX:StartFlightRecording`), lấy **heap dump** (`/actuator/heapdump`), mở bằng Eclipse MAT hoặc VisualVM: tìm ra `Map` đó qua "Dominator tree".
- Sửa: Caffeine có `maximumSize` + `expireAfterWrite`, hoặc bỏ cache. Câu trả lời cho J29.

### P5. GC và cờ JVM trên 512 MB
- Dockerfile đang dùng `-XX:+UseSerialGC -XX:TieredStopAtLevel=1`. So với G1 mặc định và với không giới hạn tier, dưới tải P1.
- Đo: p95, p99, thời gian khởi động, RSS. Giải thích vì sao repo chọn SerialGC + C1 cho free tier (J28, A11).

---

## 5. Bài Oracle: dựng lại 2 sự cố của dự án công ty (PR 3, thư mục `perf/oracle/`)

> Chỉ dựng **mô hình** (bảng `orders`/`order_items` tự đặt, dữ liệu sinh ngẫu nhiên). Không chép schema, tên bảng hay dữ liệu thật của khách (NDA, xem đầu [du-an-cong-ty.md](du-an-cong-ty.md)).

Môi trường: `gvenzl/oracle-free:slim` trong compose, SQL chạy bằng `sqlplus` trong container (hoặc SQL Developer). Có thể thêm một test Java nhỏ với MyBatis + Testcontainers `oracle-free` (mở rộng).

### O1. N+1 và giới hạn `IN` (Q8–Q12)
- Sinh 100.000 `orders`, 500.000 `order_items`.
- So sánh: 1 + N câu `SELECT ... WHERE order_id = :id` / một câu `JOIN` / `IN (...)` với 1.000 và 1.001 phần tử (thấy lỗi `ORA-01795`).
- Lấy plan thật: `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST'))` (chạy câu với hint `/*+ GATHER_PLAN_STATISTICS */`). Đọc được `TABLE ACCESS FULL`, `INDEX RANGE SCAN`, `NESTED LOOPS`, `HASH JOIN` (Q22).
- Xoá index `order_items(order_id)` rồi chạy lại: plan đổi thế nào?
- **Điền số vào câu chuyện N+1** nếu chưa lấy được số thật từ công ty: nói rõ đây là số **dựng lại**, không phải số production.

### O2. `MERGE` trong stored procedure tự `COMMIT` + khoá dòng (mục 9)
- Viết procedure `confirm_cancel(p_order_id, p_slip_no, o_result)`: `MERGE INTO` bảng slip, cập nhật trạng thái đơn, `COMMIT` bên trong, sai trạng thái thì `ROLLBACK` và trả `-1`. Mô phỏng đúng cấu trúc đã ghi ở mục 9, không chép code thật.
- Hai session sqlplus cùng gọi với **cùng** `order_id`, session 1 chưa commit (thêm `DBMS_SESSION.SLEEP(20)` trước `COMMIT`):
  - Session 2 chờ bao lâu? Xem `V$SESSION` (`BLOCKING_SESSION`, `EVENT = 'enq: TX - row lock contention'`) và `V$LOCK`.
- Gọi qua một endpoint Java nhỏ (JdbcTemplate hoặc MyBatis, có `@Transactional`), so 2 loại timeout:
  - **Timeout ở client HTTP** (`curl --max-time 10`, giống app Android): client bỏ cuộc, nhưng server và procedure **vẫn chạy tới `COMMIT`** → tái hiện "app báo timeout nhưng server vẫn cập nhật".
  - **Query timeout của JDBC** (`setQueryTimeout(10)` / `@Transactional(timeout = 10)`): driver gửi lệnh huỷ, Oracle dừng câu đang chạy (`ORA-01013`). Kiểm xem dữ liệu có đổi không, tuỳ lúc huỷ là trước hay sau `COMMIT` trong procedure.
  - Thử `@Transactional` rollback sau khi procedure đã chạy xong: không lấy lại được dữ liệu vì procedure đã tự `COMMIT` (đúng ghi chú đã sửa ở mục 9).
- Sửa thử 2 hướng, đo và ghi trade-off:
  1. `SELECT ... FOR UPDATE NOWAIT` ở đầu procedure: lỗi nhanh `ORA-00054` thay vì chờ
  2. Idempotency theo `order_id` (không sinh `slip_no` mới mỗi lần gọi): gọi lại trả kết quả cũ

---

## 6. Câu hỏi tự kiểm tra

1. p95 khác trung bình thế nào? Vì sao báo cáo p95/p99?
2. Đọc được `EXPLAIN ANALYZE` của Postgres và `DBMS_XPLAN` của Oracle: dòng nào tốn nhất, ước lượng (`E-Rows`) lệch thực tế (`A-Rows`) nghĩa là gì?
3. `OFFSET` lớn chậm vì sao? Keyset pagination đổi lại mất gì?
4. Thread dump: nhìn vào đâu để biết pool cạn, deadlock, hay chờ I/O?
5. Heap dump: shallow size khác retained size?
6. Vì sao tăng pool size không sửa được P3?
7. SerialGC vs G1: chọn cái nào cho container 512 MB, vì sao?
8. `enq: TX - row lock contention` nghĩa là gì? Tìm session đang chặn bằng view nào?
9. Vì sao `@Transactional` không rollback được procedure tự `COMMIT`?
10. Timeout ở client có dừng được câu SQL đang chạy ở DB không? Query timeout của JDBC làm gì?

## 7. Bảng kết quả (điền dần, đây là thứ mang đi phỏng vấn)

| # | Tình huống | Trước | Sau | Thay đổi |
|---|---|---|---|---|
| P1 | p95 danh sách trang sâu | `___` ms | `___` ms | index / keyset |
| P2 | p95 + số query, N+1 vs DTO | `___` / `___` | `___` / `___` | DTO projection |
| P3 | `GET /api/progress` khi pool cạn | `___` | `___` | AI ra khỏi transaction |
| P4 | Heap sau 30 phút | `___` MB | `___` MB | Cache có giới hạn |
| P5 | p99 / khởi động / RSS: Serial vs G1 | `___` | `___` | — |
| O1 | N+1 vs JOIN trên Oracle (100k đơn) | `___` | `___` | JOIN / `IN` theo lô |
| O2 | Session 2 chờ khoá | `___` s | `___` | `NOWAIT` / idempotency |

## 8. Kể khi phỏng vấn

> "Em có thói quen không tối ưu khi chưa đo. Ví dụ, em load test API danh sách với 10.000 bản ghi và giới hạn 0,5 CPU như môi trường thật: p95 từ `___` ms xuống `___` ms nhờ `___`. Em cũng tái hiện lỗi pool cạn khi gọi dịch vụ chậm bên trong transaction, đọc thread dump thấy `___` thread chờ connection. Với Oracle, em dựng lại sự cố timeout ở dự án công ty: procedure tự commit nên client timeout mà dữ liệu vẫn đổi, và dùng `V$SESSION` thấy session thứ hai chờ `enq: TX - row lock contention`."

## 9. Thứ tự làm

| Ngày | Việc |
|---|---|
| 28/12 | PR 1: compose, profile `perf`, seed, k6 |
| 29/12 | P1, P2 |
| 30/12 | P3, P4 |
| 31/12 | P5, viết incident report tiếng Anh cho P3 ([jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) mục 5.4) |
| 1–2/1 | O1, O2 trên Oracle Free |
| 3/1 | Điền bảng mục 7, trả lời mục 6, cập nhật câu chuyện N+1 và timeout trong du-an-cong-ty.md |
