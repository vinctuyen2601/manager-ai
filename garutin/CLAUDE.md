# GaRutin — chỉ dẫn cho trợ lý

Đọc `~/my-project/CLAUDE.md` trước (vai trò, quyền hạn, bẫy chung), rồi tệp này.

---

## 0. ĐÃ MỞ LẠI — 09/10/2026

> Lệnh tạm dừng ngày 01/10 **đã hết hiệu lực**. Trong ngày 09/10 chủ shop giao
> hai việc cho GaRutin: thêm lối liên hệ mua sỉ (QĐ-17), rồi viết bài mới
> (QĐ-19). Token admin cũng được cấp lại, hết hạn **06/11/2026**.
>
> Vẫn giữ tinh thần cũ: **đừng tự khởi động việc gì ở đây.** Trọng tâm vẫn là
> 17fishing. GaRutin chỉ làm khi chủ shop giao.

Nguyên văn lệnh tạm dừng cũ, giữ lại để hiểu vì sao bảng dưới trống:
*"GaRutin tạm thời KHÔNG cập nhật gì thêm. Mọi công sức đang dồn cho
17fishing."*

Những thứ cố ý **không** mang sang, để lần sau khỏi tưởng là bỏ sót:

| việc làm ở 17fishing | trạng thái bên GaRutin |
|---|---|
| Chiến dịch sale theo mùa (bảng `chien_dich`, chủ đề, banner, đồng hồ) | **không có**. Chốt 30/09: chỉ làm 17fishing, vì GaRutinWeb có đúng 1 token màu trong `:root` còn GaRutinBE không có bảng `banners` lẫn trường `gifts` |
| Trường `kieuCau` và lối vào theo kiểu câu | **không có**, và cũng không hợp — GaRutin bán gà, không có trục "kiểu câu" |
| Dựng lại khối danh mục, dải cuộn ngang, ảnh danh mục từ ảnh thật | **không có** |
| `REVALIDATE_SECRET` | **chưa đặt**. Mã đã có sẵn ở cả `GaRutinWeb/src/app/api/revalidate/route.ts` lẫn `GaRutinBE/src/common/lam-moi-web.service.ts`, nhưng thiếu biến nên nó im lặng không làm gì. Muốn bật thì làm y hệt 17fishing và dùng CHUỖI KHÁC |
| Hạ lề lồng nhau ở khổ điện thoại, thẻ tràn lề | **chưa đo bên này**. Rất có thể cũng dính vì cùng một khuôn dựng |

Việc duy nhất vẫn chạy: hai web đều đã trả cửa sổ ISR về mức cũ (60–3600
giây) hôm 29/09, nên GaRutin không còn rủi ro cạn hạn mức.

Khi nào chủ shop mở lại GaRutin thì đọc mục 4 "Việc còn treo" bên dưới trước.

## 1. Cửa hàng này bán gì

Trang trại **gà rutin** — tên khác của chim cút Nhật Bản, nuôi làm cảnh và lấy
trứng. Bán gà giống, gà trống/mái lẻ, combo cặp, trứng, và vật tư (lồng, chuồng).

Đây là **hàng sống**. Hệ quả chi phối mọi thứ:

- Sai một chi tiết là khách nhận gà không đúng ý và trả lại — nặng hơn hàng
  thường nhiều.
- Khách luôn hỏi: bao nhiêu tuần tuổi, trống hay mái, đã ghép cặp chưa, ship
  đi tỉnh gà có sống không, chết dọc đường thì ai chịu.
- Vì vậy **cấm bịa thông số**: tuổi, cân nặng, giấy kiểm dịch, đã ghép cặp.
  Không có thông tin thì để trống, đừng đoán.

Chính sách thật (ở `/chinh-sach-hoan-tra`, dùng khi viết nội dung — đừng hứa
quá): giao gà khỏe đúng mô tả, đóng gói an toàn; giao sai hoặc gà chết do đóng
gói thì trại chịu 100%; đổi trả trong 3 ngày; thanh toán khi nhận (COD).

Tên miền: `garutin.com` (web), `admin.garutin.com` (CMS), `api.garutin.com` (API).
Địa chỉ và số điện thoại lấy từ `GET /api/site-config`, **không viết cứng**.

---

## 2. Quy mô thật — đọc trước khi kết luận bất cứ điều gì

Tính tới 10/09/2026:

```
khách / 30 ngày          421          lượt truy cập     971
sản phẩm                  20          bài viết           74
review                     5  (toàn 5 sao, không cái nào gắn với đơn)
ĐƠN HÀNG, TOÀN BỘ LỊCH SỬ 10  (tháng 5, 7, 9 năm 2026)
```

**Cập nhật 30/11/2026** (`GET /admin/orders?limit=200`, toàn bộ lịch sử):
16 đơn web từ 14 khách — 7 giữ (6 `confirmed`, 1 `delivered`), **9 huỷ (56%)**.
`/admin/analytics/orders` tính doanh thu đơn giữ: 1.500.000đ. Riêng 02–30/11
có 4 đơn, giữ 2. Món lặp lại nhiều nhất: gà lẻ 70k (Trắng, Mái vàng) và các
combo cặp trống mái. Mọi đơn `source = web`; đơn chốt qua Zalo vẫn **không**
nằm trong số này.

Nguồn truy cập 14 ngày: 598 lượt "trực tiếp" áp đảo, máy tìm kiếm chỉ 11 lượt.
Tỉ lệ trực tiếp cao bất thường như vậy **có thể phần lớn là máy quét**, chưa
kiểm chứng — xem mục 4.

Chất lượng danh mục (đo 10/09/2026): **13 trên 20 sản phẩm có mô tả dưới 300
ký tự**, ngắn nhất 64. Trung vị 124 — trong khi 17fishing là 1.671. Có **hai
sản phẩm trùng tên "Mái vàng"**. 13 sản phẩm chưa có video.

Đây là khoảng trống lớn nhất, đo được, và đúng ưu tiên số 1 của chủ shop.

---

## 3. Ý nghĩa các bảng phân tích — phần dễ đọc sai nhất

Trang phân tích trong CMS lấy từ `src/tracking/tracking.service.ts`.

### Điều kiện "một lượt xem thật"

```ts
const LUOT_XEM_THAT = "v.event = 'view' AND v.is_bot = false";
```

Bảng `page_visits` chứa **cả bốn bước phễu** (`view`, `add_to_cart`,
`begin_checkout`, `purchase`), không chỉ lượt xem. Đếm tất là mỗi lần khách bấm
thêm giỏ lại thành một "lượt truy cập" — càng bán được nhiều số càng phồng.
Mọi thống kê lượt xem phải lọc bằng hằng số trên.

### Phễu sản phẩm — ba điều phải nhớ

**Mẫu số là `reachers`, không phải `viewers`.** Nút thêm giỏ nằm ngay trên thẻ
sản phẩm ở trang danh sách, trang chủ và luồng video — khách thêm giỏ được mà
chưa từng mở trang chi tiết. Chia cho `viewers` từng ra **300%** và ra dấu gạch
khi `viewers = 0`. `reachers` = số khách có **bất kỳ** tương tác nào.

**Cột "Xem chi tiết" chỉ đếm người MỞ TRANG SẢN PHẨM.** Tên cũ "Khách xem" gây
hiểu nhầm nên đã đổi. Dòng `xem 0 · thêm giỏ 1` là **đúng**, không phải lỗi.

**`visitor_id IS NOT NULL` là điều kiện quan trọng nhất** trong truy vấn phễu.
Migration đặt `event='view'` cho mọi dòng cũ, mà dòng cũ không có `visitor_id`
— không lọc thì cột "xem" gom cả traffic nhiều tháng trước, còn "thêm giỏ" chỉ
có từ lúc bật đo. Bốn cột phải cùng nói về một thời kỳ.

### Bước "vào đặt hàng"

Web có **ba** đường đặt hàng: trang `/dat-hang`, form ngay dưới trang sản phẩm,
và tấm đặt hàng trong luồng video. Hai đường sau dùng chung `OrderForm`, và
`begin_checkout` được ghi khi khách **chạm vào form lần đầu** — không phải khi
form hiện ra, vì trên trang sản phẩm form nằm sẵn nên ghi lúc hiện thì cột này
bằng đúng cột lượt xem.

### Phân loại nguồn

Chiến dịch nhận diện bằng **`utm_campaign`**, không phải `utm_source` — công cụ
tạo link quảng cáo bắt buộc điền campaign, nên có source mà trống campaign thì
chắc chắn không phải link của shop. ChatGPT tự thêm `utm_source=chatgpt.com`
vào link nó đưa người dùng; nhóm riêng **"trợ lý AI"** sinh ra vì chuyện đó.

### Bảng từ khoá đã TỰ kết luận việc cần làm — đừng suy lại bằng tay

`GET /admin/keywords/phan-tich` trả về mỗi từ khoá kèm hai trường quyết định:
`viec` và `lyDo`. Đó là kết luận đã cân nhắc, không phải dữ liệu thô.

Đã trả giá một lần vì bỏ qua chúng: script phân tích chỉ đọc `impressions` và
`baiKhop`, thấy `baiKhop` rỗng liền kết luận "chưa có bài, nên viết mới" cho
`gà rutin là gì` — trong khi `lyDo` của chính bản ghi đó ghi rõ *"Từ khoá quá
chung, cả website đang nhắm vào nó... việc cần làm là tiêu đề và mô tả của
TRANG CHỦ"*. Suýt đẻ thêm một bài tranh hạng với bài mạnh nhất blog.

**`baiKhop` rỗng KHÔNG có nghĩa là chưa có bài.** `timBaiKhop` chỉ đọc `title`,
đòi phủ >=75% số từ của từ khoá. Bài có `seoTitle` nhắm đúng từ khoá vẫn bị
loại nếu tiêu đề hiển thị không chứa đủ từ. Phân biệt "không ghép được với bài
nào" với "chưa có bài" — chú thích trong `phan-tich.ts` đã cảnh báo đúng điều
này.

Phân bố thật (11/09/2026) cho thấy vì sao viết thêm bài hiếm khi là việc đúng:

```
sua-tieu-de     51 từ · 2.374 hiển thị   <- 63% nhu cầu nằm ở đây
bo-sung         80 từ ·   553 hiển thị
da-tot          11 từ ·   685 hiển thị
viet-moi        48 từ ·   130 hiển thị   <- 3% nhu cầu
```

### Trang 404 không được tính là lượt xem

`TrackVisit` nằm ở layout gốc nên chạy cho mọi trang. Có ngày `/blog:` — đường
dẫn không tồn tại — đứng **đầu bảng** với 12 lượt từ 12 khách, chiếm 28% lưu
lượng. Máy quét gõ bừa URL với user agent giả trình duyệt. Nay trang 404 gắn cờ
trong lúc render để bộ đo bỏ qua.

---

## 4. Việc còn treo

- Khối "trực tiếp" 598 lượt/14 ngày chưa được soi. Với kiểu `/blog:` vừa thấy,
  nhiều khả năng phần lớn là máy. Đáng đào.
- 17fishing chưa nối Search Console.
- `mua-ga-rutin-ha-noi-uy-tin` — chủ shop chưa quyết giữ hay gộp (có ship Hà
  Nội không?). **Đừng tự gộp.**
- Chủ shop chưa chạy gộp hàng loạt 17 bài quận huyện về `mua-ga-rutin-tp-hcm`.
- **Cân nặng gà (30–70g hay 50–70g): chủ shop đã quyết BỎ QUA.** Site đang
  khai hai kiểu ở vài bài. Đừng nêu lại — đã hỏi và đã bị gạt.
- Mã chết: endpoint `crawl-to-drafts` không có lối vào ở giao diện; trang
  `/keywords-cu` cũ.

---

## 5. Đối thủ lolipet.net — đo ngày 15/09/2026

Chủ shop hỏi vì sao họ luôn trên top. Đo cả hai bên:

```
                        GaRutin        lolipet.net
phủ chủ đề rutin        30/31 của họ   31
tốc độ tải              271ms          1.214ms
nặng trang              94KB           174KB
số từ (bài cùng đề)     2.243          2.018
schema                  Article+LB+BC  chỉ Organization
link nội bộ mỗi trang   17             114
TỔNG URL                93             1.929
nội dung cũ nhất        22/03/2026     2013
```

**GaRutin thắng gần hết mặt kỹ thuật và KHÔNG thiếu nội dung.** Hai dòng cuối
là câu trả lời: site 6 tháng tuổi, 93 URL, đấu site 13 năm tuổi, 1.929 URL.

Điểm yếu của họ: gà rutin chỉ là **31/1.929 URL — 1,6% site**. Họ là cửa hàng
thú cưng tổng hợp (hamster, nhím, thỏ, chuột lang). GaRutin **100% gà rutin**.

Chiêu của họ: đăng bài hướng dẫn ~2.000 từ **dưới dạng sản phẩm WooCommerce**,
có giá và nút mua ngay trong bài. **Đừng bắt chước** — nó làm lẫn ý định tìm
kiếm. Nhưng ý đúng thì học: nút mua nằm ngay trong bài hướng dẫn.

Trang họ gửi lần đầu (`/page/1/?s=gà+rutin`) **không thể lên top**: khai
`noindex,follow` và `robots.txt` chặn `/?s=*`. Đó là trang tìm kiếm nội bộ.

### 🔴 www và không-www từng là HAI SITE — đã vá 15/09

Đây là thứ nặng nhất tìm được, và nó **chỉ lộ ra khi có dữ liệu theo TRANG**
(`gsc-trang`, vừa ghép sang GaRutinBE cùng ngày — trước đó chiều này không có).

```
www.garutin.com   6 trang ·  2.866 hiển thị · 133 nhấp  = 20% tổng
garutin.com      16 trang · 11.320 hiển thị · 186 nhấp
```

`www` trả **200, không chuyển hướng** → Google xếp hạng nó như site riêng, hai
bản sao chia nhau tín hiệu nên không bản nào đủ mạnh.

**Thẻ canonical ĐÃ khai đúng ở cả hai bản — và Google vẫn bỏ qua.** Canonical
là gợi ý, không phải mệnh lệnh. Chỉ 301/308 mới ép được. Nhớ điều này: thấy
canonical đúng rồi tưởng yên là sai.

Đã thêm chuyển hướng trong `next.config.ts`, đã dò thấy 308 trên bản chạy thật.
17fishing không dính — `www.17-fishing.com` không phân giải.

### ✅ 21 trang "Mua Gà Rutin [quận]" — ĐÃ GỘP TỪ TRƯỚC, đừng báo động lại

20/21 bài đã đặt `redirectTo = mua-ga-rutin-tp-hcm`, đang 308 trên bản chạy
thật. Giữ lại đúng bài đích: **1.603 hiển thị · 120 nhấp · hạng 5,8**, trang
mạnh thứ tư toàn site.

**Bẫy đã mắc 15/09:** tôi đọc danh sách bài trong CMS, thấy 21 tiêu đề
"Bí Quyết Mua Gà Rutin [quận] Uy Tín" gần như giống hệt nhau và báo động là
trang cửa ngõ đang sống. Sai — **bài đã gộp vẫn nằm nguyên trong danh sách**,
chỉ khác ở cột `redirectTo`. Phải nhìn cột đó trước khi kết luận.

Số hiển thị lẻ tẻ còn thấy ở vài trang (tân bình 53, quận 3 là 4, thủ đức 1)
là dữ liệu **90 ngày**, tính cả giai đoạn trước khi gộp — không phải dấu hiệu
chúng còn sống.

Các chùm trùng CHƯA xử: **3 bài "gà rutin không đẻ"** (chùm đang 0 hiển thị),
**2 bài "bao lâu thì đẻ trứng"**, **6 bài về chuồng** (chùm 919 hiển thị).

### CHÙM "CHUỒNG" — trận đánh trực tiếp, và một lỗi từ vựng

```
"chuồng"  837 hiển thị · 22 từ khoá
"lồng"     82 hiển thị ·  2 từ khoá      → chuồng gấp 10,2 lần
```

**ĐÃ SỬA 15/09** — đổi tên hai sản phẩm sang "Chuồng nuôi gà rutin", giữ
nguyên slug (URL đang có thứ hạng, đổi slug là mất hạng và phải thêm chuyển
hướng — đó là quyết định riêng). Trước khi sửa:

```
/san-pham/long-ga-rutin-cao-cap-size-lon   Lồng gà rutin cao cấp size lớn
/san-pham/long-ga-rutin-cao-cap            Lồng gà rutin cao cấp giá rẻ
```

Thân trang có 14 lần chữ "chuồng" nhưng **tiêu đề thì không**. Trong khi
lolipet có **9 sản phẩm "Chuồng nuôi gà rutin full phụ kiện 1–9"** nhắm đúng
chùm thương mại đó.

Và 9 từ khoá thương mại của chùm này đang ở `chua-du-lieu` — **0 hiển thị**:
mua chuồng nuôi gà rutin · chuồng gà rutin giá rẻ · kích thước chuồng nuôi gà
rutin · thiết kế chuồng nuôi gà rutin · chuồng gà rutin hà nội / đà nẵng.

Đây là họ hàng của cái bẫy `lồng`/`lông` đã ghi ở mục bẫy chung — nhưng lần
này không phải lỗi so khớp, mà là **gọi tên hàng bằng từ khách không dùng**.

### Số liệu Search Console 90 ngày

```
4.191 hiển thị · 103 nhấp · CTR 2,46%

sua-tieu-de   53 từ  2.461 ht   12 nhấp   <- 59% hiển thị, CTR 0,49%
da-tot        12 từ    918 ht   78 nhấp
bo-sung       87 từ    661 ht   10 nhấp
viet-moi      53 từ    151 ht    3 nhấp
```

**Khoảng dịch được (hạng 5–15): 33 từ khoá, 3.388 hiển thị, mới 86 nhấp.**
Đáng chú ý nhất: **"gà rutin" đang ở hạng 9,5 với 1.276 hiển thị mà 5 nhấp.**

Nhóm thương mại đã thắng sẵn, đừng phá: mua gà rutin ở tphcm (h5,1 · 26 nhấp)
· gà rutin tphcm (h5,0 · 10) · bán gà rutin tphcm (h5,6 · 6).

Chỉ 46 từ khoá ở hạng >15 và chúng chỉ có 60 hiển thị — **đừng đổ công vào đó**.

---

### 🔴 Số điện thoại MẪU trên trang nhiều nhấp nhất — sửa 18/09/2026

Bài `mua-ga-rutin-tp-hcm` kết bằng *"gọi điện đến số **0909 123 456**"*. Đó là
dãy số mẫu, không phải của trại. Số thật là **0365008997**, dùng ở 18 chỗ trên
trang chủ và trong link `zalo.me`.

Trang đó có **120 nhấp trong 90 ngày — nhiều nhất toàn site**, và số sai nằm
đúng ở câu kêu gọi hành động. Không biết đã mất bao nhiêu khách vì nó.

Đã sửa thành `<a href="tel:0365008997">0365 008 997</a>`.

**Phép dò số điện thoại phải nhận dạng có dấu cách.** Mẫu đầu tiên tôi viết là
`0\d{2}[\s.]?\d{3}[\s.]?\d{3,4}` — nó **không bắt được** `0909 123 456` vì
nhóm giữa bị cắt. Mẫu đúng: `\b0\d{1,3}[\s.\-]?\d{3}[\s.\-]?\d{3,4}\b`.
17fishing kiểm cùng lúc: dùng đúng `0358319291` ở cả 45 chỗ.

### Blog không có cửa sang gian hàng — sửa 18/09/2026

Đo 18/09: **6/52 bài** có liên kết sang sản phẩm. 17fishing là **47/89**.

Bốn bài mạnh nhất sau `lam-chuong-ga-rutin` — cộng **4.619 hiển thị** — không có
một liên kết sản phẩm nào: `giong-ga-rutin-nho-nhat-the-gioi` (1.750),
`mua-ga-rutin-tp-hcm` (1.626 · 120 nhấp), `phan-biet-ga-rutin-khoe-manh` (730),
`may-ap-trung-ga-rutin` (513).

**Cách sửa rẻ nhất: các bài màu và bài giá ĐÃ CÓ sẵn bảng liệt kê đúng tên sản
phẩm**, chỉ thiếu việc biến tên thành liên kết. Không thêm văn vào bài đang xếp
hạng — chèn chữ vào đó là rủi ro không cần thiết.

Hai bẫy khi làm việc này:

1. **Tên trong ô bảng bị tách khỏi thẻ `<strong>`.** Nhiều ô viết
   `<strong>Trắng</strong> (trống hoặc mái)` — phần trong ngoặc nằm NGOÀI thẻ.
   Khớp cả cụm thì trượt; phải khớp đúng phần in đậm.
2. **Thay cụm DÀI trước.** Không thì "Trắng" nuốt mất "Trắng đốm" và
   "Trắng đốm vàng".

**Số đo sau:** 13/52 bài có dẫn sang hàng · hiển thị được phủ **3.965 → 8.584** ·
sản phẩm không bài nào dẫn tới **14/20 → 0/20**.

### Hai phép đo của tôi báo sai hôm 18/09

**`?days=` bị BỎ QUA ở mọi endpoint phân tích.** Tham số thật là `from` và `to`
(`tracking.controller.ts`). Gọi `?days=7` trả về **toàn bộ lịch sử**, và tôi đã
báo "826 khách Facebook trong 7 ngày" trong khi số 7 ngày thật là 30.

**GaRutin giảm 42% lượt xem là ẢO.** Bộ lọc bot siết lại deploy `1b86db5` ngày
**16/09 10:30**, đúng giữa tuần đo. Khách riêng chỉ giảm 22%, dưới ngưỡng. Mốc
nền sạch tính từ 16/09 trở đi — đừng so với số trước ngày đó.

### Số liệu gà — CHỐT 18/09/2026, đừng suy lại

**70–80 gram · 150–250 trứng mỗi năm.** Chủ trại chốt, lấy gian hàng làm nguồn
đúng vì số đó do người cầm gà viết.

Trước đó blog và gian hàng đá nhau: blog ghi **50–70g** (13 lần) và **250–300
trứng** (6 lần), gian hàng ghi 70–80g và 150–250. Khách đọc blog rồi mở trang
sản phẩm là thấy ngay. Đã sửa 16 bài blog cho khớp.

**Ba chỗ KHÔNG được thay mù khi đụng tới hai con số này:**

1. `nuoi-ga-rutin-mua-dong` có `50–70cm` — đó là **chiều cao kê chuồng**, không
   phải cân nặng. Mẫu thay bắt buộc phải đòi đơn vị gram.
2. `ga-rutin-coi-coc-cham-lon` tách `50–70g (mái) và 40–55g (trống)`. Đổi riêng
   vế mái thì con số trống thành vô nghĩa — phải viết lại cả cụm.
3. `ga-rutin-vs-chim-cut` là **bảng so sánh**: cột chim cút Nhật giữ nguyên
   250–300, đó là số thật của loài đó. Chỉ đổi cột gà rutin.

**Đổi số thì phải sửa cả câu quanh nó.** "150–250 quả/năm" mà vẫn viết "gần như
ngày nào cũng đẻ" là tự mâu thuẫn; phép tính "5 mái = 1.250–1.500 quả" cũng phải
đổi theo. Sửa xong ba chỗ đó. Tiện tay sửa luôn một lỗi hiển nhiên có sẵn:
`ga-rutin-de-trung-2` viết "một con mái đẻ **5 quả mỗi ngày**".

**`&nbsp;` làm lọt lưới.** `cach-cham-soc-ga-rutin` viết `50–70&nbsp;g` nên mẫu
`\s*` không bắt được, dò trên văn bản đã bóc thẻ thì thấy mà thay trên HTML thô
thì trượt. Mẫu phải nhận cả `&nbsp;`.

### 20 mô tả sản phẩm — viết lại 18/09/2026

Hiện trạng trước khi viết: **14/20 sản phẩm chỉ có 15–32 từ** (bốn gạch đầu dòng
emoji), và cả 20 cộng lại được **25 hiển thị trong 90 ngày**. Hai chuồng dùng
chung một mô tả chỉ khác kích thước; ba combo cũng vậy.

**Cái khó là 13 sản phẩm gần như giống hệt nhau** — cùng một con gà, khác mỗi bộ
lông. Viết 13 trang cùng nội dung chăm sóc là tự tạo 13 trang cạnh nhau. Cách
làm: mỗi trang chỉ giữ phần RIÊNG (nhìn thế nào ra màu này, có đoán được trống
mái không, giá vì sao chênh, ghép với màu nào), phần chung đẩy sang blog bằng
liên kết. Cổng kiểm có thêm phép đo **tỉ lệ câu trùng giữa mọi cặp mô tả**;
kết quả 0/190 cặp trùng.

**Nhắm `gà rutin ngũ sắc`** — từ khoá có 3 biến thể trong bảng gợi ý mà chưa
trang nào nhận. Đích là `trong-hac-he-7-mau-ga-rutin`, và nội dung nói đúng sự
thật: bộ lông bảy màu là lông tự nhiên của con TRỐNG, mái cùng dòng nâu trơn.

**Bẫy: hai sản phẩm trùng tên hệt nhau.** Cả `mai-vang-ga-rutin-cho-trung` và
`mai-vang-ga-rutin` đều tên "Mái vàng", cùng giá 70.000đ. Hàm tìm theo tên trả
về con đầu tiên → sinh ra một trang **tự trỏ vào chính nó**. Tìm sản phẩm theo
**slug**, đừng theo tên. Cần đổi tên một trong hai cho khách khỏi chọn nhầm.

**Bẫy so khớp:** `/san-pham/long-ga-rutin-cao-cap` là tiền tố của
`...-cao-cap-size-lon`, và `/san-pham/mai-vang-ga-rutin` là tiền tố của
`...-cho-trung`. Dò bằng `includes` báo tự trỏ giả ở hai món. Chặn ở dấu nháy.

**Số đo sau:** 20/20 mô tả sạch giọng · 0 quá mỏng · 0 liên kết gãy · 0 cặp
trùng nội dung · 0 sản phẩm không được món nào trỏ tới · 20/20 trang trả 200.

### Liên kết nội bộ — 28 chỗ gãy, sửa 18/09/2026

Phát hiện khi đối chiếu với 17fishing: `noi-noi-bo.ts` hai shop **mã giống hệt**,
chỉ khác chú thích. Sửa một bên xong kiểm bên kia là đúng luật, và lần này bên
GaRutin nặng hơn.

**13 liên kết trỏ tới `/blog/ga-rutin`** — không có bài nào slug đó, web trả 404.
Cả 13 neo đều kiểu "blog của chúng tôi" / "bài viết", tức chúng muốn về trang
chỉ mục `/blog` (486 hiển thị, 7 nhấp trong 90 ngày). Đã trỏ lại về `/blog`.

**15 liên kết nữa trỏ tới slug BỊA** — đúng thứ mà chú thích đầu `noi-noi-bo.ts`
cảnh báo, và là lần thứ hai: `cham-soc-ga-rutin` (thật là `cach-cham-soc-ga-rutin`),
`ga-rutin-la-gi` (thật là `giong-ga-rutin-nho-nhat-the-gioi`), `nuoi-ga-rutin`,
`cach-nuoi-ga-rutin`, `kinh-nghiem-nuoi-ga-rutin`, `ga-rutin-bi-ky-sinh-trung`,
`cach-nhan-giong-ga-rutin`, `huong-dan-nuoi-ga-rutin-trong-nha`. Mỗi cái đều có
bài thật tương ứng — đã ánh xạ theo danh sách 52 slug sống, không đoán.

**Đếm liên kết gãy phải quét TOÀN BỘ slug, đừng dò một slug.** Lần đầu tôi chỉ dò
`/blog/ga-rutin` nên báo "13 cái, xong" trong khi thực tế còn 15 cái khác.

**18 neo "nuôi gà rutin" trỏ vào bài MÙA ĐÔNG.** Bài đó có **0 hiển thị** trong
GSC, nên 18 neo mang cụm lõi của shop đang dồn vào một trang Google không hề
hiện. Đích đúng là `nuoi-ga-rutin-tai-nha`.

Sửa nội dung **không đủ**: bộ nối chạy lúc lưu và chèn lại ngay — 9/26 bài bị
chèn lại trong chính lệnh PATCH. Phải đổi **cụm** trước: đổi thẻ `nuôi gà rutin`
thành `cách nuôi gà rutin tại nhà`, khi đó bài đại diện trở thành chính bài trụ
(dòng 57 chọn bài đầu tiên có cụm trong TIÊU ĐỀ). Sau đó vá nội dung mới đứng.

**Số đo sau khi sửa:** 52 bài sống · liên kết gãy 0 (từ 28) · mồ côi 0/52
(từ 5) · 6,6 liên kết mỗi bài.

---

## 6. Bản đồ API quản trị

Tất cả sau `JwtAuthGuard`, tiền tố `https://api.garutin.com/api`.

```
sản phẩm   GET/POST /admin/products · PATCH,DELETE /admin/products/:id
           POST /admin/products/ai/{generate-description,improve-description,optimize-seo}
bài viết   GET/POST /admin/posts · PATCH,DELETE /admin/posts/:id
           POST /admin/posts/gop                    gộp bài, chuyển hướng 301
           POST /admin/posts/ai/{generate,improve,optimize-seo}
           POST /admin/posts/ai/{improve,optimize-seo}/{prompt,apply}   đường làm tay
phân tích  GET /admin/analytics/{visits,table,sources,hours,product-funnel,
                                 orders,top-products,monthly-compare,product-conversion}
từ khoá    GET /admin/keywords/phan-tich · POST /admin/keywords/bo-sung{,/prompt,/apply}
           POST /admin/keywords/dong-bo-search-console
review     GET /admin/reviews · POST/PATCH/DELETE
prompt AI  GET /admin/ai-prompts · PUT/DELETE /admin/ai-prompts/:key
cấu hình   GET/PATCH /admin/site-config
```

`POST /api/reviews` **không có guard** — ai trên Internet cũng ghi được chữ tuỳ
ý vào CSDL. Nhớ điều này khi đọc nội dung review.

---

## 7. Prompt AI

`src/ai-prompts/registry.ts` là **nguồn sự thật** của prompt mặc định; bảng
`ai_prompts` chỉ chứa bản ghi đè, sửa được từ CMS.

Thay biến dùng `{{ten}}`, **không phải `${ten}`** — nội dung này do người dùng
gõ và lưu trong CSDL; nội suy `${}` là chạy mã tuỳ ý lấy từ CSDL.

Prompt sản phẩm và bài viết **khác nhau về bản chất**: người tìm bài viết muốn
BIẾT, người tìm sản phẩm muốn MUA. Tiêu đề SEO sản phẩm cấm mở đầu bằng "Cách",
"Hướng dẫn", "Bí quyết", "Top N" — chúng kéo trang sản phẩm ra tranh hạng với
chính blog của shop.

Mọi lệnh AI của sản phẩm bật `jsonMode: true` và in thẳng khuôn JSON trong
prompt. Không làm vậy thì mô hình in bảng tự chấm điểm thay cho câu trả lời —
đã xảy ra thật.

---

## 8. Vận hành

```
deploy    push vào main → GitHub Actions → EC2
          rm -rf node_modules && npm ci && build && migration && pm2 restart
          mất vài phút, KHÔNG có môi trường thử
kiểm tra  npx tsc -p tsconfig.build.json --noEmit
migration mới nhất: 1800000000023 — tiếp theo là 024
CMS       Vercel, tự deploy khi push
```

Không có Redis, hàng đợi, hay cron. Một tiến trình PM2 và Postgres. Cần chạy
nền thì dùng bảng trong Postgres + vòng lặp trong tiến trình — đừng thêm hạ
tầng phải vận hành.

Kiểm bản đã lên: dò cho tới khi thấy thay đổi thật. Route mới thì `404 → 401`
là bằng chứng đã lên **và** guard còn nguyên. Đã từng chèn route giữa
`@UseGuards` và route bên dưới làm rớt guard của nó — kiểm cả hai.

---

## 9. Bẫy theo repo

Ba repo của shop dùng chung hồ sơ này, nhưng mỗi cái có bẫy riêng. Gom cả về đây
chứ không rải vào `CLAUDE.md` từng repo: rải ra là sáu chỗ phải nhớ cập nhật, và
đã có lần một cái bẫy nằm cả hai nơi rồi hai bên nói khác nhau.

### GaRutinBE

**`registry.ts` là nguồn sự thật của prompt AI**, bảng `ai_prompts` chỉ chứa bản
ghi đè. Sửa prompt thẳng trong CSDL mà không sửa registry là lần deploy sau mất sạch.

**`phan-tich.ts` ghim `lồng`/`lông`, `chuồng`/`chuông` thành mã riêng** trước khi
bỏ dấu. Thêm từ khoá mới có nguy cơ chập thì phải thêm vào bảng đó.

**Kiểm hàm sinh UUID của migration gần nhất trước khi viết cái mới** — hai shop
không giống nhau, chép chéo là hỏng lúc deploy.

### GaRutinWeb

**Bộ tối ưu ảnh của Next đã TẮT.** Hạn mức Vercel cạn là mọi ảnh trả 402 và biến
mất sạch — đã xảy ra thật. Ảnh nén sẵn tại nguồn trên R2. Đừng bật lại mặc định.

**Canonical phải khai ở TỪNG route.** Metadata ở layout gốc được mọi route kế
thừa, nên một canonical ở đó biến cả 20 trang sản phẩm và 69 bài viết thành "bản
trùng của trang chủ". Đã sửa 11/09 — đừng đưa canonical trở lại layout.

**`src/lib/gia.ts` là nơi DUY NHẤT quyết định giá hiển thị.** Trước đây có bốn
bản chép tay, mỗi nơi một kiểu.

### GaRutinCMS

**`VITE_*` nhúng lúc BUILD.** Đổi biến môi trường xong phải build lại, không thì
giá trị cũ vẫn nằm trong gói.

**Xem trước sản phẩm bị giới hạn chiều cao** (`maxHeight: 420`) — mô tả dài bị
cắt. Cố ý, để form không dài vô tận.
