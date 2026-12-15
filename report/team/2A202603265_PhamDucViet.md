# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603265
- **Họ và tên:** Phạm Đức Việt
- **Mã nhóm và vai trò:** `NHOM11` (Nhóm 11) — P5 · Điều phối

## Việc đã thực hiện

- **T1 (Khởi động — dẫn chính):** Thiết lập repo `K5-L2-Day28-Nhom11-Triage-Student`, cập nhật phân công P1–P5 và mã nhóm cố định `NHOM11` trong [`TEAM.md`](../../TEAM.md), cấu hình quyền truy cập cho thành viên và Coach, kiểm tra `python check_setup.py` ra `"Sẵn sàng."`.
- **T2–T3:** Giữ mốc thời gian, đối chiếu chéo số liệu tái lập [`ket-qua/metrics_repro.md`](../../ket-qua/metrics_repro.md) (kèm kiểm độ nhạy `--iou 0.5` và `--consecutive-idsw`) và rà soát tính nhất quán tổng số hộp nhãn `6816` trên [`ket-qua/slices.md`](../../ket-qua/slices.md).
- **T4 (Phân loại 40 episode):** Phân loại 8 episode được giao (`#33–40`) trong [`ket-qua/triage.json`](../../ket-qua/triage.json), phản biện chéo ≥ 5 episode của P1 (`#1–8`) và kiểm soát mốc nộp phút 90 (`40/40` episode có số liệu).
- **T5–T6 (Điều phối nộp bài & bảo mật):** Kiểm định dạng và quy tắc bảo mật trước mỗi lần commit (`git status --short`, `git diff --cached --name-only`, không commit `student_pack/`, không ảnh chụp BEV/heatmap trong slide/báo cáo), đóng gói hồ sơ T1–T6 và quản lý đẩy tag `fixes-d28`, `nop-d28`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Đối chiếu khớp toàn bộ số liệu tổng hợp trước khi nộp: `40/40` episode trong `triage.json` khớp 100% `sample40.json` (`MDL 19`, `LBL 9`, `SNS 7`, `PRC 5`, `40/40` có số); tổng trọng số hộp nhãn `8658` khớp `4974×1 + 1842×2` cho Recall có trọng số v1 `83,5% (7231/8658)` vs v2 `78,1% (6762/8658)`; kiểm danh sách stage Git không chứa dữ liệu thô `student_pack/`.
- **Cách kiểm:** Chạy `python check_setup.py`, chạy kiểm độ nhạy `evalkit` (`--iou 0.5`, `--consecutive-idsw`), kiểm đếm tự động định dạng JSON/CSV cục bộ và đối chiếu `git diff --cached --name-only` với bảng hồ sơ trong `SUBMISSION.md`.
- **Điều đã học:** Trong quy trình đánh giá độc lập có mốc nộp cứng (`fixes-d28`, `nop-d28`) và yêu cầu bảo mật chặt, chia nhỏ tệp theo quyền sở hữu từng vai kết hợp phản biện chéo vòng tròn giúp cả nhóm chạy song song không xung đột, đồng thời phát hiện sớm các sai khác quan trọng (như mức tụt `40,2` đpt ở Class 5 và việc đổi cách tính Recall có trọng số theo tổng trọng số hộp) trước khi khóa sổ.
