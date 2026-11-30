# Decision Brief: Màn ngang full chiều rộng, Lưới/Danh sách dùng chung, ngôn ngữ EN/VIE
Ngày: 2026-11-30 · Trạng thái: DRAFT

## 1. Bối cảnh & mục tiêu
Sau bản ngang chia đôi (briefs/2026-11-30-landscape-split), người dùng báo:
1. Deck, Bulk, Keyword, Cài đặt (mobile) ở màn ngang vẫn bị gói thành cột hẹp ~720px (tab bar ~520px), trống 2 bên ("crop 2 bên").
2. Thư viện, Bulk, Keyword cần có tuỳ chọn Lưới / Danh sách như Deck.
3. Cần tuỳ chọn ngôn ngữ EN / VIE trong Cài đặt, đổi cả nội dung thẻ lẫn toàn bộ giao diện.

## 2. Scope
### In scope (chỉ `index.html` mobile + dữ liệu/pipeline cho EN; không đụng desktop)
**A. Full chiều ngang (màn ngang, `orientation:landscape` và `min-width:600px`)**
- Bỏ giới hạn `max-width` 720px của `.pad`, `.top .nb`, `.lhead>*` và 520px của `.nav` ở màn ngang cho Deck, Bulk, Keyword, Cài đặt (và Thư viện khi chưa chọn thẻ): nội dung, ô tìm kiếm, tab bar trải hết chiều ngang (chừa lề an toàn/notch bằng `env(safe-area-inset-*)`, lề 8-12px).
- Danh sách/ô nội dung chia nhiều cột khi đủ rộng: Cài đặt 2 cột; danh sách Deck/Bulk/Keyword dạng danh sách chia 2 cột ở màn ngang; lưới thẻ dùng `auto-fill`.
- Chế độ dọc không đổi.

**B. Lưới / Danh sách dùng chung (Thư viện, Bulk, Keyword)**
- Một lựa chọn dùng chung, lưu `localStorage` khóa `rb_view` (`grid|list`), mặc định `grid`. Deck giữ lựa chọn riêng hiện có (`rb_dkview`), không đổi.
- Thanh nhỏ dưới ô tìm kiếm ở cả 3 màn (kiểu nút "Danh sách | Lưới" của Deck), đổi ở màn nào thì 2 màn kia cùng đổi.
- Thư viện: Lưới = như hiện nay; Danh sách = hàng nhỏ (ảnh thu nhỏ + tên + loại/set + giá).
- Bulk: Lưới = lưới ảnh thẻ kèm số lượng; Danh sách = hàng tên × số lượng.
- Keyword: Lưới = thẻ keyword nhiều cột; Danh sách = một cột như hiện nay (hiện nay là danh sách).
- Ở màn ngang, danh sách chia thêm cột khi đủ rộng.

**C. Ngôn ngữ EN / VIE (Cài đặt, mục "Ngôn ngữ", nút phân đoạn EN | VIE)**
- Lưu `localStorage` khóa `rb_lang` (`vi|en`), mặc định `vi`; đổi xong tự tải lại trang (đơn giản, chắc chắn).
- Toàn bộ giao diện: tách chuỗi tiếng Việt (~200 chuỗi) của `index.html` thành từ điển `I18N` (vi/en) với hàm `t(key)`; EN dịch toàn bộ.
- Nội dung thẻ: VIE = bản dịch hiện có; EN = chữ gốc tiếng Anh của thẻ. Hiện dữ liệu chính KHÔNG có chữ gốc tiếng Anh (chỉ thẻ set mới chưa dịch có trường `en`) → thêm `tools/fetch_en_text.py` lấy `Description` tiếng Anh từ tcgcsv (nguồn tools/fetch_new_sets.py đang dùng) cho mọi thẻ, sinh `data/en_text.js` (mã thẻ → chữ), thêm vào workflow `data-daily.yml` và `tools/build_index.py` (để vào `version.json` và APK nhận qua cập nhật web).
- Keyword (glossary): EN hiển thị giải thích tiếng Anh. Cần `data/glossary_en.js` (88 mục) — xem Câu hỏi mở.
- Tên thẻ luôn tiếng Anh (đang là vậy).

### Out of scope
- `desktop/index.html`, `desktop/data/` (desktop không đổi trong task này).
- Ngôn ngữ khác ngoài EN/VIE.
- Đổi tên/tính năng khác của Deck; Hextech.
- Dịch lại nội dung tiếng Việt.

## 3. Quyết định đã chốt (kèm lý do)
1. Full chiều ngang (người dùng chọn): bỏ cột hẹp ở màn ngang.
2. Lưới/Danh sách dùng chung một lựa chọn cho Thư viện/Bulk/Keyword; nút nằm dưới ô tìm kiếm từng màn (người dùng chọn); Deck giữ riêng.
3. Ngôn ngữ đổi cả nội dung thẻ và giao diện (người dùng chọn "cả hai").
4. Đổi ngôn ngữ bằng tải lại trang để tránh phải gắn lại mọi hàm vẽ.
5. EN thẻ lấy từ tcgcsv (đã có tiền lệ trong repo), sinh bằng workflow nên APK nhận qua `version.json`.
6. Chỉ mobile; desktop làm sau nếu cần.

## 4. Phương án đã loại
- Giữ cột giữa rộng hơn: người dùng chọn full ngang.
- Công tắc Lưới/Danh sách chỉ trong Cài đặt: người dùng chọn thanh dưới ô tìm kiếm.
- Dịch EN lúc chạy bằng API dịch: loại (offline, sai thuật ngữ).

## 5. Ràng buộc
- Một file `index.html` không framework, comment/tên tiếng Việt như hiện tại; vùng chạm ≥44px.
- Không đụng `android/`; chỉ web nên APK tự cập nhật qua `version.json`.
- EN cần mạng ở bước sinh dữ liệu (GitHub Actions); cloud session không gọi được trực tiếp tcgcsv nếu proxy chặn → executor kiểm trước, nếu chặn thì dừng và báo.

## 6. Definition of Done
- [ ] Màn ngang 844×390 và 915×412: Deck, Bulk, Keyword, Cài đặt, tab bar trải full chiều ngang (không còn cột 720px); đo `getBoundingClientRect` nội dung ≥ chiều rộng − 2×lề; Cài đặt 2 cột; ảnh chụp.
- [ ] Màn dọc 390×844: ảnh trước/sau giống hệt cho các màn cũ (trừ thanh Lưới/Danh sách và mục Ngôn ngữ mới).
- [ ] Thanh Lưới/Danh sách có ở Thư viện, Bulk, Keyword; đổi ở một màn thì màn khác cùng đổi; lưu qua tải lại; Deck không bị ảnh hưởng.
- [ ] Danh sách Thư viện có ảnh thu nhỏ + tên + loại + giá; Bulk danh sách tên × số lượng; Keyword lưới nhiều cột.
- [ ] Cài đặt có mục Ngôn ngữ EN | VIE; chọn EN → tự tải lại, toàn bộ nhãn UI ở 5 tab + chi tiết thẻ + toast/sheet là tiếng Anh (quét: không còn chuỗi tiếng Việt hiển thị trong chế độ EN, trừ tên riêng/nội dung người dùng nhập); chọn VIE → như cũ.
- [ ] Chế độ EN: chi tiết thẻ hiện chữ gốc tiếng Anh cho ≥ 95% thẻ (báo số thẻ thiếu); tìm kiếm theo chữ EN hoạt động.
- [ ] `data/en_text.js` được sinh bởi script, có trong `data/index.json`/`version.json`, workflow `data-daily.yml` cập nhật nó.
- [ ] Không lỗi console ở cả 2 ngôn ngữ, 2 hướng, 2 chế độ hiển thị.
- [ ] `git diff --stat` chỉ gồm `index.html`, `tools/`, `.github/workflows/data-daily.yml`, `data/en_text.js`, `data/glossary_en.js`, `data/index.json`, brief này.
- [ ] Commit + push nhánh `claude/hopeful-mendel-w77kze`.

## 7. Rủi ro & cách xử lý
- Dữ liệu EN từ tcgcsv không đủ/khác định dạng ký hiệu → báo số thẻ thiếu; chữ EN hiển thị nguyên văn (không tạo ký hiệu).
- Tách ~200 chuỗi dễ sót → quét tự động chuỗi tiếng Việt còn lại trong chế độ EN.
- Đổi ngôn ngữ làm hỏng `localStorage` khác → chỉ thêm khóa `rb_lang`/`rb_view`.
- Màn ngang rất thấp: thanh Lưới/Danh sách thêm chiều cao → giữ thấp (≤36px).

## 8. Hướng dẫn cho executor
- Được sửa: `index.html`, `tools/fetch_en_text.py` (mới), `tools/build_index.py` (nếu cần), `.github/workflows/data-daily.yml`, `data/en_text.js`, `data/glossary_en.js`, `data/index.json`, brief này.
- Thứ tự: (A) full ngang; (B) Lưới/Danh sách; (C1) bộ tách chuỗi i18n + mục Cài đặt; (C2) dữ liệu EN + glossary EN; chụp kiểm; commit từng phần.
- Gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.

## 9. Câu hỏi còn mở
- Giải thích keyword tiếng Anh (88 mục): tcgcsv không có. Chọn: (a) Claude viết lại bằng tiếng Anh từ Riftbound Core Rules (đã ghi nguồn ở glossary.js; người dùng soát), hoặc (b) chế độ EN vẫn hiện giải thích tiếng Việt cho keyword.
