# Báo cáo Day 14 — Hoàng Kim Chi — 2A202603172

- Mã học viên dùng với `--student`: `2A202603172`.
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`.
- Tập A: `s03f52`, `s04f58`, `s05f24`.

## 1. Dự đoán trước sweep (bước 5b)

Tôi dự đoán tăng `score_thr` từ mức gốc `0.1` sẽ giúp giảm công sửa nhiều hơn việc chỉ tăng `min_points`. Trên ảnh tập A, tôi thấy nhiều cuboid dự đoán thừa nằm trên cây, bụi cây, hàng rào và dãy xe đạp đỗ. Một số hộp nền vẫn chứa khá nhiều điểm LiDAR, nên điều kiện số điểm tối thiểu chưa chắc loại được chúng. Tăng ngưỡng tin cậy có thể loại bớt các dự đoán này.

Tôi dự kiến một ngưỡng vừa phải, chẳng hạn `score_thr=0.3` hoặc `0.4`, sẽ đáng thử hơn việc giữ toàn bộ dự đoán ở mức `0.1`. Tuy nhiên, tôi chưa kết luận cấu hình nào tốt nhất: ngưỡng cao cũng có thể làm mất người đi bộ, người đi xe hai bánh hoặc vật ở xa. Theo công thức của lab, bỏ sót một vật cần thêm lại tốn `1.0`, trong khi xóa một hộp thừa chỉ tốn `0.3`. Vì vậy, giảm số hộp dự đoán chưa đủ để chứng minh giảm công sửa.

Tôi sẽ kiểm tra giả thuyết bằng lưới 15 cấu hình gồm `score_thr=0.1,0.2,0.3,0.4,0.5` và `min_points=0,5,10`, đồng thời giữ cấu hình gốc trong lưới để đối chiếu. Phần dự đoán này được lưu trước khi chạy sweep.

## 2. Tập A: sửa tay và tune

Tôi kiểm nhãn trong phạm vi 50 m, đối chiếu ảnh camera với point cloud, loại các hộp bao nền hoặc xe ghi dữ liệu, bổ sung xe buýt và kiểm tra các hộp xe hai bánh. Tôi sử dụng script hỗ trợ rà soát hình chiếu và đồng bộ cuboid với CVAT, sau đó kiểm lại nhãn trước khi chọn làm tham chiếu. Tập A có lần lượt 17, 15 và 23 hộp trên ba frame.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 49 | 6 | 1 | 21.2 |
| `best_config.json` | 42 | 6 | 1 | 19.1 |

Tôi chọn cấu hình có chi phí thấp nhất trong 15 tổ hợp: `score_thr=0.2`, `min_points=10`. So với cấu hình gốc, ngưỡng tin cậy tăng từ `0.1` lên `0.2`, số điểm tối thiểu tăng từ `0` lên `10`; các tham số khác giữ nguyên.

| Frame A | Chi phí gốc | Chi phí cấu hình chọn |
|---|---:|---:|
| `s03f52` | 10.6 | 10.3 |
| `s04f58` | 2.1 | 0.9 |
| `s05f24` | 8.5 | 7.9 |
| Tổng | 21.2 | 19.1 |

Kết quả leave-one-out do script in:

```text
s03f52: cấu hình chọn {'score_thr': '0.2', 'min_points': '10'} → 10.3 (tốt nhất có thể 9.7)
s04f58: cấu hình chọn {'score_thr': '0.2', 'min_points': '10'} → 0.9 (tốt nhất có thể 0.9)
s05f24: cấu hình chọn {'score_thr': '0.2', 'min_points': '10'} → 7.9 (tốt nhất có thể 7.9)
```

Cả ba lượt đều chọn cùng một tổ hợp khi chỉ dùng hai frame còn lại. Đây là dấu hiệu ổn định trong tập A nhỏ này. Tuy nhiên, trên `s03f52`, chi phí 10.3 vẫn cao hơn mức tốt nhất riêng frame là 9.7. Tôi giữ cấu hình tối ưu tổng để dùng cho B, thay vì chọn tham số riêng cho từng frame hoặc điều chỉnh theo B.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên s03f52](../../d14_2A202603172/compare/s03f52.jpg)

`pp_compare.py` báo chi phí giảm từ 21.2 xuống 19.1, tương đương khoảng 9.9%; terminal làm tròn thành 10%. Số hộp phải xóa giảm từ 49 xuống 42, còn số hộp phải thêm và sửa giữ ở mức 6 và 1. Mức giảm 2.1 đơn vị chi phí đến từ việc bớt 7 hộp thừa: `7 × 0.3 = 2.1`.

Dự đoán ban đầu của tôi đúng một phần về việc tăng nhẹ `score_thr` có ích, nhưng chưa đúng về mức `0.3–0.4` và việc ngưỡng tin cậy sẽ giúp nhiều hơn lọc số điểm. Khi chỉ thay một tham số, `score_thr=0.2, min_points=0` và `score_thr=0.1, min_points=10` cùng cho chi phí 20.0; phối hợp hai điều kiện mới đạt 19.1.

Với `score_thr=0.3, min_points=10`, số xóa giảm còn 35 nhưng số thêm tăng lên 11, làm tổng chi phí tăng thành 22.0. Ở mức `score_thr=0.4`, số xóa chỉ còn 18 nhưng số thêm tăng lên 18 và chi phí đạt 23.9. Điều này cho thấy lọc mạnh có thể bỏ mất vật thật; ít hộp dự đoán hơn không đồng nghĩa ít công sửa hơn.

Các màu trong ảnh compare biểu thị thao tác cần làm: xanh lá giữ nguyên, vàng cần sửa, đỏ cần xóa và xanh dương cần thêm. Vòng 50 m là phạm vi tính chi phí.

## 4. Tập B

Chưa hoàn thành 12 frame tập B. Tôi sẽ dùng cấu hình được chọn trên A để tạo pre-label B, kiểm và sửa từng frame trên CVAT, Save rồi xuất `ref_B.json` trước khi đo công sửa.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| Chưa đo | Chưa đo | Chưa đo | Chưa đo |

## 5. Giới hạn

- Chỉ có 3 frame để tune, nên cấu hình có thể phù hợp với các cảnh A nhưng kém ổn định trên cảnh khác. Tôi dùng leave-one-out để xem dấu hiệu này, không coi kết quả trên A là bảo đảm cho B.
- Mô hình học trên KITTI, khác miền dữ liệu VF. Truck và Bus không phải các lớp được mô hình KITTI nhận biết trực tiếp; các luật đổi lớp theo kích thước vẫn cần được kiểm tra bằng người.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là thước đo quy ước của bài lab, không phải thời gian thao tác thực tế và không được diễn giải thành số giờ tiết kiệm.
- Hình chiếu camera có thể chồng một hộp xa lên vật ở gần. Tôi cần đối chiếu độ sâu và cụm điểm LiDAR; số điểm trong hộp cao cũng không chứng minh đó là xe hoặc người.
