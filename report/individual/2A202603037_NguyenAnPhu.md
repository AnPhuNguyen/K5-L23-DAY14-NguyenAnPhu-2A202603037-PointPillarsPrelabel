# Báo cáo Day 14 — Nguyễn An Phú — 2A202603037

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `037`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr — tăng nhẹ so với giá trị mặc định 0.1.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Kết quả tập A có 111 box dự đoán nhưng chỉ 31 box GT; ghép được 28 cặp, phải xóa 83 box nhưng chỉ thêm 3 box và sửa 4 box. Như vậy box thừa nhiều hơn box bị sót. Tăng score_thr có thể lọc bớt các box điểm thấp và giảm công xóa. Tuy nhiên, nếu tăng quá cao sẽ bỏ sót vật thể thật, làm tăng công thêm box — nên cần kiểm tra bằng sweep.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`) | 83 | 3 | 4 | 29.9 |
| `best_config.json` (`score_thr=0.5`) | 24 | 7 | 1 | 14.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5`.
- Kết quả leave-one-out:
  - Bỏ `s01f47`: chọn `score_thr=0.5`, chi phí `3.8` (tốt nhất có thể `3.8`).
  - Bỏ `s02f19`: chọn `score_thr=0.5`, chi phí `6.6` (tốt nhất có thể `6.6`).
  - Bỏ `s03f46`: chọn `score_thr=0.5`, chi phí `4.3` (tốt nhất có thể `4.3`).
- Cấu hình có vẻ ổn định trên 3 frame tune: cả ba lượt leave-one-out đều chọn `score_thr=0.5` và đạt chi phí tốt nhất trên frame bị bỏ ra. Tôi chọn cấu hình này vì tổng chi phí giảm từ `29.9` xuống `14.7`; tuy nhiên, kết quả mới chỉ kiểm chứng trên 3 frame và trong dải ngưỡng đã sweep.

## 3. Trước/sau (bước 8)

![So sánh BEV frame s01f47](../../d14_037/compare/s01f47.jpg)

![So sánh BEV frame s02f19](../../d14_037/compare/s02f19.jpg)

![So sánh BEV frame s03f46](../../d14_037/compare/s03f46.jpg)

- `scripts/pp_compare.py` báo chi phí giảm từ `29.9` xuống `14.7`, tương đương giảm `51%` công sửa trên tập A.
- Dự đoán ở mục 1 đúng về xu hướng box thừa nhiều hơn box sót. Với cấu hình mới, số box phải xóa giảm từ `83` xuống `24`, nhưng số box phải thêm tăng từ `3` lên `7`; số box phải sửa giảm từ `4` xuống `1`. Tổng chi phí vẫn giảm `15.2` điểm vì số box thừa được lọc bớt đủ nhiều để bù cho 4 box sót tăng thêm.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 55 | 11 | 4 | 29.5 |

- Loại box cần rà soát nhiều nhất ở tập B: `Car`. Prelabel có 124 box `Car`, trong khi GT có 92; nhóm `Cyclist` cũng chênh đáng kể (27 so với 10). Đây là so sánh số lượng theo lớp, không phải phân rã chính xác chi phí sửa theo lớp. GT còn có 5 `Bus` và 1 `Truck`, nhưng prelabel không xuất hai nhãn này nên cần kiểm tra và gán lại lớp phù hợp.

## 5. Giới hạn

- Chỉ tune trên 3 frame tập A và sweep một số giá trị `score_thr` giới hạn; leave-one-out trên 3 frame chưa đủ bảo đảm cấu hình `0.5` sẽ tốt trên mọi tuyến đường hoặc dữ liệu khác.
- Model PointPillars pretrained trên KITTI không có nhãn `Truck`/`Bus` trong đầu ra gốc; các xe này có thể bị dự đoán thành `Car`, nên vẫn cần người kiểm tra lớp và kích thước.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là công thức ước lượng, không đo thời gian thao tác thực tế trên CVAT; kết quả cũng chỉ tính các box trong phạm vi chấm điểm 50 m.
