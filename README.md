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


## Xây dựng, Huấn luyện và đánh giá mô hình baseline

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

Phần này trình bày cải tiến so với baseline YOLOv8s ở trên: làm sạch dữ liệu, huấn luyện ở độ phân giải 800 px và suy luận kèm TTA. Mỗi thí nghiệm chỉ đổi một yếu tố, đánh giá trên cùng tập kiểm tra, lặp lại với nhiều seed và kiểm định bằng bootstrap. Tổng cộng 16 lần huấn luyện trên Google Colab (Tesla T4).

![Kết quả mô hình cải tiến trên một ảnh kiểm tra](docs/report/figures/fig_intro.jpg)

### Kết quả chính

Tập kiểm tra đã làm sạch (75 ảnh, 88 khung), mAP50-95, trung bình 3 seed:

| Cấu hình | mAP50-95 |
|---|---|
| E0: baseline chạy lại trên dữ liệu làm sạch (640 px) | 0,570 ± 0,009 |
| E2: dữ liệu làm sạch, huấn luyện 800 px | 0,586 ± 0,016 |
| **E2 + suy luận 800 px + TTA (cấu hình cuối)** | **0,604 ± 0,020** |

Số 0,626 ở phần baseline được đo trên tập kiểm tra gốc có 36% ảnh chân dung ngoài miền giao thông; sau khi làm sạch, baseline đo lại là 0,570.

Kết luận trung thực của nhóm: phần lớn mức tăng đến từ TTA. Khi baseline cũng dùng TTA, chênh lệch chỉ còn +0,004, khoảng tin cậy 95% [−0,016; +0,025], chưa có ý nghĩa thống kê. Các hướng không giúp (bỏ chân dung, đóng băng backbone, tăng cường mạnh, YOLO11s) được giữ lại như kết quả âm.

### Các thí nghiệm

| ID | Thay đổi so với nền | Kết quả |
|---|---|---|
| E2 | huấn luyện ở 800 px | +0,016 so với E0 |
| E2 + TTA | suy luận 800 px kèm TTA | TTA tăng điểm ở cả 6 cấu hình thử (trung bình +0,029) |
| E3 | tăng cường dữ liệu mạnh | −0,018 (3 seed) |
| E7 | bỏ ảnh chân dung khỏi train | −0,064 |
| E10 | đóng băng 10 lớp backbone | −0,044 |
| E11 | YOLO11s thay YOLOv8s | −0,019 |
| E12, E13 | tách riêng tăng cường hình học | không ủng hộ giả thuyết "xoay làm lỏng khung" |

Số đo gốc: [`results/experiments.csv`](results/experiments.csv), [`docs/results/summary_table.md`](docs/results/summary_table.md); phân tích lỗi từng cấu hình trong [`docs/eval/`](docs/eval/); rà soát dữ liệu trong [`docs/audit/`](docs/audit/).

### Cấu trúc mã nguồn bổ sung

```text
├── src/
│   ├── core/         tiện ích dùng chung (đường dẫn, đọc nhãn, hình học, vẽ)
│   ├── data/         dựng tập dữ liệu, EDA, loại ảnh trùng, rà soát nhãn
│   ├── modeling/     train, evaluate, analyze (phân tích lỗi), sweep_infer, report_tables
│   ├── validation/   bootstrap_ci, robustness (độ bền), speed_bench, deploy_threshold
│   └── demo/         predict (ảnh, video), realtime (webcam)
├── configs/exp/      mỗi thí nghiệm một file yaml
├── scripts/          tạo data yaml, notebook Colab, hình cho báo cáo
├── notebooks/        notebook Colab và các lần chạy đầy đủ
├── weights/          e0_s42.pt (baseline), e2_s42.pt (cải tiến)
├── results/, docs/   số liệu, bảng, hình, báo cáo, slide
└── data/             ảnh mẫu; cách dựng lại dữ liệu xem data/README.md
```

### Tái lập thí nghiệm

```bash
pip install -r requirements.txt
python scripts/make_data_configs.py          # sau khi dựng dữ liệu theo data/README.md
python -m src.modeling.train --exp e0 --data configs/data_v2a_resolved.yaml
python -m src.modeling.train --exp e2 --data configs/data_v2c_resolved.yaml
python -m src.modeling.analyze --weights weights/e2_s42.pt --tag e2 --imgsz 800
python -m src.modeling.report_tables
```

Báo cáo đầy đủ: [`docs/report/BAO_CAO_TIEU_LUAN.pdf`](docs/report/BAO_CAO_TIEU_LUAN.pdf). Slide: [`docs/report/SLIDE_CAI_TIEN_MO_HINH.pptx`](docs/report/SLIDE_CAI_TIEN_MO_HINH.pptx). Hướng dẫn chạy trên Colab: [`docs/COLAB_GUIDE.md`](docs/COLAB_GUIDE.md).

### Hạn chế

Tập kiểm tra chỉ 75 ảnh nên khoảng tin cậy của từng mô hình rộng khoảng ±0,10; dữ liệu là ảnh tĩnh ban ngày từ một nguồn; chưa thử trên camera giao thông thật. Chưa nên dùng để xử phạt tự động.

## Giao diện

Giao diện web (Gradio) chạy đồng thời mô hình baseline E0 và mô hình cải tiến E2 trên cùng một ảnh hoặc khung webcam, hiển thị kết quả cạnh nhau cùng số người đội mũ, số người không đội mũ và thời gian suy luận.

![Giao diện so sánh hai mô hình](docs/report/figures/fig_demo.jpg)

Repo đã kèm trọng số `weights/e0_s42.pt` và `weights/e2_s42.pt`, nên chạy được ngay không cần dữ liệu huấn luyện:

```bash
pip install -r requirements.txt

python app.py                                       # giao diện web: http://127.0.0.1:7861
python -m src.demo.predict --source data/samples    # dự đoán ảnh hoặc thư mục ảnh
python -m src.demo.realtime --compare               # webcam, ghép cạnh hai mô hình (phím q để thoát)
```

Tùy chọn: `--no-tta` (nhanh gấp đôi), `--conf 0.06` (chế độ cảnh báo, ít bỏ sót người không đội mũ). Trên RTX 3060 Laptop, cấu hình cuối (800 px kèm TTA) đạt khoảng 32 khung hình/giây; trên CPU chỉ 4–13 khung hình/giây.

### Ghi nhận và giấy phép

Dữ liệu: Roboflow Universe, `helmet-no-helmet-detection-y1g4q` v3 (MIT); ảnh mẫu giao thông từ Pexels. Mô hình và thư viện: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) (AGPL-3.0); bố cục giao diện lấy cảm hứng từ Horizon UI (MIT). Mã nguồn của nhóm phát hành theo giấy phép MIT (xem `LICENSE`).
