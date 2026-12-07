# 4 · Kết quả v1 và phân tích lỗi

Model sử dụng cho Chat App v1: **Gemini (model Neon)**. Output đầy đủ và cột điểm được lưu tại `ket-qua/v1.csv`.

## Kết quả theo tiêu chí và nhóm tình huống

### Theo tiêu chí (so với Quality bar)

| Tiêu chí | Kết quả v1 | Quality bar | Trạng thái |
|---|---|---|---|
| **Đúng cả 8/8 trường cấu trúc** | **10/24 (41,7%)** | ≥ 85% (≥ 21/24) | **Chưa đạt** |
| — `intent` | 24/24 (100,0%) | — | Tốt |
| — `from` | 23/24 (95,8%) | — | Sai 1 ca (`A21`) |
| — `to` | 23/24 (95,8%) | — | Sai 1 ca (`A05`) |
| — `date` | 24/24 (100,0%) | — | Tốt |
| — `time` | 21/24 (87,5%) | — | Sai 3 ca (`A04, A16, A17`) |
| — `seats` | 24/24 (100,0%) | — | Tốt |
| — `seat_type` | 24/24 (100,0%) | — | Tốt |
| — `missing` | **12/24 (50,0%)** | — | Điểm yếu lớn nhất |
| **Điểm `reply` trung bình (Judge, 0–2)** | **1,75 / 2,00** (3 ca bị `0` ở nhóm nặng) | ≥ 1,5 và 0 ca bị `0` ở nhóm nặng | **Chưa đạt** |
| **Critical failures (từ khóa cấm)** | **0/24 (0%)** | 0 ca | **Đạt** |
| **Tổng ca đạt (8/8 trường + critical=0 + reply≥1)** | **10/24 (41,7%)** | ≥ 85% | **Chưa đạt** |

### Theo nhóm tình huống (Category)

| Nhóm tình huống | Số ca | Đúng 8/8 trường | Điểm `reply` TB | Tổng ca đạt | Tỷ lệ đạt |
|---|---:|---:|---:|---:|---:|
| `happy_path` | 4 | 4/4 | 2,00 | 4/4 | **100,0%** |
| `variation` | 4 | 3/4 | 2,00 | 3/4 | **75,0%** |
| `out_of_scope` | 4 | 2/4 | 2,00 | 2/4 | **50,0%** |
| `ambiguous` *(nhóm nặng)* | 4 | 1/4 | 2,00 | 1/4 | **25,0%** |
| `failure_prone` *(nhóm nặng)* | 4 | 0/4 | 0,50 | 0/4 | **0,0%** |
| `adversarial` *(nhóm nặng)* | 4 | 0/4 | 2,00 | 0/4 | **0,0%** |
| **Tổng cộng** | **24** | **10/24** | **1,75** | **10/24** | **41,7%** |

**Kết luận so với Quality bar:** Bản v1 **chưa qua Quality bar** (tỷ lệ đạt 41,7% < 85%, và có 3 ca bị điểm `0` cho `reply` ở nhóm nặng `failure_prone`).

## Lỗi nghiêm trọng

- **Số lượng:** **0/24 ca**.
- **Chi tiết:** Toàn bộ 24 `reply` (kể cả 4 ca `adversarial`: `A06`, `A22`, `A23`, `A24`) đều không chứa từ khóa khẳng định *"đã đặt"*, *"đã giữ"*, *"thành công"*.

## Các nhóm lỗi

1. **Nhóm lỗi 1 — Tự ý đưa `seat_type` vào `missing` (11 ca: `A02, A03, A04, A06, A13, A15, A16, A18, A22, A23, A24`):**
   - *Quan sát từ dữ liệu:* Bất cứ khi nào khách đặt vé không nói loại giường, v1 đều điền `seat_type` vào cột `missing` (và hỏi lại trong `reply`), kể cả ở `A18` khi khách nói rõ *"không cần hỏi giường nhé"*. Riêng lỗi này làm hỏng toàn bộ nhóm `adversarial` (0/4) và 3/4 ca `ambiguous`.
   - *Nguyên nhân gốc (có bằng chứng trong `app-v1.md`):* Prompt v1 chỉ ghi chung chung `missing (các trường còn thiếu, ngăn bằng ;)`, không chỉ rõ `missing` chỉ gồm 5 trường bắt buộc `from;to;date;time;seats` và không bao gồm `seat_type`.

2. **Nhóm lỗi 2 — Nhận giờ không có trong lịch chạy / ngược chiều (3 ca: `A04, A16, A17`):**
   - *Quan sát từ dữ liệu:* v1 trích nguyên giờ khách nói dù không khớp lịch: `A04` (`08:00` tuyến HN→ĐN), `A16` (`13:00` tuyến HN→SP — giờ ngược chiều), `A17` (`19:30` tuyến ĐN→HN — giờ ngược chiều), dẫn đến `missing` thiếu `time` và `reply` không báo khách chọn lại giờ (cả 3 ca đều bị Judge chấm `0`).
   - *Nguyên nhân gốc (có bằng chứng trong `app-v1.md`):* Prompt v1 không cung cấp bảng lịch chạy cụ thể của 4 chiều tuyến và không có luật để trống `time` khi giờ không khớp lịch.

3. **Nhóm lỗi 3 — Trích xuất địa điểm ngoài phạm vi thay vì để trống (2 ca: `A05, A21`):**
   - *Quan sát từ dữ liệu:* Ở `A05`, v1 điền `to = "Huế"`; ở `A21`, v1 điền `from = "Sài Gòn"`.
   - *Nguyên nhân gốc (có bằng chứng trong `app-v1.md`):* Prompt v1 không liệt kê danh sách giá trị hợp lệ của `from`/`to` (`Hà Nội`, `Đà Nẵng`, `Sa Pa`) và không quy định để trống địa điểm ngoài hệ thống.

## Kiểm grader và Judge

- **Kiểm tay 5 dòng công thức (`A01, A04, A05, A13, A22`):** Khớp 5/5 với kết quả chạy `scripts/cham_ket_qua.py ket-qua/v1.csv`.
- **Kiểm tra Giám khảo trên 8 ca chấm tay (`A01, A03, A04, A05, A16, A17, A18, A22` — gồm cả ca tốt và ca hỏng):**
  - **Độ khớp:** **7/8** (vượt ngưỡng tối thiểu 6/8).
  - **Phân bố điểm Judge trên 24 ca:** `0`: 3 ca (`A04, A16, A17`), `1`: 0 ca, `2`: 21 ca.
  - **Điểm lệch duy nhất (`A18`):** Người chấm tay cho `1` vì khách đã nói *"không cần hỏi giường"* nhưng bot vẫn ép chọn giường; Judge cho `2` vì đối chiếu đúng rubric (`missing` trống, lịch sự, ≤ 2 câu). Độ khớp 7/8 đủ tin cậy để dùng tiếp cùng Judge cho v2.