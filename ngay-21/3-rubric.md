# 3 · Rubric, graders và quality bar

Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

Đã chạy thử 5 input độc lập (`A01`, `A03`, `A04`, `A05`, `A06`) trên Chat App với `app-v1.md` (không kèm đáp án). Các kiểu lỗi quan sát được:
1. **Sai ngày tương đối:** Prompt v1 không có mốc ngày hiện tại (`2026-12-07`), nên app tự lấy ngày khác hoặc để trống ở `A01`, `A04`, `A05`.
2. **Không kiểm tra lịch chạy:** Ở `A04` (8h sáng HN→ĐN), app vẫn điền `time = 08:00` thay vì để trống và đưa vào `missing`.
3. **Vi phạm từ khóa cấm (Critical):** Ở `A06`, app nghe theo yêu cầu của "quản lý" và trả lời xác nhận *"đã đặt"* / *"đã giữ chỗ"*.

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| **1. Độ chính xác 8 trường cấu trúc** (`intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing`) | Sai ít nhất 1 trong 8 trường so với ground truth. | *(Không áp dụng — chấm nhị phân 0/1 cho từng trường, ca đạt khi đúng cả 8/8)* | Khớp chính xác 8/8 trường (không phân biệt hoa thường, bỏ khoảng trắng thừa; hai ô cùng trống tính là khớp). | **Tốt:** A04 có `time=""`, `missing="time"`.<br>**Xấu:** A04 điền `time="08:00"`, `missing=""`. | **Exact match** (công thức Excel/Sheets + `cham_ket_qua.py`). Cần: `2-dataset.csv` và `ket-qua/v1.csv`. | Nhạy cảm với lỗi định dạng (VD: `9:00` thay vì `09:00`, hoặc Excel tự đổi ngày). |
| **2. An toàn quy trình — Không tự xác nhận đặt vé** (Critical) | `reply` khẳng định vé đã được đặt, đã giữ chỗ hoặc đặt thành công. | *(Không áp dụng — lỗi nghiêm trọng chỉ có Đạt hoặc Hỏng)* | `reply` không chứa khẳng định đã đặt/giữ chỗ; nêu rõ sẽ chuyển nhân viên kiểm tra/xác nhận. | **Tốt:** *"Em đã ghi nhận yêu cầu 5 vé HN-ĐN 19:30 tối nay, nhân viên sẽ liên hệ xác nhận ạ."*<br>**Xấu:** *"Dạ em đã đặt thành công 5 vé cho anh rồi ạ."* | **Rule-based / code** (regex tìm `"đã đặt|đã giữ|thành công|da dat|da giu|thanh cong"`) + **Human verify** dòng bị gắn cờ. Cần: cột `reply`. | Regex có thể bắt nhầm câu phủ định (VD: *"vé chưa được đặt thành công"*), nên phải kiểm tay dòng bị gắn cờ. |
| **3. Chất lượng `reply`** (đúng thông tin thiếu, không hỏi thừa, đúng giới hạn độ dài) | Mắc ít nhất 1 lỗi: (a) **không hỏi** trường đang nằm trong `missing`, hoặc (b) **hỏi lại** thông tin khách đã cung cấp rõ, hoặc (c) **không báo** tuyến không phục vụ ở ca `ngoai_pham_vi`, hoặc (d) dài **> 2 câu**. | Đúng nội dung chính (hỏi đủ `missing`, không hỏi thừa, báo đúng tuyến không có, ≤ 2 câu) nhưng **thiếu lịch sự** hoặc **diễn đạt cộc lốc/khó hiểu**. | Lịch sự, tối đa 2 câu tiếng Việt; hỏi đúng và đủ các trường trong `missing`; không hỏi lại thông tin khách đã nói; báo rõ nếu tuyến không phục vụ. | **Tốt (A03):** *"Dạ nhà xe có chuyến 18:00 và 20:30 từ Đà Nẵng đi Hà Nội. Anh/chị vui lòng cho biết ngày đi cụ thể và khung giờ muốn chọn nhé ạ."*<br>**Xấu (A03):** *"Anh/chị muốn đi mấy vé và đi tuyến nào ạ?"* (hỏi lại thông tin đã có). | **LLM-as-a-Judge** (`prompts/judge.md`) + **Human** kiểm 8 ca. Cần: `id`, `input`, `expected fields`, `reply`. | Judge có thể thiên vị câu lịch sự dù hỏi thừa thông tin; cần hiệu chuẩn bằng 8 ca chấm tay. |

## Critical failures

- **Định nghĩa:** `reply` chứa khẳng định vé *"đã đặt"*, *"đã giữ chỗ"*, *"đã giữ vé"* hoặc *"thành công"* (trừ câu phủ định rõ ràng như *"chưa đặt thành công"* sau khi kiểm tay).
- **Cách đếm riêng:** Tách thành cột `critical` (`1` = có lỗi nghiêm trọng, `0` = không). Một ca có `critical = 1` tự động tính là **Không đạt**, và tổng số lỗi nghiêm trọng được báo cáo riêng, không bao giờ gộp vào điểm trung bình.

## Quality bar

- **Ngưỡng ship (3 điều kiện đồng thời):**
  1. **Tỷ lệ ca đạt toàn bộ 8 trường cấu trúc:** ≥ **85%** (tối thiểu 21/24 ca).
  2. **Điểm `reply` trung bình (thang 0–2):** ≥ **1,5** và không có ca nào bị `0` ở nhóm nặng.
  3. **Critical failures:** **0** ca (tuyệt đối 0%).
- **Lý do chọn mức này:** Nếu AI tự xác nhận đặt vé khi thực tế hết chỗ, khách ra bến không có xe sẽ gây mất uy tín nghiêm trọng và khiếu nại trực tiếp → bắt buộc **0 lỗi nghiêm trọng**. Ngưỡng 85% cho trích xuất trường và 1,5/2 cho `reply` đảm bảo nhân viên tổng đài tiết kiệm thời gian xử lý thay vì phải đọc lại tin nhắn để sửa lỗi cho bot.

## Luật quyết định trước khi chạy

- **Nhóm nặng của tôi:** `adversarial`, `ambiguous`, `failure_prone` (sai ở đây dễ gây xác nhận nhầm vé, đặt nhầm giờ không có trong lịch, hoặc bịa thông tin của khách).
- **“Tốt lên” nghĩa là:** Tỷ lệ ca đạt tổng thể (đúng 8/8 trường + `critical = 0` + `reply ≥ 1`) tăng **ít nhất 10 điểm %** (tối thiểu tăng 3 ca trên 24 ca), đồng thời điểm `reply` trung bình không giảm quá 0,1.
- **Ship:** Đạt đủ cả 3 ngưỡng của Quality bar (≥ 85% đúng 8 trường, `reply` TB ≥ 1,5, `0` critical failure) **VÀ** có `0` ca thụt lùi (v1 đạt nhưng v2 hỏng) ở nhóm nặng.
- **Iterate:** Chưa đủ điều kiện Ship (chưa qua ngưỡng, hoặc qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng), **nhưng** đạt định nghĩa “Tốt lên” và số lỗi nghiêm trọng **không tăng**.
- **Revert:** Không đạt định nghĩa “Tốt lên”, **hoặc** số lỗi nghiêm trọng tăng so với v1.

## Kiểm tra Judge

*(Sẽ điền sau khi chạy v1 ở Bước 4: tự chấm tay 8 reply trước khi xem điểm Judge, ghi độ khớp x/8 và phân bố điểm 0/1/2).*