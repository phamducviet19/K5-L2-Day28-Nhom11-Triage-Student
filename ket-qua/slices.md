# Cắt lát — Nhóm 11

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71,2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego `<= 10 m` | 92,3% (493/534) | 91,2% (487/534) | Cao và ổn định ở cả hai bản (chênh `-1,1%`) |
| Class 5 | hộp nhãn có `cls == 5` | 84,5% (441/522) | 44,3% (231/522) | Suy giảm nghiêm trọng nhất (`-40,2%`), kéo recall gộp của v2 đi xuống |
| < 8 điểm LiDAR trong hộp | theo cột `n_points < 8` với `src=label` của `support.csv` | 8,2% (73/888) | 8,0% (71/888) | Rất thấp ở cả hai bản (`-0,2%`), phản ánh giới hạn cảm biến (SNS) |
| Gần khoảng đứt dữ liệu | trong vòng ±2 frame quanh một khoảng đứt (`T[k] is None`) | 88,5% (1127/1274) | 84,8% (1080/1274) | Giảm `-3,7%`, tương đương mức giảm gộp (`-3,6%`) |
| Khoảng cách > 30 m (tự chọn) | khoảng cách BEV từ tâm hộp nhãn tới xe ego `> 30 m` | 79,9% (3070/3842) | 78,1% (3002/3842) | Giảm nhẹ `-1,8%`, không phải nguyên nhân chính làm tụt recall v2 |

## Phân tích theo vị trí trong sequence

| Vị trí | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Đầu sequence | `frame 0–19` | 88,0% (2427/2758) | 83,8% (2310/2758) | Giảm `-4,2%` |
| Giữa sequence | `frame 20–39` | 83,2% (1808/2174) | 79,2% (1722/2174) | Giảm `-4,0%` |
| Cuối sequence | `frame 40–59` | 76,9% (1448/1884) | 74,6% (1406/1884) | Giảm `-2,2%`, nhưng mức nền thấp hơn đầu sequence ở cả hai bản |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5** suy giảm nhiều nhất: từ `84,5% (441/522)` ở v1 xuống `44,3% (231/522)` ở v2 (giảm **40,2 điểm phần trăm**). Mức giảm ở riêng Class 5 (`210` hộp TP bị mất) chiếm phần lớn tổng số hộp TP bị giảm trên toàn bộ 5 sequence (`5683 - 5438 = 245` hộp). Điều này làm thay đổi kết luận: v2 không suy giảm đều trên mọi đối tượng mà tụt mạnh ở Class 5.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát **`< 8` điểm LiDAR trong hộp** có recall rất thấp ở cả hai bản: v1 đạt `8,2% (73/888)` và v2 đạt `8,0% (71/888)` (chênh `-0,2%`). Vì cả v1 lẫn v2 đều bỏ sót hơn 91% số hộp ở lát này, nguyên nhân chính nhiều khả năng đến từ dữ liệu cảm biến thưa điểm (`SNS`) chứ không phải do lỗi riêng của mô hình v2.

## Recall có trọng số theo class (chuyển P4 đưa vào báo cáo)

- **Lý do chọn trọng số theo hộp:** Đặt trọng số dương **`w = 2`** cho **Class 4 và Class 5** (nhóm đối tượng dễ tổn thương / ưu tiên an toàn cao, đồng thời tránh việc Class 1 chiếm `4597/6816 = 67,4%` tổng số hộp che lấp suy giảm nghiêm trọng của Class 5 chỉ chiếm `522/6816 = 7,7%`) và **`w = 1`** cho **Class 1, 2, 3**. Dùng cùng bộ trọng số và cách khớp `BEV IoU >= 0.3` cho cả v1 và v2.
- **Kết quả theo từng class:**
  - Class 1 (`w=1`): v1 `82,8% (3808/4597)` | v2 `82,4% (3787/4597)`
  - Class 2 (`w=1`): v1 `91,0% (202/222)` | v2 `91,0% (202/222)`
  - Class 3 (`w=1`): v1 `80,6% (125/155)` | v2 `80,6% (125/155)`
  - Class 4 (`w=2`): v1 `83,9% (1107/1320)` | v2 `82,8% (1093/1320)`
  - Class 5 (`w=2`): v1 `84,5% (441/522)` | v2 `44,3% (231/522)`
- **Recall có trọng số theo hộp (`w=2` cho Class 4–5, `w=1` cho Class 1–3):**
  - v1: **`83,5%` (`7231 / 8658`)**
  - v2: **`78,1%` (`6762 / 8658`)** (giảm **`5,4` điểm phần trăm**, sâu hơn mức giảm `3,6` điểm phần trăm của recall thường `83,4% → 79,8%`; nếu tính trung bình cộng đều 5 class thì giảm `8,4` đpt từ `84,6% → 76,2%`).
- **IDSW (báo riêng):** v1 `49`, v2 `94` (tăng `45` sự kiện, `+91,8%`).
