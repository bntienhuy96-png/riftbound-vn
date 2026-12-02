# Decision Brief: Sửa bulk bằng văn bản (Riêng và Chung)
Ngày: 2026-12-02 · Trạng thái: CONFIRMED

## 1. Bối cảnh & mục tiêu
Bulk hiện chỉ sửa từng thẻ bằng −/+ và ✕, hoặc nhập/xuất tệp .txt (nhập có "Thêm vào"/"Thay thế"). Người dùng muốn **sửa cả bulk ngay trong app bằng văn bản** (như khung sửa deck): xem toàn bộ bulk dưới dạng các dòng `N Tên thẻ`, sửa/dán nhiều thẻ một lúc rồi lưu. Áp dụng cho cả bulk **Riêng** và bulk **Chung**. Chỉ làm ở bản web điện thoại (`index.html`); APK nhận qua cập nhật web; không đụng desktop/Java.

## 2. Scope
### In scope (chỉ `index.html`)
- Nút **"Sửa văn bản"** trong tab Bulk cho cả Riêng và Chung (cạnh Xuất/Nhập; ở Chung nằm trong khối thao tác của phòng). Mở lớp toàn màn hình (cùng kiểu khung sửa deck, có lịch sử/Back; Back hoặc "Hủy" đóng, có xác nhận nếu đã sửa).
- Khung chữ (monospace, cuộn được) chứa nội dung hiện tại của bulk đang chọn theo đúng định dạng xuất `.txt` (`Bulk:` rồi mỗi dòng `N Tên thẻ`, sắp theo tên), dùng lại `bulkText()` (Riêng) và hàm xuất tương ứng của Chung.
- **Cú pháp** dùng lại `parseBulk()`: `3 Brawl`, `3x Brawl`, `Brawl` (= 1), dòng `Bulk:` bỏ qua, dòng trống bỏ qua; số lượng 0 hoặc ≤0 = xóa thẻ; trần 999 (Riêng) / 9999 (Chung, theo luật) — vượt thì cắt về trần và báo; dòng lặp cùng tên được cộng dồn.
- **Xem trước thay đổi** tự cập nhật khi gõ (debounce): "Thêm N · Đổi M · Xóa K" và danh sách dòng **không nhận ra** (tô đỏ, nêu số dòng) — dòng không nhận ra không làm mất dữ liệu cũ và không được lưu; đếm số thẻ/số bản của bản mới. Nút **Lưu** bị tắt khi không có thay đổi hoặc khi không có dòng hợp lệ nào mà văn bản không rỗng; văn bản **hoàn toàn rỗng** = xóa hết bulk (phải xác nhận riêng).
- Ngữ nghĩa lưu: **thay thế** — thẻ có trong văn bản lấy số lượng mới; thẻ có trước nhưng không còn trong văn bản bị xóa.
- **Riêng:** ghi `rb_bulk` bằng một lần `BULK.put`; sau khi lưu hiện thông báo "Đã lưu bulk (+a ~b −c) · Hoàn tác" — **Hoàn tác** khôi phục đúng bản trước đó (giữ trong bộ nhớ tới khi đóng thông báo/thao tác bulk tiếp theo).
- **Chung (phòng):** chỉ cho sửa khi đang trong phòng; tính khác biệt so với snapshot **tại lúc bấm Lưu**, ghi bằng `increment(delta)` (không ghi đè nên không mất thay đổi của người khác), `qty` không âm (thẻ về 0 giữ doc qty 0, luật cấm xóa), chia lô ≤15 thẻ/lô như "Chép bulk riêng sang chung"; một mục nhật ký "<biệt danh> đã sửa bulk bằng văn bản (N thẻ)" (log `name:"*"`, `delta:N`, hiển thị theo mẫu mới trong nhật ký); lỗi ghi/offline/`permission-denied` báo rõ và không đóng khung (để người dùng thử lại). Không có Hoàn tác cho Chung (nêu rõ trong khung xác nhận khi lưu).
- Xác nhận trước khi lưu khi có **xóa** (liệt kê tối đa 5 tên bị xóa + "và K thẻ khác").
- i18n vi + en cho mọi chuỗi mới; hoạt động ở dọc/ngang/chia đôi; vùng chạm ≥44px; bàn phím điện thoại không che nút Lưu (nút cố định phía dưới hoặc cuộn được).

### Out of scope
- Desktop, Java/APK, luật Firestore (`firebase/firestore.rules` không đổi), nhập tệp (giữ nguyên), quét thẻ, deck, định dạng lưu bulk, tìm thẻ bằng mã/set trong văn bản, tự hoàn thành tên thẻ.

## 3. Quyết định đã chốt
1. Sửa bằng văn bản, ngữ nghĩa **thay thế** (người dùng chọn "sửa bulk dạng văn bản", áp dụng Riêng + Chung).
2. Chung dùng `increment()` delta so với snapshot lúc lưu, không ghi đè cả phòng.
3. Hoàn tác chỉ cho Riêng (Chung ghi lên máy chủ nhiều người dùng chung).
4. Dùng lại `parseBulk()`/`bulkText()` để cú pháp giống nhập/xuất .txt.

## 4. Phương án đã loại
- Chế độ "thêm vào" (cộng dồn) thay cho thay thế: nút Nhập .txt đã có "Thêm vào".
- Ghi đè cả bulk Chung bằng `set`: dễ làm mất thay đổi của người khác cùng lúc.

## 5. Ràng buộc
- Một file `index.html`, comment tiếng Việt; không phá dock, pill, bulk chung hiện có, quét thẻ (có khóa thẻ), deck kiểm bulk, EN/VIE, viền kính.
- Cloud không gọi được Firestore thật: kiểm bulk Chung bằng adapter giả `?rbfake` (hai trình duyệt).

## 6. Definition of Done
- [x] Riêng: nút "Sửa văn bản" mở khung chứa đúng văn bản xuất `.txt`; sửa một số lượng, thêm 2 thẻ mới, xóa 1 thẻ, thêm dòng sai tên → xem trước đúng ("Thêm 2 · Đổi 1 · Xóa 1", 1 dòng không nhận ra); Lưu → `rb_bulk` đúng (đối chiếu tay), dòng sai không lưu, thẻ bị bỏ khỏi văn bản bị xóa; xác nhận khi có xóa.
- [x] Hoàn tác (Riêng) khôi phục chính xác bản trước (so sánh `rb_bulk` trước/sau).
- [x] Cú pháp: `3 Brawl`, `3x Brawl`, `Brawl`, số 0, dòng `Bulk:`, dòng lặp cộng dồn, vượt trần bị cắt và báo; văn bản rỗng cần xác nhận riêng.
- [x] Chung (adapter giả, hai trình duyệt A/B cùng phòng): A sửa bằng văn bản → B thấy đổi ngay; khi B vừa thêm thẻ chung trước khi A bấm Lưu, thay đổi của B vẫn còn (không bị ghi đè); thẻ bị xóa về qty 0 và ẩn; nhật ký có mục "đã sửa bulk bằng văn bản (N thẻ)"; lỗi ghi báo rõ, không đóng khung; chưa vào phòng → không cho sửa (nút ẩn/báo).
- [x] Back/Hủy khi chưa sửa đóng ngay; đã sửa thì hỏi; lịch sử không kẹt lớp.
- [x] i18n vi + en (EN không lộ tiếng Việt ở khối mới); dọc/ngang/chia đôi dùng được, nút Lưu không bị bàn phím che (mô phỏng); không lỗi console.
- [x] Các tính năng bulk khác không đổi (−/+/✕, nhập/xuất .txt, quét thẻ thêm, tổng giá trị, deck kiểm bulk).
- [x] `git diff --stat` chỉ gồm `index.html` + brief; commit + push nhánh `claude/hopeful-mendel-w77kze`.

## 7. Rủi ro
- Văn bản lớn (hàng trăm dòng) làm xem trước chậm → debounce + parse O(n) (BY_NAME có sẵn).
- Hai người cùng sửa Chung: dùng delta nên cộng dồn (không có xung đột ghi đè), nhưng nếu người kia vừa giảm về thấp hơn delta âm → bị chặn bởi luật qty≥0, báo lỗi.
- Tên thẻ khác nhau EN/VIE: dùng đúng tên tiếng Anh như xuất .txt (bulk lưu theo tên chuẩn hóa).

## 8. Hướng dẫn cho executor
- Tham chiếu: `bulkText`, `parseBulk`, `bkImp` (nhập tệp + `openSheet`), `drawBulk`, `drawShared`, `shChange`, nút "Chép bulk riêng sang chung" (chia lô 15) và mẫu nhật ký, khung sửa deck (`dkEdit`/layer).
- Chỉ sửa `index.html` và tick DoD. Gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.

## 9. Câu hỏi còn mở
(Trống)
