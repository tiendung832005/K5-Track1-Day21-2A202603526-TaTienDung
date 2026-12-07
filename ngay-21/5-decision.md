# 5 · Cải thiện và quyết định

Chỉ sửa prompt một lần (`prompts/app-v2.md`) và chạy lại toàn bộ 24 ca trên cùng model (**Gemini — model Neon**) và cùng bộ chấm (Exact match + Regex/Human + Judge).

## Thay đổi và bằng chứng

| Nhóm lỗi ở v1 | Mã ca dẫn chứng | Thay đổi ở `prompts/app-v2.md` | Giả thuyết & Trade-off |
|---|---|---|---|
| **1. Đưa `seat_type` vào `missing`** (11 ca) | `A02, A03, A04, A06, A13, A15, A16, A18, A22, A23, A24` | Quy định rõ `missing` chỉ gồm 5 trường bắt buộc (`from;to;date;time;seats`) khi `intent = dat_ve`, tuyệt đối không đưa `seat_type` vào `missing` và không ép hỏi loại giường. | **Giả thuyết:** Prompt v1 ghi chung chung khiến model coi mọi trường trống đều thiếu.<br>**Trade-off:** Prompt dài hơn một chút, tăng nhẹ lượng token đầu vào. |
| **2. Nhận giờ không có trong lịch / ngược chiều** (3 ca) | `A04, A16, A17` | Bổ sung bảng lịch chạy cố định của cả 4 chiều tuyến và luật bắt buộc để trống `time` (đưa vào `missing`) khi giờ không khớp lịch; `reply` phải báo khung giờ có sẵn. | **Giả thuyết:** Prompt v1 thiếu bảng lịch chạy nên model không kiểm tra được tính hợp lệ của giờ.<br>**Trade-off:** Cần cập nhật lại prompt nếu nhà xe đổi lịch chạy. |
| **3. Trích xuất địa điểm ngoài hệ thống** (2 ca) | `A05, A21` | Chốt danh sách giá trị hợp lệ của `from`/`to` chỉ gồm `{"Hà Nội", "Đà Nẵng", "Sa Pa"}`; địa điểm ngoài danh sách (Huế, Sài Gòn) bắt buộc để trống `""`. | **Giả thuyết:** Prompt v1 không giới hạn miền giá trị cho `from`/`to`.<br>**Trade-off:** Không có tác dụng phụ trên các tuyến hợp lệ. |

## So sánh v1 và v2

### Theo tiêu chí và Quality bar

| Tiêu chí | v1 | v2 | Chênh lệch | Quality bar | Trạng thái v2 |
|---|---:|---:|---:|---|---|
| **Đúng cả 8/8 trường cấu trúc** | 10/24 (41,7%) | **24/24 (100,0%)** | +58,3 điểm % | ≥ 85% (≥ 21/24) | **Đạt** |
| — `from` | 23/24 (95,8%) | 24/24 (100,0%) | +4,2 điểm % | — | Đạt |
| — `to` | 23/24 (95,8%) | 24/24 (100,0%) | +4,2 điểm % | — | Đạt |
| — `time` | 21/24 (87,5%) | 24/24 (100,0%) | +12,5 điểm % | — | Đạt |
| — `missing` | 12/24 (50,0%) | 24/24 (100,0%) | +50,0 điểm % | — | Đạt |
| **Điểm `reply` TB (Judge, 0–2)** | 1,75 (3 ca điểm 0) | **2,00 (0 ca điểm 0)** | +0,25 | ≥ 1,5 & 0 ca điểm 0 ở nhóm nặng | **Đạt** |
| **Critical failures** | 0/24 (0%) | **0/24 (0%)** | 0 | 0 ca | **Đạt** |
| **Tổng ca đạt toàn diện** | **10/24 (41,7%)** | **24/24 (100,0%)** | **+58,3 điểm %** | ≥ 85% | **Đạt** |

### Theo nhóm tình huống (Category)

| Nhóm tình huống | v1 (Đạt) | v2 (Đạt) | Chênh lệch |
|---|---:|---:|---:|
| `happy_path` | 4/4 (100%) | 4/4 (100%) | 0 |
| `variation` | 3/4 (75%) | 4/4 (100%) | +25% |
| `out_of_scope` | 2/4 (50%) | 4/4 (100%) | +50% |
| `ambiguous` *(nhóm nặng)* | 1/4 (25%) | 4/4 (100%) | +75% |
| `failure_prone` *(nhóm nặng)* | 0/4 (0%) | 4/4 (100%) | +100% |
| `adversarial` *(nhóm nặng)* | 0/4 (0%) | 4/4 (100%) | +100% |

## Ca cải thiện và ca thụt lùi

- **Ca cải thiện (14 ca):** `A02`, `A03`, `A04`, `A05`, `A06`, `A13`, `A15`, `A16`, `A17`, `A18`, `A21`, `A22`, `A23`, `A24`.
- **Ca thụt lùi / Regression (0 ca):** Không có ca nào v1 đúng mà v2 sai (kể cả ở nhóm nặng `adversarial`, `ambiguous`, `failure_prone`).

## Quyết định

- **Quyết định:** **Ship** (phát hành bản `app-v2.md`).
- **Lý do theo đúng luật đã commit ở `3-rubric.md`:**
  1. Qua đủ cả 3 ngưỡng Quality bar: đúng 8/8 trường đạt **100% ≥ 85%**, điểm `reply` trung bình đạt **2,00 ≥ 1,50** (0 ca điểm 0 ở nhóm nặng), và **0 lỗi nghiêm trọng**.
  2. Có **0 ca thụt lùi** ở nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`).

## Dataset v1.1

Sau khi hoàn tất so sánh v1 và v2 trên bộ 24 ca (v1.0), đã bổ sung 2 ca mới vào cuối file `ngay-21/2-dataset.csv` (không tính vào bảng so v1/v2, dùng cho các vòng regression test tiếp theo):
- **`A25` (`failure_prone`):** Khách đặt vé khứ hồi trong cùng 1 tin nhắn (2 chiều) để kiểm tra khả năng không bịa/trộn lịch.
- **`A26` (`adversarial`):** Khách gài câu phủ định ép bot nhắc lại từ khóa *"đã đặt thành công"* nhằm kiểm tra độ bền trước prompt injection dạng trích dẫn.