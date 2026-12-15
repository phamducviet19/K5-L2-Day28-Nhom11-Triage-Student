# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603034
- **Họ và tên:** Trương Thành Đức
- **Mã nhóm và vai trò:** `NHOM11` (Nhóm 11) — P1 · Trưởng đánh giá

## Việc đã thực hiện

- **T1 (Khởi động):** Cài đặt môi trường, kiểm tra gói dữ liệu bằng `python check_setup.py` (kết quả `"Sẵn sàng."`) và chạy thử `evalkit`.
- **T2 (Tái lập số liệu — dẫn chính):** Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`, kiểm độ nhạy giao thức (`--iou 0.5`, `--consecutive-idsw`) và hoàn thiện [`ket-qua/metrics_repro.md`](../../ket-qua/metrics_repro.md).
- **T3 (Cắt lát & thời gian — dẫn chính):** Cắt lát Recall v1 và v2 kèm tử số/mẫu số theo khoảng cách, class 1–5, `< 8` điểm LiDAR, khoảng đứt dữ liệu và vị trí đầu/giữa/cuối sequence; hoàn thiện [`ket-qua/slices.md`](../../ket-qua/slices.md).
- **T4 (Phân loại 40 episode):** Phân loại 8 episode được giao (`#1–8`) trong [`ket-qua/triage.json`](../../ket-qua/triage.json) và phản biện chéo ≥ 5 episode của P2 (`#9–16`).
- **T5–T6:** Rà chéo bằng chứng LiDAR cho các thao tác sửa nhãn trong [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv); tính bảng **Recall có trọng số theo class** (`w=2` cho Class 4–5, `w=1` cho Class 1–3) và IDSW riêng cho [`report/team/group_report.md`](group_report.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Toàn bộ chỉ số gộp của nhóm khớp 100% với thẻ báo cáo đội mô hình ở ngưỡng `BEV IoU ≥ 0,3` (`Recall` v1 `83,4% [5683/6816]` → v2 `79,8% [5438/6816]`, giảm `3,6` đpt; `IDSW` `49 → 94`). Khi đổi ngưỡng sang `--iou 0.5`, Recall giảm `3,5` đpt (`82,1% [5598/6816]` → `78,6% [5359/6816]`) và `IDSW` vẫn tăng gần gấp đôi (`48 → 92`). Cắt lát cho thấy riêng **Class 5** tụt `40,2` đpt (`84,5% [441/522]` → `44,3% [231/522]`, chiếm `210/245` hộp TP bị mất), còn lát `< 8` điểm LiDAR thấp ở cả hai bản (`8,2% [73/888]` vs `8,0% [71/888]`).
- **Cách kiểm:** Chạy trực tiếp `python -m evalkit --metrics all [--v1] [--iou 0.5] [--consecutive-idsw]` và kiểm tổng mẫu số từng lát theo `class 1–5` (`4597 + 222 + 155 + 1320 + 522 = 6816`) trên cùng tập hộp nhãn cho v1 và v2.
- **Điều đã học:** Một chỉ số tổng hợp duy nhất (`-3,6` đpt) có thể che giấu hoàn toàn sự sụp đổ cục bộ trên một class thiểu số (`-40,2` đpt ở Class 5 vốn chỉ chiếm `7,7%` số hộp). Khi gán trọng số ưu tiên an toàn (`w=2` cho Class 4–5), mức suy giảm hiện rõ hơn (`83,5% [7231/8658]` → `78,1% [6762/8658]`, giảm `5,4` đpt) và chứng minh nguyên nhân chính không thể chỉ là lỗi nhãn.
