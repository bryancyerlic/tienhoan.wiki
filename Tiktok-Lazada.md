# Hướng dẫn tích hợp: TikTok Shop Partner API + Lazada Affiliate API (trực tiếp)

> Tài liệu thiết kế/hướng dẫn triển khai. **Chưa sửa code, chưa deploy.**
> Bạn đã chọn:
> - TikTok: **(B) TikTok Shop Partner Center API trực tiếp** (app_key + app_secret).
> - Lazada: **dùng Lazada Affiliate/Open Platform API trực tiếp** (bỏ AccessTrade).
>
> Ngày lập: 2026-08-29

---

## 0. Bức tranh tổng thể

Cả hai đều là tích hợp **mới hoàn toàn**, mỗi cái có **cơ chế ký request riêng**,
không dùng chung với nhau và cũng khác Shopee/AccessTrade. Điểm chung: đều tái
dùng được **khung có sẵn** của hệ thống:
- Tạo link → bọc short link `/s/{shortCode}` (như Shopee/Lazada hiện tại).
- `subId = {customerCode}-{shortCode}` để truy ngược đơn về khách.
- Đồng bộ đơn → `reconcileOrderWallet` / `creditNewOrderWallet` → vòng đời ví.
- Mẫu ký HMAC + retry/backoff đã có trong `src/lib/sync/shopee-api-sync.ts`
  (`generateHmacSignature`, `requestWithRetry`) — sao chép ý tưởng.

⚠️ **Bảo mật:** mọi app_key/app_secret/access_token lưu qua **env/settings trên
VPS**, KHÔNG hardcode, KHÔNG dán giá trị vào chat. Tài liệu này chỉ dùng tên biến.

⚠️ **Điều kiện tiên quyết (ngoài code):** cả TikTok Partner lẫn Lazada Affiliate
đều cần **tài khoản được duyệt + shop/publisher được uỷ quyền (authorize)** và
cấp `access_token`. Access token thường **hết hạn** và phải refresh — đây là
phần vận hành quan trọng nhất, xem mục 3.

---

## 1. TikTok Shop Partner Center API

### 1.1 Khái niệm & auth
- Base URL: `https://open-api.tiktokglobalshop.com` (Partner Center /
  open-api). Region VN.
- Cần: **app_key**, **app_secret** (từ Partner Center), và **access_token** lấy
  qua luồng OAuth uỷ quyền (authorize shop → nhận `auth_code` → đổi lấy
  `access_token` + `refresh_token`). Một số API affiliate cần thêm `shop_cipher`
  / `shop_id`.
- **Ký request (sign)** — chuẩn TikTok Shop Open API:
  1. Lấy tất cả query params (trừ `sign` và `access_token`) + timestamp.
  2. Sắp xếp key theo alphabet, nối thành chuỗi `key1value1key2value2...`.
  3. Bọc bằng **API path** ở đầu: `{path}` + chuỗi trên.
  4. (Với body JSON, một số version nối thêm body vào giữa.)
  5. Bọc hai đầu bằng `app_secret`: `secret + base + secret`.
  6. `sign = HMAC-SHA256(app_secret, wrapped)` → hex.
  7. Gửi kèm `sign`, `timestamp`, `app_key`, `access_token` trên query;
     header `x-tts-access-token: {access_token}` + `Content-Type: application/json`.
  → **Giống hệt ý tưởng `generateHmacSignature` của Shopee** nhưng thứ tự/sort
  khác; phải bám theo tài liệu Partner Center của bạn (endpoint "Generate
  affiliate product promotion link" và "Order/Affiliate orders").

### 1.2 API affiliate cần dùng
- **Tạo link quảng bá affiliate**: endpoint "generate affiliate product
  promotion link" (cấp product-id). Trả link + `chain_key`/tracking. Truyền
  định danh của mình (nếu API cho `sub_id`/tag) để map về khách; nếu KHÔNG cho
  gắn tag tuỳ ý thì phải **lưu map `chain_key`↔khách** trong DB lúc tạo (giống
  cách mình lưu `shortCode↔zaloId`).
- **Truy vết đơn affiliate**: endpoint "affiliate creator/partner orders" trả
  order-id + product-id + trạng thái + hoa hồng → nguồn để đồng bộ ví.
- **Resolve link `vt.tiktok.com`** → productId trước khi tạo (đã thấy productId
  trong URL ở các doc trước).

### 1.3 Việc code (khi bạn duyệt)
- `src/lib/tiktok/partner-client.ts` (mới):
  - `sign(path, params, body)` — HMAC-SHA256 theo chuẩn trên.
  - `getAccessToken()` / `refreshAccessToken()` — quản token + hết hạn (lưu
    settings key `tiktok_partner_token` gồm access/refresh/expiresAt).
  - `createPromotionLink(productUrl|productId, subTag)` → link affiliate.
  - `getAffiliateOrders(since, until, page)` → danh sách đơn.
- `src/lib/link/link-shortener.ts`: case `tiktok` gọi `createPromotionLink` thay
  vì ghép `?affiliate_id=&sub_id=` (đang sai). Lưu `productId`/`chainKey` vào
  `LinkDocument`.
- `src/lib/sync/tiktok-sync.ts` (mới): kéo `getAffiliateOrders`, map về khách,
  `createOrder`/`update` + ví. Mẫu theo `shopee-api-sync.ts` (retry/backoff).
- `bot/bot_polling.py`: bỏ nhánh chặn TikTok "đang phát triển".
- Cấu hình admin: `TIKTOK_APP_KEY`, `TIKTOK_APP_SECRET`, token (settings).

### 1.4 Rủi ro TikTok
- **Token hết hạn/refresh**: phải xử lý refresh tự động; nếu fail → tạo link/
  sync lỗi. Đây là điểm dễ vỡ nhất.
- **Ghi nhận đơn ngoài app**: TikTok ưu tiên mua in-app; link mở ngoài có thể
  rớt tracking — chạy đơn thử để đo.
- **Duyệt scope affiliate**: một số API cần category review + scope approval.
- **Sign sai**: rất dễ sai thứ tự sort/bọc secret → luôn test bằng 1 call thật
  (ví dụ "get authorized shops") trước khi làm tạo link.

---

## 2. Lazada Affiliate / Open Platform API (trực tiếp, bỏ AccessTrade)

### 2.1 Khái niệm & auth
- Base URL theo region VN: `https://api.lazada.vn/rest` (hoặc
  `api.lazada.com`/theo doc của bạn).
- Cần: **app_key**, **app_secret**, và **access_token** (luồng OAuth: authorize
  → `auth/token/create` với `auth_code` → nhận access + refresh token).
- **Ký request (sign) — chuẩn Lazada (đã xác thực từ nhiều nguồn):**
  1. Tập hợp **tất cả tham số hệ thống + tham số API** (gồm `app_key`,
     `timestamp` (mili-giây), `sign_method=sha256`, `access_token` nếu API cần),
     **trừ** `sign`.
  2. **Sắp xếp key theo alphabet.**
  3. Nối thành chuỗi `key1value1key2value2...` (không dấu phân tách).
  4. **Ghép API path vào đầu**: `base = {apiPath}{key1}{value1}...`.
     (ví dụ path `/product/get`).
  5. `sign = HMAC-SHA256(app_secret, base)` → **HEX IN HOA**.
  6. Gửi kèm query: `app_key, timestamp, sign_method=sha256, access_token, sign`.
  → Đây chính là công thức nhiều SDK Lazada dùng (xác nhận qua ví dụ công khai:
  `base_str = path + 'access_token' + token + 'app_key' + key + 'sign_method' +
  'sha256' + 'timestamp' + ts`, rồi `hash_hmac('sha256', base_str, secret)`).

### 2.2 API affiliate cần dùng
- **Tạo link tiếp thị**: endpoint affiliate "generate promotion link / get link"
  của Lazada Affiliate (nhận product URL/offer, trả tracking link). Hỗ trợ
  **sub-id** (tham số kiểu `sub_aff_id`/`sub1`) → dùng `{customerCode}-{shortCode}`.
- **Báo cáo đơn/hoa hồng**: endpoint affiliate orders/transactions → nguồn đồng
  bộ ví.
- Lưu ý: bộ API affiliate của Lazada **tách riêng** với API seller; tài khoản
  của bạn phải được bật quyền **Affiliate**.

### 2.3 Việc code (khi bạn duyệt)
- `src/lib/lazada/lazada-client.ts` (mới):
  - `sign(apiPath, params)` — HMAC-SHA256 hex-uppercase theo chuẩn 2.1.
  - `getAccessToken()`/`refreshAccessToken()` (settings key `lazada_token`).
  - `createAffiliateLink(productUrl, subId)` → tracking link.
  - `getAffiliateOrders(since, until, page)` → đơn + hoa hồng.
- `src/lib/link/link-shortener.ts`: case `lazada` **đổi** từ
  `go.isclix.com/deep_link/...` (AccessTrade) sang gọi `createAffiliateLink`.
  → Bỏ phụ thuộc `ACCESSTRADE_CAMPAIGN_ID` cho Lazada.
- `src/lib/sync/lazada-sync.ts` (mới): kéo `getAffiliateOrders` → ví.
- Cấu hình: `LAZADA_APP_KEY`, `LAZADA_APP_SECRET`, token (settings). Bỏ dùng
  AccessTrade cho Lazada.

### 2.4 Rủi ro Lazada
- **Sign hex phải IN HOA** và **timestamp mili-giây** — sai là "IncompleteSignature".
- **Access token hết hạn** → cần refresh (giống TikTok).
- **Region/base URL** phải đúng (`.vn`).
- Chuyển từ AccessTrade sang trực tiếp: **link Lazada cũ (deep_link) vẫn track
  qua AccessTrade** — chỉ link tạo MỚI mới đi trực tiếp. Không hồi tố.

---

## 3. Vấn đề chung quan trọng nhất: quản lý access_token

Cả TikTok Partner lẫn Lazada đều dùng **OAuth access_token có hạn** (khác Shopee
Open API vốn chỉ ký bằng secret). Cần một cơ chế chung:
- Lưu `{ accessToken, refreshToken, expiresAt }` trong `settings`
  (key riêng mỗi nền tảng).
- Trước mỗi call: nếu `expiresAt` gần hết → gọi refresh, lưu lại.
- Có trang admin để **khởi tạo uỷ quyền lần đầu** (dán `auth_code` sau khi
  authorize trên portal của TikTok/Lazada) → đổi lấy token.
- Nếu refresh fail → ghi log + Discord alert (tái dùng `_notify_discord`/
  health-monitor pattern) để bạn biết mà uỷ quyền lại.

Đây là phần **nhiều việc và dễ vỡ nhất**, nên tách thành bước làm đầu tiên.

---

## 4. Lộ trình đề xuất (thứ tự làm)

Vì cả hai lớn và phụ thuộc token thật, nên làm **từng nền tảng, có kiểm chứng**:

**Giai đoạn 0 — Chuẩn bị (bạn làm, ngoài code):**
- TikTok: tạo app trên Partner Center, lấy app_key/secret, authorize shop, lấy
  access_token + refresh_token. Xác nhận có scope affiliate.
- Lazada: đăng ký Lazada Open Platform + bật Affiliate, lấy app_key/secret,
  authorize, lấy token.

**Giai đoạn 1 — Nền tảng token + 1 call thử:**
- Viết client + cơ chế token cho 1 nền tảng (đề xuất **Lazada trước** vì sign
  đơn giản, tài liệu rõ). Test bằng 1 API đọc (ví dụ "get seller/affiliate
  info") để chắc sign + token đúng.

**Giai đoạn 2 — Tạo link:**
- Nối vào `buildAffiliateUrl`/`shortenLink`. Test tạo link thật cho 1 sản phẩm,
  mở thử.

**Giai đoạn 3 — Đồng bộ đơn + ví:**
- Viết sync, chạy thử, mua 1 đơn test, xác nhận đơn về đúng khách + ví đúng.

**Giai đoạn 4 — Lặp lại cho nền tảng còn lại** + bỏ chặn bot + cấu hình admin.

**Giai đoạn 5 — Verify + build + deploy** theo quy trình (tsc, test, tag mới).

---

## 5. File dự kiến đụng (tổng hợp)

Mới:
- `src/lib/tiktok/partner-client.ts`, `src/lib/sync/tiktok-sync.ts`
- `src/lib/lazada/lazada-client.ts`, `src/lib/sync/lazada-sync.ts`
- `src/lib/auth/oauth-token-store.ts` (dùng chung quản token TikTok/Lazada)
- API admin: khởi tạo/refresh uỷ quyền + chạy sync thủ công.

Sửa:
- `src/lib/link/link-shortener.ts` (case tiktok = Partner API; case lazada =
  Lazada API thay AccessTrade).
- `bot/bot_polling.py` (bỏ chặn TikTok; Lazada đã có link → trả link).
- Trang Cấu hình admin (nhập key + trạng thái token).
- `.env.example` / `docker-compose.yml` (biến mới).

---

## 6. Cần bạn cung cấp/xác nhận để mình bắt đầu code

1. **TikTok Partner**: base URL region của bạn (VN?), và bạn đã có
   **access_token + refresh_token** chưa, hay mới chỉ có app_key/app_secret
   (cần làm luồng authorize trước)?
2. **Lazada**: base URL (`api.lazada.vn/rest`?), đã bật **Affiliate API** +
   có token chưa?
3. Muốn mình **làm Lazada trước hay TikTok trước**? (đề xuất Lazada trước.)
4. Với TikTok: API tạo link của bạn có cho gắn **sub_id/tag tuỳ ý** để map về
   khách không, hay phải map bằng `chain_key`? (quyết định cách lưu DB.)

> KHÔNG dán token/secret vào chat. Khi triển khai, mình sẽ đọc chúng từ env
> trên VPS. Sau khi chốt, mình sẽ code từng giai đoạn + kiểm chứng bằng call
> thật trước khi đi tiếp.
