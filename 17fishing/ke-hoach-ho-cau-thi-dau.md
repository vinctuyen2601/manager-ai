# Kế hoạch: Hồ câu dịch vụ — thi đấu nhiều người (game câu cá)

Soạn 08/12/2026 theo yêu cầu chủ shop: *"làm hồ câu dịch vụ để có thể cho nhiều người chơi vào thi đấu"*.
Trạng thái: **GIAI ĐOẠN 1 ĐÃ LÊN (09/12/2026)** — BE `89a9f60`+`85f6dbb` (migration 065), game `9cd1c77`, CMS `b1e4556`.
**Chưa có giải nào được tạo** — chủ shop tạo trong CMS → Tổng quan → Giải câu cá. Giai đoạn 2–3 chưa làm.

### Chủ shop đã chốt (09/12/2026)
| | Chốt |
|---|---|
| Luật điểm | **Tổng ký** |
| Số lượt | **Không giới hạn** — bảng xếp hạng lấy **lượt tốt nhất** mỗi người (không cộng dồn, khỏi cày) |
| Đồ | **HAI thể thức**: `thue` đồ thuê ngang nhau, *ăn tiền giải* · `ba_chu` mang đồ riêng, *"bá chủ server"*, xếp hạng khoe |
| Vé | **Miễn phí** |
| Giải thưởng | Nhập trong CMS khi tạo giải — **chưa chốt giá trị; chưa tra thủ tục khuyến mại** |

### Đã làm khác kế hoạch gốc — đọc trước khi sửa
- Không làm điểm câu mới: ca thi chạy ở **hồ đầu + bộ cảnh `hodichvu`** (dãy chòi câu, bảng hiệu), chỗ ngồi gốc.
- Đồ thuê = Phong Vân + dây PE + giun + phao lông công (`DO_THUE` main.js), qua `S.doThue` — KHÔNG ghi vào
  `save.equip`. Thi đồ thuê còn tắt: thiên phú lực kéo, sức cá theo cấp (`GIAI_LV` 3), bo nhanh theo cấp, nới tân
  thủ, nới Lv.≤4, tự bo. Mô phỏng: người khá Lv.1 lên 60/60, Lv.40 57/60, bo 20–55 s/con — ngang nhau thật.
- Chống gian lận: máy chủ rút sẵn cả ca cá; chỉ số tăng dần; thời gian bo ≥ max(8 s, 4 s × kg) (đồ thuê) /
  max(1 s, 0,05 s × kg) (bá chủ) — ngưỡng ~40% mức nhanh nhất mô phỏng được; nộp cách nhau ≥ 4 s. Sai thì **từ
  chối con đó**, 3 lần mới loại cả lượt (1 lần có thể là mạng gửi lại).
- Ca 10 phút đồ thuê ≈ 10–15 con (mỗi con bo 20–55 s) — nếu thấy chậm, rút `thoiLuong` hoặc nới đồ thuê trong `luat`.

---

## 1. Số liệu làm nền (đừng bỏ qua mục này)

Phễu game 30 ngày tới 08/12/2026 (`GET /api/admin/analytics/game?ngay=30`):

| | |
|---|---|
| Người vào game | **41** (4–14 người/ngày) |
| Người câu lên ít nhất 1 con | 19 |
| Đăng nhập số điện thoại | 12 |
| Khách mới nguồn `fishing3d` | 9 |

**Hệ quả:** 14 người/ngày rải đều 24 giờ thì hầu như không bao giờ có 2 người online cùng lúc. Thi đấu
"vào phòng, đấu trực tiếp" mà làm trước thì người chơi sẽ thấy **phòng trống** — tệ hơn là không có tính năng.

Nên kế hoạch đi theo thứ tự: **thi đấu lệch giờ trước** (ai chơi lúc nào cũng được, so bảng xếp hạng chung),
**cảm giác đông người** sau, **đấu trực tiếp cùng lúc** chỉ khi số người online cùng giờ đủ lớn.

Mục tiêu của game vẫn là **thu tệp khách 17-fishing**. Giải đấu là cách kéo người đăng nhập bằng số điện thoại
và quay lại — giải thưởng là phiếu mua hàng ở shop, nên người nhận giải là khách có lý do vào shop.

---

## 2. Hồ dịch vụ trong game trông thế nào

Một điểm câu mới **"Hồ dịch vụ 17-Fishing"**, mô phỏng hồ câu dịch vụ thật ở Việt Nam:

- **Câu theo ca**: mỗi lượt thi đấu là một ca ngắn (đề xuất **10 phút** thời gian chơi), đồng hồ đếm ngược trên HUD.
- **Đồ thuê của hồ**: mọi người dùng cùng một bộ cần + dây + mồi do hồ phát. Cấp và đồ riêng **không** mang vào —
  người mới Lv.1 và người Lv.40 thi ngang nhau, chỉ hơn nhau ở tay bo. Đây là điều kiện để giải đấu công bằng và
  để người mới dám vào.
- **Cá thả theo giải**: mỗi giải có danh sách loài + khung cân riêng (giải "Chép" / giải "Trắm" / giải "Cá tạp").
- **Luật tính điểm** chọn theo giải: tổng ký · con to nhất · số con. Hồ dịch vụ thật hay chơi cả ba.
- **Tự bo tắt** trong ca thi đấu (thi tay bo).
- Cảnh: dãy chòi câu dọc bờ, các chòi khác có **người câu ảo** — tên người chơi thật đang/đã thi trong giải này,
  thỉnh thoảng giật cá lên theo đúng kết quả thật của họ (xem mục 4, giai đoạn 2).

---

## 3. Chống gian lận — phần khó nhất

Hiện **toàn bộ logic câu chạy ở máy người chơi** (rút cá `S.pickFish`, trận bo `cdFight`, lưu `localStorage`).
Ai mở console cũng sửa được cân cá. Không sao với game vui, nhưng **có giải thưởng thật thì phải có máy chủ làm trọng
tài**. Mức đủ dùng cho quy mô này:

1. **Máy chủ phát lượt**: bấm "Vào thi" → máy chủ tạo lượt, trả `seed` + **danh sách cá đã rút sẵn** (loài, cân) cho cả
   ca. Máy người chơi chỉ được câu đúng các con đó, theo thứ tự.
2. **Nộp kết quả**: mỗi con lên cá gửi `{chỉ số con, thời gian bo, nhật ký nén của trận bo}`. Máy chủ kiểm:
   con đó có trong danh sách đã phát · thời gian bo ≥ mức tối thiểu theo cân · tổng thời gian ≤ thời lượng ca +
   sai số mạng · không nộp quá thời hạn.
3. **Một số điện thoại — một lượt tính điểm / giải** (hoặc N lượt, chọn lượt tốt nhất — chủ shop chọn).
4. **Trao giải qua Zalo**: số điện thoại không xác thực (đã chốt không OTP), nên **trước khi trao giải gọi/nhắn Zalo**
   người thắng. Đây cũng là lúc chủ shop có cuộc trò chuyện thật với khách — chính là mục tiêu.

Chưa cần: chạy lại trận bo phía máy chủ, chống bot tinh vi. Giải nhỏ, người ít — kiểm hợp lý + gọi xác minh là đủ.
Nếu giải lớn lên thì mới tính tới phát lại nhật ký trận bo ở máy chủ.

---

## 4. Các giai đoạn

### Giai đoạn 1 — Giải đấu lệch giờ (làm trước) · ước ~4–6 phiên làm việc

**Backend `17fishing-BE`** (migration 065):

```
game_giai   id · ten · bat_dau · ket_thuc · luat jsonb (loài, khung cân, cách tính điểm, số lượt/người, thời lượng ca)
            · giai_thuong jsonb · trang_thai (nhap|mo|dong|da_trao)
game_luot   id · giai_id · customer_id · seed · danh_sach_ca jsonb · bat_dau · nop_luc · ket_qua jsonb · diem · hop_le · ly_do
```

```
GET  /customer-auth/game-giai              giải đang mở + bảng xếp hạng (công khai, cache 30 s)
POST /customer-auth/game-giai/:id/vao      token game → tạo lượt, trả seed + danh sách cá
POST /customer-auth/game-giai/luot/:id/ca  nộp từng con lên cá (kiểm như mục 3)
POST /customer-auth/game-giai/luot/:id/xong  chốt lượt, tính điểm
```

Mọi lệnh gọi đều ngắn — không đụng trần 30 giây của CloudFront. Không cần WebSocket.

**CMS `17fishing-CMS`:** trang "Giải câu cá": tạo/sửa giải (luật, thời gian, giải thưởng) · bảng xếp hạng ·
đánh dấu lượt không hợp lệ · nút "đã trao giải" · xuất danh sách số điện thoại người dự giải.

**Game `fishing3d`:**
- Điểm câu "Hồ dịch vụ" (cảnh chòi câu), nút **🏆 Giải đấu** trong Hành trang: xem giải đang mở, luật, bảng xếp hạng,
  thời gian còn lại; bắt buộc đăng nhập.
- Chế độ thi: đồ thuê, tự bo tắt, đồng hồ ca, cá lấy từ danh sách máy chủ phát, kết quả nộp từng con.
- Kết thúc ca: thẻ tổng kết + hạng hiện tại + nút chia sẻ (ảnh khoe có sẵn trong `anh-khoe.js`).
- Sự kiện phễu mới (`game_giai_vao`, `game_giai_xong`) — **sửa whitelist BE trước, deploy, rồi mới bắn từ game**.

### Giai đoạn 2 — Cảm giác đông người · ~2–3 phiên

- Game hỏi máy chủ mỗi ~10 giây khi đang ở hồ dịch vụ: "ai vừa lên cá gì" → dòng tin chạy
  *"Anh Tuấn vừa lên Chép 3,2 kg"*, và người câu ảo ở các chòi giật cá đúng lúc đó.
- Lượt đã thi xong vẫn hiện thành **bóng người câu** phát lại theo nhịp thật — hồ trông có người dù không ai online.
- Vẫn chỉ là hỏi định kỳ (polling), không WebSocket.

### Giai đoạn 3 — Đấu trực tiếp cùng giờ · CHỈ LÀM KHI SỐ LIỆU CHO PHÉP

Điều kiện mở: một **giải hẹn giờ** (vd 20h tối thứ Bảy) có **≥ 15 người** vào cùng khung 30 phút, hai lần liên tiếp.

Khi đó: thêm `@nestjs/websockets` + socket.io vào BE (CloudFront hỗ trợ WebSocket; một máy EC2 + pm2 đủ cho vài
trăm kết nối), phòng 6–10 người, cùng một danh sách cá, bảng điểm sống. Trước mốc đó, làm phần này là xây phòng trống.

---

## 5. Chi phí

- **Hạ tầng:** gần như 0. Mỗi lượt thi ~20–40 lệnh gọi nhỏ; 100 lượt/ngày vẫn là tải không đáng kể cho máy hiện tại.
  Bảng `game_luot` mỗi dòng vài KB.
- **Giải thưởng:** chủ shop quyết. Đề xuất phiếu giảm giá shop (vd 50–100k cho hạng 1–3/tuần) — chỉ tốn khi khách mua
  thật, và buộc người thắng vào shop.
- **Công làm:** giai đoạn 1 khoảng 4–6 phiên (BE + CMS + game + kiểm bằng mô phỏng), giai đoạn 2 thêm 2–3.

---

## 6. Rủi ro

| Rủi ro | Cách đỡ |
|---|---|
| Không ai dự giải (41 người/tháng) | Giải 1 tuần, không cần đông cùng lúc; quảng bá giải trên trang shop + Zalo OA + nhóm câu cá; đo bằng `game_giai_vao` |
| Sửa console để gian lận | Máy chủ phát cá + kiểm thời gian (mục 3); xác minh Zalo trước khi trao |
| Số điện thoại ảo lấy giải | Trao giải chỉ qua liên hệ Zalo/điện thoại thật |
| **Quy định khuyến mại** | Giải thưởng có giá trị trong chương trình gắn với bán hàng có thể thuộc diện phải thông báo/đăng ký khuyến mại. **Chưa tra cứu** — cần kiểm trước khi công bố giải có thưởng. Giải thuần thi tài (xếp hạng theo kỹ năng, không bốc thăm) thường nhẹ thủ tục hơn giải may rủi |
| Bảng xếp hạng trống làm nản | Giai đoạn 2 (bóng người câu) + để lượt thử của chủ shop/nhân viên hiện như người chơi thường |

---

## 7. (Đã chốt 09/12/2026 — xem đầu tệp) Câu hỏi gốc

1. **Giải thưởng** là gì, bao nhiêu, mỗi tuần hay mỗi đợt? (Ảnh hưởng thủ tục khuyến mại — mục 6.)
2. **Số lượt tính điểm / người / giải**: 1 lượt duy nhất, hay N lượt lấy lượt tốt nhất? (Nhiều lượt = người quay lại nhiều hơn.)
3. **Luật mặc định** cho giải đầu: tổng ký, con to nhất hay số con?
4. **Đồ thuê ngang nhau** (đề xuất) hay cho mang đồ riêng?
5. Có muốn **vé vào hồ bằng xu** trong game không (vừa tiêu bớt xu đang lạm phát — xem báo cáo cân bằng)?

## 8. Ghi vào nhật ký quyết định khi chốt

Khi chủ shop chốt, ghi QĐ mới vào `chung/NHAT-KY-QUYET-DINH.md` với dự đoán đo được, ví dụ:
*"giải tuần đầu có ≥ 10 số điện thoại dự giải, trong đó ≥ 3 số chưa từng đăng nhập game"* — kiểm bằng `game_luot` +
`customers.created_at`.
