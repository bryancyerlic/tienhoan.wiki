# Nghiên cứu: Làm Affiliate TikTok (TikTok Shop)

> Tài liệu nghiên cứu/thiết kế. **Chưa sửa code, chưa deploy.**
> Bối cảnh: link `https://vt.tiktok.com/ZS9BfDPQXYYok-hbIZI/` được share từ tài
> khoản TikTok của bạn (ảnh chụp: "Chia sẻ sản phẩm để nhận 62.943đ cho mỗi lượt
> bán · Hoa hồng 12%"). Câu hỏi: làm sao đưa affiliate TikTok vào hệ thống như
> đang làm với Shopee.
>
> Ngày lập: 2026-08-28

---

## TL;DR (kết luận nhanh)

- **TikTok Shop affiliate KHÁC hẳn mô hình Shopee của hệ thống.** Không thể chỉ
  "gắn thêm `sub_id`/`affiliate_id` vào URL sản phẩm" như Shopee. TikTok tracking
  là **native trong app**, gắn với **tài khoản creator** đã tham gia chương trình,
  không chấp nhận `sub_id` tùy ý do mình bịa ra.
- **Code hiện đã có "khung" TikTok nhưng chỉ là placeholder sai bản chất.**
  `platform-detector` nhận `tiktok.com`/`vt.tiktok.com`; `buildAffiliateUrl` có
  case `tiktok` (append `?affiliate_id=&sub_id=`); nhưng **bot đang chủ động chặn
  TikTok** ("Tính năng đang phát triển") và luồng đồng bộ đơn/ hoa hồng chỉ có
  Shopee. Cái case `tiktok` hiện tại **không tạo ra tracking hợp lệ** với TikTok.
- **Có 3 con đường khả thi**, xếp theo độ thực tế: (A) Sub-affiliate qua **mạng
  tiếp thị liên kết** (AccessTrade…) — giống hệt cách Lazada đang đi; (B) Dùng
  **TikTok Shop Partner Center API** (mạnh nhất nhưng cần tư cách Partner + duyệt);
  (C) **Thủ công** — lưu sẵn link creator do người dùng tự lấy, hệ thống chỉ quản
  lý/rút gọn (không tự sinh link cho khách).
- **Điểm chặn lớn nhất:** hoa hồng TikTok gắn với **1 tài khoản creator** (của
  bạn). Mô hình hiện tại của hệ thống là "mỗi khách có `sub_id` riêng để chia
  hoa hồng lại cho khách" — điều này **TikTok không hỗ trợ trực tiếp** như Shopee.
  Cần làm rõ mục tiêu (xem mục 5) trước khi chọn hướng.

---

## 1. Link bạn gửi là gì?

- `vt.tiktok.com/...` là **short link chia sẻ sản phẩm TikTok Shop**. Khi share
  từ nút "Chia sẻ sản phẩm để nhận hoa hồng", TikTok tạo link gắn với **creator
  affiliate** (tài khoản của bạn đã bật kiếm tiền/affiliate).
- Fetch thử link → ra **trang sản phẩm** (Gimbal AI C12…). Tham số theo dõi
  affiliate của TikTok **không nằm ở dạng query `sub_id` công khai** mà được
  TikTok xử lý nội bộ khi người dùng mở trong app TikTok. Mở ngoài app (trình
  duyệt) thường **mất tracking**.
- Hoa hồng "12% · 62.943đ/đơn" là mức seller đặt cho creator — **gắn với tài
  khoản creator**, không phải một `sub_id` tùy ý.

→ Đây là bản chất "creator affiliate", **không phải** "publisher link + subId"
kiểu Shopee/Lazada mà hệ thống đang dựng.

---

## 2. Hiện trạng code

### Đã có (khung, nhưng chưa đúng cho TikTok)
- `src/lib/link/platform-detector.ts`: nhận `tiktok.com` và short domain
  `vt.tiktok.com` (đánh dấu `isShortUrl`).
- `src/lib/link/link-shortener.ts`:
  - `buildAffiliateUrl` case `tiktok`: `\`${url}?affiliate_id=${id}&sub_id=${subId}\``
    — **đây là giả định kiểu Shopee, không tạo tracking TikTok hợp lệ.**
  - `loadAffiliateIds()` có field `tiktok` (env `TIKTOK_AFFILIATE_ID`).
- `src/lib/types`: `Platform` gồm `tiktok`; `OrderDocument.platform` hỗ trợ.

### Đang chặn / chưa có
- **Bot chặn TikTok**: `bot/bot_polling.py` (~dòng 1043) khi phát hiện platform
  `tiktok`/`lazada` → trả "⚠️ Hệ thống chưa hỗ trợ TikTok Shop. Tính năng đang
  phát triển…" rồi dừng. Không tạo link.
- **Không có luồng đồng bộ hoa hồng TikTok**: `order-sync` (CSV) và
  `shopee-api-sync` chỉ cho Shopee. Không có nguồn nào kéo đơn/hoa hồng TikTok về.
- **`VALID_PLATFORMS`** ở API tạo đơn/lọc chỉ `shopee/tiktok/lazada` cho lọc,
  nhưng không có pipeline dữ liệu TikTok thật.

---

## 3. TikTok Shop affiliate hoạt động thế nào (khác Shopee ra sao)

Tóm tắt từ tài liệu TikTok Shop Partner Center + tổng quan affiliate (đã diễn
giải lại cho tuân thủ giấy phép):

- **Native, gắn creator**: affiliate TikTok Shop diễn ra trong app; đơn được ghi
  nhận khi mua **trong TikTok** qua link/vid của creator. Link ngoài app dễ mất
  tracking → tỉ lệ rớt cao.
- **Partner Center API có tồn tại** cho *partner/agency*: có API tạo link quảng
  bá sản phẩm ở cấp product-ID, và API truy vết đơn affiliate của creator (order
  ID + product ID). Nhưng cần **tư cách Partner được duyệt**, không mở cho mọi
  người như "publisher link" của mạng affiliate.
- **Không có `sub_id` tùy ý kiểu Shopee**: mô hình Shopee của hệ thống chèn
  `sub_id = {customerCode}-{shortCode}` để **truy ngược về từng khách** và chia
  lại hoa hồng. TikTok **không cho** gắn định danh khách tùy ý vào link creator.

Nguồn: [TikTok Shop Partner Center — generate affiliate product promotion link](https://partner.tiktokshop.com/docv2/page/generate-affiliate-product-promotion-link),
[creator affiliate trace orders](https://partner.tiktokshop.com/docv2/page/creator-search-affiliate-trace-orders),
[non-US affiliate partner (TAP)](https://partner.tiktokshop.com/docv2/page/non-us-tiktok-shop-affiliate-partner-tap),
[tổng quan (Shopify)](https://www.shopify.com/blog/tiktok-affiliate-marketing).
> Nội dung đã được tóm tắt/diễn giải lại để tuân thủ giấy phép nguồn.

---

## 4. Ba con đường khả thi

### Phương án A — Sub-affiliate qua mạng tiếp thị liên kết (AccessTrade…) — KHẢ THI NHẤT
TikTok Shop VN có mặt trên các network (ví dụ **AccessTrade**) dưới dạng chiến
dịch. Đăng ký publisher → lấy **deep link** kèm mã theo dõi của mình (giống hệt
cách **Lazada đang đi** trong hệ thống: `go.isclix.com/deep_link/{campaignId}?url=&sub1=`).
- **Tận dụng lại y hệt kiến trúc Lazada đã có.**
- Tracking do **network** lo; hệ thống dùng `sub1`/`utm` để truy ngược về khách
  (giống `subId` hiện tại) — **nếu network cho phép sub-id**, đây là mảnh ghép
  quan trọng để chia hoa hồng lại cho khách như Shopee.
- Đồng bộ hoa hồng: kéo báo cáo từ **network** (API hoặc CSV), tương tự
  `shopee-api-sync`/`order-sync` nhưng nguồn là AccessTrade.
- **Cần kiểm chứng thực tế:** (1) TikTok Shop có trong network bạn dùng không;
  (2) network có hỗ trợ **sub-id/publisher sub** để phân bổ về từng khách không;
  (3) TikTok có chấp nhận đơn từ deep-link ngoài app không (nhiều trường hợp
  TikTok ưu tiên in-app, deep-link có thể bị giảm/không ghi nhận).

### Phương án B — TikTok Shop Partner Center API — MẠNH NHƯNG RÀO CẢN CAO
Trở thành **TikTok Shop Partner/Agency**, dùng API tạo link quảng bá + truy vết
đơn.
- Ưu: chính chủ, dữ liệu đơn/hoa hồng chuẩn, có thể tự động hóa.
- Nhược: **cần đăng ký + được TikTok duyệt tư cách Partner** (không đơn giản);
  API phức tạp (ký request, phân quyền shop/creator); mô hình vẫn xoay quanh
  creator/campaign, khó map 1-1 với "sub_id mỗi khách".

### Phương án C — Thủ công / bán tự động — NHẸ NHẤT, LÀM NGAY ĐƯỢC
Không tự sinh link affiliate. Thay vào đó:
- Người vận hành (bạn) tự lấy link creator từ app TikTok (như link đã gửi), rồi
  **dán vào hệ thống** để lưu/rút gọn/gắn sản phẩm. Hệ thống chỉ **quản lý link
  + redirect + thống kê click**, KHÔNG tracking hoa hồng tự động.
- Với khách: bot có thể trả lại **link creator của shop** (một link chung) thay
  vì "đang phát triển". Nhưng **không chia hoa hồng theo từng khách** được (vì
  TikTok gắn hoa hồng vào creator, không vào subId khách).
- Ưu: làm nhanh, gỡ thông báo "đang phát triển", tận dụng short-link sẵn có.
- Nhược: không có vòng đời hoa hồng/ví cho TikTok như Shopee; chỉ là chia sẻ link.

---

## 5. Câu hỏi mấu chốt phải chốt trước (quyết định hướng đi)

Mục tiêu của "affiliate TikTok" là gì? Hai kịch bản rất khác nhau:

1. **Bạn (shop/creator) tự kiếm hoa hồng TikTok**, hệ thống chỉ giúp tạo/chia sẻ
   link cho tiện → **Phương án C** là đủ (và làm ngay được). Không cần chia hoa
   hồng cho khách.
2. **Tái tạo mô hình như Shopee**: mỗi khách có link riêng, khách mua thì **khách
   được hoàn tiền** một phần → bắt buộc phải có **tracking theo từng khách** +
   **nguồn dữ liệu đơn/hoa hồng**. Chỉ **Phương án A** (nếu network hỗ trợ sub-id)
   hoặc **B** (Partner API) mới đáp ứng. Đây là phần **bất định lớn nhất** và cần
   kiểm chứng với network/TikTok trước khi cam kết.

---

## 6. Đề xuất lộ trình (nếu muốn tiến hành)

1. **Xác nhận mục tiêu** (mục 5) — quan trọng nhất.
2. **Kiểm chứng khả thi (không code):**
   - Kiểm tra tài khoản của bạn trên network (AccessTrade…) xem **TikTok Shop có
     chiến dịch** không, và **có cho sub-id publisher** không.
   - Test 1 deep-link ngoài app xem TikTok **có ghi nhận đơn** không (đơn thử).
3. **Nếu A khả thi:** nhân bản pipeline Lazada:
   - `buildAffiliateUrl` thêm nhánh `tiktok` đúng dạng deep-link network (thay vì
     append `sub_id` sai hiện tại).
   - Thêm cấu hình campaignId/publisher trong `affiliateIds`.
   - Bỏ chặn TikTok trong `bot_polling.py`; thêm luồng đồng bộ đơn TikTok (API/CSV
     của network) giống `shopee-api-sync`/`order-sync`.
4. **Nếu chỉ cần C:** thêm loại link "thủ công" cho TikTok (lưu link creator +
   sản phẩm), bot trả link đó; không đụng vòng đời hoa hồng.
5. **B (Partner API):** chỉ theo đuổi nếu quy mô lớn và sẵn sàng làm thủ tục
   Partner.

---

## 7. File sẽ đụng nếu triển khai (tham khảo, chưa làm)

- `src/lib/link/link-shortener.ts` — sửa/định nghĩa lại nhánh `tiktok` trong
  `buildAffiliateUrl` cho đúng cơ chế đã chọn; cấu hình id/campaign trong
  `loadAffiliateIds`.
- `src/lib/link/platform-detector.ts` — đã nhận TikTok; có thể cần resolve
  short-link `vt.tiktok.com` → URL sản phẩm/productId trước khi tạo link.
- `bot/bot_polling.py` — bỏ nhánh chặn "TikTok đang phát triển"; xử lý tạo link
  TikTok (tùy phương án).
- Luồng đồng bộ mới cho TikTok (nếu A/B) — tương tự `src/lib/sync/*` của Shopee.
- Cấu hình admin (trang Cấu hình) — thêm id/campaign TikTok.

---

## 8. Trả lời trực tiếp

Link `vt.tiktok.com/...` bạn gửi là **link affiliate creator của TikTok Shop** —
tracking gắn với **tài khoản của bạn**, không phải kiểu `sub_id` mỗi khách như
Shopee. Vì vậy **không thể** làm affiliate TikTok "y hệt Shopee" chỉ bằng cách
gắn param vào URL (case `tiktok` trong code hiện tại là placeholder sai bản chất
và bot đang chặn TikTok).

Con đường thực tế nhất để "làm affiliate TikTok" trong hệ thống là **Phương án A
— đi qua mạng tiếp thị liên kết (AccessTrade…) giống Lazada**, với điều kiện
kiểm chứng được là network có TikTok Shop + hỗ trợ sub-id để phân bổ về từng
khách. Nếu chỉ cần chia sẻ link kiếm hoa hồng cho chính shop thì **Phương án C**
(quản lý link thủ công) làm được ngay.

Cần bạn chốt mục tiêu ở **mục 5** để mình đề xuất bước triển khai cụ thể (vẫn
chưa code cho tới khi bạn duyệt).
