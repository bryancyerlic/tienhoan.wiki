# Nghiên cứu 5 tính năng đề xuất (đợt 2)

> Tài liệu nghiên cứu/thiết kế. **Chưa sửa code, chưa deploy.** Mỗi mục gồm:
> hiện trạng code (file + dòng), phân tích, phương án đề xuất, file cần sửa,
> rủi ro, ước lượng công sức.

Ngày lập: 2026-08-24

---

## Mục lục
1. [Tạo đơn bằng tay tự động tính hoa hồng](#1-tạo-đơn-bằng-tay-tự-động-tính-hoa-hồng)
2. [Session sai → về trang chủ + force logout (all / user chỉ định)](#2-session-sai--về-trang-chủ--force-logout)
3. [Report log cho lệnh `id`](#3-report-log-cho-lệnh-id)
4. [Bot trả lời theo câu tự cấu hình (auto-reply)](#4-bot-trả-lời-theo-câu-tự-cấu-hình)
5. [Detect spam + lọc từ cấm + báo admin qua Discord](#5-detect-spam--lọc-từ-cấm--báo-admin)

---

## 1. Tạo đơn bằng tay tự động tính hoa hồng

### Hiện trạng
- Route `POST /api/admin/orders/create` (`src/app/api/admin/orders/create/route.ts`):
  admin phải **tự nhập cả 5 con số**: `commissionGross`, `tax`, `commissionNet`,
  `systemFee`, `customerEarning` (mỗi cái qua `parseAmount`, mặc định 0 nếu bỏ
  trống). Sau đó tự cập nhật ví theo `status`.
- **ĐÃ có sẵn công cụ tính tự động** dùng ở đồng bộ CSV:
  - `calculateCommission(grossAmount, config)` (`src/lib/cashback/cashback-engine.ts`)
    — thuần, tính: `tax = gross*taxRate`, `net = gross - tax`,
    `systemFee = net*systemFeeRate`, `customerEarning = net*customerEarningRate`.
  - `loadCommissionConfig()` — đọc `taxRate/systemFeeRate/customerEarningRate`
    từ settings (mặc định 11%/20%/80%).
- Nghĩa là **logic tính đã có và đã được kiểm thử property-based**, chỉ là route
  tạo tay chưa dùng nó.

### Vấn đề
Nhập tay 5 số dễ sai (lệch tax/fee/earning, không khớp cấu hình %), dẫn tới ví
khách sai. Không tận dụng `calculateCommission` đang có.

### Phương án đề xuất
Cho phép admin **chỉ nhập `commissionGross`** (+ chọn status, khách, mã đơn,
tên SP), hệ thống **tự tính** phần còn lại:

1. **Route** (`orders/create/route.ts`):
   - Nếu body chỉ có `commissionGross` (hoặc thêm cờ `autoCalc: true`):
     `const cfg = await loadCommissionConfig();`
     `const b = calculateCommission(commissionGross, cfg);`
     rồi dùng `b.tax / b.commissionNet / b.systemFee / b.customerEarning`.
   - Vẫn giữ đường "nhập tay đầy đủ" cho trường hợp đặc biệt (ghi đè), ví dụ khi
     admin truyền đủ 5 số thì tôn trọng số nhập.
   - Phần cập nhật ví (đã có) giữ nguyên vì nó dựa vào `customerEarning`.
2. **UI admin** (trang tạo đơn trong `src/app/(admin)/admin/orders/page.tsx`):
   - Mặc định chỉ hiện ô "Tổng hoa hồng (gross)"; hiển thị **preview** tax/net/
     fee/earning tính realtime (gọi API hoặc tính client theo % cấu hình).
   - Có nút "Nhập thủ công" để mở 5 ô nếu cần ghi đè.

### File liên quan
- `src/app/api/admin/orders/create/route.ts` — thêm nhánh auto-calc.
- `src/app/(admin)/admin/orders/page.tsx` — form tạo đơn + preview.
- Tái dùng `calculateCommission` + `loadCommissionConfig` (không sửa).

### Rủi ro / lưu ý
- **An toàn, chi phí thấp** — tái dùng logic đã kiểm thử. Chỉ cần đảm bảo giữ
  đường ghi đè thủ công để không mất linh hoạt.
- Nhớ preview đúng công thức (net = gross − tax, rồi fee/earning trên net).

### Ước lượng
- Nhỏ. Không cần hạ tầng mới.

---

## 2. Session sai → về trang chủ + force logout

### Hiện trạng
- **Về trang chủ khi session sai (ĐÃ có một phần):**
  - `src/middleware.ts` chặn các route customer bảo vệ: nếu **không có cookie**
    session → redirect `/`. Nhưng middleware **chỉ kiểm tra sự tồn tại cookie**,
    không kiểm tra token còn hợp lệ trong DB.
  - `validateSession()` (`src/lib/auth/magic-link.ts`) mới là nơi xác thực thật
    (token + `type:"customer"` + `expiresAt > now`). Dùng ở API/Server
    Component. Trả `null` nếu sai → route customer redirect về entry.
  - Khoảng trống: **cookie còn nhưng token đã bị thu hồi/hết hạn** → middleware
    vẫn cho qua (vì có cookie), chỉ tới lớp validate mới chặn. Trải nghiệm chưa
    "sạch" (một số trang có thể chớp nội dung trước khi redirect).
- **Force logout: CHƯA có.** Không có cơ chế xoá session hàng loạt. Session lưu
  ở collection `sessions` (`type`, `token`, `userId`, `expiresAt`), có TTL index
  theo `expiresAt`. Xoá document = vô hiệu session ngay lần validate kế tiếp.

### Phương án đề xuất

**(a) Chuẩn hoá "session sai → trang chủ":**
- Giữ middleware như "chốt chặn nhẹ" (có cookie mới cho vào). Đảm bảo mọi trang
  customer + API đều gọi `validateSession`/`requireCustomer` và khi `null` thì:
  - Trang: redirect `/` (đã làm ở `requireCustomerSession`).
  - API: trả 401 (đã có `requireCustomer`).
- Cân nhắc: khi validate fail ở trang, **xoá cookie** trong response để lần sau
  middleware cũng chặn sớm (tránh loop chớp trang).

**(b) Force logout — 2 mức:**
- **Toàn bộ user (all):** xoá tất cả session `type:"customer"` (và/hoặc admin):
  `sessions.deleteMany({ type: "customer" })`. Lần request kế tiếp `validateSession`
  trả `null` → về trang chủ. Đơn giản, hiệu quả tức thì.
- **User chỉ định:** xoá theo `userId` (customerId) hoặc theo `zaloId`:
  tra customer → `sessions.deleteMany({ userId: customer._id, type: "customer" })`.
  Đồng thời có thể vô hiệu magic link chưa dùng của họ.
- **Cách triển khai:**
  - API admin mới: `POST /api/admin/sessions/force-logout` với body
    `{ scope: "all" | "customer" | "admin", customerId?/zaloId? }`, gate
    `requireAdminFeature("users")` (hoặc `"settings"`).
  - UI: nút trong trang admin (Khách hàng → chi tiết: "Đăng xuất tất cả thiết bị
    của khách này"; và trang Hệ thống/Cấu hình: "Đăng xuất tất cả người dùng").
  - Ghi `audit_logs` cho hành động này (nhạy cảm).

**(c) Tuỳ chọn nâng cao — "session epoch":**
- Thay vì xoá từng document, lưu một mốc `sessionEpoch` (global và/hoặc theo
  customer). `validateSession` từ chối session tạo trước epoch. Cho phép "force
  logout all" chỉ bằng cách tăng epoch (không cần deleteMany, không đụng TTL).
  Phức tạp hơn nhưng gọn cho quy mô lớn. Giai đoạn đầu dùng `deleteMany` là đủ.

### File liên quan
- `src/lib/auth/magic-link.ts` — `validateSession` (có thể thêm kiểm tra epoch).
- `src/middleware.ts` — (tuỳ chọn) xoá cookie khi biết token hỏng.
- API mới `src/app/api/admin/sessions/force-logout/route.ts`.
- UI: trang admin Khách hàng (chi tiết) + Hệ thống.
- `sessions` collection (đã có index `token`, TTL `expiresAt`).

### Rủi ro / lưu ý
- Force logout all sẽ khiến **mọi khách phải mở lại magic link** — cân nhắc thời
  điểm dùng (ví dụ khi nghi ngờ lộ session). Nên có xác nhận 2 bước ở UI.
- Đảm bảo cũng cân nhắc admin session (có nên buộc admin đăng nhập lại không).
- Ghi audit log rõ ràng.

### Ước lượng
- Mức deleteMany + UI: nhỏ–vừa. Mức epoch: vừa.

---

## 3. Report log cho lệnh `id`

### Hiện trạng
- `bot/db.py` **đã có** `write_bot_log(instance_id, level, event, details)` ghi
  vào collection `bot_logs` (có TTL 30 ngày, index `botInstanceId`).
- API admin đọc log: `GET /api/admin/bots/[id]/logs`, và trang admin Bot có tab
  "Nhật ký".
- **NHƯNG `write_bot_log` gần như không được gọi** trong `bot_polling.py`
  (grep chỉ thấy `BOT_INSTANCE_ID` dùng ở report-group, không thấy log command).
  → Tab "Nhật ký" hầu như trống, không có dấu vết ai gõ `id`, khi nào.
- Nhánh xử lý `id` (`handle_command`, ~dòng 1289) tạo magic link + reply, nhưng
  **không ghi log**.

### Phương án đề xuất
Ghi `bot_logs` cho lệnh `id` (và có thể mở rộng các lệnh khác):

1. **Bot cần biết instance id của chính nó.** Hiện `get_bot_instance()` lấy
   instance đầu tiên; nên truyền `BOT_INSTANCE_ID` qua env (đã tham chiếu ở
   report-group) hoặc lấy từ `get_bot_instance()["_id"]` một lần lúc start rồi
   cache.
2. Trong nhánh `cmd == "id"` (và bọc chung `handle_command`), gọi:
   `write_bot_log(instance_id, "info", "command_id", {"zaloId": zalo_id,
   "displayName": display_name, "groupId": group_id})`.
   - Cân nhắc log cả lệnh khác: `command_donhang`, `command_vitien`,
     `command_ruttien`, `command_addbank` — với `event` phân biệt.
   - **KHÔNG log nội dung nhạy cảm** (không log chính magic link URL — nó là
     token đăng nhập). Chỉ log sự kiện + ai + khi nào.
3. **Không chặn luồng:** log là best-effort (đã bọc try/except trong
   `write_bot_log`), lỗi log không được làm hỏng việc trả lời.

### File liên quan
- `bot/bot_polling.py` — `handle_command` (nhánh `id` + điểm chung), lấy/cache
  `instance_id`.
- `bot/db.py` — `write_bot_log` (đã có, không cần sửa).
- (Tuỳ chọn) trang admin Bot → tab Nhật ký: thêm bộ lọc theo `event`.

### Rủi ro / lưu ý
- **Không log magic link/token** (rủi ro bảo mật — xem doc bảo mật).
- TTL 30 ngày đã có → không lo phình vô hạn.
- Nếu bật log cho MỌI lệnh trên nhóm 1000 khách, khối lượng log có thể lớn — cân
  nhắc chỉ log lệnh quan trọng hoặc thêm sampling.

### Ước lượng
- Nhỏ. Chủ yếu thêm lời gọi `write_bot_log` + cache instance id.

---

## 4. Bot trả lời theo câu tự cấu hình (auto-reply)

### Hiện trạng
- `onMessage` (`bot/bot_polling.py`, ~dòng 941): thứ tự xử lý hiện tại là
  (1) bỏ tin của chính bot → (2) lọc nhóm bật → (3) nếu bắt đầu `#` hoặc `id` →
  `handle_command` → (4) phát hiện URL e-commerce → trả link.
- Templates trả lời cố định lưu ở `settings.bot_templates`, đọc qua
  `get_templates()` / `_render_template()` / `_get_template_bool()`.
- **Chưa có** cơ chế "khách gõ câu X → bot trả câu Y" do admin tự định nghĩa.

### Phương án đề xuất
Thêm **bộ luật auto-reply** (keyword/phrase → câu trả lời) admin cấu hình:

1. **Lưu trữ:** một mảng luật trong settings (ví dụ key `bot_autoreplies`) hoặc
   collection mới `bot_autoreplies`:
   ```
   { id, enabled, matchType: "exact"|"contains"|"regex",
     pattern: "phí ship", reply: "Shop freeship đơn từ 50k nha 🚚",
     caseSensitive: false, priority: number,
     scope: "all" | [groupId...], cooldownSec?: number }
   ```
2. **Bot:** trong `onMessage`, CHÈN bước kiểm tra auto-reply **sau** khi loại tin
   của bot và lọc nhóm, **trước hoặc sau** command tuỳ ý:
   - Đề xuất: sau `handle_command` (ưu tiên lệnh hệ thống), và **chỉ khi tin
     không phải command và không chứa URL** — để tránh đè lên chức năng chính.
   - Duyệt luật theo `priority`, match theo `matchType`; luật đầu khớp → trả
     `reply` (qua `_reply`), có thể kèm mention/cooldown chống spam.
3. **Cache + refresh:** tải luật cùng cơ chế cache templates (TTL ~120s) để admin
   đổi không cần restart bot.
4. **Admin UI + API:**
   - `GET/PUT /api/admin/bot-autoreplies` (hoặc gộp vào bot-templates) — CRUD
     luật, gate `"bots"`.
   - Trang admin: bảng luật (bật/tắt, loại match, pattern, câu trả lời, phạm vi
     nhóm, độ ưu tiên).

### File liên quan
- `bot/bot_polling.py` — thêm bước match auto-reply trong `onMessage`; helper
  tải luật (tương tự `_refresh_templates`).
- `bot/db.py` — thêm `get_autoreplies()` đọc settings/collection.
- API admin mới + trang admin (bảng luật).
- `src/lib/types` — kiểu `BotAutoReplyRule` (nếu dùng collection).

### Rủi ro / lưu ý
- **Chống vòng lặp / spam:** không auto-reply cho tin của bot; thêm cooldown mỗi
  nhóm/mỗi luật để tránh trả liên tục; giới hạn độ dài reply.
- **Regex do admin nhập** có thể gây ReDoS (regex thảm hoạ) — nếu cho phép
  `matchType: regex`, phải giới hạn độ dài pattern + timeout match, hoặc chỉ cho
  `exact/contains` ở giai đoạn đầu (an toàn hơn).
- Thứ tự ưu tiên với command/URL cần rõ ràng để không "cướp" chức năng chính.

### Ước lượng
- Vừa (bot matching + cache + API + UI). Nếu chỉ `exact/contains` thì nhẹ hơn.

---

## 5. Detect spam + lọc từ cấm + báo admin

### Hiện trạng
- `onMessage` xử lý mọi tin nhóm bật. **Chưa có** kiểm duyệt nội dung
  (spam/từ cấm).
- Đã có sẵn hạ tầng tái dùng:
  - `_notify_discord(event, message, blocking=False)` — gửi Discord, rate-limit
    60s/sự kiện.
  - `write_bot_log(...)` — ghi `bot_logs`.
  - Chống trùng URL đã có (`_recent_urls`, TTL 30s) — một dạng anti-spam nhẹ.

### Phương án đề xuất
Thêm **module kiểm duyệt** chạy đầu `onMessage` (sau khi loại tin của bot, lọc
nhóm), trước command/URL:

1. **Từ cấm (banned words):**
   - Danh sách admin cấu hình (settings key `bot_banned_words` hoặc collection).
   - Match không phân biệt hoa thường, có thể chuẩn hoá dấu (tuỳ chọn) để bắt
     biến thể. Khi khớp:
     - Không xử lý tin đó (không trả link/không auto-reply).
     - Ghi `bot_logs` (`event: "banned_word"`, kèm `zaloId`, nhóm, từ khớp).
     - `_notify_discord("moderation", "⚠️ Từ cấm trong nhóm X từ <tên>: ...")`.
     - (Tuỳ chọn) trả cảnh báo nhẹ trong nhóm, hoặc im lặng.
2. **Detect spam (heuristic):**
   - Theo tần suất: đếm số tin của cùng `author_id`/nhóm trong cửa sổ thời gian
     (ví dụ > N tin/10 giây → nghi spam). Lưu bộ đếm in-memory theo
     `(group_id, author_id)` (giống `_recent_urls`).
   - Theo nội dung: tin lặp lại giống hệt nhiều lần; quá nhiều link; flood ký tự.
   - Khi nghi spam: ghi log + `_notify_discord("spam", ...)`; **không** auto-ban
     (bot khó có quyền), chỉ cảnh báo admin để xử lý tay.
3. **Cấu hình + ngưỡng:** admin bật/tắt từng phần, chỉnh ngưỡng (số tin/giây,
   danh sách từ), phạm vi nhóm.
4. **Admin UI + API:** CRUD danh sách từ cấm + ngưỡng spam; xem log kiểm duyệt.

### File liên quan
- `bot/bot_polling.py` — bước kiểm duyệt đầu `onMessage`; bộ đếm tần suất
  in-memory; gọi `_notify_discord` + `write_bot_log`.
- `bot/db.py` — `get_banned_words()` / `get_moderation_config()`.
- API admin mới + trang admin (từ cấm, ngưỡng spam, log kiểm duyệt).
- Tái dùng `_notify_discord` (đã có, thêm event `moderation`/`spam` + emoji).

### Rủi ro / lưu ý
- **False positive:** từ cấm nên là danh sách rõ ràng; cân nhắc "cả từ" thay vì
  substring để tránh chặn nhầm (ví dụ chặn "cấm" lại khớp trong "cẩm nang"). Cho
  admin chọn chế độ khớp.
- Spam heuristic dễ báo nhầm — đặt ngưỡng bảo thủ + rate-limit thông báo Discord
  để không spam ngược lại admin.
- Bộ đếm in-memory reset khi bot restart — chấp nhận được cho anti-spam nhẹ; nếu
  cần bền vững thì lưu DB (nặng hơn).
- **Quyền hạn:** bot (zlapi) có thể không xoá tin/kick được thành viên; nên xác
  định rõ hành động khả thi (cảnh báo/notify) vs không (auto-moderation cứng).

### Ước lượng
- Vừa. Từ cấm: nhẹ. Spam heuristic + cấu hình + UI: vừa.

---

## Tổng kết mức độ khả thi

| # | Tính năng | Độ khó | Điểm bất định chính |
|---|-----------|--------|---------------------|
| 1 | Tạo đơn tay tự tính hoa hồng | Nhỏ | Không đáng kể — tái dùng `calculateCommission` |
| 2 | Session sai → home + force logout | Nhỏ–Vừa | Chọn cơ chế: deleteMany (đơn giản) vs epoch (gọn khi lớn) |
| 3 | Report log lệnh `id` | Nhỏ | Cần cache `instance_id`; tránh log token |
| 4 | Auto-reply theo câu | Vừa | Chống vòng lặp/spam; regex do admin (ReDoS) |
| 5 | Detect spam + từ cấm + báo Discord | Vừa | False positive; quyền hạn hành động của bot |

**Đề xuất thứ tự làm:** #1 (rẻ, giá trị cao, tái dùng logic đã test) → #3 (rẻ,
tăng khả năng quan sát) → #2 (bảo mật/vận hành) → #4 → #5 (kiểm duyệt, nhiều
tinh chỉnh).

> Cần bạn chốt để triển khai:
> - Mục 2: force logout dùng `deleteMany` (đơn giản) hay "session epoch"? Có
>   force cả admin không?
> - Mục 4: giai đoạn đầu chỉ cho `exact/contains` (an toàn) hay cần `regex`?
> - Mục 5: từ cấm khớp "cả từ" hay "chứa chuỗi"? Bot có cần cố gắng xoá tin/kick
>   (nếu zlapi hỗ trợ) hay chỉ cảnh báo admin?
