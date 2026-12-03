# Báo cáo Day 19 · Active learning

Bản nộp phần đã hoàn thành gồm bộ test đã chốt, baseline COCO và model sau vòng 0. Model đã chọn ảnh cho vòng 1. Vòng 1 và vòng 2 chưa có kết quả huấn luyện.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` huấn luyện sẵn trên COCO.
- **Bộ test** 30 ảnh từ ba đoạn ghi, gồm 83 box `car`, 9 box `truck` và 13 box `pedestrian`. Nhãn test và SHA-256 được chốt tại commit `8438e07` trước khi đo baseline.
- **Dữ liệu vòng 0** 20 ảnh từ bảy đoạn ghi, gồm 38 box `car`, 5 box `truck` và 6 box `pedestrian`. Danh sách được tạo bằng seed 42 để phân bố ảnh giữa nhiều đoạn ghi. Các ảnh cùng đoạn cách nhau ít nhất ba giây.
- **Quy ước bổ sung khi gán nhãn** N/A (chưa có ghi chú quy ước bổ sung ngoài hướng dẫn của đề).

## 2. Kết quả từng phase

Baseline và vòng 0 được đo trên cùng 30 ảnh test. Vòng 0 khởi tạo từ weight COCO, train 50 epoch trên ảnh đầu vào 640 px, với `freeze=23`. Bảng lấy từ `results/summary.md`. AP50 được tính riêng theo lớp tại ngưỡng IoU 0,50 và mAP50 là trung bình AP50 của ba lớp.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.677 | 0.827 | 0.771 | 0.798 | 0.885 | 0.387 | 0.759 |
| round0 | 20 | 0.741 | 0.874 | 0.790 | 0.830 | 0.916 | 0.558 | 0.748 |

Checkpoint trong `models/final.pt` lấy từ vòng 0, vòng cuối đã huấn luyện và đánh giá.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 0/15 | N/A (chưa có nhãn đã duyệt để đối chiếu với 69 box gợi ý) | `d19_188.jpg`, điểm bất định 0,9447. Một số xe nhỏ hoặc sát mép phải nên hình dạng xe chỉ hiện rõ một phần. |
| round2 | N/A (vòng 1 chưa sinh danh sách) | N/A (chưa có nhãn gợi ý để soát) | N/A (chưa có điểm bất định) |

## 4. Phân tích

- **So với baseline COCO** mAP50 tăng từ 0,677 lên 0,741, tương đương khoảng 6,4 điểm phần trăm. Precision tăng từ 0,827 lên 0,874, recall tăng từ 0,771 lên 0,790 và F1 tăng từ 0,798 lên 0,830.
- **Kết quả theo lớp** `truck` cải thiện nhiều nhất về AP50, từ 0,387 lên 0,558, đồng thời số box nhận nhầm giảm từ 9 xuống 3 ở ngưỡng tin cậy 0,25. AP50 của `car` tăng từ 0,885 lên 0,916. AP50 của `pedestrian` giảm từ 0,759 xuống 0,748. Sáu box người đi bộ ở vòng 0 có thể chưa đủ để đại diện cho các trường hợp ở xa hoặc trong vùng tối.
- **Bỏ sót ở `d19_042.jpg`** Vòng 0 bỏ sót một `pedestrian` có box 11 × 32 px ở vùng tối bên phải. Kích thước nhỏ và độ tương phản thấp là hai nguyên nhân có thể giải thích lỗi này.
- **Nhận nhầm ở `d19_184.jpg`** Vòng 0 dự đoán `truck` với độ tin cậy 0,277, trong khi nhãn test là `car`. IoU khoảng 0,91 cho thấy box nằm đúng vị trí xe. Nhìn từ phía sau, thùng xe pickup dễ khiến model nhầm lớp. Theo quy ước của bài, pickup thông thường thuộc `car`.
- **Ảnh do model chọn** Danh sách vòng 0 trải trên bảy đoạn ghi. Vòng 1 có ảnh từ bốn đoạn, trong đó đoạn R07 chiếm 6/15 ảnh. Danh sách vòng 1 ưu tiên những ảnh có dự đoán bất định cao, như `d19_188.jpg` với các xe nhỏ và xe sát mép ảnh.

## 5. Giới hạn

- Bộ test chỉ gồm 30 ảnh từ ba đoạn ghi. Kết quả mô tả các tình huống trong những đoạn này. Lớp `truck` chỉ có chín box test nên vài trường hợp nhận đúng hoặc sai cũng có thể ảnh hưởng đáng kể đến chỉ số theo lớp.
- Tiến độ dừng sau vòng 0 vì 15 ảnh vòng 1 chưa được soát và duyệt. Nếu có thêm hai giờ, phần ưu tiên là rà đủ 15 ảnh, chú ý người đi bộ nhỏ và xe dễ nhầm lớp. Sau đó chạy vòng 1 và vòng 2 với cùng weight khởi tạo, cấu hình và bộ test để xem thay đổi theo từng lớp.
