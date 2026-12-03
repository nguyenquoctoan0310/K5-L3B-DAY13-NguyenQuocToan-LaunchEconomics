# Bảng lỗi và cách khắc phục · Nhiệm vụ C

20 ca lỗi nằm trong `docs/Ngay13_Lab13_De_bai_hoc_vien.docx`. Năm loại theo Google PAIR: **Do người dùng · Hệ thống · Ngữ cảnh · Giới hạn hệ thống · Ngầm**. Gắn nhãn theo nguyên nhân gốc, không theo chỗ cần sửa.

> **Lưu ý: bài làm cá nhân.** Nguyễn Quốc Toàn vắng buổi lab nên làm một mình, không có người gắn nhãn thứ hai. Để vẫn có hai bộ nhãn tách rời: bộ 1 do Toàn tự gắn trước, chỉ đọc mô tả 20 ca trong đề; bộ 2 do trợ lý AI (Claude) gắn riêng. Hai bộ **không** độc lập theo đúng nghĩa của RULES.md (không phải hai người), nên tỉ lệ đồng thuận dưới đây chỉ để tham khảo.

## Hai bộ nhãn độc lập

Người gắn nhãn 1: Nguyễn Quốc Toàn · Người gắn nhãn 2: Claude (trợ lý AI, thay cho thành viên thứ hai)

| Ca | Nhãn người 1 | Nhãn người 2 | Trùng? | Nhãn thống nhất |
| --: | --- | --- | --- | --- |
| 1 | (Toàn điền) | Do người dùng | | Do người dùng |
| 2 | (Toàn điền) | Hệ thống | | Hệ thống |
| 3 | (Toàn điền) | Ngữ cảnh | | Ngữ cảnh |
| 4 | (Toàn điền) | Giới hạn hệ thống | | Giới hạn hệ thống |
| 5 | (Toàn điền) | Ngầm | | Ngầm |
| 6 | (Toàn điền) | Do người dùng | | Do người dùng |
| 7 | (Toàn điền) | Hệ thống | | Hệ thống |
| 8 | (Toàn điền) | Hệ thống | | Hệ thống |
| 9 | (Toàn điền) | Do người dùng | | Do người dùng |
| 10 | (Toàn điền) | Ngữ cảnh | | Ngữ cảnh |
| 11 | (Toàn điền) | Giới hạn hệ thống | | Giới hạn hệ thống |
| 12 | (Toàn điền) | Ngầm | | Ngầm |
| 13 | (Toàn điền) | Giới hạn hệ thống | | Giới hạn hệ thống |
| 14 | (Toàn điền) | Do người dùng | | Do người dùng |
| 15 | (Toàn điền) | Hệ thống | | Hệ thống |
| 16 | (Toàn điền) | Ngữ cảnh | | Ngữ cảnh |
| 17 | (Toàn điền) | Ngầm | | Ngầm |
| 18 | (Toàn điền) | Ngữ cảnh | | Ngữ cảnh |
| 19 | (Toàn điền) | Giới hạn hệ thống | | Giới hạn hệ thống |
| 20 | (Toàn điền) | Hệ thống | | Hệ thống |

Tổng theo nhãn thống nhất: Do người dùng 4 (1, 6, 9, 14) · Hệ thống 5 (2, 7, 8, 15, 20) · Ngữ cảnh 4 (3, 10, 16, 18) · Giới hạn hệ thống 4 (4, 11, 13, 19) · Ngầm 3 (5, 12, 17).

**Tỉ lệ đồng thuận:** ... / 20 = ...% (Toàn điền sau khi so cột 1 với cột 2)

## Quy tắc phân biệt cho các ca dễ lẫn / không trùng

- **Ca 6, 9 là do người dùng, không phải hệ thống:** gốc lỗi là khách chọn sai mục / nhập sai mã; việc trợ lý không gợi ý là chỗ cần sửa, nằm ở cột khắc phục.
- **Ca 13 là giới hạn hệ thống:** yêu cầu ngoài phạm vi thì là giới hạn, kể cả khi trợ lý xử lý giới hạn đó kém.
- **Ca 8, 15 là hệ thống, không phải ngầm:** sai đã lộ ra (trích dẫn nhìn thấy được, nhân viên bắt được); ngầm chỉ khi không ai nhận ra cho tới lúc kiểm tra mẫu.
- **Ca 18 là ngữ cảnh:** số tiền đúng chính sách, chỉ giả định "khách hiểu cách tính" là không khớp.
- **Ca 12 là ngầm:** kết quả đúng nhưng chi phí token gấp 3 lần suốt 3 tuần không ai thấy — "sai" có thể là sai về chi phí.
- (Toàn bổ sung một câu cho mỗi ca bộ 1 và bộ 2 không trùng.)

## Bảng khắc phục cho 5 ca, mỗi loại một ca

Cách phát hiện phải đo được (event, ngưỡng, tần suất). Người phụ trách là một vai trò, không ghi "cả đội".

| Ca | Loại lỗi | Phát hiện bằng gì | Khắc phục thế nào | Ai phụ trách |
| --: | --- | --- | --- | --- |
| 9 | Do người dùng | Event `input_validation_failed` (reason = ma_khong_hop_le, trace_id); cảnh báo khi > 2% số yêu cầu/ngày | Nhận diện mẫu mã đơn sàn TMĐT và tra sang mã vận đơn; không tra được thì hướng dẫn kèm ảnh chỗ tìm mã vận đơn | PM trợ lý hoàn phí |
| 7 | Hệ thống | Đối soát mỗi giờ: tin nhắn "đã hoàn" không có `refund_ledger_write` ket_qua = ok cùng trace_id; ngưỡng 0 ca, có ca là báo động | Chỉ báo "đã hoàn" khi sổ cái trả ok; lỗi 503 sau 3 lần thì báo "đang xử lý" và `handoff_to_staff` | Kỹ sư trưởng agent |
| 18 | Ngữ cảnh | Tỉ lệ `ticket_reopened` reason = so_tien mà kiểm tra thấy số tiền đúng, theo tuần; ngưỡng > 1% số yêu cầu đã đóng | Mẫu tin nhắn luôn ghi cách tính: "30.000 đ × 50% (trễ 24–48 giờ) = 15.000 đ" | Trưởng nhóm CSKH |
| 4 | Giới hạn hệ thống | Event `handoff_to_staff` với reason = thieu_du_lieu, đếm theo loại yêu cầu mỗi tuần; quoc_te hiện chỉ thành công 27,3% | Giữ cách chuyển nhân viên kèm tóm tắt; đưa quoc_te ra khỏi phạm vi pilot | PM trợ lý hoàn phí |
| 17 | Ngầm | `audit_sample_checked`: kiểm tra mẫu 100 đơn/tuần so với bảng giá hiện hành; ngưỡng 1% đơn lệch | Xoá bộ nhớ đệm khi có bảng giá mới; ghi phiên bản bảng giá vào trace để truy lại | Kế toán trưởng |
