# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603261
- **Họ và tên:** Trần Trọng Hoàng Vũ
- **Mã nhóm và vai trò:** `NHOM11` (Nhóm 11) — P2 · Trưởng phân loại

## Việc đã thực hiện

- **T1–T3:** Kiểm tra `error_triage.html` với mã cố định `NHOM11`, chạy `python -m evalkit --sample NHOM11` tạo [`ket-qua/sample40.json`](../../ket-qua/sample40.json), khảo sát bản đồ nhiệt 5 sequence và chia đều 40 episode cho 5 thành viên (8 episode/người).
- **T4 (Phân loại 40 episode — dẫn chính):** Trực tiếp phân loại 8 episode (`#9–16`), phản biện chéo ≥ 5 episode của P3 (`#17–24`), hợp nhất bài làm của cả 5 thành viên, rà soát và xử lý xung đột, kiểm đạt đủ `40/40` episode và `40/40` bằng chứng có số liệu, xuất và nộp [`ket-qua/triage.json`](../../ket-qua/triage.json).
- **T5–T6:** Kiểm chéo bằng chứng LiDAR cho các thao tác sửa nhãn; tổng hợp bảng phân bố `MDL / LBL / SNS / PRC` và viết phần giới hạn suy luận trên mẫu v2 cho [`report/team/group_report.md`](group_report.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Mẫu 40 episode của `NHOM11` trong [`ket-qua/triage.json`](../../ket-qua/triage.json) khớp 100% danh sách [`ket-qua/sample40.json`](../../ket-qua/sample40.json) (`40/40` đã gán, `40/40` bằng chứng có con số) với phân bố nguyên nhân gốc: **`MDL` `19/40` (`47,5%`), `LBL` `9/40` (`22,5%`), `SNS` `7/40` (`17,5%`), `PRC` `5/40` (`12,5%`)**.
- **Cách kiểm:** Nhập hợp nhất từng tệp phân loại vào `error_triage.html`, đối chiếu cảnh báo trùng và cờ thiếu số, phản biện chéo vòng tròn ≥ 5 episode/người và đối chiếu nhất quán với kết quả cắt lát ở `ket-qua/slices.md` (`MDL` cao nhất tương thích với việc Class 5 giảm `40,2` đpt và `IDSW` tăng `49 → 94`).
- **Điều đã học:** Làm việc theo đơn vị **episode** tránh bị lặp lỗi trên hàng chục frame của cùng một track làm méo tỉ lệ nguyên nhân, đồng thời hiểu rõ giới hạn suy luận: vì mẫu 40 episode được lấy có tầng ưu tiên trên riêng v2 nên chỉ dùng mô tả cấu trúc lỗi của mẫu v2 chứ không quy trực tiếp thành phần trăm suy giảm recall v1→v2 nếu chưa so cùng hộp/frame hai phiên bản.
