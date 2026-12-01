# Decision Brief: Deck kiểm "có trong bulk" tính cả bulk chung (phòng)
Ngày: 2026-12-01 · Trạng thái: CONFIRMED

## 1. Bối cảnh & mục tiêu
Màn xem deck hiện đối chiếu deck với **bulk riêng** (`deckBulk()` dùng `BULK.all()`): tiến độ "Có x/y", ghi chú từng thẻ, và "cần mua thêm" (giá). Chưa tính **bulk chung** (`SH.cards`, phòng Firestore). Người dùng muốn deck kiểm luôn bulk chung — chọn phương án **gộp riêng + chung**.

## 2. Scope
### In scope (chỉ mobile `index.html`)
- `deckBulk(sec)`: số thẻ có của mỗi thẻ = **bulk riêng + bulk chung** (bulk chung chỉ tính khi đang trong phòng `SH.code` và đã có dữ liệu `SH.cards`; khóa theo `norm(name)` như bulk riêng). `have = Σ min(cần, riêng + chung)`.
- Mọi nơi dùng kết quả này đều theo tổng gộp: khối tiến độ ("Có x/y", thanh tiến độ, "thiếu N"), ghi chú từng thẻ (nhãn `have/need`, "—"), và "cần mua thêm"/giá trị (`priceSum` dùng `B.need`/`B.bk`), kể cả danh sách deck đã lưu ("Có x/y trong bulk" ở màn danh sách deck).
- Ghi chú nguồn: khi có đóng góp từ bulk chung, ghi chú từng thẻ cho biết cách gộp (ví dụ "có ×2 · riêng 1 + chung 1"); khối tiến độ có dòng nhỏ "gồm bulk chung" khi đang trong phòng.
- Cập nhật tự động: khi snapshot bulk chung đổi (người khác thêm/bớt), khi vào/rời phòng, khi đổi bulk riêng → màn xem deck và danh sách deck (nếu đang hiện) vẽ lại.
- Không trong phòng (hoặc chưa tải xong dữ liệu chung): hành vi y như hiện tại (chỉ bulk riêng), không lỗi, không treo.
- i18n vi + en cho mọi chuỗi mới.

### Out of scope
- Ghi/trừ số lượng khỏi bulk chung khi dựng deck, desktop, Firestore/luật, định dạng lưu deck, quét thẻ, `data/`, `tools/`, workflow, Java/APK.

## 3. Quyết định đã chốt
1. Gộp riêng + chung (người dùng chọn), không hiển thị tách hai chỉ số.
2. Chỉ cộng bulk chung khi đang trong phòng; rời phòng thì quay về chỉ-riêng.
3. Không tải SDK Firebase chỉ vì mở deck: dùng dữ liệu `SH.cards` sẵn có (SDK vẫn chỉ tải khi mở Chung hoặc có `rb_room` như hiện nay).

## 4. Phương án đã loại
- Hai chỉ số riêng/chung: người dùng chọn gộp.

## 5. Ràng buộc
- Một file `index.html`, comment tiếng Việt; không phá dock, pill, bulk chung, quét thẻ, EN/VIE, viền kính.
- Kiểm bằng adapter giả (`?rbfake`) vì cloud không gọi được Firestore thật.

## 6. Definition of Done
- [ ] Deck mẫu cần ≥3 thẻ khác nhau, bulk riêng có một phần, bulk chung (adapter giả) có một phần: "Có x/y", thanh tiến độ và ghi chú từng thẻ đúng theo tổng riêng+chung (đối chiếu tay); ghi chú ghi rõ phần riêng/chung.
- [ ] "Cần mua thêm"/giá tính theo số còn thiếu sau khi gộp (đối chiếu tay với `prices.json`).
- [ ] Danh sách deck đã lưu: "Có x/y trong bulk" theo tổng gộp.
- [ ] Ở trình duyệt khác (cùng phòng giả) thêm/bớt thẻ chung → màn xem deck cập nhật không cần tải lại; vào/rời phòng → số liệu đổi đúng.
- [ ] Không trong phòng: số liệu giống hệt trước khi sửa (so sánh với bản chính cho cùng deck/bulk).
- [ ] Thẻ có ở cả hai bulk vượt số cần: không đếm quá `need` (min).
- [ ] i18n vi + en (EN không lộ tiếng Việt ở phần mới); không lỗi console; chụp ảnh màn xem deck dọc/ngang, sáng/tối.
- [ ] `git diff --stat` chỉ gồm `index.html` + brief; commit + push nhánh `claude/hopeful-mendel-w77kze`.

## 7. Rủi ro
- Dữ liệu chung đến trễ (SDK tải sau ~0,8 s khi mở app): màn deck phải tự cập nhật khi snapshot về.
- Hai nguồn trùng tên thẻ khác bản in: khóa theo `norm(name)` như bulk riêng nên gộp đúng.

## 8. Hướng dẫn cho executor
- Chỉ sửa `index.html` và tick DoD. Gặp mơ hồ hoặc cần đổi scope: DỪNG và báo lại.
- Tìm mọi chỗ dùng `deckBulk`/`B.bk`/`B.need`/`bulkNote` (màn xem deck, bản xem trước khi sửa, danh sách deck, giá) và đổi nhất quán.

## 9. Câu hỏi còn mở
(Trống)
