# Báo cáo Day 14 — Trương Thành Đức — 2A202603034


- Mã học viên dùng với `--student`: 034
- `seed_tag` trong `frames_A.txt`: AC-_MUFc

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tham số giảm công sửa nhiều nhất là score_thr = 0.3
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Hiện tại trong file pred_A.json đang để score_thr = 0.1 nên có hiện tượng đánh nhiều box thừa nhiều và bỏ sót cũng nhiều, nên phải tăng điểm score_thr lên để tránh gán nhiễu đối tượng

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 34 | 6 | 5 | 18.7|
| `best_config.json` | 6 | 8 | 5 | 12.3 |

- Tham số đã đổi trong `best_config.json`: score_thr: 0.1 -> 0.5
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
Tham số đã đổi: score_thr: 0.1 -> 0.5

frame     chi phí gốc   của bạn
s01f17            7.4       4.2
s02f20            6.5       3.6
s04f20            4.8       4.5
TỔNG             18.7      12.3

Cấu hình của bạn giảm 34% công sửa so với cấu hình gốc trên 3 frame.
Ảnh so sánh: d14_034\compare/
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: 
+   Cấu hình tương đối ổn định và đều tốt hơn cấu hình gốc ở mọi frame
+   Tôi sẽ chọn cấu hình theo best_config.json vì nó giảm chi phí đáng kể (~34%), tăng score_thr: 0.1 → 0.5 mặc dù làm tăng 2 box bị sót nhưng loại bỏ được 28 box thừa, điều này rất đáng để đánh đổi
## 3. Trước/sau (bước 8)
![compare](../../d14_034/compare/s01f17.jpg)

- `scripts/pp_compare.py` báo giảm 34% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: 
+ Dự đoán mục 1 của tôi gần đúng do tôi dự đoán tăng score_thr = 0.3 thì chi phí giảm , các box đoán đúng nhiều hơn và bỏ các box thừa đi khá tốt nhưng lại không hiệu quả so với việc tăng score_thr = 0.5 của chương trình

| score_thr | min_points | cost | delete | add | edit | s01f17 | s02f20 | s04f20 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.5 | 0 | 12.3 | 6 | 8 | 5 | 4.2 | 3.6 | 4.5 |
| 0.3 | 10 | 15.5 | 20 | 7 | 5 | 6.0 | 4.7 | 4.8 |

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_034/frames_B.txt --config d14_034/best_config.json --gt d14_034/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 37 | 16 | 10 | 32.1 |

- Loại box tốn công sửa nhất ở tập B: Box bị sót phải thêm mới tốn công nhất (chiếm gần một nửa tổng chi phí), tập trung chủ yếu ở Truck/Bus (model KITTI không có 2 lớp này nên bỏ sót hoàn toàn, phải vẽ tay) và Cyclist (vừa dễ bị bỏ sót vừa phát sinh nhiều box thừa); ngoài ra Car cũng tốn công do số lượng xe nhiều nên phát sinh nhiều thao tác xóa box nhiễu và chỉnh lại kích thước, vị trí.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
+ Tập tune quá nhỏ (chỉ 3 frame): Việc chọn best_config.json trên 3 frame tập A dễ bị phụ thuộc vào từng khung hình (overfit); khi kiểm tra leave-one-out, cấu hình tốt nhất vẫn dao động giữa score_thr = 0.4 và 0.5, nên không đảm bảo tối ưu cho mọi cảnh mới ở tập B.
+ Giới hạn miền dữ liệu của model KITTI: PointPillars được huấn luyện trên KITTI nên không có lớp Truck và Bus (ở tập B vẫn bỏ sót các xe cỡ lớn này, phải vẽ tay hoàn toàn), đồng thời nhận diện Cyclist và Pedestrian kém ổn định trên LiDAR VF.
+ Chi phí sửa chỉ là công thức ước lượng: Công thức 0.3·xóa + 1.0·thêm + 0.5·sửa (tính trong bán kính 50 m và chưa xét thời gian xoay lại xe bị ngược đầu 180°) là chỉ số quy ước để so sánh cấu hình, chưa phải thời gian thao tác thực tế trên CVAT nên không thể quy đổi thành số giờ công tiết kiệm.
