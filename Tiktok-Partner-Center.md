# Hướng dẫn chi tiết: Thiết lập TikTok Shop Partner Center (affiliate)

> Hướng dẫn **thao tác trên portal + luồng xác thực** để lấy được thứ hệ thống
> cần: `app_key`, `app_secret`, và `access_token` (có scope Affiliate) để tạo
> link affiliate + đối soát đơn.
>
> Tài liệu quy trình — **chưa sửa code, chưa deploy.** Phần code triển khai nằm ở
> `docs/nghien-cuu-tiktok-partner-lazada-truc-tiep.md`.
>
> Ngày lập: 2026-08-29

---

## 0. Bức tranh: bạn cần lấy được 3 thứ

1. **app_key + app_secret** — từ App bạn tạo trên Partner Center.
2. **access_token (+ refresh_token)** — lấy qua luồng uỷ quyền (authorize) shop
   hoặc partner account.
3. **Quyền/scope Affiliate** được duyệt — nếu thiếu sẽ gặp lỗi
   `105005 "you should apply auth pkg for this api"`.

Ba thứ này lấy xong thì bàn giao cho hệ thống (cấu hình qua env/settings, **không
dán vào chat**).

⚠️ **Thuật ngữ token quan trọng** (TikTok Shop phân loại theo "entity tag"):
| Loại token | Dùng cho | Định danh kèm theo |
|---|---|---|
| **Seller access token** | dữ liệu cấp seller / 1 shop | `shop_cipher` (khi thao tác 1 shop) |
| **Partner access token** | API cấp account (partner/agency) | `category_asset_cipher` cho **Affiliate Partner campaign** |
| **Creator access token** | dữ liệu của creator | — |

→ Làm affiliate kiểu **muahang.pro** (partner sinh link phân phối) thường cần
**Partner access token** + asset cipher. Làm affiliate kiểu **shop của bạn tự
chạy** thì dùng **Seller access token** + `shop_cipher`. **Xác định bạn thuộc
loại nào** trước — quyết định toàn bộ phần sau (xem mục 6).

---

## 1. Tài khoản & điều kiện tiên quyết

1. Có tài khoản **TikTok Shop Partner Center**: <https://partner.tiktokshop.com>.
   - Nếu làm **partner/agency**: đăng ký chương trình **TAP (TikTok Shop
     Affiliate Partner)** / partner để được cấp quyền affiliate.
   - Nếu làm **seller**: cần **TikTok Shop Seller** (shop VN) đã hoạt động.
2. Được duyệt **developer/app** trên Partner Center (một số scope cần "apply auth
   package" và chờ duyệt — xem mục 4).

---

## 2. Tạo App trên Partner Center (lấy app_key + app_secret)

1. Đăng nhập <https://partner.tiktokshop.com> → vào khu **Developer /
   App management** (Manage Apps).
2. Bấm **Create App** (hoặc Create a new app):
   - **App name**: ví dụ `tienhoan-affiliate`.
   - **App type**: chọn loại phù hợp (App cho affiliate/partner).
   - **Region**: chọn **Vietnam (VN)**.
3. Sau khi tạo, mở App → tab **App Information / Credentials**, ghi lại:
   - **App key** (còn gọi `app_key`).
   - **App secret** (`app_secret`) — chỉ hiện 1 lần, lưu kỹ.
   - **Service ID** (`service_id`) — dùng để dựng link uỷ quyền.
4. Cấu hình **Redirect/Callback URL** (Auth callback): trỏ về một URL của bạn để
   nhận `auth_code` sau khi shop consent. Ví dụ:
   `https://tienhoan.online/app/db-admin/tiktok/callback`
   (URL này chỉ cần nhận query `code=...` — có thể tạm dùng một trang admin để
   copy `code` bằng tay ở giai đoạn đầu).

---

## 3. Đăng ký API scope (đặc biệt: Affiliate)

1. Trong App → tab **App Scopes / API packages**.
2. Bật (subscribe) các nhóm scope cần:
   - **Affiliate** (creator/partner affiliate): để "generate promotion link" +
     "affiliate orders". Đây là nhóm **bắt buộc** cho mục tiêu của bạn.
   - **Authorization** (mặc định — để lấy token).
   - (Tuỳ mô hình) **Product** để đọc thông tin sản phẩm.
3. Một số scope affiliate cần **apply auth package** và **chờ TikTok duyệt**
   (đây là nguyên nhân lỗi `105005`). Nếu bấm gọi API mà báo 105005 → vào đây
   apply đúng package cho API đó rồi chờ duyệt.

---

## 4. Uỷ quyền (authorize) để lấy access_token

TikTok Shop dùng OAuth: shop/partner **consent** → bạn nhận `auth_code` → đổi
lấy `access_token` + `refresh_token`.

### 4.1 Dựng link uỷ quyền
Từ App → **Authorization** sẽ có sẵn "Authorization URL". Dạng:
```
https://services.tiktokshop.com/open/authorize?service_id={service_id}&state={random}
```
- Mở link này, **đăng nhập bằng tài khoản shop/partner** cần uỷ quyền → bấm
  **Authorize/Confirm**.
- TikTok redirect về **Callback URL** (mục 2.4) kèm `?code={auth_code}&state=...`.
- **Copy `auth_code`** (dùng 1 lần, hết hạn nhanh — đổi token ngay).

### 4.2 Đổi auth_code lấy access_token
Gọi API **Get Access Token** (endpoint auth, KHÔNG cần ký sign như API thường):
```
GET https://auth.tiktok-shops.com/api/v2/token/get
    ?app_key={app_key}
    &app_secret={app_secret}
    &auth_code={auth_code}
    &grant_type=authorized_code
```
Response (rút gọn):
```json
{
  "data": {
    "access_token": "...",
    "access_token_expire_in": 1699999999,
    "refresh_token": "...",
    "refresh_token_expire_in": 1699999999,
    "seller_name": "...",
    "granted_scopes": ["..."]
  }
}
```
→ Lưu `access_token`, `refresh_token`, và mốc hết hạn. **access_token thường hết
hạn (vài giờ–vài ngày)**; `refresh_token` dài hơn.

### 4.3 Refresh access_token (khi gần hết hạn)
```
GET https://auth.tiktok-shops.com/api/v2/token/refresh
    ?app_key={app_key}
    &app_secret={app_secret}
    &refresh_token={refresh_token}
    &grant_type=refresh_token
```
→ Nhận `access_token` mới. **Hệ thống phải tự làm bước này định kỳ** (đã nêu
trong doc code — `oauth-token-store`).

### 4.4 Lấy shop_cipher (nếu dùng Seller token)
Nếu bạn thao tác theo shop: gọi **Get Authorized Shops**
(`/authorization/202309/shops`) để lấy `shop_cipher` + `shop_id` → truyền vào các
API cấp shop.

---

## 5. Cách ký request cho API nghiệp vụ (sau khi có token)

Mọi API "thường" (trừ token endpoint) phải có **sign**. Chuẩn TikTok Shop Open
API:
1. Thu thập **query params** (gồm `app_key`, `timestamp` (giây), và tham số API),
   **loại trừ** `sign` và `access_token`.
2. **Sắp xếp key theo alphabet**, nối `key1value1key2value2...`.
3. Ghép **API path** vào **đầu**: `{path}` + chuỗi ở bước 2.
4. (Nếu request có body JSON và `content-type: application/json`, nối **body**
   vào sau chuỗi params — theo tài liệu endpoint.)
5. Bọc 2 đầu bằng `app_secret`: `app_secret + base + app_secret`.
6. `sign = HMAC-SHA256(app_secret, wrapped)` → **hex**.
7. Gửi kèm: query `app_key`, `timestamp`, `sign`; header
   `x-tts-access-token: {access_token}`, `Content-Type: application/json`.

> Đây là lý do nên **test 1 API đọc đơn giản trước** (vd Get Authorized Shops)
> để chắc sign đúng, trước khi làm tạo link.

---

## 6. Chọn đúng bộ API Affiliate (quan trọng — quyết định mô hình)

TikTok Shop có 3 nhóm affiliate API theo vai:
- **Affiliate Seller API** — shop của bạn mở cộng tác, theo dõi chuyển đổi từ
  affiliate của shop mình. (Bạn là **người bán**.)
- **Affiliate Partner API** — agency: sinh **product promotion link** phân phối,
  truy vết đơn theo campaign (cần `category_asset_cipher`). (Bạn là **đối tác/
  agency** — giống muahang.pro.)
- **Affiliate Creator API** — link cá nhân của creator.

**Câu hỏi chốt:** mục tiêu của bạn là *phân phối link cho nhiều khách và ăn hoa
hồng partner* (→ **Partner API**) hay *chạy affiliate cho chính shop của bạn*
(→ **Seller API**)? Chọn sai nhóm → token/cipher/endpoint khác nhau hết.

API sẽ dùng (tên tham khảo trong API Reference của bạn):
- **Generate affiliate product promotion link** (partner) hoặc tương đương —
  input product_id, output link + tracking.
- **Affiliate orders / trace orders** — input khoảng thời gian, output order_id +
  product_id + trạng thái + hoa hồng → đồng bộ về ví.

---

## 7. Checklist bàn giao cho hệ thống (khi xong portal)

Cung cấp (qua cấu hình an toàn, không phải chat):
- [ ] `TIKTOK_APP_KEY`, `TIKTOK_APP_SECRET`
- [ ] `access_token` + `refresh_token` (+ mốc hết hạn) — hoặc để hệ thống tự
      chạy luồng authorize (mục 4) qua trang admin.
- [ ] `service_id` (dựng link authorize) + Redirect URL đã đăng ký.
- [ ] Xác nhận **vai**: Partner hay Seller (mục 6).
- [ ] Nếu Seller: `shop_cipher`. Nếu Partner affiliate campaign:
      `category_asset_cipher`.
- [ ] Xác nhận scope Affiliate đã **được duyệt** (không còn lỗi 105005).
- [ ] Region = VN, base URL: API `https://open-api.tiktokglobalshop.com`,
      auth `https://auth.tiktok-shops.com`.

---

## 8. Lỗi thường gặp & cách xử lý

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `105005` "apply auth pkg" | Chưa đăng ký/duyệt scope cho API đó | Mục 3 — apply auth package, chờ duyệt |
| `Invalid signature`/sign sai | Sai thứ tự sort / thiếu path / body | Bám đúng mục 5; test API đọc trước |
| `access_token invalid/expired` | Token hết hạn | Refresh (mục 4.3); tự động hoá |
| Redirect không có `code` | Callback URL chưa khớp App | Đăng ký đúng Redirect URL (mục 2.4) |
| `shop_cipher` bị thiếu | API cấp shop cần cipher | Get Authorized Shops (mục 4.4) |
| Không có endpoint tạo link | Sai vai (Seller vs Partner) | Xác định lại vai (mục 6) |

---

## 9. Bước tiếp theo

1. Bạn hoàn tất **mục 2–4** trên portal → có app_key/secret + 1 access_token +
   biết vai (Partner/Seller).
2. Báo mình: **vai nào**, **base URL/region**, đã có **token** chưa, API tạo link
   có cho **sub_id/tag tuỳ ý** không (để map về khách) hay phải dùng
   `chain_key`/cipher.
3. Mình sẽ code theo `docs/nghien-cuu-tiktok-partner-lazada-truc-tiep.md`
   (client + ký + quản token + tạo link + sync ví), kiểm chứng bằng call thật
   từng bước — chỉ code khi bạn duyệt.

> Nhắc lại: **không dán app_secret/token vào chat.** Khi triển khai, cấu hình qua
> env/settings trên VPS.
