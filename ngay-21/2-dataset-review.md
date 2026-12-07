# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A12 | Input ban đầu có "đổi tối nay sang ngày mai", `date = 2026-12-07` | Đổi input thành yêu cầu hủy chuyến tối nay (`2026-12-07`, `22:00`) | Tránh mơ hồ giữa ngày vé cũ và ngày muốn đổi sang, giúp ground truth duy nhất. |
| A13 | Input ban đầu "đặt vé đi Sa Pa 6h sáng mai", `from = Hà Nội` | Đổi input thành "đặt vé đi Đà Nẵng tối mai", `from = ""`, `missing = from;time;seats` | Khách không nêu điểm đi thì không được tự suy luận `from`, phải đưa vào `missing`. |
| A19 | `from = ""`, `to = ""` | `from = Đà Nẵng`, `to = Sa Pa` | Đặc tả quy định vẫn trích các địa điểm có trong hệ thống dù không có tuyến thẳng, chỉ gán `intent = ngoai_pham_vi`. |

## Soát chéo 5 ca với bạn cùng bàn

- **5 ca được soát:** A03, A13, A16, A19, A22.
- **Kết quả đối chiếu:** Khớp 5/5 về `intent` và `missing`.
- **Điểm trao đổi:** Ở ca A19 (Đà Nẵng → Sa Pa), hai bên thảo luận liệu `from`/`to` có nên để trống không; sau khi đối chiếu lại đặc tả ("vẫn trích các trường khách nói rõ và có giá trị hợp lệ"), cả hai thống nhất giữ `from = Đà Nẵng`, `to = Sa Pa` và `intent = ngoai_pham_vi`.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Không còn ca `NEEDS_REVIEW` sau khi chỉnh sửa A12 và A13.
- Đặc tả ở `1-task.md` đã đủ rõ cho cả 24 ca, không cần bổ sung thêm luật mới.