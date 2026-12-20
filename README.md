# Nhận dạng người đội mũ bảo hiểm bằng YOLOv8

## Giới thiệu

Đồ án phát triển hệ thống phát hiện đối tượng để phân biệt người đội mũ bảo hiểm (`helmet`) và người không đội mũ bảo hiểm (`no helmet`) trong ảnh.

## Thu thập dữ liệu
### Nguồn dữ liệu
Nhóm sử dụng bộ dữ liệu Helmet and No Helmet Detection được công bố trên nền tảng Roboflow Universe.

Tên dự án: helmet-no-helmet-detection-y1g4q

Nguồn: Roboflow Universe

Phiên bản: Version 3

Giấy phép: MIT

Định dạng nhãn: YOLO

Số lượng lớp: 2 lớp đối tượng.
### Các lớp đối tượng
Mã lớp

Tên lớp

Ý nghĩa

0

helmet

Người đội mũ bảo hiểm

1

no helmet

Người không đội mũ bảo hiểm
## Khảo sát dữ liệu

## Huấn luyên mô hình baseline

### Trách nhiệm cá nhân

- Nhận dataset đã được nhóm thu thập dữ liệu bàn giao.
- Kiểm tra và chuẩn bị dataset cho YOLOv8.
- Huấn luyện mô hình YOLOv8s-baseline bằng Google Colab.
- Đánh giá mô hình trên tập test.
- Lưu trọng số và bàn giao trọng số cho thành viên phát triển giao diện.

### Cấu trúc thực nghiệm

```text
├── ex_baseline/
│   ├── YOLOv8s_baseline.ipynb
│   ├── ex_baseline.md
│   ├── helmet_dataset_clean.zip
│   └── results/
│       ├── configs/
│       ├── metadata/
│       ├── models/
│       ├── plots/
│       ├── reports/
│       ├── tables/
│       └── results/
```

Cấu trúc trên được xác minh từ thư mục dự án hiện tại.

### Tài liệu thực nghiệm

Chi tiết quy trình, cấu hình, kết quả training và evaluation của mô hình YOLOv8s-baseline nằm trong [ex_baseline.md](ex_baseline/ex_baseline.md).

Mã notebook thực thi: [YOLOv8s_baseline.ipynb](ex_baseline/YOLOv8s_baseline.ipynb).

Trọng số mô hình tốt nhất: [best.pt](ex_baseline/results/models/best.pt).

### Cách chạy thưc nghiệm baseline

Notebook được thiết kế để chạy trên **Google Colab**, sử dụng YOLOv8 để huấn luyện và đánh giá mô hình nhận dạng người đội mũ và không đội mũ. Dataset cần được chuẩn bị theo định dạng YOLO, bao gồm các tập `train`, `val`, `test` và tệp cấu hình `data.yaml`.

1. Mở notebook huấn luyện YOLOv8 trên Google Colab.
2. Chọn **Runtime > Change runtime type**, sau đó chọn **GPU** nếu có.
3. Chọn **Runtime > Run all** để thực thi notebook theo thứ tự.
4. Khi được yêu cầu, tải lên tệp ZIP chứa dataset hoặc cung cấp đường dẫn đến dataset trên Google Drive theo hướng dẫn trong notebook.
5. Chạy hết notebook để thực hiện huấn luyện, đánh giá mô hình trên tập test và lưu các kết quả như trọng số, biểu đồ và chỉ số đánh giá.

**Lưu ý:** Tên notebook, tên tệp ZIP, đường dẫn dataset và thư mục lưu kết quả cần được điều chỉnh theo cấu trúc thực tế của dự án.

## Cải tiến mô hình

## Giao diện