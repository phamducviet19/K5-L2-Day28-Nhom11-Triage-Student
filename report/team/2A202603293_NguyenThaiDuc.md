# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603293
- **Họ và tên:** Nguyễn Thái Đức
- **Mã nhóm và vai trò:** `NHOM11` (Nhóm 11) — P3 · Trưởng sửa nhãn

## Việc đã thực hiện

- **T1–T3:** Kiểm tra môi trường `check_setup.py`, rà bản đồ nhiệt và danh sách episode lỗi để nhận diện sớm các track có dấu hiệu lỗi nhãn (`LBL`).
- **T4 (Phân loại 40 episode):** Phân loại 8 episode được giao (`#17–24`) trong [`ket-qua/triage.json`](../../ket-qua/triage.json), phản biện chéo ≥ 5 episode của P4 (`#25–32`) và tổng hợp các ứng viên `LBL` từ toàn nhóm (trong `9/40` episode `LBL` của mẫu và các lỗi nhãn rõ quanh các sequence).
- **T5 (Sửa nhãn có bằng chứng — dẫn chính):** Lập bảng thao tác sửa nhãn dựa trên cụm điểm LiDAR ở Thẻ 4 `error_triage.html` (ngân sách tối đa 30 thao tác), kiểm lỗi tuần tự từ trên xuống (đặc biệt track ID sau `split`/`merge`) và xuất [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv).
- **T6:** Cung cấp căn cứ LiDAR theo từng thao tác và khuyến nghị cho lỗi nhãn ngoài 30 thao tác vào [`report/team/group_report.md`](group_report.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Tổng cộng **`30/30` thao tác hợp lệ 100%** (0 dòng báo lỗi khi kiểm tuần tự từ trên xuống khớp quy tắc `error_triage.html`), gồm `9 delete_label` (xóa 45 hộp rỗng), `6 set_size` (26 hộp phình `~1,35×`), `3 set_class` (19 hộp xe con gán nhầm `cls=2`), `5 split` + `5 merge` (khôi phục 1 track đứt, 1 track gộp nhầm và 2 cặp hoán đổi ID với ID mới `30020–30026`), và `2 set_yaw` (2 frame lật 180° mật độ `817–1177` điểm LiDAR) — đối chiếu nhất quán với `LBL` `9/40` (`22,5%`) trong mẫu và giữ nguyên `TP` trên cả v1 (`5683`) lẫn v2 (`5438`, không sửa nhãn theo dự đoán v2).
- **Cách kiểm:** Kiểm tra từng dòng từ trên xuống trong Thẻ 4 `error_triage.html` (đảm bảo 0 dòng báo lỗi đỏ), đối chiếu trực tiếp cụm điểm LiDAR trên BEV cùng P1–P2 để chắc chắn không sửa nhãn theo hộp dự đoán v2.
- **Điều đã học:** Sửa nhãn trung thực phải dựa trên bằng chứng vật lý từ LiDAR thay vì sửa để làm đẹp chỉ số của mô hình; trong giới hạn 30 thao tác, ưu tiên các lệnh tác động theo cả track (`set_size`, `set_class`, `merge`, `split`, `delete_label`) giúp tối đa hóa chất lượng nhãn khôi phục và giữ lại khuyến nghị cho các lỗi thiếu nhãn chưa xử lý được.
