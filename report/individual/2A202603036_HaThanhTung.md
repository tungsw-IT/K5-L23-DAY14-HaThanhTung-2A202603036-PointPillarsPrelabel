# Báo cáo Day 14 — Hà Thanh Tùng — 2A202603036

- Mã học viên dùng với `--student`: `036`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ `0.1` lên `0.4`, giữ `min_points=0`.
- Vì sao: Trên tập A, tôi thấy nhiều hộp dự đoán ở cây, bụi và vỉa hè. Số đo cấu hình gốc có 53 hộp thừa, 9 vật thể bị sót và 3 hộp cần sửa. Tôi dự đoán tăng ngưỡng tin cậy sẽ loại bớt hộp nhiễu và giảm công xóa. Tuy nhiên, ngưỡng cao cũng có thể loại hộp của vật thể thật, nên chưa thể khẳng định chi phí sẽ giảm trước khi chạy sweep.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 53 | 9 | 3 | 26.4 |
| `best_config.json` | 7 | 13 | 2 | 16.1 |

- Tham số đã đổi trong `best_config.json`:  tăng `score_thr` từ 0.1 lên 0.5, giữ `min_points=0`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - s01f50: chọn score_thr=0.5, min_points=0 → chi phí 8.6; tốt nhất có thể 8.3.
  - s02f39: chọn score_thr=0.4, min_points=10 → chi phí 5.0; tốt nhất có thể 2.9.
  - s04f19: chọn score_thr=0.5, min_points=0 → chi phí 4.6; tốt nhất có thể 4.6.
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình chưa ổn định hoàn toàn giữa các frame. Leave-one-out cho thấy s01f50 chỉ chênh 0.3 và s04f19 đạt mức tốt nhất có thể, nhưng s02f39 chênh 2.1. Tôi vẫn chọn score_thr=0.5, min_points=0 vì có chi phí tổng thấp nhất trong các cấu hình đã thử: 16.1 so với 26.4 của cấu hình gốc, giảm khoảng 39%. Tuy nhiên, số vật thể bị sót tăng từ 9 lên 13 nên vẫn cần rà và bổ sung nhãn khi sửa tay.

## 3. Trước/sau (bước 8)

![So sánh trước và sau trên s04f19](../../d14_036/compare/s04f19.jpg)

- `scripts/pp_compare.py` báo giảm khoảng 39% công sửa trên tập A: tổng chi phí từ 26.4 xuống 16.1. Riêng s04f19 trong ảnh giữ nguyên chi phí 4.6.
- Dự đoán ở mục 1 đúng về xu hướng: tăng score_thr giúp giảm công sửa, nhưng ngưỡng dự đoán 0.4 chưa phải tốt nhất. Với score_thr=0.4, min_points=0, chi phí giảm từ 26.4 xuống 18.2. Cấu hình tốt nhất là score_thr=0.5, min_points=0: số hộp cần xóa giảm từ 53 xuống 7, cần thêm tăng từ 9 lên 13, cần sửa giảm từ 3 xuống 2. Tổng chi phí còn 16.1, giảm khoảng 39%; lợi ích từ giảm hộp thừa lớn hơn phần chi phí tăng do bỏ sót vật thể.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_036/frames_B.txt --config d14_036/best_config.json --gt d14_036/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 24 | 3 | 38.1 |

- Loại box tốn công sửa nhất ở tập B: các vật thể bị model bỏ sót, cần vẽ cuboid mới. Có 24 hộp cần thêm, đóng góp 24.0 vào tổng chi phí 38.1, cao hơn phần xóa hộp thừa (12.6) và chỉnh hộp sai (1.5).

## 5. Giới hạn

- Tập A chỉ có 3 frame nên cấu hình được chọn có thể chưa phù hợp với mọi cảnh. Leave-one-out cho thấy kết quả còn khác nhau giữa các frame, đặc biệt ở s02f39.
- Model được huấn luyện trên KITTI với Car, Cyclist và Pedestrian, không học trực tiếp Truck/Bus. Việc đổi lớp xe lớn dựa vào kích thước nên vẫn cần kiểm tra thủ công.
- Chi phí 0.3 × xóa + 1.0 × thêm + 0.5 × sửa là số đo quy ước, không phải thời gian thao tác thực tế. Mức giảm 39% trên tập A không có nghĩa tiết kiệm 39% thời gian sửa nhãn.


## 6. Bonus — Đo thao tác sửa nhãn tập B

### Công cụ và phạm vi

- Công cụ: Tampermonkey với `cvat-telemetry-addon.user.js`.
- Job ID: 33.
- Bắt đầu bật script tại frame chỉ số 4 trên CVAT (đếm từ 0), tiếp tục đến frame 11, tương ứng 8 frame từ `s03f34` đến `s05f46`. Không có log cho frame 0–3.
- File log: [JSON telemetry](../../d14_036/d14-telemetry-job33-1795715126060.json).
- Bảng metric: [telemetry.csv](../../d14_036/telemetry.csv).

### Kết quả telemetry

| Chỉ số | Kết quả |
|---|---:|
| Click trên canvas | 1064 |
| Sự kiện phím được ghi | 100 |
| Trung vị khoảng thời gian giữa các click | 2313 ms |
| Khoảng cách trung bình giữa các click | 269 px |
| Tỷ lệ sự kiện bàn phím | 0.09 |
| Khoảng thời gian từ sự kiện đầu đến cuối | 4148 giây — 69 phút 8 giây |

Các phím được ghi nhiều nhất:

| Phím | Số lần |
|---|---:|
| Delete | 29 |
| Ctrl+F12 | 21 |
| f | 17 |
| Ctrl+s | 12 |
| Ctrl+v | 6 |

Delete là phím được ghi nhiều nhất, nhưng số lần nhấn không đồng nghĩa với số hộp xóa thành công. Các sự kiện Ctrl+F12 có thể liên quan đến kiểm tra công cụ; không coi toàn bộ sự kiện phím là thao tác chỉnh nhãn.

### Đối chiếu với số đo công sửa

Cộng kết quả `scripts/pp_prelabel.py --gt` của đúng 8 frame có chỉ số 4–11:

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s03f34 | 5 | 4 | 0 | 5.5 |
| s03f53 | 3 | 3 | 0 | 3.9 |
| s04f09 | 2 | 2 | 0 | 2.6 |
| s04f29 | 1 | 2 | 0 | 2.3 |
| s04f45 | 1 | 1 | 0 | 1.3 |
| s05f02 | 9 | 1 | 1 | 4.2 |
| s05f22 | 6 | 5 | 0 | 6.8 |
| s05f46 | 5 | 2 | 1 | 4.0 |
| **Tổng** | **32** | **20** | **2** | **30.6** |

Áp dụng công thức chi phí của lab:

| Thao tác | Số hộp | Trọng số | Chi phí |
|---|---:|---:|---:|
| Xóa | 32 | 0.3 | 9.6 |
| Thêm | 20 | 1.0 | 20.0 |
| Sửa | 2 | 0.5 | 1.0 |
| **Tổng** | **54** | | **30.6** |

Thêm hộp đóng góp chi phí quy ước lớn nhất: 20.0/30.6, khoảng 65.4%. Tỷ lệ này được tính từ trọng số lab, không chứng minh thao tác thêm chiếm 65.4% thời gian thực tế.

### Đánh giá trọng số và giới hạn

Log ghi nhận 1064 click và 100 sự kiện phím, nhưng chưa gắn từng sự kiện với thao tác xóa, thêm hoặc sửa. Vì vậy, dữ liệu hiện tại chưa đủ để tính click/box hoặc giây/box riêng cho từng loại thao tác, xác nhận trọng số `0.3/1.0/0.5`, hay đề xuất bộ trọng số thay thế có căn cứ.

Các giới hạn:

- Log không bao gồm frame 0–3 và chưa được tách thành từng phiên theo frame.
- Nếu frame chỉ số 4 đã được sửa một phần trước khi bật script, log cũng không bao phủ toàn bộ thao tác trên frame đó.
- Tổng 54 là số thao tác hộp theo phép ghép dự đoán với nhãn tham chiếu, không phải số lần thao tác thực tế; một hộp có thể được chỉnh nhiều lần.
- Khoảng thời gian 4148 giây có thể bao gồm nghỉ, quan sát và kiểm tra công cụ, không phải thời gian chỉnh nhãn thuần.
- Khoảng cách click đo bằng pixel màn hình, phụ thuộc bố cục giao diện và góc nhìn.
- Dữ liệu chỉ phản ánh một người thực hiện trên một phần tập B, nên chỉ là bằng chứng sơ bộ, không dùng để suy rộng mức tiết kiệm thời gian.