# Báo cáo Day 14 — Hà Thanh Tùng — 2A202603036

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `036`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ `0.1` lên `0.4`, giữ `min_points=0`.
- Vì sao: Trên tập A, tôi thấy nhiều hộp dự đoán ở cây, bụi và vỉa hè. Số đo cấu hình gốc có 53 hộp thừa, 9 vật thể bị sót và 3 hộp cần sửa. Tôi dự đoán tăng ngưỡng tin cậy sẽ loại bớt hộp nhiễu và giảm công xóa. Tuy nhiên, ngưỡng cao cũng có thể loại hộp của vật thể thật, nên chưa thể khẳng định chi phí sẽ giảm trước khi chạy sweep.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 53 | 9 | 3 | 26.4 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_036/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_036/frames_B.txt --config d14_036/best_config.json --gt d14_036/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

