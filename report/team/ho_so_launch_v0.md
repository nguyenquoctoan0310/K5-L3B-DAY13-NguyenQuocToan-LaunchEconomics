# Hồ sơ launch v0 · Trợ lý hoàn phí LogiX-VN · Gate 2a

Một trang. Cột trạng thái chỉ nhận: **Xong, có bằng chứng · Chưa · Giả lập**. Mục nào dựa trên cột `_simulated` ghi Giả lập. Người phụ trách là một vai trò, không ghi "cả đội". Gate 2a chỉ duyệt kế hoạch pilot.

Nhóm: NguyenQuocToan (làm cá nhân) · Lớp: L3B

| Mục | Con số chính | Trạng thái | Người phụ trách |
| --- | --- | --- | --- |
| 1 · Chi phí mỗi việc thành công | 4.472 đ [simulated] = 16,3× hoá đơn token + tool chia số yêu cầu (274,7 đ); phạm vi noi_dia + hang_nang 3.414 đ, cộng cố định 4.599 đ [simulated] | Giả lập | PM trợ lý hoàn phí |
| 2 · Ba yếu tố nhạy nhất | Số ca làm lại ±51,8% · tỉ lệ xem lại ±40,7% · lương +23,1% [simulated]; giá token chỉ +5,6% | Giả lập | PM trợ lý hoàn phí |
| 3 · So với nhân viên tự làm | Cả hệ thống 5.865 đ/yêu cầu = 0,49× của 12.000 đ [simulated]; theo loại 0,22× / 0,69× / 1,88× / 0,85× [simulated]; **bất lợi:** xem lại 100% thì 0,98–1,03× [simulated] | Giả lập | Giám đốc vận hành |
| 4 · Chỉ số chính, chỉ số dùng, chỉ số an toàn | Trong đợt chạy thử: chính 82,83% · bỏ qua gợi ý 27,12% · mở lại 7 ngày 4,25% (phạm vi 3,97%); 10 event có trace_id | Xong, có bằng chứng | Trưởng nhóm CSKH |
| 5 · Bảng lỗi và cách khắc phục | 20 ca: 4 người dùng · 5 hệ thống · 4 ngữ cảnh · 4 giới hạn · 3 ngầm; 5 dòng khắc phục có ngưỡng; ca 7 và 20 (báo hoàn sai, hoàn trùng) phải sửa trước pilot | Chưa (một bộ nhãn do AI gắn, không có bộ độc lập thứ hai) | Kỹ sư trưởng agent |
| 6 · Pilot plan | Chia theo nhân viên 20 + 20, mde 6 điểm, 859/nhóm, DE 6,96, m ≥ 299; **bất lợi:** power 0,64 nếu tác động thật chỉ 5 điểm; 3 luật dừng | Xong, có bằng chứng | Giám đốc vận hành |
| 7 · Rủi ro kinh tế | Làm lại ×2 → 6.787 đ; xem lại 100% → 11.743–12.415 đ; khối lượng một nửa → +2.370 đ/việc [simulated] | Giả lập | PM trợ lý hoàn phí |

**Đề xuất: Go có điều kiện** — pilot chỉ cho noi_dia + hang_nang (quoc_te 1,88× và doi_tac 0,85× [simulated] để ngoài), với các điều kiện:

- Sửa khoá chống trùng và đối soát sổ cái (ca 7, 20) trước ngày bắt đầu — Kỹ sư trưởng agent, kiểm tra 2026-12-21.
- Ký chấp nhận mde 6 điểm (power 0,64 ở mức 5 điểm) — Giám đốc vận hành, kiểm tra 2026-12-21.
- Bật đủ 10 event có trace_id; thay phút simulated bằng phút đo thật sau tuần 1 — PM trợ lý hoàn phí, kiểm tra 2027-01-08.
- Kế hoạch giảm xem lại theo bậc, mục tiêu ≤ 5 phút mỗi lần xem lại, vì xem lại 100% thì không tiết kiệm (B4: 0,98–1,03× [simulated]) — Trưởng nhóm CSKH, kiểm tra 2027-01-15.
