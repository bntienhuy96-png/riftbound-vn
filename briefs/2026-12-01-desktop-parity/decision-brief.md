# Decision Brief: Đưa bulk chung, tổng giá trị, Lưới/Danh sách, deck nâng cấp và EN/VIE sang bản desktop
Ngày: 2026-12-01 · Trạng thái: HỦY (2026-12-01) — người dùng quyết định dùng bản điện thoại cho cả máy tính; desktop giữ nguyên, không bảo trì thêm. Chưa thực thi dòng code nào.

## 1. Bối cảnh & mục tiêu
Bản desktop (`desktop/index.html`, ~90 KB, bố cục sidebar + thư viện lưới/sách chi tiết, Deck, In proxy A4, Bulk, Keyword) mới chỉ nhận dữ liệu và giao diện kính; các tính năng mới của bản điện thoại chưa có. Người dùng chọn đưa sang desktop 3 nhóm:
1. Bulk chung (phòng, dùng chung Firebase) + pill Riêng | Chung.
2. Tổng giá trị bulk, Lưới/Danh sách, deck kiểm bulk chung, chia nhóm deck theo loại, xuất .txt deck.
3. EN/VIE.
Desktop và điện thoại cùng origin GitHub Pages nên dùng chung `localStorage` trong cùng trình duyệt (`rb_bulk`, `rb_decks`, `rb_style`, `rb_view`, `rb_lang`, `rb_room`, `rb_nick`).

## 2. Scope
### In scope (chỉ `desktop/index.html`; chuyển logic từ `index.html` và viết lại phần giao diện theo bố cục desktop)
**A. Bulk chung (phòng Firebase)**
- Màn Bulk: pill **Riêng | Chung** trên thanh công cụ (nhớ `rb_bulkmode`). Riêng = như hiện nay.
- Chung chưa vào phòng: Biệt danh (`rb_nick`, 1–20 ký tự), Tạo phòng (mã 8 ký tự `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, hiển thị XXXX-XXXX), Nhập mã + Vào; lỗi "Không tìm thấy phòng".
- Đã vào phòng (`rb_room`, tự vào lại): mã phòng (chạm để sao chép), Rời phòng (xác nhận, chỉ xóa liên kết cục bộ), danh sách thẻ chung với −/+ (về 0 ẩn), thời gian thực (`onSnapshot`, `increment()`), nhật ký 5 mục mới nhất, Xuất .txt, Chép bulk riêng sang chung (xác nhận, lô ≤15 thẻ khi ghi), trạng thái offline/lỗi (kể cả `permission-denied` → "Chưa cấu hình luật Firestore").
- Nút thêm thẻ vào bulk ở panel chi tiết (sách) thêm vào bulk **theo pill đang chọn** (Chung + đã vào phòng → bulk chung +1, ghi nhật ký; ngược lại bulk riêng); hiển thị "Có trong bulk ×n" theo bulk đang chọn.
- Dùng đúng cấu hình Firebase/luật như bản điện thoại (project `bulk-server-c3a41`, `firebase/firestore.rules` không đổi, SDK 10.12.5 tải lười chỉ khi mở Chung hoặc có `rb_room`), mô hình dữ liệu `rooms/{code}`, `cards/{norm(name)}`, `log/{id}`. Adapter giả `?rbfake` để kiểm thử như bản điện thoại.

**B. Tổng giá trị & Lưới/Danh sách**
- Khối tổng giá trị bulk (USD + VND, số thẻ, số bản, ghi chú thẻ thiếu giá) cho **cả Riêng và Chung**, nổi bật ở đầu Bulk, cập nhật tức thì.
- **Lưới / Danh sách** dạng pill, một lựa chọn dùng chung (`rb_view`, đồng bộ với điện thoại) cho **Thư viện, Bulk, Keyword**: Thư viện danh sách = hàng (ảnh nhỏ + tên + loại/set + giá) thay lưới, panel chi tiết bên phải giữ nguyên; Bulk Lưới = lưới ảnh có số lượng, Danh sách = hàng tên × số lượng; Keyword Lưới = nhiều cột, Danh sách = một cột. Deck giữ lựa chọn riêng hiện có (nếu có).

**C. Deck**
- Deck kiểm "có trong bulk" theo tổng **bulk riêng + bulk chung** (khi đang trong phòng): tiến độ, ghi chú từng thẻ ("riêng a + chung b"), "cần mua thêm"/giá, danh sách deck đã lưu, xem trước khi sửa; tự vẽ lại khi bulk chung đổi hoặc vào/rời phòng.
- **Chia nhóm theo loại thẻ** ở màn xem deck và xem trước: Legend, Champions, Units, Gears, Spells, Tokens, Battlefields, Runes, Sideboard, Không rõ (không đổi văn bản deck đã lưu).
- Xuất .txt: giữ nút xuất từng deck sẵn có, thêm **"Xuất tất cả deck"** (một tệp, mỗi deck có dòng `# <tên deck>`).

**D. Ngôn ngữ EN/VIE**
- Nút phân đoạn **EN | VIE** trong chân sidebar (cạnh bộ chọn phong cách/sáng-tối); lưu `rb_lang` (mặc định `vi`), đổi xong tự tải lại.
- Từ điển `I18N` vi/en cho toàn bộ giao diện desktop (~190 dòng tiếng Việt), hàm `t()`; chữ gốc tiếng Anh của thẻ đọc từ `window.RB_EN` (`data/en_text.js`, nạp khi chọn EN; hiện vẫn là file giữ chỗ cho tới khi chạy workflow Data daily — thiếu chữ thì hiện bản dịch tiếng Việt kèm ghi chú tiếng Anh, như điện thoại); giải thích keyword giữ tiếng Việt.

### Out of scope
- Quét thẻ bằng camera (làm sau), màn ngang/dock/chia đôi, `index.html` (điện thoại), Java/APK, `firebase/firestore.rules`, workflow, `data/`, `tools/`, In proxy A4 (chỉ i18n chuỗi), thay đổi giao diện kính hiện có.

## 3. Quyết định đã chốt
1. Chuyển thẳng logic sang `desktop/index.html`, giữ hai file riêng (người dùng chọn); không tách module chung.
2. Lưới/Danh sách làm cho Bulk + Keyword + Thư viện, dùng chung `rb_view`.
3. Dùng chung dữ liệu cục bộ và Firebase với bản điện thoại (cùng khóa `localStorage`, cùng phòng).
4. Giao diện viết lại theo bố cục desktop (toolbar/sidebar/bento), không sao chép nguyên bố cục điện thoại.

## 4. Phương án đã loại
- Tách `shared/*.js`: rủi ro hồi quy bản điện thoại đang chạy, cần thêm file vào APK/OTA.

## 5. Ràng buộc
- Chỉ sửa `desktop/index.html` (+ brief). Không phá giao diện kính/Linear, thư viện sách, In proxy, deck hiện có; kích thước file chấp nhận tăng nhưng báo cáo.
- Cloud không gọi được Firebase thật: kiểm bằng `?rbfake`; không bật Auth/Analytics; không dùng khóa bí mật.
- Màn kiểm: 1440×900 và 1024×768, sáng/tối, Kính và Linear.

## 6. Definition of Done
- [ ] Bulk: pill Riêng|Chung; Riêng như cũ (nhập/xuất .txt, +/−, tổng giá trị).
- [ ] Chung: tạo/nhập phòng (mã đúng định dạng), lỗi sai mã/thiếu biệt danh, rời phòng, +/−, nhật ký ≤5, xuất .txt, chép riêng→chung (lô ≤15), offline/lỗi; hai trình duyệt giả cùng phòng đồng bộ ngay và cùng +1 → tổng đúng.
- [ ] Nút thêm bulk ở panel chi tiết theo pill (Chung+phòng → chung; ngược lại → riêng).
- [ ] Khối tổng giá trị Riêng và Chung đúng với `prices.json` (≥3 thẻ mẫu), cập nhật tức thì, ẩn tiền khi chưa có giá.
- [ ] Lưới/Danh sách ở Thư viện, Bulk, Keyword; một lựa chọn dùng chung, lưu qua tải lại; đồng bộ `rb_view` với bản điện thoại (cùng khóa).
- [ ] Deck kiểm gộp riêng+chung (số liệu và giá đúng tính tay, tự cập nhật khi chung đổi, không trong phòng = như hiện tại); chia nhóm theo loại; "Xuất tất cả deck".
- [ ] EN|VIE: chọn EN → tải lại, mọi nhãn UI ở các màn (Thư viện, Deck, In proxy, Bulk, Keyword, sidebar, thông báo) là tiếng Anh, quét chuỗi tiếng Việt còn lại = 0 (trừ giải thích keyword/chữ dịch thẻ); VIE như cũ.
- [ ] Ảnh chụp trước/sau ở 1440×900 và 1024×768, sáng/tối, Kính + Linear cho Thư viện (lưới + danh sách), Bulk (Riêng, Chung chưa vào, Chung trong phòng), Keyword, Deck (nhóm theo loại), In proxy; các màn không thuộc scope (In proxy, bố cục sách) không đổi ngoài chuỗi dịch.
- [ ] Không lỗi console; tải desktop không làm SDK Firebase nạp khi không dùng Chung/`rb_room` (kiểm request mạng).
- [ ] `git diff --stat` chỉ gồm `desktop/index.html` + brief; commit (chia theo A/B/C/D) + push nhánh `claude/hopeful-mendel-w77kze`.

## 7. Rủi ro
- Khối lượng lớn (nhiều trăm dòng): làm tuần tự A → B → C → D, commit và kiểm từng bước.
- Bố cục desktop khác điện thoại: giao diện phòng/pill phải đặt vào toolbar/panel phù hợp, không vỡ cửa sổ hẹp (1024px).
- `i18n` sót chuỗi: quét tự động.
- Dữ liệu EN thẻ chưa có đến khi chạy workflow Data daily.

## 8. Hướng dẫn cho executor
- Tham chiếu mã nguồn: `index.html` (các hàm `SH`/`shWatch`/`fsAdapter`/`drawShared`/`shChange`, `I18N`/`t()`, `bulkItemsHTML`, `deckGroups`/`deckBulk`/`deckBody`, `setView`/`paintVseg`, `priceSum`); briefs `briefs/2026-11-30-shared-bulk-room`, `2026-11-30-bulk-total-scan-search`, `2026-11-30-landscape-fullwidth-viewmode-lang`, `2026-12-01-deck-check-shared-bulk`.
- Chỉ sửa `desktop/index.html` và tick DoD trong brief. Gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.

## 9. Câu hỏi còn mở
(Trống)
