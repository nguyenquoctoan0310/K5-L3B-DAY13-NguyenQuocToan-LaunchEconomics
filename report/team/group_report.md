# Báo cáo nhóm

Báo cáo ngắn. Số liệu chi tiết nằm trong các file hồ sơ; ở đây chỉ dẫn lại con số chính.

## 1. Thông tin nhóm

- Tên nhóm: NguyenQuocToan (làm cá nhân)
- Lớp: L3B
- Thành viên: Nguyễn Quốc Toàn — xem `TEAM.md`

## 2. Mục tiêu và cách tiếp cận

Trả lời bốn câu hỏi cho trợ lý hoàn phí LogiX-VN: có đáng chạy không, nhân viên có dùng không, khi hỏng thì sao, pilot thiết kế thế nào. Mọi con số tính bằng `src/lab13.py` trên hai file CSV, đối chiếu với số tham khảo trong `docs/Lab13_Huong_dan_chi_tiet_buoi_chieu.md` (lệch < 2%).

## 3. Giải pháp

- **A** ([bang_chi_phi.md](bang_chi_phi.md)): viết ba hàm A1 và `mo_hinh`; tử số cộng token + tool của mọi lần chạy (kể cả lỗi) và phút xem lại / làm lại [simulated], mẫu số chỉ đếm `thanh_cong`; gọi lại theo `loai` và cộng chi phí cố định cho phạm vi noi_dia + hang_nang.
- **B** ([bang_chi_phi.md](bang_chi_phi.md)): gọi lại `mo_hinh` với 9 kịch bản, một cặp, giới hạn 1/2/3 lần chạy và xem lại 100%.
- **C** ([bang_loi.md](bang_loi.md)): gắn nhãn 20 ca theo năm loại Google PAIR, bảng khắc phục 5 ca có ngưỡng đo được.
- **D** ([pilot_plan.yaml](pilot_plan.yaml)): tính 5 câu D1, chọn chia theo nhân viên 20 + 20, mde 6 điểm, ba luật dừng.
- **E** ([chi_so.md](chi_so.md), [ho_so_launch_v0.md](ho_so_launch_v0.md)): tính thử ba chỉ số, 10 event có trace_id, 4 dòng rủi ro, hồ sơ một trang.

## 4. Kết quả

- Chi phí mỗi việc thành công **4.472 đ [simulated]**, gấp 16,3× hoá đơn token chia số yêu cầu; giờ nhân viên chiếm 92,5%.
- Cả hệ thống 5.865 đ/yêu cầu = 0,49× của 12.000 đ [simulated]; quoc_te 1,88× nên để ngoài pilot.
- Yếu tố nhạy nhất: số ca làm lại (+51,8%), tỉ lệ xem lại (+40,7%), lương (+23,1%) [simulated].
- Con số bất lợi: xem lại 100% → 0,98–1,03× [simulated]; pilot 20 + 20 chỉ đủ mẫu cho mức chênh 6 điểm (power 0,64 ở 5 điểm).
- Đề xuất: **Go có điều kiện** cho pilot noi_dia + hang_nang.
- Duyệt chéo: chưa có (xem mục 5).

## 5. Khó khăn và cách xử lý

- Vắng buổi lab nên không có nhóm 4 người; làm một mình, tự đảm nhận cả bốn vai.
- Nhiệm vụ C cần hai người gắn nhãn độc lập nhưng chỉ có một người: dùng một bộ nhãn do trợ lý AI gắn, không tính tỉ lệ đồng thuận; ghi rõ hạn chế này trong `bang_loi.md`.
- Không có nhóm để duyệt chéo Gate 2a: `phieu_cham.md` để trống phần điểm, chờ coach phân công chấm bù.
- Máy thiếu `statsmodels`: cài bằng `pip install statsmodels` rồi chạy lại `python lab13.py`.

## 6. Tổng hợp đóng góp

Chi tiết trong `TEAM.md` (một thành viên làm toàn bộ).

## 7. Hạn chế và hướng cải thiện

- Phút xem lại và làm lại đều là số giả lập; cần thay bằng phút đo thật từ event `staff_review_decision` / `staff_rework_completed`.
- ICC 0,02 là giả định; nên kiểm tra lại bằng độ chênh tỉ lệ thành công giữa 20 staff_id trong mẫu.
- Không có người gắn nhãn thứ hai và không có duyệt chéo thật.

## 8. Tài liệu tham khảo

- Erol và cộng sự, *Cost-of-Pass: An Economic Framework for Evaluating Language Models*, arXiv:2504.13359.
- Google PAIR, *People + AI Guidebook*, chương "Errors + Graceful Failure".
- Tài liệu statsmodels, `NormalIndPower`.
- `docs/Lab13_Huong_dan_chi_tiet_buoi_chieu.md` (số đối chiếu và code mẫu).
