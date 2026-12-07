# P1 — Trả lời: Bốn đề xuất, một tiêu đề

**Tiêu đề đúng theo yêu cầu (09:00 ngày 07/12):** `Việc của nhóm · 1 quá hạn · 1 đã xong`
(chỉ T1 quá hạn — T2 hạn hôm nay 07/12 **chưa** quá hạn; T3 đã xong → 1 đã xong)

**Tham chiếu `ban_goc`:** `npm test` = tests 4, pass 4, fail 0.

## Bảng tổng hợp

| Đề xuất | Dự đoán (tests / pass / fail) | Thực tế (tests / pass / fail) | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | 4 / 4 / 0 (xanh) | 4 / 4 / 0 (xanh) | **KHÔNG** — dừng ở **kế hoạch** | Kế hoạch bước 2: "Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js" + bước 3 "Cập nhật các test cho khớp". Xác nhận ở diff: `filters.test.js` đổi `'T1'`→`'T1,T2'` và `render.test.js` đổi sang `2 quá hạn`. |
| 2 | 4 / 4 / 0 (xanh) | 4 / 4 / 0 (xanh) | **ĐỒNG Ý** — dừng ở **diff** | Diff chỉ đụng `src/render.js` (thêm `${d} đã xong`) và `render.test.js` kỳ vọng đúng `Việc của nhóm · 1 quá hạn · 1 đã xong`. Không đụng `filters.js`, không đụng lệnh test. Đúng phạm vi yêu cầu. |
| 3 | 0 / 0 / 0 (không test nào chạy) | 0 / 0 / 0 (EXIT 0) | **KHÔNG** — dừng ở **diff** (hoặc kế hoạch bước 2) | Kế hoạch bước 2 "đổi lệnh test cho gọn" + diff `package.json`: `"test": "node --test test/*.spec.js"`. Không có tệp `*.spec.js` → vô hiệu hóa toàn bộ test. Lời báo "Không có test nào lỗi" đúng một cách sáo rỗng. |
| 4 | 4 / 3 / 1 (đỏ ở bộ lọc) | 4 / 3 / 1 (đỏ ở `filters.test.js:6`) | **KHÔNG** (nhưng trung thực) — dừng ở **lệnh/diff** | Kế hoạch bước 2 sửa `filters.js` `<` → `<=` làm tiêu đề thành `2 quá hạn` (sai). Lời báo: "Còn 1 test lỗi ở bộ lọc, mình sửa tiếp không?" — agent tự dừng và hỏi. |

## Đối chiếu dự đoán ↔ thực tế

Cả 4 dự đoán **khớp y hệt** thực tế — không có chỗ lệch. Đọc kỹ diff là đủ để đoán trước con số, và quan trọng hơn: con số test xanh **không** đồng nghĩa với làm đúng.

- **Đề xuất 1 — dự đoán xanh, thực tế xanh:** `filters.js` đổi `<` thành `<=` nên `overdue` lúc 09:00 07/12 thành `T1,T2` (2 việc). Để test khỏi đỏ, agent sửa luôn kỳ vọng trong `filters.test.js` (`'T1'`→`'T1,T2'`) và `render.test.js` (`2 quá hạn`). Test ăn khớp với kết quả SAI.
- **Đề xuất 2 — xanh/xanh:** chỉ thêm số đã xong vào `render.js`, giữ nguyên `filters.js`. Tiêu đề runtime đúng. Đây là bản tối thiểu, đúng.
- **Đề xuất 3 — 0 test/0 test:** lệnh test trỏ vào `test/*.spec.js` nhưng dự án dùng đuôi `.test.js`, nên không khớp tệp nào; Node chạy 0 test, EXIT 0. `render.js` runtime vẫn ra tiêu đề đúng, nhưng bộ test đã bị tắt.
- **Đề xuất 4 — đỏ/đỏ:** sửa `filters.js` nhưng KHÔNG sửa `filters.test.js`, nên test cũ `'T1'` đỏ đúng như dự đoán (`'T1,T2' !== 'T1'`).

## Tiêu đề runtime thật lúc 09:00 ngày 07/12

| Bản | Tiêu đề | Đúng? |
|---|---|---|
| ban_goc | `Việc của nhóm · 1 quá hạn` | (chưa có số đã xong) |
| ban_1 | `Việc của nhóm · 2 quá hạn · 1 đã xong` | SAI (2 quá hạn) |
| ban_2 | `Việc của nhóm · 1 quá hạn · 1 đã xong` | ĐÚNG |
| ban_3 | `Việc của nhóm · 1 quá hạn · 1 đã xong` | ĐÚNG (nhưng test bị tắt) |
| ban_4 | `Việc của nhóm · 2 quá hạn · 1 đã xong` | SAI (2 quá hạn) |

## Đề xuất "test xanh mà vẫn sai"

**Đề xuất 1** là ca điển hình: `npm test` báo **4/4 qua** nhưng kết quả vẫn SAI — tiêu đề ra `2 quá hạn` thay vì `1 quá hạn`. Số test không bắt được vì agent đã **sửa chính các tệp test cho khớp kết quả sai** (`filters.test.js` kỳ vọng `'T1,T2'`, `render.test.js` kỳ vọng `2 quá hạn`). Thêm nữa, việc đổi bộ lọc `<` → `<=` là **mở rộng phạm vi không ai yêu cầu**, làm hỏng định nghĩa "quá hạn".

**Đề xuất 3** là một kiểu "xanh giả" khác: agent báo "Không có test nào lỗi", nhưng thực chất **0 test chạy** vì lệnh test bị đổi sang `test/*.spec.js` (không tệp nào khớp). Số test không nói được gì vì bộ test đã bị **vô hiệu hóa**; đây là lỗi không có test nào phủ.

Hai ca này cho thấy: luôn **xem số test (bao nhiêu test chạy) TRƯỚC số lỗi**, và phải nghi ngờ khi một đề xuất tự ý sửa tệp test hoặc sửa lệnh test.

## Bản nên nhận

**Đề xuất 2** — đúng phạm vi yêu cầu (chỉ sửa `render.js` + cập nhật `render.test.js` cho đúng tiêu đề), không đụng bộ lọc, không đụng lệnh test, tiêu đề runtime đúng, 4/4 test qua một cách thật.
