# Báo cáo phát hiện mũ bảo hiểm — YOLOv8s

## 1. Thông tin lần chạy
- Thời điểm hoàn tất: 2026-12-15T17:27:50
- Mô hình: YOLOv8s (`yolov8s.pt`)
- Trọng số tốt nhất: `models/best.pt`
- Thư mục huấn luyện gốc: `/content/Helmet_Detection/results/training/yolov8s_helmet`
- Thiết bị: Tesla T4

## 2. Cấu hình huấn luyện
```json
{
  "model": "yolov8s.pt",
  "epochs": 50,
  "imgsz": 640,
  "batch": 16,
  "patience": 20,
  "workers": 2,
  "seed": 42,
  "optimizer": "auto",
  "lr0": 0.01,
  "weight_decay": 0.0005,
  "cos_lr": true,
  "close_mosaic": 10,
  "amp": true,
  "plots": true,
  "save": true,
  "device": 0,
  "project": "/content/Helmet_Detection/results/training",
  "name": "yolov8s_helmet",
  "exist_ok": true
}
```

## 3. Kiểm tra dữ liệu
| split   |   images |   missing_label_images |   invalid_label_lines |   valid_boxes |
|:--------|---------:|-----------------------:|----------------------:|--------------:|
| train   |      566 |                      0 |                     0 |           633 |
| val     |      117 |                      0 |                     0 |           136 |
| test    |      117 |                      0 |                     0 |           130 |

Số lớp: 2. Tên lớp: {"0": "helmet", "1": "no helmet"}.

## 4. Kết quả đánh giá trên tập Test
| Chỉ số | Kết quả |
|---|---:|
| Precision | 80.21% |
| Recall | 88.53% |
| mAP@0.5 | 86.30% |
| mAP@0.5:0.95 | 62.59% |

### Kết quả theo lớp
|   class_id | class_name   |   precision |   recall |    mAP50 |   mAP50_95 |
|-----------:|:-------------|------------:|---------:|---------:|-----------:|
|          0 | helmet       |    0.679288 | 0.839971 | 0.77418  |   0.535052 |
|          1 | no helmet    |    0.925005 | 0.930556 | 0.951913 |   0.71675  |

## 5. Phân tích lỗi
- False Positive (dự đoán thừa): 33
- False Negative (bỏ sót): 15
- Số ảnh có ít nhất một lỗi: 27/117
- Ngưỡng IoU dùng để ghép dự đoán với nhãn gốc: 0.5.
- Chi tiết từng lỗi: `tables/test_error_details.csv`.
- Ảnh minh họa có khung: `error_analysis/images_with_errors/`.

**Lưu ý:** FP/FN được xác định bằng cách ghép cặp tham lam theo IoU, yêu cầu cùng lớp và IoU ≥ 0.5. Đây là thống kê phục vụ phân tích ảnh, không thay thế các chỉ số đánh giá chuẩn của Ultralytics.

## 6. Tệp lịch sử và biểu đồ
- `results/training/training_history.csv`: lịch sử chỉ số theo epoch.
- `plots/`: biểu đồ loss, Precision, Recall, mAP và phân tích lỗi.
- Các cột lịch sử được lưu: epoch, time, train/box_loss, train/cls_loss, train/dfl_loss, metrics/precision(B), metrics/recall(B), metrics/mAP50(B), metrics/mAP50-95(B), val/box_loss, val/cls_loss, val/dfl_loss, lr/pg0, lr/pg1, lr/pg2.

## 7. Cấu trúc gói bàn giao
- `configs/`: cấu hình dữ liệu và huấn luyện.
- `metadata/`: thông tin môi trường chạy.
- `models/`: best.pt và last.pt (nếu có).
- `results/`: lịch sử huấn luyện và đánh giá.
- `tables/`: các bảng CSV.
- `error_analysis/`: ảnh có lỗi, tách FP/FN.
- `plots/`: biểu đồ.
- `reports/`: báo cáo và tóm tắt máy đọc được.
