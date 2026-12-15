# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603335
- **Họ và tên:** Nguyễn Phương Nga
- **Mã nhóm và vai trò:** `NHOM11` (Nhóm 11) — P4 · Trưởng báo cáo

## Việc đã thực hiện

- **T1–T3:** Kiểm tra môi trường, đối chiếu đầy đủ tiêu chí chấm trong `RUBRIC.md`, dựng khung báo cáo một trang, bảng quyết định và bố cục 5 slide trình bày.
- **T4 (Phân loại 40 episode):** Phân loại 8 episode được giao (`#25–32`) trong [`ket-qua/triage.json`](../../ket-qua/triage.json) và phản biện chéo ≥ 5 episode của P5 (`#33–40`).
- **T5:** Tổng hợp song song căn cứ LiDAR cho các thao tác sửa nhãn từ P3 vào báo cáo nhóm.
- **T6 (Báo cáo & quyết định — dẫn chính):** Hợp nhất số liệu tổng hợp từ toàn nhóm để hoàn thiện [`report/team/group_report.md`](group_report.md), [`ket-qua/decision.md`](../../ket-qua/decision.md) và bộ 5 slide [`ket-qua/present.pdf`](../../ket-qua/present.pdf) (chỉ dùng số tổng hợp, không kèm ảnh dữ liệu VinFast).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Kiểm tra tính nhất quán giữa bốn nguồn bằng chứng tổng hợp: `metrics_repro.md` (`Recall` `83,4% → 79,8%`, `IDSW` `49 → 94`), `slices.md` (Class 5 giảm `40,2` đpt `84,5% → 44,3%`; `< 8` điểm LiDAR `8,2%` vs `8,0%`), `triage.json` (`MDL 19/40`, `LBL 9/40`, `SNS 7/40`, `PRC 5/40`) và Recall có trọng số (`83,5% [7231/8658]` → `78,1% [6762/8658]`, giảm `5,4` đpt) đều thống nhất dẫn tới quyết định **`Rework`** cho mô hình v2.
- **Cách kiểm:** Đối chiếu chéo tử số/mẫu số tổng hợp trên tất cả bảng trong `group_report.md`, `decision.md` và 5 slide `present.pdf` theo checklist `RUBRIC.md` và quy định bảo mật `RULES.md`.
- **Điều đã học:** Một khuyến nghị kỹ thuật đáng tin cậy phải tách rõ đối tượng quyết định (mô hình v2 `Rework`, bộ nhãn `Rework` có mục tiêu, vùng khoảng đứt/thưa điểm `Hold`), gắn điều kiện định lượng rõ ràng (Recall Class 5 ≥ `84%`, IDSW ≤ `55`) và trung thực nêu giới hạn của mẫu phân tích thay vì suy diễn quá dữ liệu.
