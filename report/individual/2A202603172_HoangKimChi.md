# Báo cáo Day 14 — Hoàng Kim Chi — 2A202603172

- Mã học viên dùng với `--student`: `2A202603172`.
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`.
- Tập A: `s03f52`, `s04f58`, `s05f24`.

## 1. Dự đoán trước sweep (bước 5b)

Tôi dự đoán tăng `score_thr` từ mức gốc `0.1` sẽ giúp giảm công sửa nhiều hơn việc chỉ tăng `min_points`. Trên ảnh tập A, tôi thấy nhiều cuboid dự đoán thừa nằm trên cây, bụi cây, hàng rào và dãy xe đạp đỗ. Một số hộp nền vẫn chứa khá nhiều điểm LiDAR, nên điều kiện số điểm tối thiểu chưa chắc loại được chúng. Tăng ngưỡng tin cậy có thể loại bớt các dự đoán này.

Tôi dự kiến một ngưỡng vừa phải, chẳng hạn `score_thr=0.3` hoặc `0.4`, sẽ đáng thử hơn việc giữ toàn bộ dự đoán ở mức `0.1`. Tuy nhiên, tôi chưa kết luận cấu hình nào tốt nhất: ngưỡng cao cũng có thể làm mất người đi bộ, người đi xe hai bánh hoặc vật ở xa. Theo công thức của lab, bỏ sót một vật cần thêm lại tốn `1.0`, trong khi xóa một hộp thừa chỉ tốn `0.3`. Vì vậy, giảm số hộp dự đoán chưa đủ để chứng minh giảm công sửa.

Tôi sẽ kiểm tra giả thuyết bằng lưới 15 cấu hình gồm `score_thr=0.1,0.2,0.3,0.4,0.5` và `min_points=0,5,10`, đồng thời giữ cấu hình gốc trong lưới để đối chiếu. Phần dự đoán này được lưu trước khi chạy sweep.

## 2. Tập A: sửa tay và tune

Tôi kiểm nhãn trong phạm vi 50 m, đối chiếu ảnh camera với point cloud, loại các hộp bao nền hoặc xe ghi dữ liệu, bổ sung xe buýt và kiểm tra các hộp xe hai bánh. Tôi sử dụng công cụ hỗ trợ rà soát ảnh chiếu và cập nhật cuboid, sau đó kiểm lại bản v2 trước khi chọn làm nhãn tham chiếu. Tập A đã chấp nhận có lần lượt 17, 15 và 23 hộp trên ba frame.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 49 | 6 | 1 | 21.2 |
| `best_config.json` | Chưa chạy sweep | Chưa chạy sweep | Chưa chạy sweep | Chưa chạy sweep |

- Tham số đã đổi: sẽ ghi từ kết quả sweep.
- Kết quả leave-one-out: sẽ bổ sung nguyên văn từ terminal.
- Lý do lựa chọn và độ ổn định: sẽ đánh giá sau khi có số liệu.

## 3. Trước/sau (bước 8)

Chưa chạy so sánh. Tôi sẽ chèn ảnh từ `d14_2A202603172/compare/`, ghi chi phí trước/sau và đối chiếu với dự đoán ở mục 1 bằng số hộp xóa, thêm và sửa.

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
