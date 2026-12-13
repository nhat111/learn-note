# Spec: korean-practice, nhánh `feat/spring-security`

> 11/12/2026. Bù phần **Spring Security** trong [jd-tech-lead-fpt.md](jd-tech-lead-fpt.md) (mục 3: 🟡 thiếu OAuth2 và `SecurityFilterChain` tự viết).
> Làm sau [spec JPA](spec-korean-practice-jpa.md). Bro tự viết code, AI chỉ giải thích và review.

> **Quy định khi mở PR trên korean-practice** (thêm 13/12): merge vào `master` là lên production ngay, nên mỗi PR làm theo mục "Review guide for every PR" trong `CLAUDE.md` của korean-practice:
> - Cuối mô tả PR có mục **"Hướng dẫn review"** (tiếng Việt): Tóm tắt · Giả định của test · Đọc file nào · Rủi ro · Kiểm tra sau khi merge · Câu hỏi tự kiểm tra (đáp án trong `<details>`).
> - Đụng auth, CORS, secret của backend hoặc cách lưu tiến độ (`ProgressStore`, đồng bộ) thì rủi ro là **`cao`**, ghi ngay dòng đầu mô tả PR.
> - CI **Backend tests** là check bắt buộc trên `master` (bật 13/12): CI đỏ thì không merge, sửa cho xanh chứ không bỏ qua test.

---

## 0. Hiện trạng (đọc từ code ngày 11/12)

| Thứ | Hiện tại |
|---|---|
| Xác thực | `AccessKeyFilter` (servlet filter tự viết): so header `X-Access-Key` với `APP_ACCESS_KEY` bằng `MessageDigest.isEqual`. Không set key thì mở hết |
| Đường mở | `/api/health`, request `OPTIONS` (preflight) |
| CORS | `CorsFilter` đăng ký `HIGHEST_PRECEDENCE`, đứng trước access key để 401 vẫn có header CORS (B2) |
| Giới hạn | `RequestSizeLimit` chặn body > 1 MB theo `Content-Length`. **Chưa có rate limit**: ai có URL + key có thể gọi `/api/roleplay` liên tục, tốn tiền Claude (câu tình huống 6) |
| Phân quyền | Không có: ai có key là làm được mọi thứ |
| Frontend | `client.ts` gửi `X-Access-Key` lấy từ trang Settings. **Không sửa frontend trong nhánh này** |
| Lỗi | `{error, message}`: `unauthorized`, `too_large`… |
| CI | Chưa có workflow chạy test backend (chỉ có `audio-pages.yml`, `tts.yml`) |

---

## 1. Spec 5 dòng

```
Mục tiêu:   Chuyển xác thực sang Spring Security (SecurityFilterChain), thêm JWT ngắn hạn, phân quyền 2 role,
            rate limit cho API gọi AI.
Ràng buộc:  Frontend hiện tại (gửi X-Access-Key) phải chạy y như cũ. 401 vẫn có header CORS. Mã lỗi giữ dạng
            {error, message}. Không có tài khoản người dùng, không lưu mật khẩu.
Không làm:  Không làm đăng ký/đăng nhập, không OAuth2 login với Google. Frontend chỉ sửa cho PR 3 (mục 1b).
Xong khi:   Test cũ trong ApiIntegrationTest xanh không sửa assertion; test mới cho JWT, role, 429 xanh; CI chạy trên mỗi PR.
Kiểm tra:   Vẽ được filter chain theo thứ tự thật (in ra từ log DEBUG), trả lời 10 câu ở mục 6.
```

---

## 1b. Chức năng người dùng thấy

| PR | Người dùng thấy gì | Loại |
|---|---|---|
| PR 0 (CI) | Không thấy gì | Hạ tầng: PR nào làm hỏng test thì bị chặn trước khi merge |
| PR 1 (filter chain) | Không thấy gì, app chạy y như cũ (đó chính là tiêu chí xong) | Refactor |
| PR 2 (JWT + role) | Không thấy gì | **Bài tập để học.** App không có tài khoản nên JWT + 2 role là thừa; giữ để trả lời phỏng vấn, ghi rõ điều này trong mô tả PR |
| PR 3 (rate limit) | **Giới hạn lượt dùng AI**: biết mình còn bao nhiêu lượt, hết lượt thì được báo rõ khi nào dùng lại | ✅ Chức năng thật: bảo vệ tiền API Claude |

**Frontend PR 3** (`src/api/client.ts`, `src/i18n/vi.ts`, `src/pages/AiRoleplayPage.tsx`, `src/components/AiEmailCheck.tsx`):
- Backend trả header `X-RateLimit-Remaining` trên mọi response AI thành công (nhớ thêm vào `exposedHeaders` của CORS, không thì JS không đọc được: bài B2 lần nữa).
- `client.ts`: kind mới `rate_limited`; đọc `Retry-After` để báo "Bạn đã dùng hết lượt AI. Thử lại sau {n} phút."
- Dưới ô chat và ô kiểm tra email: dòng nhỏ "Còn {n} lượt AI trong giờ này". Không có header (backend cũ) thì không hiện.

Phần frontend dùng chung cho mọi PR có mã lỗi mới (làm 1 lần ở PR đầu tiên cần tới):
- `src/api/client.ts`: thêm giá trị vào `ApiErrorKind`, map `code` → kind trong `request()` (cạnh dòng `ai_disabled`/`ai_failed`).
- `src/i18n/vi.ts`: thêm câu tiếng Việt vào `vi.backend.errors`. TypeScript sẽ báo lỗi nếu thiếu, vì `apiErrorMessage` tra theo `kind`.
- Luật CLAUDE.md: chữ trên UI bằng tiếng Việt; mọi lời gọi đi qua `client.ts`; **không có backend thì màn hình vẫn chạy như cũ**.

---

## 2. PR 0: CI cho backend (nửa ngày, làm trước)

> ✅ **Đã có (13/12):** `.github/workflows/backend.yml` (korean-practice PR #87, #88) chạy trên mọi PR, và branch protection trên `master` đã bắt buộc check "Backend tests". Còn lại để tự học: đọc file workflow và trả lời được vì sao không để bộ lọc `paths` khi check là bắt buộc, vì sao PR `auto/tts` cần `workflow_dispatch`.

`.github/workflows/backend.yml`: chạy khi `backend/**` đổi, `actions/setup-java` (Temurin 21, cache Maven), `./mvnw -B verify`.
Bật branch protection: cấm merge khi CI đỏ ([vibe-coding-hieu-qua.md](vibe-coding-hieu-qua.md) mục 1).
> Câu chuyện leadership: "em thêm CI trước khi đụng vào security, để mọi thay đổi sau có lưới an toàn".

---

## 3. PR 1: `SecurityFilterChain` thay `AccessKeyFilter`

### 3.1. Thiết kế

- Thêm `spring-boot-starter-security`. Xoá `FilterRegistrationBean` của `AccessKeyFilter` và `CorsFilter` trong `WebConfig`.
- Một `SecurityFilterChain` cho `/api/**`:
  ```java
  http.securityMatcher("/api/**")
      .cors(Customizer.withDefaults())                 // dùng CorsConfigurationSource bean (chuyển từ WebConfig)
      .csrf(AbstractHttpConfigurer::disable)           // API stateless, không dùng cookie (SP34)
      .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
      .addFilterBefore(accessKeyAuthFilter, AuthorizationFilter.class)
      .authorizeHttpRequests(a -> a
          .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
          .requestMatchers("/api/health").permitAll()
          .anyRequest().hasRole("LEARNER"))
      .exceptionHandling(e -> e
          .authenticationEntryPoint(jsonEntryPoint)    // 401 {"error":"unauthorized",...}
          .accessDeniedHandler(jsonDeniedHandler));    // 403 {"error":"forbidden",...}
  ```
- `AccessKeyAuthenticationFilter`: đọc `X-Access-Key`, so sánh constant-time (giữ cách cũ, A10), đúng thì đặt `Authentication` có `ROLE_LEARNER` vào `SecurityContextHolder`. **Không tự ghi response 401** nữa: để `AuthenticationEntryPoint` lo.
- `APP_ACCESS_KEY` trống: giữ hành vi cũ (mở hết). Cách làm: khi trống, filter gán luôn `ROLE_LEARNER` cho mọi request. Ghi rõ trong code là chỉ dành cho dev local.
- `RequestSizeLimit` giữ nguyên, nhưng phải chạy **sau** CORS. Tự kiểm: nó đang là `@Component` (servlet filter thường), vậy nó đứng trước hay sau `FilterChainProxy` của Spring Security? 413 hiện có header CORS không?

### 3.2. Việc phải tự làm và ghi lại

- [ ] Bật `logging.level.org.springframework.security=DEBUG`, gọi 1 request, chép danh sách filter theo thứ tự vào PR. Đánh dấu filter của mình nằm ở đâu
- [ ] Giải thích: `DelegatingFilterProxy` → `FilterChainProxy` → `SecurityFilterChain`. Vì sao Spring Security chỉ là **một** servlet filter nhìn từ Tomcat?
- [ ] Vì sao filter tự viết trong Spring Security **không nên** là `@Component`? (bị đăng ký 2 lần: một lần vào chain của Tomcat, một lần vào chain của Security. Cách tắt: `FilterRegistrationBean.setEnabled(false)` hoặc không để là bean)
- [ ] Test cũ `missingKeyIs401WithCorsHeaders` phải xanh không sửa. Nếu đỏ: vì sao? (đúng bài B2)

---

## 4. PR 2: JWT ngắn hạn + 2 role

### 4.1. Luồng

```
POST /api/auth/token   header X-Access-Key: <key>
  → 200 {"accessToken":"<jwt>","expiresIn":900,"roles":["LEARNER"]}

GET /api/progress      header Authorization: Bearer <jwt>
  → 200 (không cần X-Access-Key nữa)
```

- Dùng `spring-boot-starter-oauth2-resource-server`: `.oauth2ResourceServer(o -> o.jwt(...))`. Key HMAC (HS256) lấy từ env `APP_JWT_SECRET` (≥ 32 byte), tạo token bằng `NimbusJwtEncoder`, kiểm bằng `NimbusJwtDecoder.withSecretKey(...)`.
- Claim: `sub` (`learner`/`admin`), `roles`, `iat`, `exp` (15 phút), `iss`. Map `roles` → `GrantedAuthority` bằng `JwtAuthenticationConverter`.
- **Cả hai cách cùng chạy**: `X-Access-Key` (frontend hiện tại) và `Bearer` (client mới). Đây là cách đổi cơ chế xác thực mà không làm hỏng client cũ (SP24, Q23).

### 4.2. Role

| Role | Có được từ | Được làm |
|---|---|---|
| `LEARNER` | `APP_ACCESS_KEY` | Mọi API hiện có |
| `ADMIN` | `APP_ADMIN_KEY` (env mới, tuỳ chọn) | Thêm: `DELETE /api/roleplay/sessions/{id}`, `GET /api/admin/usage` (số lần gọi AI theo ngày, dùng cho spec resilience/perf), `/actuator/**` trừ `health` |

- Phân quyền theo URL trong `authorizeHttpRequests` **và** thử một chỗ bằng `@PreAuthorize("hasRole('ADMIN')")` (`@EnableMethodSecurity`). Ghi vào PR: khi nào dùng cách nào.
- So sánh với SP35 (dự án công ty: "chỉ quản lý cửa hàng mới được xác nhận huỷ"): phân quyền theo role khác phân quyền theo **dữ liệu** (quản lý cửa hàng A không được huỷ đơn cửa hàng B) thế nào?

### 4.3. Việc phải tự làm

- [ ] Token hết hạn: response trả gì? Header `WWW-Authenticate` có gì? Đổi body sang `{error:"token_expired"}` được không?
- [ ] Thử sửa 1 ký tự trong payload JWT (base64) rồi gửi: lỗi ở bước nào?
- [ ] Viết vào PR: HS256 khác RS256 ở đâu, khi nào phải dùng RS256 (nhiều service cùng kiểm token, chỉ 1 service ký: nối với System Design)
- [ ] Vì sao không có refresh token ở đây? Nếu có tài khoản thật thì refresh token lưu ở đâu, thu hồi thế nào?

---

## 5. PR 3: rate limit cho API gọi AI

- Thư viện: Bucket4j (`com.bucket4j:bucket4j_jdk17-core`), bucket lưu trong `ConcurrentHashMap` (Caffeine có hết hạn nếu muốn gọn bộ nhớ).
- Áp cho `POST /api/roleplay`, `POST /api/email/check`, `POST /api/roleplay/sessions/{id}/turns`.
- Khoá bucket: `principal` (learner/admin). Không có principal (key trống, dev) thì theo IP.
- Giới hạn từ config: `app.rate-limit.ai.capacity: 20`, `refill: 20 per 1h`, `burst: 5 per 1m`.
- Vượt: **429** `{"error":"rate_limited","message":"..."}` + header `Retry-After` (giây). CORS header phải có (lại bài B2).
- Đặt ở đâu: filter trong Security chain (sau xác thực, để biết principal) hay `HandlerInterceptor`? Chọn một, ghi lý do vào PR (B3).

Việc phải tự làm:
- [ ] IP sau proxy Render: `request.getRemoteAddr()` trả gì khi có `forward-headers-strategy: framework`? Client tự gửi `X-Forwarded-For` giả thì sao?
- [ ] Rate limit trong bộ nhớ: chạy **2 instance** thì giới hạn thực tế thành bao nhiêu? (để dành cho [spec resilience](spec-korean-practice-resilience.md) mục 5, chưa sửa ở đây)
- [ ] Test: gọi 6 lần trong 1 phút, lần 6 nhận 429 với `Retry-After`. Dùng clock giả để test không phải chờ

---

## 6. Câu hỏi tự kiểm tra trước khi merge

1. Authentication khác authorization; mỗi cái nằm ở filter nào trong chain? (SP32)
2. `SecurityContextHolder` lưu ở đâu? Liên quan `ThreadLocal` thế nào, và `@Async` thì sao? (J26, SP37)
3. Vì sao tắt CSRF được ở đây? Khi nào **không** được tắt? (SP34)
4. Vì sao CORS phải cấu hình trong Security (`.cors()`) chứ không chỉ ở `WebMvcConfigurer`?
5. 401 khác 403; ai sinh ra mỗi cái (`AuthenticationEntryPoint` vs `AccessDeniedHandler`)?
6. JWT stateless: muốn thu hồi token trước khi hết hạn thì làm gì? Cái giá là gì? (SP33)
7. Vì sao so sánh key phải constant-time? (A10)
8. Phân quyền theo URL vs `@PreAuthorize`: ưu nhược?
9. Rate limit theo IP sai ở đâu khi người dùng ở sau NAT công ty?
10. OAuth2: resource server, authorization server, client là gì? Bài này đang đóng vai nào?

## 7. Kể khi phỏng vấn

> "Backend side project ban đầu dùng một servlet filter tự viết để kiểm access key. Em chuyển sang Spring Security: `SecurityFilterChain` stateless, giữ tương thích với client cũ bằng một authentication filter cho header cũ, song song với JWT qua OAuth2 resource server; thêm role ADMIN cho các API quản trị và rate limit theo principal cho các API tốn tiền AI. Trước khi đổi, em thêm CI và giữ nguyên bộ test cũ để chứng minh không có gì bị hỏng."

## 8. Thứ tự làm

| Ngày | Việc |
|---|---|
| 21/12 | PR 0 (CI) + PR 1 (filter chain, test cũ xanh) |
| 22/12 | PR 2 (JWT, role, `@PreAuthorize`) |
| 23/12 | PR 3 (rate limit, 429), trả lời mục 6 |
