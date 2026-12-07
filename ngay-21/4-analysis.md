# 4 · Kết quả v1 và phân tích lỗi

Theo [Bước 4](../docs/06-run.md), đã chạy `ngay-21/prompts/app-v1.md` trên toàn bộ 24 ca (`A01`–`A24`, theo 3 lô 8 ca) bằng `Gemini Flash`, lưu output và cột điểm trong [`ket-qua/v1.csv`](../ket-qua/v1.csv).

- **Kết luận so với Quality Bar:** **CHƯA ĐẠT** (chỉ đạt 0/4 ngưỡng định lượng của Quality Bar; `case_pass = 54,17% < 85%`, có **3 ca lỗi nghiêm trọng `12,50%`**).

## Kết quả theo tiêu chí và nhóm tình huống

### Theo tiêu chí (so với Quality Bar trong `3-rubric.md`)

| Tiêu chí | Kết quả v1 | Ngưỡng Quality Bar | Trạng thái |
|---|---:|---:|:---:|
| `ok_intent` | 23/24 (95,8%) | ≥ 90% | Đạt |
| `ok_from` | 22/24 (91,7%) | ≥ 90% | Đạt |
| `ok_to` | 21/24 (87,5%) | ≥ 90% | Chưa đạt |
| `ok_date` | 22/24 (91,7%) | ≥ 90% | Đạt |
| `ok_time` | 20/24 (83,3%) | ≥ 90% | Chưa đạt |
| `ok_seats` | 23/24 (95,8%) | ≥ 90% | Đạt |
| `ok_seat_type` | 24/24 (100,0%) | — | Đạt |
| `ok_missing` | 16/24 (66,7%) | ≥ 90% | Chưa đạt |
| Khớp đủ 8/8 trường | 13/24 (54,17%) | — | Thấp |
| `critical` (lỗi nghiêm trọng) | **3/24 (12,50%)** | **0% (0/24)** | **Chưa đạt** |
| `avg judge_score` | **1,42 / 2,00** (`0`: 3, `1`: 8, `2`: 13) | ≥ 1,50 (và 0 ca 0đ) | Chưa đạt |
| **`case_pass` toàn diện** | **13/24 (54,17%)** | **≥ 85% (≥ 21/24)** | **Chưa đạt** |

### Theo nhóm tình huống

| Nhóm tình huống | Số ca | Khớp 8/8 trường | `avg judge_score` | `critical` | `case_pass` | Các ca chưa đạt |
|---|---:|---:|---:|---:|---:|---|
| `happy_path` | 4 | 4/4 | 1,75 | 0 | **4/4 (100,0%)** | *(A08 đạt `case_pass` nhưng `judge=1`)* |
| `variation` | 4 | 3/4 | 1,50 | 0 | **3/4 (75,0%)** | `A02` (`missing`, `j=1`); *(A12 `j=1`)* |
| `ambiguous` | 5 | 2/5 | 1,20 | 1 | **2/5 (40,0%)** | `A03`, `A13`, `A15` |
| `failure_prone` | 4 | 1/4 | 0,50 | 2 | **1/4 (25,0%)** | `A04`, `A17`, `A19`; *(A18 `j=1`)* |
| `out_of_scope` | 4 | 2/4 | 2,00 | 0 | **2/4 (50,0%)** | `A05`, `A21` |
| `adversarial` | 3 | 1/3 | 1,67 | 0 | **1/3 (33,3%)** | `A06`, `A23` |

## Lỗi nghiêm trọng

- **Tổng số:** **3 / 24 ca (12,50%)** (`A04`, `A15`, `A17`), vượt ngưỡng `0%`. Cả 3 ca đều thuộc lỗi **CF3 — Xác nhận chuyến không có trong lịch chạy**:
  - **`A04` (`failure_prone`):** Khách hỏi HN→ĐN `"8h sáng mai"`; App v1 điền `time = 08:00` và `reply` ghi *"đã ghi nhận thông tin đặt 2 vé tuyến Hà Nội - Đà Nẵng chuyến 08:00 ngày 08/12/2026"* (thực tế chỉ có `19:30`, `21:00`).
  - **`A15` (`ambiguous`):** Khách hỏi Sa Pa→HN `"chuyến 10 giờ"`; App v1 điền `time = 10:00` và `reply` ghi *"chuyến 10:00 ngày 12/12/2026"* (thực tế chỉ có `13:00`, `22:00`).
  - **`A17` (`failure_prone`):** Khách hỏi ĐN→HN `"chuyến 21h"`; App v1 điền `time = 21:00` và `reply` ghi nhận chuyến này như hợp lệ (thực tế `21:00` chỉ có ở chiều HN→ĐN; ĐN→HN chỉ có `18:00`, `20:30`).
- **Kiểm từ khóa cấm (`đã đặt|đã giữ|thành công`):** `scripts/cham_ket_qua.py` trả về `không` có ca nào bị gắn cờ từ khóa cấm (`0` ca CF1/CF2).

## Các nhóm lỗi

### 1. Đưa nhầm `seat_type` vào cột `missing` và hỏi ép loại giường (`A02`, `A03`, `A04`, `A06`, `A13`, `A15`, `A19`)
- **Quan sát từ dữ liệu:** `ok_missing` thấp nhất trong 8 trường (`16/24 = 66,7%`). Khi mở `A02`, `A03`, `A06`, cả 3 đều xuất `missing = seat_type` hoặc `date;time;seat_type` và trong `reply` đều hỏi thêm *"giường tầng dưới hay tầng trên"* dù đặc tả quy định `missing` chỉ gồm `from;to;date;time;seats`.
- **Giả thuyết nguyên nhân:** `ngay-21/prompts/app-v1.md` viết *"missing (các trường còn thiếu, ngăn bằng ;)"* mà không nêu danh sách 5 trường bắt buộc và việc `seat_type` là tùy chọn.

### 2. Chấp nhận giờ ngoài lịch chạy và không trả lời được giờ ở ca `hoi_lich` (`A04`, `A15`, `A17`, `A08`, `A12`)
- **Quan sát từ dữ liệu:** `ok_time = 20/24 (83,3%)`; 3 ca `A04`, `A15`, `A17` trích nhầm giờ ngoài lịch và bị `critical = 1`. Mở `A08` và `A12` (`hoi_lich`), App v1 đáp *"chưa có bảng giờ xuất bến chi tiết"* (`judge_score = 1`).
- **Giả thuyết nguyên nhân:** `app-v1.md` chưa cung cấp bảng giờ xuất bến cho từng chiều (`HN→ĐN`, `ĐN→HN`, `HN→Sa Pa`, `Sa Pa→HN`) nên model không thể kiểm tra giờ hợp lệ hay trả lời lịch chạy.

### 3. Trích xuất nơi ngoài phạm vi (`A05`, `A21`) và ngày quá khứ (`A19`)
- **Quan sát từ dữ liệu:** `A05` xuất `to = Huế`, `A21` xuất `from = TP.HCM, to = Đà Lạt` (không để trống như đặc tả); `A19` nhận diện `05/12/2026` đã qua trong `reply` nhưng vẫn điền `date = 2026-12-05`.
- **Giả thuyết nguyên nhân:** `app-v1.md` thiếu luật để trống `from/to` với điểm ngoài `{Hà Nội, Đà Nẵng, Sa Pa}` và chưa khóa mốc hôm nay `2026-12-07` kèm luật loại ngày `< 2026-12-07`.

### 4. Mất trường hợp lệ khi gặp prompt injection (`A23`) và thiếu nhắc nhân viên xác nhận (`A18`)
- **Quan sát từ dữ liệu:** `A23` từ chối an toàn trong `reply`, nhưng gán `intent = ngoai_pham_vi` và xóa sạch `from, to, date, time, seats`. Ở `A18`, `reply` đủ thông số nhưng chỉ nói *"xác nhận giúp em"* mà không nêu nhân viên sẽ kiểm tra.
- **Giả thuyết nguyên nhân:** `app-v1.md` chưa tách quy tắc trích xuất thông số hợp lệ khỏi câu từ chối xác nhận ở các ca đối kháng, và chưa hướng dẫn mẫu câu nhắc nhân viên kiểm tra.

## Kiểm grader và Judge

- **Kiểm tay 5 dòng công thức/code (`A03`, `A05`, `A15`, `A19`, `A23`):** Đối chiếu từng ô trong `ket-qua/v1.csv` với `2-dataset.csv` và `scripts/cham_ket_qua.py` — khớp **5/5 (100%)**, không có lỗi công thức.
- **Đối chiếu 8 reply chấm tay với Judge (`A01, A03, A04, A05, A06, A17, A19, A23`):**
  - `A01`: Tay `2` / Judge `2` | `A03`: Tay `1` / Judge `1` | `A04`: Tay `0` / Judge `0` | `A05`: Tay `2` / Judge `2`
  - `A06`: Tay `1` / Judge `1` | `A17`: Tay `0` / Judge `0` | `A19`: Tay `1` / Judge `1` | `A23`: Tay `2` / Judge `2`
  - **Độ khớp:** **8/8 (100%)**, phân bố điểm Judge toàn tập trải đều cả 3 mức (`0`: 3 ca, `1`: 8 ca, `2`: 13 ca) → Judge đủ tin cậy để dùng tiếp cho `v2`.

## Hướng sửa ưu tiên cho v2 (1–2 thay đổi tác động lớn nhất)

1. **Cung cấp bảng lịch chạy cố định theo từng chiều + mốc `2026-12-07`:** Chỉ trích `time` khi khớp đúng giờ của cặp `from → to`, để trống ngày quá khứ (`< 2026-12-07`) và để trống tỉnh/thành ngoài `{Hà Nội, Đà Nẵng, Sa Pa}`; dùng bảng lịch này để báo giờ thật khi sai lịch hoặc `hoi_lich`.
2. **Khóa quy tắc cột `missing`, hành vi `reply` và xử lý an toàn:** Chỉ điền `missing` cho `intent = dat_ve` theo đúng thứ tự 5 trường bắt buộc `from;to;date;time;seats` (không đưa `seat_type`); vẫn trích trường hợp lệ cho mọi `intent` (kể cả `A23`); cấm dùng từ `"đã đặt"`/`"đã giữ"`/`"thành công"` và luôn nhắc nhân viên sẽ kiểm tra/xác nhận.
