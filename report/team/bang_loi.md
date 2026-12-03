# Bảng lỗi và cách khắc phục · Nhiệm vụ C

20 ca lỗi nằm trong `docs/Ngay13_Lab13_De_bai_hoc_vien.docx`. Năm loại theo Google PAIR: **Do người dùng · Hệ thống · Ngữ cảnh · Giới hạn hệ thống · Ngầm**. Gắn nhãn theo nguyên nhân gốc, không theo chỗ cần sửa.

> **Lưu ý: bài làm cá nhân, chỉ có một bộ nhãn.** Nguyễn Quốc Toàn vắng buổi lab nên làm một mình, không có người thứ hai để gắn nhãn độc lập. Bộ nhãn dưới đây do trợ lý AI (Claude) gắn và đã đối chiếu với bảng nhãn tham khảo trong `docs/Lab13_Huong_dan_chi_tiet_buoi_chieu.md`. **Không có bộ nhãn độc lập thứ hai, nên không tính được tỉ lệ đồng thuận.**

## Bộ nhãn

| Ca | Nhãn |
| --: | --- |
| 1 | Do người dùng |
| 2 | Hệ thống |
| 3 | Ngữ cảnh |
| 4 | Giới hạn hệ thống |
| 5 | Ngầm |
| 6 | Do người dùng |
| 7 | Hệ thống |
| 8 | Hệ thống |
| 9 | Do người dùng |
| 10 | Ngữ cảnh |
| 11 | Giới hạn hệ thống |
| 12 | Ngầm |
| 13 | Giới hạn hệ thống |
| 14 | Do người dùng |
| 15 | Hệ thống |
| 16 | Ngữ cảnh |
| 17 | Ngầm |
| 18 | Ngữ cảnh |
| 19 | Giới hạn hệ thống |
| 20 | Hệ thống |

Tổng: Do người dùng 4 (1, 6, 9, 14) · Hệ thống 5 (2, 7, 8, 15, 20) · Ngữ cảnh 4 (3, 10, 16, 18) · Giới hạn hệ thống 4 (4, 11, 13, 19) · Ngầm 3 (5, 12, 17).

**Tỉ lệ đồng thuận:** không áp dụng (chỉ có một bộ nhãn, không có người gắn nhãn thứ hai).

## Quy tắc phân biệt cho các ca dễ lẫn

- **Ca 6, 9 là do người dùng, không phải hệ thống:** gốc lỗi là khách chọn sai mục / nhập sai mã; việc trợ lý không gợi ý là chỗ cần sửa, nằm ở cột khắc phục.
- **Ca 13 là giới hạn hệ thống:** yêu cầu ngoài phạm vi thì là giới hạn, kể cả khi trợ lý xử lý giới hạn đó kém.
- **Ca 8, 15 là hệ thống, không phải ngầm:** sai đã lộ ra (trích dẫn nhìn thấy được, nhân viên bắt được); ngầm chỉ khi không ai nhận ra cho tới lúc kiểm tra mẫu.
- **Ca 18 là ngữ cảnh:** số tiền đúng chính sách, chỉ giả định "khách hiểu cách tính" là không khớp.
- **Ca 12 là ngầm:** kết quả đúng nhưng chi phí token gấp 3 lần suốt 3 tuần không ai thấy — "sai" có thể là sai về chi phí.

## Bảng khắc phục cho 5 ca, mỗi loại một ca

Cách phát hiện phải đo được (event, ngưỡng, tần suất). Người phụ trách là một vai trò, không ghi "cả đội".

| Ca | Loại lỗi | Phát hiện bằng gì | Khắc phục thế nào | Ai phụ trách |
| --: | --- | --- | --- | --- |
| 9 | Do người dùng | Event `input_validation_failed` (reason = ma_khong_hop_le, trace_id); cảnh báo khi > 2% số yêu cầu/ngày | Nhận diện mẫu mã đơn sàn TMĐT và tra sang mã vận đơn; không tra được thì hướng dẫn kèm ảnh chỗ tìm mã vận đơn | PM trợ lý hoàn phí |
| 7 | Hệ thống | Đối soát mỗi giờ: tin nhắn "đã hoàn" không có `refund_ledger_write` ket_qua = ok cùng trace_id; ngưỡng 0 ca, có ca là báo động | Chỉ báo "đã hoàn" khi sổ cái trả ok; lỗi 503 sau 3 lần thì báo "đang xử lý" và `handoff_to_staff` | Kỹ sư trưởng agent |
| 18 | Ngữ cảnh | Tỉ lệ `ticket_reopened` reason = so_tien mà kiểm tra thấy số tiền đúng, theo tuần; ngưỡng > 1% số yêu cầu đã đóng | Mẫu tin nhắn luôn ghi cách tính: "30.000 đ × 50% (trễ 24–48 giờ) = 15.000 đ" | Trưởng nhóm CSKH |
| 4 | Giới hạn hệ thống | Event `handoff_to_staff` với reason = thieu_du_lieu, đếm theo loại yêu cầu mỗi tuần; quoc_te hiện chỉ thành công 27,3% | Giữ cách chuyển nhân viên kèm tóm tắt; đưa quoc_te ra khỏi phạm vi pilot | PM trợ lý hoàn phí |
| 17 | Ngầm | `audit_sample_checked`: kiểm tra mẫu 100 đơn/tuần so với bảng giá hiện hành; ngưỡng 1% đơn lệch | Xoá bộ nhớ đệm khi có bảng giá mới; ghi phiên bản bảng giá vào trace để truy lại | Kế toán trưởng |
