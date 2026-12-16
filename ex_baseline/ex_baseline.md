# Thực nghiệm cá nhân — YOLOv8s-baseline

Tài liệu này mô tả công việc tôi trực tiếp thực hiện trong quá trình huấn luyện và đánh giá mô hình YOLOv8s-baseline. Dataset được mô tả là dữ liệu đầu vào đã nhận từ nhóm thu thập dữ liệu, không phải dataset do tôi thu thập.

## 1. Giới thiệu và mục tiêu

- Phát hiện người đội mũ bảo hiểm (`helmet`) và người không đội mũ bảo hiểm (`no helmet`) trong ảnh.
- Sử dụng YOLOv8s với pretrained weights.
- Thực hiện phương pháp baseline, không thay đổi kiến trúc hoặc bổ sung mô hình cải tiến.
- Thực hiện training và evaluation trên Google Colab.
- Lưu trọng số `best.pt` để phục vụ bàn giao.

Notebook thực nghiệm: [YOLOv8s_baseline.ipynb](YOLOv8s_baseline.ipynb).

## 2. Định nghĩa bài toán

Đây là bài toán object detection hai lớp:

| Class ID | Tên lớp |
|---:|---|
| 0 | `helmet` |
| 1 | `no helmet` |

Mỗi ảnh đầu vào được dự đoán bounding box, class ID và confidence score. Kích thước inference: 640×640.

## 3. Dataset nhận bàn giao và kiểm tra ban đầu

Dataset đầu vào là [helmet_dataset_clean.zip](helmet_dataset_clean.zip), do nhóm thu thập dữ liệu cung cấp dưới dạng đã có cấu trúc YOLO.

Các hạng mục kiểm tra có bằng chứng trong notebook:

- Tìm và đọc `data.yaml`.
- Xác định đường dẫn train, validation và test.
- Kiểm tra danh sách tên lớp.
- Kiểm tra số lớp và class ID.
- Kiểm tra ảnh thiếu nhãn.
- Kiểm tra dòng nhãn không hợp lệ.
- Kiểm tra test split để đánh giá độc lập.

Thông tin nguồn gốc, thời điểm thu thập và quy trình thu thập dataset không thuộc phần tài liệu cá nhân này: `[NEED DATA]`.

## 4. Cấu trúc và kiểm tra dataset

Cấu trúc được xác minh trong ZIP:

```text
helmet_dataset_clean/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

| Split | Số ảnh | Ảnh thiếu nhãn | Dòng nhãn sai | Bounding box hợp lệ |
|---|---:|---:|---:|---:|
| Train | 566 | 0 | 0 | 633 |
| Validation | 117 | 0 | 0 | 136 |
| Test | 117 | 0 | 0 | 130 |

Bảng kết quả: [dataset_audit.csv](results/tables/dataset_audit.csv). Cấu hình dataset đã chuẩn hóa: [data_resolved.yaml](results/configs/data_resolved.yaml).

## 5. Chuẩn bị dữ liệu

- Giải nén ZIP trong Google Colab.
- Chuẩn hóa đường dẫn train, validation và test.
- Chuyển `names` sang dạng dictionary `class_id -> class_name`.
- Kiểm tra class ID có trong danh sách lớp.
- Kiểm tra bounding box theo hệ tọa độ YOLO và khoảng giá trị `[0,1]`.
- Kiểm tra tập test tồn tại trước khi chạy evaluation.

Không có bằng chứng dataset bị thay đổi nhãn hoặc được tạo lại sau khi bàn giao; phần kiểm tra này chỉ xác nhận tính tương thích với YOLOv8.

## 6. Tổ chức train, validation và test

| Split | Số ảnh | Vai trò |
|---|---:|---|
| Train | 566 | Cập nhật tham số mô hình |
| Validation | 117 | Theo dõi training và chọn mô hình |
| Test | 117 | Đánh giá cuối cùng độc lập |

Đường dẫn đã được lưu trong [data_resolved.yaml](results/configs/data_resolved.yaml).

## 7. Lựa chọn mô hình baseline

- Mô hình: YOLOv8s.
- File trọng số khởi tạo: `yolov8s.pt`.
- Trạng thái pretrained: `true`.
- Phương pháp: baseline.
- Không thay đổi kiến trúc.
- Không thử mô hình cải tiến hoặc cấu hình cải tiến.

## 8. Môi trường training trên Google Colab

Thông tin được ghi trong [environment.json](results/metadata/environment.json):

| Thành phần | Phiên bản hoặc thông tin |
|---|---|
| Platform | Linux-6.6.159+x86_64 |
| Python | 3.13.18 |
| Ultralytics | 8.4.239 |
| PyTorch | 2.14.1+cu130 |
| CUDA | 13.0 |
| GPU | Tesla T4 |
| NumPy | 2.4.6 |
| Pandas | 3.1.2 |
| OpenCV | 4.14.0 |

Notebook cài đặt Ultralytics và các thư viện cần thiết bằng `pip` trong Colab. Không sử dụng cấu hình môi trường local trong phần thực nghiệm này.

## 9. Cấu hình và hyperparameter

| Tham số | Giá trị |
|---|---|
| Mô hình | `yolov8s.pt` |
| Epoch | 50 |
| Ảnh đầu vào | 640 |
| Batch size | 16 |
| Patience | 20 |
| Optimizer | `auto` |
| Seed | 42 |
| Learning rate ban đầu | 0.01 |
| Weight decay | 0.0005 |
| Cosine LR | `true` |
| Close mosaic | 10 |
| AMP | `true` |
| Device | GPU 0 |

Cấu hình tóm tắt: [training_config.json](results/configs/training_config.json). Cấu hình Ultralytics đầy đủ: [ultralytics_args.yaml](results/configs/ultralytics_args.yaml).

## 10. Quy trình training

1. Tạo cấu trúc thư mục trong Colab.
2. Cài đặt thư viện và ghi nhận môi trường.
3. Tải và giải nén dataset đã bàn giao.
4. Chuẩn hóa đường dẫn và kiểm tra nhãn.
5. Khởi tạo mô hình `YOLO("yolov8s.pt")`.
6. Huấn luyện bằng `model.train(...)`.
7. Ghi nhận lịch sử training theo epoch.
8. Lưu `best.pt` và `last.pt`.
9. Chạy evaluation trên tập test.
10. Dự đoán tập test và phân tích FP/FN.

Lịch sử training: [training_history.csv](results/results/training/training_history.csv).

## 11. Kết quả training và validation

Dữ liệu epoch 50:

| Chỉ số | Giá trị |
|---|---:|
| Train box loss | 0.49133 |
| Train class loss | 0.35463 |
| Train DFL loss | 0.93592 |
| Validation box loss | 0.79733 |
| Validation class loss | 0.63312 |
| Validation DFL loss | 1.15975 |
| Precision | 0.82809 |
| Recall | 0.83740 |
| mAP50 | 0.87823 |
| mAP50-95 | 0.70177 |

![Tổng hợp kết quả training và validation](results/plots/results.png)

*Hình 1. Tổng hợp kết quả Ultralytics của 50 epoch.*

![Biểu đồ metric training](results/plots/training_metrics.png)

*Hình 2. Precision, Recall, mAP50 và mAP50-95 theo epoch.*

![Biểu đồ loss train và validation](results/plots/training_losses_separated.png)

*Hình 3. Loss box, class và DFL trên train và validation.*

## 12. Model evaluation

Evaluation trên tập test được thực hiện bằng trọng số tốt nhất với `split="test"`.

| Chỉ số | Giá trị |
|---|---:|
| Precision | 80.2146% |
| Recall | 88.5263% |
| F1-score suy ra | 84.1658% |
| mAP50 | 86.3047% |
| mAP50-95 | 62.5901% |

F1-score là giá trị suy ra từ Precision và Recall tổng thể vì không lưu metric F1 trực tiếp:

```text
F1 = 2 × Precision × Recall / (Precision + Recall)
   = 84.1658%
```

Kết quả theo lớp:

| Lớp | Precision | Recall | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|
| `helmet` | 67.9288% | 83.9971% | 77.4180% | 53.5052% |
| `no helmet` | 92.5005% | 93.0556% | 95.1913% | 71.6750% |

File metric: [test_metrics.json](results/results/evaluation/test_metrics.json).

## 13. Confusion Matrix

| Confusion Matrix | Normalized Confusion Matrix |
|:---:|:---:|
| ![Confusion matrix](results/plots/confusion_matrix.png) | ![Normalized confusion matrix](results/plots/confusion_matrix_normalized.png) |
| *Hình 4. Confusion matrix trên tập test.* | *Hình 5. Confusion matrix được chuẩn hóa.* |

## 14. Precision-Recall Curve và F1 Curve

| Precision-Recall Curve | F1 Curve |
|:---:|:---:|
| ![Precision-Recall curve](results/plots/BoxPR_curve.png) | ![F1 curve](results/plots/BoxF1_curve.png) |
| *Hình 6. Đường cong Precision-Recall.* | *Hình 7. Đường cong F1 theo confidence threshold.* |

## 14. Phân tích dự đoán đúng và sai

Notebook dự đoán trên 117 ảnh test với các tham số:

| Tham số | Giá trị |
|---|---|
| `imgsz` | 640 |
| `conf` | 0.25 |
| `iou` | 0.7 |
| IoU ghép FP/FN | 0.5 |

### Kết quả phân tích FP/FN

| Loại lỗi | Tổng |
|---|---:|
| False Positive | 33 |
| False Negative | 15 |
| Ảnh có ít nhất một lỗi | 27/117 |

| Lớp | FP | FN |
|---|---:|---:|
| `helmet` | 25 | 10 |
| `no helmet` | 8 | 5 |

## 15. Phân tích lỗi trên tập test

| Số lượng lỗi | Lỗi theo từng lớp |
|:---:|:---:|
| ![Biểu đồ số lượng lỗi](results/plots/test_error_counts.png) | ![Lỗi theo từng lớp](results/plots/test_errors_by_class.png) |
| *Hình 8. Số lượng False Positive và False Negative trên tập test.* | *Hình 9. Phân bố FP/FN theo lớp.* |

Chi tiết từng lỗi: [test_error_details.csv](results/tables/test_error_details.csv). Ảnh có box dự đoán sai: [thư mục images_with_errors](results/error_analysis/images_with_errors/).

## 16. So sánh Ground-truth và Prediction trên tập test

| Ground-truth | Prediction |
|:---:|:---:|
| ![Mẫu ground-truth test](results/results/evaluation/test_metrics/val_batch0_labels.jpg) | ![Mẫu dự đoán trên tập test](results/results/evaluation/test_metrics/val_batch0_pred.jpg) |
| *Hình 10. Mẫu ground-truth của một batch test.* | *Hình 11. Dự đoán của mô hình trên batch test tương ứng.* |

## 17. Giới hạn của mô hình baseline

- Lớp `helmet` có Precision 67.9288%, thấp hơn lớp `no helmet`.
- mAP50-95 tổng thể là 62.5901%, thấp hơn mAP50 là 86.3047%.
- Có 33 FP và 15 FN trên tập test.
- Có 27/117 ảnh chứa ít nhất một lỗi.
- Chưa có minh chứng inference trên ảnh mới ngoài tập test.
- Chưa có `[NEED DATA]` về điều kiện tổng quát trong điều kiện ánh sáng, góc nhìn và thời tiết khác nhau.
- Không thực hiện cải tiến hoặc so sánh với mô hình khác vì không thuộc phạm vi công việc cá nhân.

## 18. Lưu và inference

Trọng số đã lưu:

- [best.pt](results/models/best.pt)
- [last.pt](results/models/last.pt)

Các bản weights trong thư mục chạy Ultralytics:

- [weights/best.pt](results/results/training/yolov8s_helmet/weights/best.pt)
- [weights/last.pt](results/results/training/yolov8s_helmet/weights/last.pt)

Việc xuất sang ONNX hoặc TensorRT `[NEED DATA]`.

Mô hình đã được nạp và dự đoán trên 117 ảnh test trong notebook.

```python
from ultralytics import YOLO

model = YOLO("best.pt")
results = model.predict(
    source="image.jpg",
    imgsz=640,
    conf=0.25,
    iou=0.7,
)
```

| Kiểm tra | Trạng thái |
|---|---|
| Nạp `best.pt` | Đã thực hiện |
| Dự đoán tập test | Đã thực hiện |
| Lưu metric test | Đã thực hiện |
| Phân tích FP/FN | Đã thực hiện |
| Dự đoán ảnh mới ngoài tập test | `[NEED DATA]` |

## 19. Tóm tắt thực nghiệm

- Đã nhận và kiểm tra dataset theo cấu trúc YOLO.
- Đã chuẩn bị dữ liệu train/validation/test.
- Đã huấn luyện YOLOv8s-baseline trong 50 epoch trên Google Colab với GPU Tesla T4.
- Đã đánh giá trên tập test gồm 117 ảnh.
- Precision đạt 80.2146%, Recall 88.5263%, mAP50 86.3047% và mAP50-95 62.5901%.
- Đã lưu `best.pt` và `last.pt`.
- Đã chuẩn bị trọng số và tài nguyên cần thiết để bàn giao cho thành viên UI.
