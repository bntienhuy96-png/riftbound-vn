# Decision Brief: Gỡ hẳn code giao diện Hextech (đang ẩn)
Ngày: 2026-12-01 · Trạng thái: DONE (đã thực thi, xem DoD)

## 1. Bối cảnh & mục tiêu
Phong cách Hextech ("Legacy" theo Showdown Calc) đang bị ẩn bằng `HEXTECH_ON=false` ở cả `index.html` (mobile) và `desktop/index.html`; mã vẫn nằm trong file (~110 chỗ mỗi file: biến token, khối CSS `html[data-style=hextech]`, trang trí `.hxg/.hxd/.hx-ring`, mục trong danh sách phong cách, font). Người dùng muốn gỡ hẳn để file gọn và hết mã chết.

## 2. Scope
### In scope
- **`index.html` và `desktop/index.html`:** xóa
  - cờ `HEXTECH_ON`, nhánh `hextech` trong `okStyle()`/`TC`, mục Hextech (đã comment) trong danh sách phong cách, và mọi nhắc tới "hextech" trong mã JS/HTML (kể cả các phần tử trang trí `.hxg/.hxd/.hx-ring` trong markup và JS vẽ/ẩn chúng);
  - toàn bộ khối token `html[data-style=hextech]` và các luật CSS `html[data-style=hextech] …`, `:where(html[data-style=hextech]) …`, các biến chỉ dùng cho Hextech (`--gold*`, `--g0/--g2`, `--font-display` nếu chỉ Hextech dùng, v.v.), các `@keyframes`/hiệu ứng chỉ phục vụ Hextech;
  - comment/khối chú thích mô tả Hextech.
- **Tương thích ngược:** người dùng nào đã lưu `rb_style="hextech"` tự rơi về `glass` (như hiện nay); không báo lỗi.
- **Phông:** `fonts/` (Josefin Sans, Lexend + `OFL.txt`) và các `@font-face` tương ứng — chỉ xóa phần **chỉ phục vụ Hextech** (kiểm bằng cách tìm mọi chỗ dùng `Josefin Sans`, `Lexend`, `--font-display`, `--font`); nếu phông nào còn được Glass/Linear dùng thì giữ nguyên.
- Cập nhật nơi tham chiếu thư mục/file phông nếu bị xóa (`sw.js` SHELL nếu có, `tools/build_index.py`, `.github/workflows/apk.yml` — bước `cp -r data img icons fonts vendor` sẽ lỗi nếu thư mục `fonts` biến mất → sửa tối thiểu).
- Không đổi giao diện của Glass (Kính) và Linear: so ảnh chụp trước/sau.

### Out of scope
- Mọi tính năng khác, dữ liệu, Java/APK, bulk chung, quét thẻ, deck.

## 3. Quyết định đã chốt
1. Gỡ hẳn (không giữ lại dưới dạng comment).
2. Giữ khả năng chạy của `rb_style` cũ bằng việc rơi về `glass`.
3. Phông: chỉ xóa nếu thật sự không còn nơi nào dùng (đã kiểm), tránh làm vỡ Glass/Linear.

## 4. Phương án đã loại
- Giữ nguyên chỉ ẩn: người dùng muốn gỡ.

## 5. Ràng buộc
- Chỉ xóa/rút gọn, không đổi hành vi. Không chạm vào các tính năng đang được người khác/agent chỉnh (xem mục 8: làm sau khi các thay đổi đang chạy đã merge để khỏi xung đột).

## 6. Definition of Done
- [x] `grep -ci hextech` trên `index.html` và `desktop/index.html` = 0 (và không còn `.hxg/.hxd/.hx-ring/--gold`), trừ nhắc tới chuỗi `rb_style` cũ trong comment tương thích nếu cần (nêu rõ).
- [x] Chọn `rb_style=hextech` trong localStorage → app mở bằng Kính, không lỗi console (mobile + desktop).
- [x] Ảnh chụp trước/sau cho Kính (sáng/tối) và Linear (sáng/tối): mobile 390×844 và desktop 1440×900 các màn Thư viện, Chi tiết thẻ, Bulk, Deck, Cài đặt — giống hệt (so pixel; chênh lệch nếu có phải giải thích).
- [x] Danh sách phong cách trong Cài đặt vẫn chỉ có Kính và Linear; đổi phong cách hoạt động.
- [x] Phông: báo cáo phông nào xóa/giữ và lý do; nếu xóa thì `fonts/` và các tham chiếu (build, workflow, sw) khớp, workflow `apk.yml` không còn tham chiếu file không tồn tại (kiểm bằng đọc script/chạy `tools/build_index.py` cục bộ).
- [x] Kích thước `index.html`, `desktop/index.html` và tổng `fonts/` trước/sau được báo cáo.
- [x] `git diff --stat` chỉ gồm `index.html`, `desktop/index.html`, phông, các file build/workflow cần sửa, brief; commit + push nhánh `claude/hopeful-mendel-w77kze`.

## 7. Rủi ro
- Biến/hằng dùng chung giữa Hextech và Glass bị xóa nhầm → so ảnh pixel + tìm mọi tham chiếu trước khi xóa.
- `apk.yml`/`build_index.py` còn tham chiếu `fonts/` → sửa cùng lúc.

## 8. Hướng dẫn cho executor
- THỨ TỰ: tác vụ "deck kiểm bulk chung" đã commit trên cùng nhánh (4b82e61) nên làm tiếp trên nhánh này, không có agent nào khác đang sửa `index.html`.
- Được sửa: `index.html`, `desktop/index.html`, `fonts/**`, `sw.js`, `tools/build_index.py`, `.github/workflows/apk.yml` (tối thiểu), brief này.
- Gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.

## 9. Câu hỏi còn mở
(Trống)

## 10. Kết quả thực thi
- `index.html` 268623 → 249368 B; `desktop/index.html` 109236 → 89568 B; `fonts/` 151009 B → xóa hẳn (Josefin Sans + Lexend chỉ Hextech dùng; Kính/Linear dùng phông hệ thống `--font`).
- `grep -ci hextech`: 103/111 → 0/0. Ảnh trước/sau (Kính, Linear × sáng/tối; mobile + desktop): chỉ lệch nhiễu 1–270 px rải rác, cùng mức giữa hai lần chụp bản cũ.
- `version.json` do CI (`version-on-push.yml`) tự sinh lại, không sửa tay.
