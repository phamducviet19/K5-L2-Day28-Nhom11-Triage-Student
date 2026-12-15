# Tái lập số liệu — Nhóm 11

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0% | 5683 / 6816 | Khớp hoàn toàn với giao thức mặc định (`BEV IoU >= 0.3`) |
| Recall | v2 | 79,8% | 79,8% | 0,0% | 5438 / 6816 | Khớp hoàn toàn với giao thức mặc định (`BEV IoU >= 0.3`) |
| Precision | v1 | 96,8% | 96,8% | 0,0% | 5683 / 5869 | Khớp hoàn toàn với giao thức mặc định (`BEV IoU >= 0.3`) |
| Precision | v2 | 95,9% | 95,9% | 0,0% | 5438 / 5673 | Khớp hoàn toàn với giao thức mặc định (`BEV IoU >= 0.3`) |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện | Đếm số lần đổi ID trên cùng track GT đã khớp |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện | Đếm số lần đổi ID trên cùng track GT đã khớp |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện | Đếm số lần track GT bị đứt quãng rồi khớp lại |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện | Đếm số lần track GT bị đứt quãng rồi khớp lại |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU >= 0.3 (mặc định của `evalkit`).
- Cách khớp: Khớp 1-1 theo BEV IoU trên từng frame.
- Có xét class không: Không lọc theo class khi khớp mặc định (lệch class được tách thành loại lỗi `cls` riêng khi phân tích episode).
- Cách gộp sequence: Cộng dồn `GT`, `Pred`, `TP`, `IDSW`, `Frag` trên cả 5 sequence (`6816` hộp nhãn), sau đó tính `Recall = TP / GT` và `Precision = TP / Pred`.
- Nếu có số không khớp công bố: Không có chênh lệch — toàn bộ số liệu nhóm đo khớp 100% với số đội mô hình công bố.
- Kiểm độ nhạy ngưỡng IoU (`--iou 0.5`): Recall gộp v1 = `82,1% (5598/6816)`, v2 = `78,6% (5359/6816)` (giảm `3,5` đpt); Precision v1 = `95,4% (5598/5869)`, v2 = `94,5% (5359/5673)`; IDSW v1 = `48`, v2 = `92` (tăng `44`). Kết luận v2 suy giảm so với v1 không nhạy với ngưỡng IoU.
- Kiểm cách đếm IDSW liên tiếp (`--consecutive-idsw`, `IoU >= 0.3`): IDSW v1 = `27`, v2 = `51` (tăng `24`, `+88,9%`). Gần một nửa số IDSW ở cả hai bản xảy ra qua khoảng gián đoạn, nhưng ngay cả trên các frame liên tiếp v2 vẫn đổi ID gần gấp đôi v1.
