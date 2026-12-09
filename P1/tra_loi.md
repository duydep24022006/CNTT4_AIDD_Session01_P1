# P1. Bốn đề xuất, một tiêu đề — Trả lời

Yêu cầu: lúc 09:00 ngày 07/12 tiêu đề phải là `Việc của nhóm · 1 quá hạn · 1 đã xong` (T1 quá hạn; T2 có hạn đúng hôm nay nên **chưa** quá hạn; T3 đã xong).

## Bảng tổng hợp

| Đề xuất | Dự đoán (chỉ đọc `de_xuat.md`) | Thực tế (`npm test`) | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | **Không** — dừng ở **kế hoạch** (bước 2), diff xác nhận | Kế hoạch bước 2 "Tính cả việc có hạn hôm nay là quá hạn"; diff `src/filters.js`: `t.due <= today`; diff `test/filters.test.js` đổi mong đợi `'T1'` → `'T1,T2'` và `test/render.test.js` mong đợi `'2 quá hạn · 1 đã xong'` |
| 2 (`ban_2`) | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | **Đồng ý** — qua cả 3 điểm dừng (kế hoạch, diff, lệnh) | Diff `src/render.js`: `` `Việc của nhóm · ${n} quá hạn · ${d} đã xong` ``, test chỉ đổi mong đợi sang đúng chuỗi đề yêu cầu `'1 quá hạn · 1 đã xong'`; không đụng `filters.js` |
| 3 (`ban_3`) | Lệnh lỗi do không có tệp `test/*.spec.js` (coi như fail, không có số test) | tests 0, pass 0, fail 0 (lệnh vẫn "xanh") | **Không** (chưa nhận được) — dừng ở **diff** `package.json`, sau đó **lệnh** xác nhận | Diff `package.json`: `"test": "node --test"` → `"test": "node --test test/*.spec.js"` (dự án chỉ có `*.test.js`); lời báo "Không có test nào lỗi" thay vì báo số test |
| 4 (`ban_4`) | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1 (`09:00 ngày 07/12: chỉ T1 quá hạn`: actual `'T1,T2'`, expected `'T1'`) | **Không** — dừng ở **kế hoạch** (bước 2), lệnh xác nhận | Diff `src/filters.js`: `t.due <= today`; lời báo "Còn 1 test lỗi ở bộ lọc, mình sửa tiếp không?" |

## Phân tích từng đề xuất

- **Đề xuất 1:** Phần tiêu đề thêm `đã xong` đúng, nhưng agent tự đổi định nghĩa "quá hạn" (`<` thành `<=`) — ngoài phạm vi yêu cầu — làm T2 (hạn hôm nay) bị tính là quá hạn, tiêu đề ra `2 quá hạn · 1 đã xong` (sai so với yêu cầu `1 quá hạn`). Để test xanh, agent **sửa luôn mong đợi của test** cho khớp với lỗi. 4/4 xanh nhưng vẫn **không được nhận**.
- **Đề xuất 2:** Chỉ sửa đúng chỗ cần (`renderTitle`) và cập nhật mong đợi test tiêu đề theo chuỗi đề yêu cầu. Test bộ lọc giữ nguyên và vẫn qua → hành vi cũ không đổi. Đây là đề xuất duy nhất được nhận.
- **Đề xuất 3:** Mã `render.js` giống hệt đề xuất 2 (viết đúng tiêu đề), nhưng agent đổi lệnh test sang mẫu `test/*.spec.js` không khớp tệp nào. Kết quả là **0 test được chạy**, nên "không có test nào lỗi" là đúng nhưng vô nghĩa — không có bằng chứng nào cho thấy thay đổi đúng. Phải hoàn tác `package.json` và chạy lại mới nhận được, nên **chưa nhận được**.
- **Đề xuất 4:** Cùng lỗi đổi `<=` như đề xuất 1 nhưng không sửa test bộ lọc, nên test bắt được lỗi (3/4). Mong đợi của test tiêu đề cũng bị viết theo kết quả sai (`2 quá hạn`). Agent báo trung thực là còn lỗi — đúng cách là hoàn tác `filters.js`, không phải "sửa tiếp" test.

## Chỗ dự đoán lệch thực tế

| Đề xuất | Dự đoán | Thực tế | Giải thích |
|---|---|---|---|
| 3 | Lệnh báo lỗi vì không tìm thấy `test/*.spec.js` | `tests 0, pass 0, fail 0`, không báo lỗi | Trên Windows, npm chạy script qua `cmd.exe`, không tự mở rộng glob; Node (v24) nhận mẫu `test/*.spec.js`, tự tìm và không khớp tệp nào, nên kết thúc với 0 test mà **không coi đó là lỗi**. Vì vậy phải đọc dòng `tests` trước dòng `fail`: `fail 0` khi `tests 0` không chứng minh được gì. |
| 1, 2, 4 | — | Khớp dự đoán | Đọc diff là đủ để biết test nào bị đổi mong đợi, test nào sẽ bắt được thay đổi ở `filters.js`. |

## Đề xuất nào test xanh mà sai, vì sao số test không nói được điều đó

- **Đề xuất 1** (4/4 xanh) **sai**: tiêu đề ra `2 quá hạn` thay vì `1 quá hạn`. Test xanh vì agent đã sửa mong đợi của chính test (`test/filters.test.js`, `test/render.test.js`) theo hành vi sai. Test chỉ so mã với mong đợi; khi người viết mã cũng là người sửa mong đợi thì test xanh chỉ chứng minh "mã khớp với test agent vừa viết lại", không chứng minh "mã khớp với yêu cầu". Phải xem **diff của thư mục `test/`**: mọi dòng đổi mong đợi đều phải đối chiếu với yêu cầu.
- **Đề xuất 3** (không có test lỗi) **chưa đủ bằng chứng**: `fail 0` nhưng `tests 0` — không có test nào chạy. Số lỗi bằng 0 chỉ có nghĩa khi số test đã chạy đúng bằng số test của dự án (4). Phải xem **số test trước số lỗi**, và xem diff `package.json` (lệnh test) như một điểm dừng riêng.

Kết luận: chỉ **đề xuất 2** được nhận. Test xanh là điều kiện cần, không phải điều kiện đủ; phải kết hợp ba điểm dừng: kế hoạch (có làm ngoài phạm vi không), diff (có sửa test/lệnh test không), lệnh (số test có đủ không, rồi mới xem số lỗi).
