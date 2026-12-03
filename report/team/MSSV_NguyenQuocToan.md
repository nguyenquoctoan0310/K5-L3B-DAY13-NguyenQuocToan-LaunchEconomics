# Báo cáo cá nhân — NguyenQuocToan-(MSSV)

> Đổi tên file này thành `<MSSV>_NguyenQuocToan.md` sau khi điền MSSV.

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Toàn
- MSSV: (điền)
- Email: (điền)
- Vai trong nhóm: làm cá nhân, đảm nhận cả bốn vai (người viết code, người kiểm số, người gắn nhãn 1, người giữ hồ sơ)

## 2. Phần việc phụ trách

Toàn bộ nhiệm vụ A–E vì vắng buổi lab, không được xếp vào nhóm 4 người.

## 3. Đóng góp cụ thể

- Viết `src/lab13.py`: ba hàm A1, `mo_hinh`, tách theo loại (A3), chi phí cố định (A4), độ nhạy B1–B4, cỡ mẫu D1, chỉ số E1.
- Điền sáu file hồ sơ trong `report/team/`, `group_report.md`, `TEAM.md`.

## 4. Bằng chứng

- `src/ket_qua_lab13.txt`: output của `python lab13.py` (ba phép thử ĐẠT; 4.472 đ [simulated]; 1.251 và 859 mỗi nhóm).
- Tự kiểm số bằng tay: 4.373.585 ÷ 978 = 4.472 đ; (4.373.585 + 222 × 12.000) ÷ 1.200 = 5.865 đ [simulated].
- Kiểm tra tính tuyến tính B1: "giảm một nửa" = nửa mức "gấp đôi" (5,6 → 2,8; 40,7 → 20,3; 51,8 → 25,9).

## 5. Công cụ AI đã dùng

- Claude (Claude Code): gợi ý code cho `lab13.py`, soạn khung các file hồ sơ, gắn bộ nhãn thứ hai ở nhiệm vụ C (thay cho thành viên thứ hai).
- Tự kiểm tra: chạy `python lab13.py`, so từng số với bảng đối chiếu trong `docs/Lab13_Huong_dan_chi_tiet_buoi_chieu.md`; kiểm `yaml.safe_load` cho `pilot_plan.yaml`; kiểm không còn từ cấm theo quy tắc 5 trong hồ sơ.

## 6. Tự đánh giá

- Hiểu được: vì sao tử số tính mọi lần chạy còn mẫu số chỉ đếm việc thành công; vì sao số cụm (c / ICC) giới hạn cỡ mẫu hiệu dụng.
- Hạn chế: không có người gắn nhãn độc lập thứ hai và chưa duyệt chéo Gate 2a.
