# Decision Brief: Làm mỏng viền sáng của UI mica (style Kính)
Ngày: 2026-11-30 · Trạng thái: DRAFT

## 1. Bối cảnh & mục tiêu
Style "Kính" (mica) hiện có viền sáng dày: `--glass-bw:1px` (viền) cộng highlight mép trên `--glass-hi: inset 0 1px 0 …`. Người dùng thấy viền hơi dày. Mục tiêu: làm viền/highlight mỏng lại, giữ nguyên chất liệu kính.

## 2. Scope
### In scope
- Style Kính (`html[data-style=glass]`), sáng và tối, ở `index.html` (mobile/APK) và `desktop/index.html`.
- Giảm `--glass-bw` từ 1px xuống 0.5px (hairline, dùng cùng `--hair` của app).
- Giảm highlight mép trên: `inset 0 1px 0 …` → `inset 0 .5px 0 …` ở các token `--glass-hi` của style Kính (sáng + tối).
- Giữ nguyên màu/độ trong suốt của viền (không đổi alpha) để chỉ đổi độ dày; nếu trên máy DPR thấp 0.5px bị mất nét thì dùng 0.75px.

### Out of scope
- Hextech, Linear; màu nền, blur, bóng, bo góc, grain.
- Viền thường (`--line`) của các style không phải kính.
- `data/`, `img/`, `icons/`, `android/`.

## 3. Quyết định đã chốt
1. Chỉ đổi độ dày, không đổi màu/alpha (người dùng chỉ nói "dày").
2. Sửa ở token (`--glass-bw`, `--glass-hi`) để mọi thành phần mica đổi cùng lúc, không sửa từng selector.
3. Áp cả mobile và desktop để hai bản nhất quán.

## 4. Phương án đã loại
- Giảm alpha viền: loại vì làm viền mờ chứ không mỏng.
- Bỏ hẳn viền: loại vì mất cảm giác kính.

## 5. Ràng buộc
Không đổi gì khác ngoài các token trên; giữ phong cách code hiện tại.

## 6. Definition of Done
- [ ] `--glass-bw` ở style Kính = .5px (hoặc .75px nếu .5px mất nét) trong cả 2 file; mọi `--glass-hi` style Kính dùng mép trên ≤ .5px.
- [ ] Ảnh chụp Playwright trước/sau (Thư viện, Chi tiết thẻ, tab bar, ô tìm kiếm) ở Kính sáng + Kính tối, mobile 390×844 và desktop 1440×900: viền thấy mỏng hơn rõ rệt, không mất viền.
- [ ] Hextech và Linear không đổi (so ảnh chụp).
- [ ] `git diff --stat` chỉ gồm `index.html`, `desktop/index.html` (+ `version.json`/`sw.js` nếu quy trình yêu cầu).
- [ ] Không lỗi console.

## 7. Rủi ro
- Viền .5px có thể gần như biến mất trên màn DPR 1 → dùng .75px làm dự phòng.

## 8. Hướng dẫn cho executor
- Chỉ sửa 2 file HTML ở các token nêu trên; gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.

## 9. Câu hỏi còn mở
(Trống)
