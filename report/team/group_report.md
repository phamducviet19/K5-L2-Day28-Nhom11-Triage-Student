# Báo cáo gửi đội mô hình — Nhóm 11 (`NHOM11`)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập khớp 100% số liệu công bố (`Recall` giảm `3,6` điểm phần trăm từ `83,4%` xuống `79,8%`; `IDSW` tăng từ `49` lên `94`), nhưng bác bỏ kết luận rằng nguyên nhân chính là nhãn dữ liệu: riêng **Class 5** tụt `40,2` điểm phần trăm (`84,5% → 44,3%`, mất `210/245` hộp TP bị suy giảm) trên cùng tập nhãn cố định, và **`MDL` chiếm tỉ lệ cao nhất (`19/40` = `47,5%`)** trong mẫu 40 episode v2. Nhóm đề xuất **`Rework`** cho mô hình v2 trước khi phát hành, kết hợp **`Rework` có mục tiêu** cho phần lỗi nhãn (`LBL 9/40`) và **`Hold`** theo dõi thêm vùng thưa điểm LiDAR / khoảng đứt dữ liệu (`SNS 7/40`, `PRC 5/40`).

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = `83,4%` (`5683 / 6816`), v2 = `79,8%` (`5438 / 6816`). Chênh lệch = **`-3,6` điểm phần trăm** (`-245` hộp TP). Khi siết ngưỡng `BEV IoU ≥ 0,5`, xu hướng không đổi (`82,1% [5598/6816] → 78,6% [5359/6816]`, chênh `-3,5` điểm phần trăm).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số | Tỉ lệ trong mẫu |
| --- | ---: | ---: | ---: |
| MDL (Mô hình) | 19 | 40 | 47,5% |
| LBL (Nhãn) | 9 | 40 | 22,5% |
| SNS (Cảm biến) | 7 | 40 | 17,5% |
| PRC (Quy trình) | 5 | 40 | 12,5% |

**Giới hạn suy luận:** Chưa đủ chứng cứ để quy trực tiếp từng điểm phần trăm suy giảm recall (`-3,6` đpt) cho từng nguyên nhân từ riêng mẫu 40 episode. Lý do: `sample40.json` chỉ lấy trên v2 và có tầng ưu tiên (tối đa 24 episode loại `id/cls/yaw/size`, sau đó `miss/fp ≥ 3` frame), nên phân bố trên chỉ mô tả cấu trúc lỗi của mẫu v2; để quy phần chênh lệch chính xác cần đối chiếu cùng hộp nhãn và cùng frame giữa v1 và v2 trên toàn bộ `6816` hộp.

## Căn cứ sửa nhãn

- Các thao tác trong [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv) (`30/30` dòng hợp lệ 100% khi kiểm tuần tự từ trên xuống trong `error_triage.html`, nộp tại tag `fixes-d28`) chỉ nhắm vào các lỗi `LBL` có bằng chứng vật lý trực tiếp từ cụm điểm LiDAR và động học bù ego, tuyệt đối không sửa nhãn để khớp hộp dự đoán v2 (cả v1 và v2 có hành vi giống hệt trên toàn bộ các track được sửa; `TP` v1 `5683` và v2 `5438` không đổi, chỉ loại hộp rỗng và giảm đồng đều `5` IDSW trên cả hai bản):
  - **Dòng 1–9 (`9 delete_label`, 45 hộp rỗng):** 9 track nhãn 5 frame (`sequence_01` ×3, `sequence_04` ×3, `sequence_05` ×3) có `0` điểm LiDAR trong hộp (trừ 1 điểm nhiễu đơn lẻ), kích thước & cao độ bất biến (`std = 0,000 m`), độ dịch chuyển bù ego `0,000 m/frame` và tia LiDAR đi xuyên qua vùng trống phía sau hộp.
  - **Dòng 10–15 (`6 set_size`, 26 hộp phình kích thước):** 6 track Class 1 (`sequence_01` ×2, `sequence_04` ×2, `sequence_05` ×2) có frame đầu đúng kích thước xe con khớp bề rộng/dài cụm điểm LiDAR BEV (`~4,0–4,5 × 1,7–2,1 m`), rồi đột ngột phóng đại `~1,35×` ở cả 3 chiều (`l, w, h`) trên các frame sau; khôi phục theo frame gốc ổn định và phạm vi cụm điểm LiDAR.
  - **Dòng 16–18 (`3 set_class`, 19 hộp sai class):** 3 track (`sequence_01` ×2, `sequence_05` ×1) có kích thước LiDAR chuẩn xe con (`4,19–4,44 × 1,69–1,80 × 1,40–1,58 m`, `19–1343` điểm/frame) nhưng bị gán nhầm `cls = 2` suốt track; sửa về `cls = 1`.
  - **Dòng 19–28 (`5 split` + `5 merge`, 4 lỗi ID track):** Gộp 1 track bị cắt đôi không có khoảng đứt (`sequence_01`, lệch quỹ đạo bù ego `0,34 m`, lệch hướng `0,2°`, dòng 19); tách 1 track gộp nhầm hai xe ngược chiều nhảy ngang `14,1 m` (`sequence_04`, dòng 20 → ID mới `30020`); tách và ghép chéo khôi phục 2 cặp track hoán đổi ID (dòng 21–24 ở `sequence_01` dùng ID mới `30021/30022`, dòng 25–28 ở `sequence_05` dùng ID mới `30025/30026`, giảm sai số ngang tại điểm nối từ `0,95–3,92 m` về `≤ 0,03 m`).
  - **Dòng 29–30 (`2 set_yaw`, 2 frame lật 180° mật độ điểm cao nhất):** Khôi phục hướng `+π` rad tại 2 frame bị lật ngược `~180°` so với vectơ vận tốc bù ego (`8,9–12,5 m/s`) và các frame kề không lỗi cùng track (`817` và `1177` điểm LiDAR trong hộp).
- **Khuyến nghị ngoài ngân sách 30 thao tác / ngoài 6 lệnh sửa:** (1) `20` frame lật hướng `180°` còn lại trên 5 track Class 1 (`sequence_01`, `sequence_04`, `sequence_05`) cần công cụ sửa `set_yaw` theo dải frame; (2) `9` track vật thể thật bị thiếu nhãn hoàn toàn (`3` mỗi sequence `01/04/05`, `3–6` frame/track, `60–2952` điểm LiDAR/frame) cần đội dữ liệu gán bổ sung vì 6 lệnh không hỗ trợ thêm hộp mới. *(Cập nhật điểm khôi phục nhãn sau khi Coach chấm tag `fixes-d28`.)*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (tụt mạnh Class 5 & tăng IDSW trên v2) | Class 5 giảm `40,2` đpt: v1 `84,5% (441/522)` → v2 `44,3% (231/522)` (mất `210/245` TP toàn cục); `IDSW` tăng `49 → 94` (`+91,8%`, vẫn tăng `27 → 51` với `--consecutive-idsw`); `MDL` chiếm `19/40` (`47,5%`) mẫu v2. | Đội mô hình kiểm tra lại dữ liệu huấn luyện / ngưỡng lọc detector Class 5 và logic liên kết track của tracker v2; chưa phát hành cho tới khi phục hồi Recall Class 5 và IDSW. | **Cao (P0)** |
| 2 | **LBL** (lỗi nhãn cục bộ) | `LBL` chiếm `9/40` (`22,5%`) mẫu v2; `Precision` của `sequence_03` thấp hơn hẳn ở cả hai bản (`86,4%` v1, `85,1%` v2 so với `97–100%` các sequence khác). | Áp dụng các thao tác sửa nhãn có bằng chứng LiDAR trong `ket-qua/fixes.csv` (≤ 30 thao tác) và mở vòng QC tập trung vào các track sai kích thước/class/thiếu nhãn (ưu tiên `sequence_03`). | **Trung bình–Cao (P1)** |
| 3 | **SNS** (thưa điểm LiDAR) | Lát `< 8` điểm LiDAR có recall cực thấp ở cả hai bản: v1 `8,2% (73/888)` vs v2 `8,0% (71/888)` (chênh `-0,2` đpt); `SNS` chiếm `7/40` (`17,5%`) mẫu v2. | Không dùng lát `< 8` điểm để đánh giá hồi quy mô hình; tách riêng báo cáo vùng đủ điểm (`≥ 8` điểm) và cân nhắc kết hợp camera khi vật xa/bị che. | **Trung bình (P2)** |
| 4 | **PRC** (quanh khoảng đứt dữ liệu ego) | Lát `±2` frame quanh khoảng đứt giảm `-3,7` đpt (`88,5% [1127/1274] → 84,8% [1080/1274]`), tương đương mức giảm chung `-3,6` đpt; `PRC` chiếm `5/40` (`12,5%`) mẫu v2; gần một nửa IDSW (`49→27` ở v1, `94→51` ở v2) rơi vào khung không liên tiếp. | Rà soát cơ chế bù ego / khởi tạo lại track sau khoảng đứt dữ liệu (`ego = null`) và đo riêng tỉ lệ IDSW quanh khoảng đứt ở v1 vs v2. | **Trung bình (P2)** |

## Recall có trọng số theo class

**Trọng số đã chọn và lý do:** Đặt trọng số **`w = 2`** cho **Class 4 và Class 5** (các nhóm đối tượng dễ tổn thương / ưu tiên an toàn cao và dễ bị che lấp bởi Class 1 vốn chiếm `4597/6816 = 67,4%` số hộp) và **`w = 1`** cho **Class 1, 2, 3**. Dùng cùng bộ trọng số và giao thức khớp `BEV IoU ≥ 0,3` cho cả v1 và v2.

- Tổng trọng số mọi hộp nhãn: `(4597 + 222 + 155) × 1 + (1320 + 522) × 2 = 4974 + 3684 = 8658`.
- Tổng trọng số hộp nhãn đã khớp v1: `(3808 + 202 + 125) × 1 + (1107 + 441) × 2 = 4135 + 3096 = 7231`.
- Tổng trọng số hộp nhãn đã khớp v2: `(3787 + 202 + 125) × 1 + (1093 + 231) × 2 = 4114 + 2648 = 6762`.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường | IDSW (báo riêng) |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1 | 7231 | 8658 | **83,5%** | 83,4% (5683/6816) | 49 |
| v2 | 6762 | 8658 | **78,1%** | 79,8% (5438/6816) | 94 |

So với recall thường (`-3,6` đpt), **recall có trọng số giảm mạnh hơn (`-5,4` đpt)** do suy giảm tập trung sâu ở Class 5 (`84,5% → 44,3%`; nếu tính trung bình đều 5 class, mức giảm lên tới `-8,4` đpt từ `84,6% → 76,2%`). **IDSW** tăng `+45` sự kiện (`49 → 94`, `+91,8%`).

## Quyết định: **Rework** (Mô hình v2) — điều kiện: phục hồi Recall Class 5 ≥ `84%` và IDSW ≤ `55` sau khi đánh giá lại trên bộ nhãn đã làm sạch.

Chi tiết theo từng đối tượng nằm trong [`ket-qua/decision.md`](../../ket-qua/decision.md). *(Ghi chú quy trình theo `RULES.md`: Mọi số liệu tổng hợp đều được nhóm tự tái lập và đối chiếu trực tiếp bằng `evalkit` trên máy cục bộ.)*
