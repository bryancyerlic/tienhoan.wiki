# Nghiên cứu chuyên sâu: Tính năng MGM (Member Get Member)

> Mục tiêu: trích thêm một phần hoa hồng làm ngân sách thưởng để khách hàng chủ động mời người mới vào nhóm Zalo, tăng số người tham gia mà **không làm âm biên lợi nhuận** của hệ thống.

---

## 1. Bối cảnh kinh tế hiện tại (số liệu lấy từ code)

Mỗi đơn hàng, hoa hồng affiliate (`commissionGross`) được chia theo `cashback-engine.ts`:

```
tax             = gross × 11%          (taxRate = 0.11)
net             = gross − tax          (= gross × 0.89)
systemFee       = net × 20%            (systemFeeRate = 0.20)  → phần HỆ THỐNG giữ
customerEarning = net × 80%            (customerEarningRate = 0.80) → phần KHÁCH nhận
```

Ràng buộc bất biến (admin settings validate): `systemFeeRate + customerEarningRate = 100%`.

**Ví dụ với 1 đơn có gross = 100.000đ:**

| Khoản | Công thức | Số tiền |
|---|---|---|
| Thuế (11%) | 100.000 × 0.11 | 11.000đ |
| Net | 100.000 − 11.000 | 89.000đ |
| **Hệ thống giữ** (systemFee) | 89.000 × 20% | **17.800đ** |
| Khách nhận (customerEarning) | 89.000 × 80% | 71.200đ |

Điểm mấu chốt: **nguồn duy nhất để trích thưởng MGM mà không lỗ là `systemFee` (17.800đ/đơn ví dụ trên).** Đây là phần lãi gộp của hệ thống. Mọi mô hình thưởng bên dưới đều được thiết kế để **thưởng < systemFee** trên các đơn phát sinh, nên hệ thống vẫn dương.

---

## 2. Ba mô hình thưởng — phân tích ưu/nhược

### Mô hình A — Thưởng cố định 1 lần khi bạn mới có đơn đầu tiên
Người giới thiệu (referrer) nhận **X đồng cố định** khi người được giới thiệu (referee) có **đơn đầu tiên hợp lệ** (chuyển sang `completed`).

- **Ưu:** đơn giản, dễ hiểu, dễ truyền thông ("mời 1 bạn có đơn = nhận Xđ"). Chi phí có trần rõ ràng (X × số bạn).
- **Nhược:** không khuyến khích referee mua tiếp; nếu X quá cao dễ bị "cày" tài khoản ảo.
- **Rủi ro lỗ:** chỉ lỗ nếu X > systemFee của riêng đơn đầu. Kiểm soát bằng cách đặt X nhỏ + chỉ chi khi đơn đầu completed (đã có gross thực).

### Mô hình B — Thưởng theo % hoa hồng của người được mời (override commission) ⭐ khuyến nghị
Referrer nhận **R% của phần `systemFee`** trên **mọi đơn completed** của referee, trong một **thời hạn** (ví dụ 90 ngày hoặc trọn đời — cấu hình được).

- **Ưu:** tự cân bằng — thưởng luôn là một lát cắt của lãi gộp nên **không bao giờ lỗ**; thưởng tỉ lệ thuận với giá trị thật referee tạo ra → khuyến khích mời người mua thật, mua nhiều; chống ảo tự nhiên (tài khoản ảo không mua thì không sinh thưởng).
- **Nhược:** con số mỗi lần nhỏ hơn, truyền thông cần khéo ("nhận % hoàn tiền từ bạn bè trọn đời").
- Đây là mô hình chuẩn của Involve Asia / AccessTrade (sub-affiliate / 2-tier). [Nội dung được diễn giải lại cho phù hợp giấy phép].

### Mô hình C — Điểm thưởng quy đổi (mockup hiện có)
Trang `referral/page.tsx` đang mô tả mô hình điểm ("100 điểm ≈ 45.000"). Điểm tách khỏi ví tiền thật.

- **Ưu:** linh hoạt (đổi quà, đổi voucher), tạo cảm giác game hóa.
- **Nhược:** cần thêm hệ thống điểm ↔ tiền, thêm ví điểm song song → phức tạp, dễ lệch sổ. Hạ tầng ledger hiện tại là **tiền**, không phải điểm.

### Khuyến nghị: **B là chính + A là "mồi" (hybrid)**

> **A (mồi):** thưởng nhỏ cố định khi referee có đơn đầu tiên (tạo cảm giác thắng ngay).
> **B (bền vững):** cộng thêm % systemFee của mọi đơn tiếp theo trong thời hạn cấu hình.

Cách này vừa có "phần thưởng tức thì" để kích hoạt hành vi mời, vừa có "dòng thu nhập thụ động" để giữ chân — mà tổng chi luôn nằm trong systemFee.

---

## 3. Đề xuất con số cụ thể (an toàn biên lợi nhuận)

Tất cả đều là **settings cấu hình được** (bật/tắt + chỉnh số không cần deploy). Giá trị khởi tạo gợi ý:

| Tham số (settings key) | Gợi ý mặc định | Ý nghĩa |
|---|---|---|
| `mgmEnabled` | `false` | Công tắc tổng (bật khi sẵn sàng) |
| `mgmSignupBonus` | `10.000đ` | Thưởng mồi (Mô hình A) khi referee có đơn đầu completed |
| `mgmReferrerRate` | `0.10` (10%) | Referrer nhận 10% của **systemFee** mỗi đơn completed của referee (Mô hình B) |
| `mgmRefereeRate` | `0.05` (5%) | (tùy chọn) referee cũng nhận thêm 5% systemFee cho chính mình như "quà chào mừng" |
| `mgmDurationDays` | `90` | Thời hạn hưởng % (0 = trọn đời) |
| `mgmMinFirstOrder` | `20.000đ` gross | Đơn đầu phải đạt ngưỡng gross tối thiểu mới kích hoạt (chống đơn rác) |
| `mgmMaxReferrals` | `100` | Trần số người 1 khách được tính thưởng (chống farm) |
| `mgmBonusBucket` | `pending` | Thưởng vào `pending` trước, chỉ chuyển `available` khi đơn nguồn của referee `completed` |

**Kiểm tra biên lợi nhuận với các số trên** (đơn gross 100.000đ, systemFee = 17.800đ):
- Referrer: 10% × 17.800 = **1.780đ**
- Referee bonus: 5% × 17.800 = **890đ**
- Tổng chi MGM/đơn = 2.670đ → hệ thống vẫn giữ **17.800 − 2.670 = 15.130đ** (dương ~85%).
- Cộng thưởng mồi 10.000đ chỉ 1 lần cho đơn đầu: hoàn vốn ngay khi referee mua tổng gross ≳ **56.000đ** trong đời (10.000 ÷ 17.8% ≈ 56.000). Với người mua thật, ngưỡng này đạt rất nhanh.

> Nguyên tắc vàng: **tổng (mgmReferrerRate + mgmRefereeRate) phải < 1.0** để thưởng luôn nhỏ hơn systemFee → **toán học đảm bảo không lỗ trên đơn phát sinh**. Thưởng mồi cố định là chi phí "thu hút" có trần, chấp nhận như chi phí marketing.

---

## 4. Vấn đề cốt lõi: Attribution — "ai mời ai"?

Hiện **không có** cơ chế nào ghi nhận người mời. Sự kiện join nhóm Zalo **không mang id người mời đáng tin**. Cần một cơ chế tường minh. Ba lựa chọn:

### 4.1. Mã giới thiệu + lệnh bot (khuyến nghị, khả thi cao nhất)
- Mỗi khách đã có sẵn `customerCode` (7 ký tự, unique) → **dùng luôn làm mã giới thiệu**, không cần sinh field mới.
- Người mới gõ trong nhóm: `#gioithieu <mã>` (hoặc nhập ở trang `referral`).
- Bot gọi API gắn `referredBy` cho khách mới.
- **Ràng buộc chống lạm dụng:**
  - Chỉ gắn được **1 lần** và chỉ khi tài khoản **chưa có đơn nào** (người mới thật sự).
  - Không tự giới thiệu chính mình (`referredBy != self`).
  - Không tạo vòng lặp A→B→A (kiểm tra chuỗi).
  - Có cửa sổ thời gian: phải nhập mã trong vòng N ngày kể từ khi đăng ký.

### 4.2. Link giới thiệu (deep link `?ref=<customerCode>`)
- Trang `referral` đã render sẵn "referralLink". Khi người mới bấm link → magic-link/đăng ký mang theo `ref`.
- **Ưu:** một chạm, không cần gõ lệnh. **Nhược:** khách vào qua nhóm Zalo thường không đi qua web link → tỉ lệ đính kèm ref thấp. Nên dùng **bổ trợ** cho 4.1.

### 4.3. Kết hợp: hiển thị mã trong welcome message
- Khi bot chào người mới (`_send_welcome_message`), chèn: "Được bạn bè mời? Gõ `#gioithieu <mã của người mời>` để cả hai cùng nhận thưởng."
- Tận dụng đúng luồng welcome đã có (đã batch chống spam).

---

## 5. Thiết kế kỹ thuật (tái dùng hạ tầng, không dựng hệ thống song song)

### 5.1. Dữ liệu
- `CustomerDocument`: thêm
  - `referredBy?: ObjectId` (customer đã mời)
  - `referralAppliedAt?: Date` (thời điểm gắn mã, để tính thời hạn)
  - (mã giới thiệu = `customerCode` sẵn có, không thêm field)
- `TransactionDocument.type`: thêm 2 loại **có ledger thật** (lấp lỗ hổng hiện tại là earning không được ghi ledger):
  - `"referral_bonus"` (thưởng cho referrer)
  - `"referral_welcome"` (quà cho referee)
- Settings: các key ở mục 3, ghi qua đúng pattern `upsertSettingKey` (versioned + audit).

### 5.2. Điểm kích hoạt thưởng (trigger)
Đặt tại **`order-lifecycle.ts` khi đơn của referee chuyển `pending → completed`** (và ở các sync importer khi tạo/reconcile đơn completed):
1. Đơn thuộc referee có `referredBy` → tính:
   - Nếu là **đơn đầu tiên completed** và đạt `mgmMinFirstOrder` → cộng `mgmSignupBonus` cho referrer.
   - Cộng `mgmReferrerRate × order.systemFee` cho referrer (nếu còn trong `mgmDurationDays`).
   - (tùy chọn) cộng `mgmRefereeRate × order.systemFee` cho chính referee.
2. Cộng tiền qua **hàm ví có sẵn**: `addPending()` (rồi `movePendingToAvailable` khi phù hợp) — thưởng sống chung ví, chung `totalEarned`, hiển thị luôn ở trang ví.
3. Ghi 1 dòng `transactions` (`referral_bonus`/`referral_welcome`) để **audit được**.
4. **Idempotency (bắt buộc):** mỗi đơn chỉ sinh thưởng **đúng 1 lần**. Dùng cờ trên đơn (`referralBonusPaid: true`) hoặc guard bằng `updateOne({ _id, referralBonusPaid: {$ne:true} })` — giống cách state-machine hiện tại chống cộng ví 2 lần.

### 5.3. Xử lý hoàn/hủy (clawback thưởng)
- Nếu đơn nguồn của referee bị `cancelled/refund` sau khi đã trả thưởng → **thu hồi thưởng tương ứng** bằng cơ chế `recordClawback` đã có (type mới `referral_clawback` hoặc dùng lại clawback với source `"MGM"`).
- Đây là lý do nên để thưởng vào `pending` trước, chỉ "chín" (available) khi đơn nguồn thật sự `completed` ổn định — giảm rủi ro phải đòi lại tiền đã cho.

### 5.4. Bề mặt người dùng
- **Bot:** thêm lệnh `#gioithieu <mã>` trong `handle_command` + `COMMAND_DESCRIPTIONS`; chèn hướng dẫn vào welcome.
- **Trang khách `referral/page.tsx`:** nối 2 API thật `/api/customer/referral` (trả `customerCode`, link, số bạn đã mời, tổng thưởng) và `/api/customer/referral/apply` (nhập mã). Bỏ số liệu placeholder.
- **Admin:** thêm khối cấu hình MGM trong trang settings (bật/tắt + các số mục 3, có validate tổng rate < 1); thêm cột/tab thống kê "referrals" (ai mời ai, thưởng đã chi) trong trang customers/reports.

---

## 6. Chống gian lận (bắt buộc trước khi bật)

| Vector tấn công | Biện pháp |
|---|---|
| Tự mời chính mình | `referredBy != self`; chặn cùng `primaryZaloId`/`mergedZaloIds` |
| Vòng lặp A↔B | Kiểm tra chuỗi referredBy, cấm chu trình |
| Tài khoản ảo không mua | Mô hình B tự miễn nhiễm (không mua = không thưởng); thưởng mồi chỉ chi khi đơn đầu `completed` + đạt `mgmMinFirstOrder` |
| Farm hàng loạt | `mgmMaxReferrals` trần; cảnh báo Discord khi 1 khách vượt ngưỡng bất thường |
| Nhập mã sau khi đã mua nhiều | Chỉ cho gắn khi tài khoản **0 đơn** và trong `mgm... window` |
| Đòi lại khi hoàn đơn | Thưởng vào `pending`, "chín" theo đơn nguồn; clawback tự động khi hủy |

---

## 7. Lộ trình triển khai đề xuất (chia nhỏ, có thể làm dần)

1. **Nền dữ liệu + settings** (không rủi ro): thêm field `referredBy`, các settings key, type transaction mới. Chưa bật.
2. **Attribution:** lệnh bot `#gioithieu` + API `/apply` + ràng buộc chống lạm dụng. Cho nhập mã nhưng chưa chi thưởng.
3. **Engine thưởng:** hook vào `order-lifecycle` + sync importer, idempotent, ghi ledger. Bật ở chế độ "dry-run" (ghi log, chưa cộng tiền) để kiểm định trên đơn thật.
4. **Clawback thưởng** khi hủy đơn nguồn.
5. **Bề mặt:** hoàn thiện trang referral khách + khối cấu hình/thống kê admin.
6. **Bật thật** với số bảo thủ (mục 3), theo dõi Discord + báo cáo 2 tuần rồi tinh chỉnh.

---

## 8. Kết luận & khuyến nghị chốt

- **Nguồn thưởng hợp lý = trích từ `systemFee`** (lãi gộp), **không** đụng vào `customerEarning` (phần khách đang nhận) và **không** dựng ví điểm song song.
- **Mô hình nên chọn: Hybrid A+B** — thưởng mồi cố định nhỏ (kích hoạt) + % systemFee theo đơn của người được mời (bền vững, tự chống lỗ).
- **Số khởi điểm an toàn:** mồi 10.000đ (chỉ khi đơn đầu completed ≥ 20.000đ gross), referrer 10% systemFee, referee 5% systemFee, thời hạn 90 ngày, trần 100 người. Ràng buộc bất biến: `referrerRate + refereeRate < 1`.
- **Việc khó nhất không phải là tiền, mà là attribution** — chốt cơ chế `#gioithieu <customerCode>` qua bot là con đường khả thi và ít gian lận nhất, tái dùng `customerCode` sẵn có.
- Toàn bộ thiết kế **tái dùng** wallet-manager, cashback-engine, settings versioning, clawback và luồng welcome hiện có — rủi ro kỹ thuật thấp, không tạo hệ thống mới song song.

---

*Tài liệu nghiên cứu/thiết kế — chưa có thay đổi code nào được thực hiện. Nếu duyệt hướng Hybrid A+B, triển khai bắt đầu từ Bước 1 (nền dữ liệu + settings) theo lộ trình mục 7.*
