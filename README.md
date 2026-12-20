# Nhận dạng người đội mũ bảo hiểm bằng YOLOv8

## Giới thiệu

Đồ án phát triển hệ thống phát hiện đối tượng để phân biệt người đội mũ bảo hiểm (`helmet`) và người không đội mũ bảo hiểm (`no helmet`) trong ảnh.


## Thu thập dữ liệu

### Nguồn dữ liệu

Nhóm sử dụng bộ dữ liệu **Helmet and No Helmet Detection** được công bố trên nền tảng Roboflow Universe.

- **Tên dự án:** `helmet-no-helmet-detection-y1g4q`
- **Nguồn:** [Roboflow Universe](https://universe.roboflow.com/anuwats-workspace/helmet-no-helmet-detection-y1g4q/dataset/3)
- **Phiên bản:** Version 3
- **Giấy phép:** MIT
- **Định dạng nhãn:** YOLO
- **Số lượng lớp:** 2 lớp đối tượng.

### Các lớp đối tượng

| Mã lớp | Tên lớp     | Ý nghĩa               |
|:------:|-------------|-----------------------|
| 0      | `helmet`    | Người đội mũ bảo hiểm |
| 1      | `no helmet` | Người không đội mũ bảo hiểm |

### Quy mô bộ dữ liệu

Bộ dữ liệu ban đầu gồm 800 hình ảnh, được chia thành ba tập:

| Tập dữ liệu | Số lượng ảnh | Mục đích |
|-------------|-------------:|----------|
| Train       | 566          | Huấn luyện mô hình |
| Valid       | 117          | Kiểm tra trong quá trình huấn luyện và lựa chọn mô hình |
| Test        | 117          | Đánh giá mô hình cuối cùng |
| **Tổng**    | **800**      | |

### Cách tổ chức dữ liệu

Bộ dữ liệu sau khi tải về và giải nén có cấu trúc cơ bản:

```text
helmet_dataset_original/
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
└── data.yaml
```

Trong đó:

- `images/`: Chứa hình ảnh.
- `labels/`: Chứa tệp nhãn tương ứng với hình ảnh.
- `data.yaml`: Chứa thông tin đường dẫn và tên các lớp đối tượng.

Sau khi thu thập, nhóm tiến hành khảo sát cấu trúc, số lượng ảnh, định dạng nhãn và chất lượng dữ liệu trước khi đưa vào quá trình tiền xử lý.


## Khảo sát dữ liệu

Sau khi tải và giải nén bộ dữ liệu, nhóm tiến hành khảo sát nhằm xác định cấu trúc, số lượng, định dạng nhãn và chất lượng dữ liệu. Đây là bước cần thiết để đánh giá khả năng sử dụng bộ dữ liệu cho bài toán phát hiện đối tượng bằng YOLOv8.

### 1. Khảo sát cấu trúc và số lượng dữ liệu

Bộ dữ liệu được chia thành ba tập Train, Valid và Test. Mỗi tập bao gồm thư mục hình ảnh (`images`) và thư mục nhãn tương ứng (`labels`).

Kết quả khảo sát ban đầu:

| Tập dữ liệu | Số ảnh | Số file nhãn |
|-------------|-------:|-------------:|
| Train       | 566    | 566          |
| Valid       | 117    | 117          |
| Test        | 117    | 117          |
| **Tổng**    | **800**| **800**      |

Số lượng ảnh và file nhãn tương ứng bằng nhau ở cả ba tập. Tuy nhiên, điều này chưa đủ để khẳng định nội dung nhãn chính xác, do đó cần tiếp tục kiểm tra định dạng và tọa độ của từng nhãn.

### 2. Khảo sát định dạng nhãn

Trong quá trình kiểm tra, nhóm phát hiện bộ dữ liệu ban đầu chứa hai dạng nhãn chính:

**Bounding Box**

Là hình chữ nhật bao quanh đối tượng, sử dụng định dạng YOLO Detection:

```text
class_id x_center y_center width height
```

Trong đó:

- `class_id`: Mã lớp đối tượng.
- `x_center`, `y_center`: Tọa độ tâm của Bounding Box.
- `width`, `height`: Chiều rộng và chiều cao của Bounding Box.

**Polygon**

Là nhãn được biểu diễn bằng nhiều cặp tọa độ tạo thành đường bao quanh đối tượng:

```text
class_id x1 y1 x2 y2 x3 y3 ...
```

Polygon mô tả đường viền đối tượng chi tiết hơn so với Bounding Box.

### 3. Kết quả khảo sát nhãn ban đầu

| Tập dữ liệu | Bounding Box | Polygon | Nhãn rỗng |
|-------------|-------------:|--------:|----------:|
| Train       | 396          | 237     | 103       |
| Valid       | 85           | 51      | 29        |
| Test        | 83           | 47      | 21        |
| **Tổng**    | **564**      | **335** | **153**   |

Kết quả cho thấy:

- Có 564 nhãn Bounding Box.
- Có 335 nhãn Polygon.
- Có 153 file nhãn rỗng.
- Không phát hiện dòng nhãn sai định dạng trong lần khảo sát ban đầu.
- Các tọa độ nhãn được kiểm tra nằm trong khoảng chuẩn hóa [0, 1].

### 4. Khảo sát chất lượng nhãn

Nhóm tiến hành kiểm tra nhãn bằng chương trình Python và trực quan hóa Bounding Box, Polygon trên hình ảnh thực tế.

Mục đích:

- Kiểm tra nhãn có bao quanh đúng đối tượng hay không.
- Kiểm tra mã lớp có phù hợp với hai lớp đã quy định hay không.
- Kiểm tra tọa độ và cấu trúc nhãn.
- Phát hiện các trường hợp nhãn không hợp lệ hoặc thiếu thông tin.

Qua khảo sát, nhóm nhận thấy bộ dữ liệu có sự không đồng nhất về định dạng nhãn giữa Bounding Box và Polygon. Vì vậy, cần chuyển đổi và thống nhất định dạng nhãn trước khi sử dụng cho YOLOv8 Detection.

Ngoài ra, các file nhãn rỗng được giữ lại trong quá trình khảo sát vì chúng có thể đại diện cho hình ảnh không chứa đối tượng mục tiêu được gán nhãn, chưa có đủ căn cứ để xem là dữ liệu lỗi.

### 5. Kết luận khảo sát

Qua quá trình khảo sát, nhóm xác định bộ dữ liệu có 800 hình ảnh, 800 file nhãn và hai lớp đối tượng Helmet, No Helmet.

Tuy nhiên, dữ liệu ban đầu tồn tại hai định dạng nhãn Bounding Box và Polygon. Do đó, nhóm cần thực hiện chuyển đổi Polygon sang Bounding Box, thống nhất định dạng YOLO Detection và kiểm định lại chất lượng nhãn trước khi bàn giao cho giai đoạn huấn luyện mô hình.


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