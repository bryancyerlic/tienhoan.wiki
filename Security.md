# Nghiên cứu bảo mật chuyên sâu — TienHoan Platform

> Tài liệu đánh giá bảo mật (security assessment). **Chỉ nghiên cứu, KHÔNG sửa
> code, KHÔNG deploy.** Dựa trên đọc mã nguồn thực tế (file + dòng). Mỗi phát
> hiện có: mô tả, mức độ, vị trí code, tác động, khuyến nghị.

Ngày lập: 2026-08-24
Phạm vi: Next.js app (admin + customer portal + API), bot Zalo & scheduler
(Python), MongoDB, nginx, hạ tầng Docker/VPS.

---

## Tóm tắt điều hành

Hệ thống có **nền tảng bảo mật khá tốt** ở lớp xác thực: bcrypt cho mật khẩu
admin, MFA TOTP bắt buộc, khóa tài khoản sau 5 lần sai, session HttpOnly +
sliding expiry, magic link single-use first-click-wins, so sánh token bot theo
kiểu constant-time, fail-closed khi thiếu secret. Đây là điểm mạnh cần giữ.

Tuy nhiên có một số **điểm cần lưu ý** xếp theo mức độ:

| Mức | Vấn đề | Khu vực |
|-----|--------|---------|
| CAO | Credentials bot (cookies/imei) lưu **verbatim, không mã hóa** dù type ghi "encrypted" | DB `bot_instances`, `scheduler_bots` |
| CAO | Secrets thật (mật khẩu Mongo, token) từng xuất hiện trong steering/scripts dạng plaintext | Ops / repo history |
| CAO | MongoDB publish cổng `127.0.0.1:27017` + auth mạnh — cần đảm bảo không lộ ra ngoài | docker-compose |
| TRUNG | `/api/shorten` **công khai, không auth** — bề mặt lạm dụng + SSRF hạn chế (fetch server-side) | `src/app/api/shorten` |
| TRUNG | Rate limiting chỉ ở nginx; nếu bypass nginx (gọi thẳng app:3000 trong mạng) thì không có giới hạn | nginx + app |
| TRUNG | Admin URL "ẩn" (`/app/db-admin`) chỉ là bảo mật-qua-che-giấu, không phải kiểm soát | middleware |
| TRUNG | CSP còn nới lỏng (`unsafe-inline`, `unsafe-eval` cho script) | nginx |
| THẤP | Magic link fingerprint do client cung cấp — chống lạm dụng yếu | magic-link |
| THẤP | Chưa thấy CSRF token cho các API dùng cookie (dựa vào SameSite=lax) | toàn API |
| THẤP | Log có thể chứa dữ liệu nhạy cảm (URL, lỗi) | bot + app |

---

## 1. Xác thực & phiên (Authentication & Session)

### 1.1 Điểm mạnh (giữ nguyên)
- **Admin login** (`src/lib/auth/admin-auth.ts`):
  - Mật khẩu verify bằng `bcryptjs.compare` (không so sánh chuỗi thô).
  - **MFA TOTP** verify với step 30s, tolerance ±1 step; nếu tài khoản có
    `totpSecret` thì **bắt buộc** cả password + TOTP đúng.
  - **Khóa tài khoản**: 5 lần sai liên tiếp → khóa 15 phút (`applyAuthAttempt`
    thuần, dễ kiểm thử). Thành công thì reset counter.
  - **Chống user enumeration**: username sai và password sai đều trả cùng thông
    báo "Invalid username or password".
  - Session token `randomBytes(32).toString("hex")` (đủ entropy), sliding
    inactivity 30 phút; hết hạn thì xóa khỏi DB.
- **Customer session / Magic link** (`src/lib/auth/magic-link.ts`):
  - Token ngẫu nhiên, TTL 5 phút, **single-use** qua
    `findOneAndUpdate({isClaimed:false, expiresAt:{$gt:now}})` (first-click-wins
    atomic — chống race để claim 2 lần).
  - Tạo link mới **vô hiệu hóa link cũ chưa dùng** của cùng customer (chỉ 1 link
    sống tại một thời điểm).
  - Session 24h, cookie HttpOnly + `secure` (khi production) + `SameSite=lax`.
- **Cookie flags**: tất cả cookie session đặt `httpOnly:true`,
  `secure: NODE_ENV==="production"`, `sameSite:"lax"`, `path:"/"` — thấy nhất
  quán ở `admin/login`, `auth/claim`, `admin/logout`, `customer/logout`.

### 1.2 Điểm cần lưu ý

**[THẤP] Browser fingerprint do client cung cấp** (`claimMagicLink`,
`src/lib/auth/magic-link.ts`):
- Magic link "khóa theo browserFingerprint" nhưng fingerprint là giá trị client
  gửi lên, có thể giả mạo. Nó chỉ tăng ma sát chứ không phải kiểm soát mạnh. Vì
  link single-use + TTL 5 phút nên rủi ro thực tế thấp, nhưng **không nên coi
  fingerprint là ràng buộc bảo mật**.
- Khuyến nghị: giữ single-use + TTL ngắn (đã tốt); không nới TTL; cân nhắc gắn
  session với IP/UA phía server thay vì tin fingerprint client (tùy chọn).

**[THẤP] Chưa có CSRF token cho API dùng cookie**:
- Các API customer (`/api/customer/*`) và admin (`/api/admin/*`) dựa vào cookie
  session. Bảo vệ CSRF hiện chỉ nhờ `SameSite=lax`. `lax` chặn hầu hết CSRF
  cross-site cho `POST` (form) nhưng **không chặn** một số kịch bản (ví dụ
  top-level GET có side-effect, hoặc trình duyệt cũ). Các mutation quan trọng
  (rút tiền, duyệt withdrawal, sửa settings) nên cân nhắc thêm CSRF token hoặc
  kiểm tra `Origin`/`Referer` header.
- Ưu tiên thấp vì đa số API mutation dùng `POST`/`PUT`/`PATCH` JSON (khó CSRF từ
  form thường), nhưng nên rà các route `GET` có side-effect.

**[TRUNG] Admin URL "ẩn" là security-through-obscurity** (`src/middleware.ts`):
- `/admin/*` bị redirect về `/app/db-admin/*`, coi như "giấu" đường admin. Đây
  **không phải kiểm soát bảo mật** — mọi route admin vẫn phải (và hiện có)
  `requireAdminFeature`. Điểm tốt: RBAC được enforce ở tầng API, không dựa vào
  URL ẩn. Cần đảm bảo **mọi** trang/route admin đều gọi `requireAdminFeature`
  (đã thấy áp dụng nhất quán ở các route đã đọc).

---

## 2. API nội bộ của Bot (`/api/bot/*`)

### 2.1 Điểm mạnh
- `requireBotAuth` (`src/lib/auth/bot-api.ts`):
  - **Fail-closed**: nếu server chưa cấu hình `BOT_API_TOKEN` → từ chối phục vụ
    (không mặc định cho qua).
  - So sánh token **constant-time-ish** (`safeEqual`: so length trước, rồi XOR
    toàn bộ không short-circuit) → tránh lộ token qua timing.
  - Parse `Authorization: Bearer` cẩn thận, trả `null` khi header xấu.

### 2.2 Điểm cần lưu ý

**[TRUNG] Token bot là secret dùng chung (shared secret), quyền rộng**:
- Bất kỳ ai có `BOT_API_TOKEN` đều gọi được `/api/bot/magic-link`,
  `/api/bot/wallet`, `/api/bot/orders`, `/api/bot/request-withdrawal`,
  `/api/bot/register`, ... **với bất kỳ `zaloId` nào** (impersonate customer:
  tạo magic link, xem ví, tạo lệnh rút tiền cho người khác).
- Rủi ro: nếu token lộ (log, env leak, image), attacker có thể tạo magic link
  cho bất kỳ khách nào → chiếm phiên portal của họ. `request-withdrawal` cũng
  đáng chú ý (dù việc thực chi vẫn cần admin duyệt).
- Khuyến nghị:
  - Xoay (rotate) `BOT_API_TOKEN` định kỳ và khi nghi ngờ lộ; dùng token dài
    ngẫu nhiên (đã có hướng dẫn `openssl rand`).
  - Đảm bảo `/api/bot/*` **chỉ truy cập được trong mạng nội bộ Docker** (bot →
    `http://app:3000`), không expose ra nginx/công khai. Kiểm tra nginx **không**
    proxy `/api/bot/*` ra ngoài (chỉ `/api/shorten`, `/api/*` chung — cần rà kỹ,
    xem mục 4).
  - Cân nhắc thêm giới hạn tần suất cho `/api/bot/magic-link` và
    `/api/bot/request-withdrawal`.

---

## 3. Link shortener công khai (`/api/shorten`) & SSRF

### 3.1 Hiện trạng
- `POST /api/shorten` **không yêu cầu auth** (dùng cho bot + trang convert-link).
  Có validate: `url` bắt buộc, ≤ 2048 ký tự, `zaloId`/`groupId` phải là string.
- Nó **gọi mạng server-side**:
  - `resolveShortUrl(url)` — chỉ follow redirect với **domain short đã whitelist**
    (`shp.ee`, `s.shopee.vn`, `lzd.co`, `vt.tiktok.com`), tối đa 10 hop, timeout
    5s, 3 lần thử. → **SSRF bị giới hạn tốt** vì chỉ resolve domain đã biết.
  - `fetchProductInfo(resolvedUrl/url, platform)` — fetch trang sản phẩm để lấy
    OG tags/commission. Đây là **fetch tới URL do người dùng cung cấp** (sau khi
    đã qua detect platform: chỉ shopee/tiktok/lazada/shopeefood). Vì platform
    phải là hợp lệ nên URL đích bị giới hạn theo domain nền tảng — **giảm SSRF**,
    nhưng cần xác nhận `fetchProductInfo` không theo redirect tới nội bộ.

### 3.2 Điểm cần lưu ý

**[TRUNG] Bề mặt lạm dụng công khai + SSRF hạn chế**:
- Vì không auth, endpoint có thể bị **spam tạo link / dò quét** (mỗi request tạo
  1 doc `links`, gọi HTTP ngoài). Rate limit hiện chỉ ở nginx
  (`shorten_limit` 2r/s + burst) — nếu gọi thẳng `app:3000` (bypass nginx trong
  mạng) thì **không giới hạn**.
- SSRF: đã hạn chế nhờ (a) resolve chỉ domain whitelist, (b) shorten chỉ nền
  tảng hợp lệ. Rủi ro còn lại: `fetchProductInfo` có thể theo redirect của trang
  nền tảng tới đích khác. Cần rà `product-info.ts`/`fetchImpl` xem có chặn
  redirect tới IP nội bộ (169.254.x, 10.x, 127.x, metadata endpoint) không.
- Khuyến nghị:
  - Thêm rate limit **ở tầng app** (không chỉ nginx) cho `/api/shorten` — vì
    nếu container app bị gọi trực tiếp trong mạng thì nginx không bảo vệ.
  - Trong `fetchProductInfo`: đặt timeout ngắn, **không follow redirect** (hoặc
    chặn redirect tới IP private/loopback/metadata), giới hạn kích thước
    response, chỉ chấp nhận `http(s)`.
  - Cân nhắc yêu cầu token bot (nhẹ) cho `/api/shorten` nếu chỉ bot + portal
    (đã đăng nhập) mới cần — nhưng trang convert-link công khai có thể cần mở.

**[THẤP] Log URL người dùng**:
- URL sản phẩm/redirect có thể được log. Không phải PII nặng, nhưng nên tránh
  log toàn bộ body/URL ở mức info trong production.

---

## 4. Nginx / TLS / hạ tầng

### 4.1 Điểm mạnh (từ cấu hình đã biết)
- TLS: nginx phục vụ cert Let's Encrypt thật (không self-signed), auto-renew
  cron. TLS 1.2/1.3, ciphers hiện đại, HSTS 1 năm + includeSubDomains.
- Security headers: `X-Content-Type-Options: nosniff`, `X-Frame-Options:
  SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, HSTS.
- Rate limit zones: `api_limit`, `shorten_limit`.
- MongoDB publish chỉ `127.0.0.1:27017` (không ra internet), auth bật bằng
  root user/password.

### 4.2 Điểm cần lưu ý

**[TRUNG] CSP còn nới lỏng**:
- CSP hiện có `script-src 'self' 'unsafe-inline' 'unsafe-eval'` và
  `img-src ... https:` (mọi HTTPS). `unsafe-inline`/`unsafe-eval` làm giảm hiệu
  quả chống XSS. Next.js cần một số inline runtime; nên tiến tới **nonce-based
  CSP** khi ổn định. `img-src https:` rộng (cần cho ảnh Shopee CDN) — chấp nhận
  được nhưng nới.
- Khuyến nghị: lộ trình siết CSP bằng nonce/hash; thu hẹp `connect-src` về đúng
  API cần thiết.

**[TRUNG] `/api/bot/*` không được lộ ra public qua nginx**:
- Cần xác nhận block `location /api/` trong nginx **không** vô tình cho phép gọi
  `/api/bot/*` từ internet. Nếu có, kẻ tấn công có token có thể gọi từ ngoài.
  An toàn hơn: chặn `/api/bot/` tại nginx (chỉ cho mạng nội bộ), vì bot gọi trực
  tiếp `app:3000` không qua nginx.

**[CAO] MongoDB & lộ cổng**:
- Publish `127.0.0.1:27017` là để ops truy cập; **phải đảm bảo VPS không forward
  cổng này ra ngoài** và firewall (ufw) chỉ mở 80/443/22. Nếu 27017 lộ ra
  internet với mật khẩu yếu → toàn bộ dữ liệu (khách, ví, credentials bot) bị
  đọc/ghi.
- Khuyến nghị: kiểm tra `ufw`/iptables trên VPS; cân nhắc bỏ hẳn publish 27017
  (chỉ dùng mạng docker nội bộ) và truy cập ops qua SSH tunnel.

---

## 5. Quản lý bí mật (Secrets) & Credentials

### 5.1 [CAO] Credentials bot KHÔNG được mã hóa
- `BotInstanceDocument.credentials` (và `SchedulerBotDocument.credentials`) có
  comment type ghi `imei: string; // encrypted`, `cookies: string; // encrypted`
  **NHƯNG thực tế lưu verbatim** (module admin bots ghi rõ: "Credentials are
  persisted verbatim (no project-level encryption-at-rest utility exists yet)").
- Tác động: cookies Zalo (`zpw_sek`, ...) + IMEI là **credentials đăng nhập
  Zalo**. Ai đọc được DB (dump backup, truy cập Mongo, lộ ảnh chứa dữ liệu) là
  chiếm được phiên Zalo của bot → gửi tin danh nghĩa bot, đọc nhóm.
- API admin che khi trả về (chỉ mask phone + boolean `hasImei/hasCookies`) —
  tốt cho lớp API, nhưng **dữ liệu trong DB vẫn plaintext**.
- Khuyến nghị:
  - Mã hóa at-rest cookies/imei bằng `ENCRYPTION_KEY` (đã có biến env dành cho
    mục đích này). Có thể dùng AES-GCM: lưu ciphertext + iv + tag; bot giải mã
    khi khởi động (cần chia sẻ key cho container bot).
  - Nếu chưa mã hóa được ngay: siết chặt quyền truy cập DB + backup (mục 6),
    coi backup là dữ liệu tối mật.
  - Cập nhật lại comment type để không gây hiểu nhầm "đã encrypted".

### 5.2 [CAO] Secrets plaintext trong tài liệu/scripts
- Trong quá trình vận hành, mật khẩu Mongo (`THAY_BANG_...`), mật khẩu SSH VPS,
  token đã xuất hiện dạng plaintext trong steering/scripts helper. Đây là rủi ro
  nếu repo bị lộ hoặc chia sẻ.
- Khuyến nghị:
  - Không commit secrets thật vào repo/scripts. Dùng biến môi trường / file
    `.env` (đã trong `.gitignore` — cần xác nhận) và secret manager.
  - Xoay các secret đã từng xuất hiện plaintext (Mongo password, BOT_API_TOKEN,
    SESSION_SECRET, mật khẩu SSH).
  - `.env` phải nằm ngoài image (đang dùng `env_file` runtime — tốt), và không
    bị COPY vào image.

### 5.3 SESSION_SECRET / ENCRYPTION_KEY
- Cần đảm bảo là chuỗi ngẫu nhiên mạnh (hướng dẫn `openssl rand` đã có), khác
  nhau giữa các môi trường, và không bị hardcode.

---

## 6. Sao lưu (Backup) & dữ liệu nhạy cảm

- Thư mục `backups/` chứa dump MongoDB — trong đó có **toàn bộ dữ liệu khách,
  ví, và credentials bot (plaintext)**. Đây là mục tiêu giá trị cao.
- Khuyến nghị:
  - Backup phải được **mã hóa** (hoặc lưu ở nơi có kiểm soát truy cập chặt).
  - Không để backup trong thư mục web-served hoặc image.
  - Xác nhận `backups/` nằm trong `.gitignore`.
  - Áp dụng vòng đời (retention) + xóa an toàn backup cũ.

---

## 7. Kiểm soát nhập liệu & tính toàn vẹn nghiệp vụ

### 7.1 Điểm mạnh
- Validation nhất quán qua `ValidationError` với giới hạn độ dài (name ≤100,
  credential ≤20k, URL ≤2048, affiliate ID ≤128, tối đa 10 ID/nền tảng...).
- Số học ví/hoa hồng có kiểm tra invariant (fee + earning = 100%).
- Dùng MongoDB driver có tham số hóa (không ghép chuỗi query) → **không có SQL
  injection**; rủi ro NoSQL injection thấp vì input được validate kiểu.

### 7.2 Điểm cần lưu ý
- **Rút tiền**: luồng `request-withdrawal` (bot) tạo lệnh, admin duyệt/chi. Cần
  đảm bảo:
  - Kiểm tra số dư server-side tại thời điểm duyệt (không tin số client gửi).
  - Idempotency: chống double-submit tạo 2 lệnh rút cùng số dư.
  - Audit log cho mọi thay đổi trạng thái tiền (đã thấy `audit_logs` cho
    settings — nên phủ cả withdrawal/order edit).
- **Đồng bộ CSV/API**: xem tài liệu `nghien-cuu-tinh-nang.md` mục 4 — cập nhật
  trạng thái đơn không guard có thể làm sai số dư; đây cũng là vấn đề toàn vẹn.

---

## 8. Bot & Scheduler (Python)

- Bot/scheduler kết nối Mongo trực tiếp bằng `MONGODB_URI` (chứa mật khẩu) —
  chỉ trong mạng docker nội bộ (tốt).
- Discord webhook: lưu trong settings; là **secret** (ai có URL webhook gửi được
  tin vào kênh admin). Nên coi là bí mật, không log, có thể xoay.
- Bot xử lý input từ nhóm Zalo (tin nhắn công khai). Cần đảm bảo:
  - Không eval/exec nội dung tin nhắn (không thấy — tốt).
  - Xử lý ảnh/QR (`pyzbar`/PIL) trên input không tin cậy: đã có guard bắt lỗi
    ảnh hỏng (đã sửa trước đó). Giữ giới hạn kích thước tải ảnh.
  - Rate/anti-spam khi trả lời (đã có TTL chống trùng URL).
- Scheduler đăng bài: input là link admin nhập (đã validate http(s) + độ dài).

---

## 9. Kiểm soát truy cập & phân quyền (RBAC)

- RBAC rõ ràng: `checkPermission(role, feature)`, "mod" bị chặn
  `settings`, `users`, `backup`. Mọi route admin gọi `requireAdminFeature`.
- Điểm cần rà: đảm bảo **không có route admin nào quên** gọi
  `requireAdminFeature` (kiểm kê toàn bộ `src/app/api/admin/**`). Các route
  scheduler mới cũng đã gate `"bots"`.
- Không có route nào tự suy quyền từ URL ẩn (tốt).

---

## 10. Checklist khuyến nghị (ưu tiên)

**Ưu tiên CAO (làm sớm):**
1. Mã hóa at-rest credentials bot/scheduler (cookies/imei) bằng `ENCRYPTION_KEY`.
2. Xoay toàn bộ secret đã từng xuất hiện plaintext (Mongo pw, BOT_API_TOKEN,
   SESSION_SECRET, SSH pw). Đảm bảo `.env`/`backups/` trong `.gitignore`.
3. Kiểm tra firewall VPS: chỉ mở 80/443/22; đảm bảo 27017 không lộ ra ngoài.
4. Mã hóa/khóa chặt truy cập thư mục `backups/`.

**Ưu tiên TRUNG:**
5. Rate limit `/api/shorten` ở tầng app (phòng bypass nginx). Cân nhắc rate limit
   `/api/bot/magic-link` + `/api/bot/request-withdrawal`.
6. Chặn `/api/bot/*` tại nginx (chỉ nội bộ).
7. Trong `fetchProductInfo`: chặn redirect tới IP nội bộ/metadata, timeout,
   giới hạn size, chỉ http(s).
8. Lộ trình siết CSP bằng nonce (bỏ `unsafe-inline`/`unsafe-eval`).
9. Audit log cho mọi mutation tiền (withdrawal, order edit).

**Ưu tiên THẤP:**
10. Cân nhắc CSRF token / kiểm tra Origin cho mutation dùng cookie; rà route GET
    có side-effect.
11. Không log URL/body nhạy cảm ở mức info trong production.
12. Xem lại việc tin `browserFingerprint` client cho magic link.

---

## Phụ lục — Vị trí code đã khảo sát

| Chủ đề | File |
|--------|------|
| Admin auth (bcrypt, MFA, lockout, session) | `src/lib/auth/admin-auth.ts` |
| Bot API token (constant-time, fail-closed) | `src/lib/auth/bot-api.ts` |
| Magic link (single-use, TTL, first-click-wins) | `src/lib/auth/magic-link.ts` |
| Cookie flags (HttpOnly/secure/SameSite) | `admin/login`, `auth/claim`, `*/logout` routes |
| Middleware (admin URL rewrite, customer guard) | `src/middleware.ts` |
| Public shorten + SSRF surface | `src/app/api/shorten/route.ts`, `src/lib/link/url-resolver.ts` |
| Settings validation + audit | `src/app/api/admin/settings/route.ts` |
| RBAC | `src/lib/auth/admin-auth.ts` (`checkPermission`), `admin-api-session.ts` |
| Bot/scheduler credentials (verbatim) | `src/lib/types` (`BotInstanceDocument`, `SchedulerBotDocument`), admin bots route note |
| Nginx TLS/headers/CSP/rate-limit | `nginx/nginx.conf`, `nginx/conf.d/tienhoan.conf` |

> Lưu ý: đây là đánh giá dựa trên đọc mã nguồn, **chưa thực hiện kiểm thử xâm
> nhập (pentest) động**. Một số kết luận (SSRF trong `fetchProductInfo`, nginx
> có lộ `/api/bot/*` không, firewall VPS) cần **xác minh thực tế** trước khi kết
> luận cuối cùng.
