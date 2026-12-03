# Báo cáo Day 19 · Active learning

Đã chốt bộ test, đo baseline COCO và hoàn thành vòng 0. Các mục `N/A` ghi rõ dữ liệu còn thiếu.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO).
- **Số ảnh test và số box theo từng lớp** 30 ảnh, 83 box `car`, 9 box `truck`, 13 box `pedestrian`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Danh sách được tạo bằng `al.py init --seed 42` để lấy ảnh từ nhiều đoạn ghi.
- **Quy ước bổ sung khi gán nhãn** N/A (chưa có ghi chú quy ước bổ sung).

## 2. Kết quả từng phase

Bảng dưới đây được lấy từ `results/summary.md`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.677 | 0.827 | 0.771 | 0.798 | 0.885 | 0.387 | 0.759 |
| round0 | 20 | 0.741 | 0.874 | 0.790 | 0.830 | 0.916 | 0.558 | 0.748 |

Baseline và vòng 0 dùng cùng bộ test và weight khởi tạo. Vòng 0 train trên GPU với 20 ảnh, gồm 38 box `car`, 5 box `truck` và 6 box `pedestrian`.

## 3. Từng vòng active learning

Vòng 0 đã sinh danh sách ảnh và nhãn gợi ý cho vòng 1.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 0/15 | N/A (chưa nhập nhãn đã duyệt) | N/A (chờ đối chiếu ảnh đã duyệt) |
| round2 | N/A (vòng 1 chưa sinh danh sách) | N/A (chưa có thống kê chỉnh sửa) | N/A (chưa có điểm bất định) |

## 4. Phân tích

- **So sánh model sau train với baseline COCO** mAP50 tăng từ 0,677 lên 0,741 ở vòng 0. Precision tăng từ 0,827 lên 0,874 và recall tăng từ 0,771 lên 0,790.
- **Kết quả theo lớp** AP50 của `car` tăng từ 0,885 lên 0,916. `truck` tăng nhiều nhất, từ 0,387 lên 0,558. `pedestrian` giảm từ 0,759 xuống 0,748.
- **Lỗi theo ID ảnh ở baseline** Trong `d19_024.jpg`, một box `pedestrian` ở sát mép trái có kích thước 11 × 23 px và không giao với dự đoán nào có độ tin cậy từ 0,25. Trong `d19_184.jpg`, baseline dự đoán `truck` với độ tin cậy 0,768 tại vị trí được gán `car`, với IoU khoảng 0,95. Đây là hai ảnh để đối chiếu khi viết giả thuyết về nguyên nhân lỗi.
- **Lỗi theo ID ảnh ở vòng 0** Trong `d19_042.jpg`, một box `pedestrian` cao 32 px không giao với dự đoán nào có độ tin cậy từ 0,25. Trong `d19_184.jpg`, một box dự đoán `truck` có độ tin cậy 0,277 và IoU khoảng 0,91 với nhãn `car`.
- **So sánh ảnh được chọn** Vòng 0 dùng 20 ảnh lấy từ nhiều đoạn ghi theo seed 42. Vòng 1 dùng 15 ảnh do model chọn theo độ bất định. Nhận xét về nội dung cụ thể của ảnh đang chờ bước soát nhãn.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi. Số liệu phản ánh các tình huống xuất hiện trong ba đoạn này. Với 9 box `truck`, một vài dự đoán sai có thể ảnh hưởng đáng kể đến kết quả của lớp.
- Đã hoàn thành vòng 0. Bước kế tiếp là soát và duyệt các nhãn gợi ý vòng 1, rồi huấn luyện lại trên toàn bộ ảnh đã gán đến vòng đó.
