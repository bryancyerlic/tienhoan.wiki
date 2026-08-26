# Nghiên cứu 4 tính năng đề xuất

> Tài liệu nghiên cứu/thiết kế. **Chưa sửa code, chưa deploy.** Mỗi mục gồm:
> hiện trạng code (file + dòng), phân tích, phương án đề xuất, các file cần sửa,
> rủi ro và ước lượng công sức.

Ngày lập: 2026-08-24

---

## Mục lục
1. [Short link cho Lazada và TikTok](#1-short-link-cho-lazada-và-tiktok)
2. [Lệnh `id` / `#id` inbox riêng từng người (có bật/tắt trong admin)](#2-lệnh-id--id-inbox-riêng-từng-người)
3. [Referral là "web" thay vì "Zalo" khi click sang Shopee (có bật/tắt)](#3-referral-là-web-thay-vì-zalo)
4. [Đồng bộ CSV không cập nhật đơn đã "chờ rút tiền" / "đã thanh toán"](#4-đồng-bộ-csv-không-ghi-đè-đơn-đã-xử-lý)

---

## 1. Short link cho Lazada và TikTok

### Hiện trạng
Việc dựng URL affiliate nằm ở `buildAffiliateUrl()` trong
`src/lib/link/link-shortener.ts` (khoảng dòng 130–158). Hàm này ĐÃ có nhánh cho
cả 4 nền tảng:

```ts
case "shopee":
  return `https://s.shopee.vn/an_redir?origin_link=${enc(url)}&affiliate_id=${affiliateId}&sub_id=${subId}`;
case "shopeefood": ... // append mmp_pid/utm_* vào url gốc
case "tiktok": {
  const sep = url.includes("?") ? "&" : "?";
  return `${url}${sep}affiliate_id=${affiliateId}&sub_id=${subId}`;
}
case "lazada":
  return `https://go.isclix.com/deep_link/${affiliateId}?url=${enc(url)}&sub1=${subId}`;
```

- Nhận diện nền tảng: `src/lib/link/platform-detector.ts`
  - `tiktok` ⇐ `tiktok.com` (bao gồm subdomain `vt.tiktok.com`)
  - `lazada` ⇐ `lazada.vn`, `lzd.co`
  - Short-URL domains cần resolve: `lzd.co`, `vt.tiktok.com`
- Affiliate ID được cấu hình ở admin (`src/app/api/admin/settings/route.ts`):
  key settings `affiliateIds`, đã hỗ trợ đủ 4 nền tảng
  (`AFFILIATE_PLATFORMS = ["shopee","shopeefood","tiktok","lazada"]`), mỗi nền
  tảng tối đa 10 ID. Fallback env: `SHOPEE_AFFILIATE_ID`, `TIKTOK_AFFILIATE_ID`,
  `ACCESSTRADE_CAMPAIGN_ID`/`LAZADA_AFFILIATE_ID` (xem `loadAffiliateIds` /
  `pickAffiliateId` trong `link-shortener.ts`).
- `shortenLink()` (cùng file) đã tự phát hiện nền tảng → gọi `buildAffiliateUrl`
  cho đúng nền tảng → lưu `links` doc → trả `shortUrl`. Nghĩa là **luồng short
  link cho tiktok/lazada đã chạy về mặt kỹ thuật**.

### Vấn đề thực sự (cần xác minh)
Đường ống đã có, nhưng **định dạng affiliate URL cho Lazada/TikTok cần được xác
nhận là ĐÚNG với chương trình affiliate thật của bạn**, vì mỗi mạng tiếp thị
liên kết (AccessTrade, TikTok Shop, Lazada Affiliate...) có format deep-link
riêng:

- **Lazada** đang giả định đi qua **AccessTrade** (`go.isclix.com/deep_link/{campaignId}`).
  - `affiliateId` cho Lazada thực chất là **campaign ID của AccessTrade**, không
    phải "affiliate id" thường. Cần đảm bảo admin nhập đúng campaign ID.
  - `sub1={subId}` là tham số tracking phụ của AccessTrade — cần xác nhận
    AccessTrade cho phép và trả lại `sub1` trong báo cáo để đối soát.
  - Nếu bạn KHÔNG dùng AccessTrade mà dùng Lazada Affiliate trực tiếp, format sẽ
    khác hẳn (ví dụ dùng `lazada.vn/...?sub_aff_id=...` hoặc link do Lazada
    Partner tạo).
- **TikTok Shop** hiện chỉ **append `affiliate_id` + `sub_id` vào URL gốc**. Đây
  là cách đơn giản nhất nhưng thường **KHÔNG đủ** để TikTok ghi nhận hoa hồng:
  - TikTok Shop affiliate thường yêu cầu link được tạo qua **TikTok Affiliate
    (Seller/Creator) hoặc một mạng trung gian**, không phải chỉ gắn query param.
  - Cần xác nhận: đối tác affiliate TikTok của bạn nhận link dạng nào? Có
    deep-link riêng (giống Shopee `an_redir`) không?

### Phương án đề xuất
Chia 2 mức:

**Mức A — nếu format hiện tại đúng với đối tác của bạn (chỉ cần bật dùng):**
- Không cần sửa code build. Chỉ cần:
  1. Vào admin → Cấu hình → nhập affiliate ID cho `tiktok` và campaign ID cho
     `lazada`.
  2. Xác minh nhận diện domain: gửi thử link `lazada.vn/...`, `lzd.co/...`,
     `tiktok.com/...`, `vt.tiktok.com/...` vào bot/`/api/shorten` và kiểm tra
     `links.affiliateUrl` sinh ra.
- Việc cần làm thêm: viết vài test đối chiếu format (property test đã có cho
  `buildAffiliateUrl`).

**Mức B — nếu cần format khác (khả năng cao với TikTok):**
- Sửa nhánh `tiktok` / `lazada` trong `buildAffiliateUrl` theo đúng deep-link
  của đối tác. Vì hàm này thuần (pure) nên dễ chỉnh + test.
- Có thể cần thêm cấu hình mới (ví dụ base deep-link URL cho từng nền tảng) vào
  settings, tương tự cách `affiliateIds` đang làm.

### File liên quan
- `src/lib/link/link-shortener.ts` — `buildAffiliateUrl`, `loadAffiliateIds`.
- `src/lib/link/platform-detector.ts` — nhận diện domain (đã đủ tiktok/lazada).
- `src/app/api/admin/settings/route.ts` + trang admin Cấu hình — nhập ID.
- `__tests__/*link*` / property test `buildAffiliateUrl`.

### Rủi ro / lưu ý
- **Không thể tự xác minh format đúng từ code** — phụ thuộc hợp đồng affiliate.
  Cần bạn cung cấp: đang dùng mạng nào cho TikTok/Lazada, và 1 link mẫu do mạng
  đó tạo để đối chiếu.
- Nếu format sai, link vẫn "chạy" (redirect tới sản phẩm) nhưng **không được
  tính hoa hồng** — lỗi âm thầm, khó phát hiện.

### Ước lượng
- Mức A: rất nhỏ (chỉ cấu hình + kiểm thử).
- Mức B: nhỏ–vừa (sửa 1–2 nhánh pure + test + có thể thêm settings).

---

## 2. Lệnh `id` / `#id` inbox riêng từng người

### Hiện trạng
- Trong `bot/bot_polling.py`, khi tin nhắn là `id` hoặc bắt đầu bằng `#`
  (dòng ~942), bot gọi `handle_command(...)`.
- Nhánh `cmd == "id"` (dòng ~1289) tạo magic link và đặt `reply`, rồi **cuối
  `handle_command` (dòng ~1427)** gửi bằng:
  ```py
  self._reply(reply, thread_id, thread_type, mention_uid=zalo_id,
              mention_name=display_name, quote_message=quote_msg)
  ```
  → `thread_id`/`thread_type` là **của nhóm** (GROUP), nên link đăng nhập hiện
  đang được **trả công khai trong nhóm** (có quote + mention).
- `self._reply()` (dòng ~2365) dựng `Message` rồi `self.send(msg,
  thread_id=..., thread_type=...)`. zlapi hỗ trợ cả `ThreadType.USER` (nhắn
  riêng tới 1 user) lẫn `ThreadType.GROUP`.
- Cơ chế bật/tắt bằng cờ boolean đã có sẵn: `_get_template_bool(key, default)`
  (dòng ~1726) đọc từ `settings.bot_templates`. Ví dụ đang dùng: `quote_reply`,
  `react_heart`.
- Phía admin, các cờ boolean được whitelist trong
  `src/app/api/admin/bot-templates/route.ts` (hiện chỉ `react_heart`,
  `quote_reply`) và render trong trang `src/app/(admin)/admin/bot-templates/page.tsx`.

### Rủi ro nghiệp vụ quan trọng
`id` trả về **magic link đăng nhập** (hiệu lực 5 phút, first-click-wins). Trả
link này **công khai trong nhóm là rủi ro bảo mật** — người khác trong nhóm có
thể bấm trước và chiếm phiên. Vì vậy **inbox riêng cho từng người là cải tiến
đúng đắn về bảo mật**, nên cân nhắc đặt mặc định BẬT.

### Phương án đề xuất
Thêm một cờ mới, ví dụ `id_dm_enabled` (mặc định `true`):

1. **Bot (`bot/bot_polling.py`)** — trong nhánh `cmd == "id"`:
   - Nếu `self._get_template_bool("id_dm_enabled", True)` và đang ở nhóm
     (`thread_type == GROUP`):
     - Gửi magic link **riêng tới người dùng**: `self._reply(reply,
       author_id, ThreadType.USER, ...)` (dùng `author_id` làm `thread_id`,
       `ThreadType.USER`).
     - Tuỳ chọn: gửi thêm 1 dòng ngắn TRONG nhóm ("Đã gửi link riêng cho bạn qua
       tin nhắn 👋") để người dùng biết mà mở hộp thoại — nhưng không kèm link.
   - Nếu tắt cờ: giữ nguyên hành vi cũ (trả trong nhóm).
   - Lưu ý kỹ thuật cần kiểm chứng: bot **có thể nhắn riêng cho user chưa từng
     kết bạn** không? Với zlapi nhắn `ThreadType.USER` tới `uidFrom` thường hoạt
     động trong ngữ cảnh cùng nhóm, **nhưng cần test thực tế** — nếu Zalo chặn
     nhắn riêng người lạ thì phải fallback về nhóm và thông báo.
2. **Admin API (`bot-templates/route.ts`)** — thêm `id_dm_enabled` vào interface
   `BotTemplates`, `DEFAULT_TEMPLATES`, và khối merge boolean:
   ```ts
   if (typeof input.id_dm_enabled === "boolean") templates.id_dm_enabled = input.id_dm_enabled;
   ```
3. **Admin UI (`bot-templates/page.tsx`)** — thêm 1 toggle "Gửi link `id` riêng
   cho từng người (inbox)".

### File liên quan
- `bot/bot_polling.py` — nhánh `cmd == "id"` (~1289) + chỗ gửi cuối
  `handle_command` (~1427); có thể tách riêng đường gửi cho `id`.
- `src/app/api/admin/bot-templates/route.ts` — whitelist cờ mới.
- `src/app/(admin)/admin/bot-templates/page.tsx` — toggle UI.

### Rủi ro / lưu ý
- **Cần test khả năng nhắn riêng của zlapi** với người dùng trong nhóm (đặc biệt
  người chưa kết bạn). Đây là điểm bất định lớn nhất.
- Nếu nhắn riêng thất bại (bị chặn), phải có fallback rõ ràng (gửi nhóm hoặc báo
  người dùng chủ động nhắn bot trước).
- Cân nhắc áp dụng cùng logic cho các lệnh khác trả magic link (`#ruttien` khi
  chưa có STK cũng trả `magic_url`).

### Ước lượng
- Vừa (bot + API + UI đơn giản), nhưng **phần test nhắn riêng zlapi có thể phát
  sinh** nếu Zalo chặn — cần thời gian thử nghiệm.

---

## 3. Referral là "web" thay vì "Zalo"

### Hiện trạng
- Khách bấm short link → `src/app/s/[code]/route.ts` → tăng `clicks` →
  **`NextResponse.redirect(link.affiliateUrl, 302)`**. Nó redirect tới đúng
  `affiliateUrl` đã lưu, **không thêm/sửa tham số gì**.
- `affiliateUrl` cho Shopee (từ `buildAffiliateUrl`):
  `https://s.shopee.vn/an_redir?origin_link=...&affiliate_id=...&sub_id=...`
  — **hiện KHÔNG có tham số nào đánh dấu kênh "web" hay "Zalo"**.
- Cột "Kênh" = "Zalo" trong file CSV Shopee (thấy ở dữ liệu import) **không do hệ
  thống mình set** — đó là Shopee tự gán dựa trên **ngữ cảnh mở link** (user
  agent / referrer / app). Khi khách bấm link **trong app Zalo**, webview Zalo
  mở → Shopee ghi nhận kênh = Zalo. Khi mở bằng trình duyệt web thường → kênh =
  web/khác.
- `order-sync.ts` / `shopee-api-sync.ts` **không đọc/không dùng** cột "Kênh" —
  chỉ đọc orderId, subId, commission, status, itemName. Nên "Kênh" hiện chỉ mang
  tính hiển thị trong báo cáo Shopee.

### Phân tích — vì sao khó
"Referral = web thay vì Zalo" **phần lớn do Shopee quyết định dựa trên
referrer/UA của trình duyệt mở link**, không phải một tham số ta gắn vào URL.
Có hai hướng:

- **Hướng A — điều khiển bằng tham số Shopee (nếu Shopee hỗ trợ):** một số
  chương trình cho phép truyền `utm_source` / `utm_medium` / `channel` vào
  `origin_link`. Nếu Shopee affiliate của bạn đọc các tham số này để phân loại
  kênh, ta có thể **chèn `utm_source=web` (hoặc bỏ dấu hiệu Zalo)** khi dựng
  affiliate URL hoặc tại bước redirect. Cần xác minh Shopee có tôn trọng chúng.
- **Hướng B — điều khiển bằng cách mở link ngoài webview Zalo:** vì Zalo mở link
  trong webview nội bộ (UA chứa "Zalo iOS/..."), Shopee gán kênh Zalo. Muốn
  thành "web", có thể ép mở bằng **trình duyệt ngoài** (ví dụ redirect qua một
  trang trung gian cố mở external browser, hoặc dùng cơ chế `intent://` /
  `googlechrome://`). Cách này phức tạp, phụ thuộc thiết bị và **thường không đáng
  tin cậy**.

### Phương án đề xuất (khả thi nhất)
Thêm một setting bật/tắt, ví dụ `referralSource` (giá trị `"web"` | `"zalo"` |
`"default"`) trong `settings`, và:

1. **Nơi chèn tham số:** tại `buildAffiliateUrl` (Shopee branch) **hoặc** tại
   redirect handler `/s/[code]` — chèn `utm_source`/`utm_medium` tương ứng vào
   `origin_link` (hoặc query của affiliate URL). Đặt ở redirect handler linh hoạt
   hơn vì đổi setting không phải tạo lại link.
2. **Admin toggle:** thêm vào `src/app/api/admin/settings/route.ts` + trang Cấu
   hình một mục "Nguồn giới thiệu (referral): Web / Zalo".
3. **Bot đăng link:** nếu muốn nhất quán, đảm bảo link bot gửi cũng đi qua `/s/`
   để redirect handler áp dụng được setting (hiện short link đã ở dạng
   `{APP_BASE_URL}/s/{code}` nên OK).

### File liên quan
- `src/app/s/[code]/route.ts` — nơi redirect, chèn tham số kênh.
- `src/lib/link/link-shortener.ts` — nếu chọn chèn lúc dựng URL.
- `src/app/api/admin/settings/route.ts` + trang Cấu hình — toggle.

### Rủi ro / lưu ý
- **Điểm bất định lớn:** liệu Shopee có phân loại kênh theo `utm_source` mình
  truyền, hay chỉ theo referrer/UA thực tế của trình duyệt? **Cần thử nghiệm
  thực tế:** tạo link có `utm_source=web`, bấm trong Zalo, chờ đơn về và xem cột
  "Kênh" trong báo cáo Shopee đổi thành gì.
- Nếu Shopee chỉ nhìn UA/referrer thì tham số URL **sẽ không đổi được kênh** —
  khi đó tính năng này về cơ bản không khả thi bằng cách gắn param, và Hướng B
  (ép mở browser ngoài) là lựa chọn duy nhất nhưng không đáng tin.
- Khuyến nghị: làm toggle + chèn `utm_source` trước (rẻ), rồi **đo thực tế** vài
  đơn để kết luận có tác dụng không.

### Ước lượng
- Phần code (setting + chèn param): nhỏ.
- Phần **xác minh hiệu quả thực tế**: cần theo dõi nhiều ngày qua báo cáo Shopee.

---

## 4. Đồng bộ CSV không ghi đè đơn đã xử lý

### Hiện trạng
Trong `src/lib/sync/order-sync.ts` (`importShopeeCsv`, khối "existing order"
~dòng 372–395):

```ts
const existingOrder = await orders.findOne({ orderId: parsed.orderId });
if (existingOrder) {
  const updateFields = {
    status: parsed.status,        // ⚠️ GHI ĐÈ vô điều kiện
    commissionGross, tax, commissionNet, systemFee, customerEarning, updatedAt,
  };
  if (parsed.itemName) updateFields.itemName = parsed.itemName;
  if (parsed.status === "paid") updateFields.paidAt = now;
  if (parsed.status === "cancelled") updateFields.cancelledAt = now;
  await orders.updateOne({ orderId: parsed.orderId }, { $set: updateFields });
  result.ordersUpdated += 1;
  continue;
}
```

- **Không có guard nào** ngăn một dòng CSV `completed` ghi đè lên đơn đang ở
  `paid` hoặc `pending_withdrawal`. → đúng vấn đề bạn nêu: đơn đã xử lý xong
  (đã chuyển sang chờ rút / đã thanh toán) sẽ bị **kéo ngược về `completed`** khi
  import lại file cũ.
- `OrderStatus` (src/lib/types): `"pending" | "completed" | "paid" |
  "pending_withdrawal" | "cancelled"`.
- Đường API sync (`src/lib/sync/shopee-api-sync.ts`, ~dòng 574) có **cùng vấn
  đề** — cũng ghi đè `status` vô điều kiện.
- Về ví tiền: nhánh update **không** gọi `addPending` (chỉ nhánh tạo mới +
  status `pending` mới cộng ví). Nhưng việc đổi status ngược sai vẫn làm **sai
  số dư khả dụng / trạng thái rút tiền** ở các bước sau vì các đơn đó đã tham gia
  luồng rút tiền.

### Phương án đề xuất
Thêm guard: **các trạng thái "đã xử lý cuối dòng đời" không bị hạ cấp bởi CSV
`completed`.** Cụ thể, coi `paid` và `pending_withdrawal` là **terminal đối với
đồng bộ** — khi đơn đang ở các trạng thái này, CSV KHÔNG được đổi `status` (và
cân nhắc không đổi cả commission).

Logic đề xuất trong khối `existingOrder`:
```
PROCESSED = {"paid", "pending_withdrawal"}
if existingOrder.status in PROCESSED and parsed.status == "completed":
    → BỎ QUA cập nhật status (giữ nguyên). Có thể vẫn cập nhật itemName nếu thiếu.
    → đếm vào một biến "skipped" để báo cáo.
else:
    → cập nhật như cũ.
```

Cân nhắc thêm (tùy quyết định nghiệp vụ):
- Có nên cho phép `cancelled` từ CSV ghi đè lên `paid`/`pending_withdrawal`
  không? (Ví dụ Shopee hủy đơn sau khi đã thanh toán — trường hợp hiếm nhưng
  cần hoàn/trừ ví). Đề xuất: **vẫn cho `cancelled` ghi đè** nhưng phải kèm xử lý
  hoàn ví (ngoài phạm vi guard đơn giản này) — hoặc để riêng cho admin xử lý tay.
- Áp dụng guard **giống hệt** ở `shopee-api-sync.ts`.

Kết quả trả về `CsvImportResult` nên thêm trường `skipped` (số đơn bị bỏ qua vì
đã xử lý) để admin thấy rõ.

### File liên quan
- `src/lib/sync/order-sync.ts` — khối `existingOrder` (~372).
- `src/lib/sync/shopee-api-sync.ts` — khối `existing` (~574).
- `src/lib/types/index.ts` — `CsvImportResult` (thêm `skipped` nếu muốn báo cáo).
- Trang admin Đồng bộ — hiển thị số "bỏ qua" nếu thêm.
- Test: `__tests__/order-sync.unit.test.ts` — thêm case "completed không ghi đè
  paid/pending_withdrawal".

### Rủi ro / lưu ý
- **Đây là thay đổi an toàn và rõ ràng nhất trong 4 mục** — logic thuần, dễ test,
  không phụ thuộc bên thứ ba.
- Cần thống nhất: `cancelled` có được ghi đè trạng thái đã xử lý không (ảnh hưởng
  hoàn ví). Nếu chưa chắc, giai đoạn 1 chỉ chặn `completed` ghi đè
  `paid`/`pending_withdrawal`, để `cancelled` cho admin xử lý tay.
- Nhớ áp dụng cả 2 đường (CSV + API sync) để tránh lệch hành vi.

### Ước lượng
- Nhỏ. Logic guard + test. Không cần thay đổi hạ tầng.

---

## Tổng kết mức độ khả thi

| # | Tính năng | Độ khó | Điểm bất định chính |
|---|-----------|--------|---------------------|
| 1 | Short link Lazada/TikTok | Nhỏ–Vừa | Format deep-link đúng với đối tác affiliate (đặc biệt TikTok) — cần link mẫu |
| 2 | `id`/`#id` inbox riêng + toggle | Vừa | zlapi có nhắn riêng được user trong nhóm không (cần test) |
| 3 | Referral "web" thay "Zalo" + toggle | Nhỏ (code) | Shopee có phân loại kênh theo param mình gắn không — **phải đo thực tế** |
| 4 | CSV không ghi đè đơn đã xử lý | Nhỏ | Quy tắc với `cancelled` (hoàn ví) — quyết định nghiệp vụ |

**Đề xuất thứ tự làm:** #4 (an toàn, giá trị cao, rõ ràng) → #2 (bảo mật magic
link) → #1 (cấu hình + xác minh format) → #3 (làm toggle + đo thực tế trước khi
kết luận).

> Cần bạn cung cấp thêm để chốt phương án:
> - Mục 1: đang dùng mạng affiliate nào cho TikTok & Lazada, và 1 link mẫu do
>   mạng đó tạo.
> - Mục 3: chấp nhận thử nghiệm `utm_source` rồi theo dõi báo cáo Shopee vài
>   ngày để xác nhận hiệu quả.
> - Mục 4: `cancelled` từ CSV có được phép ghi đè đơn đã `paid`/`pending_withdrawal`
>   (kèm hoàn ví) hay để admin xử lý tay.
