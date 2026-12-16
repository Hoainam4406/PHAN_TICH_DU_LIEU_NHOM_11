# Phân tích dữ liệu Shopee – Nhóm 11 (DS111.R12)

## 1. Thông tin chung

| Mục | Nội dung |
| --- | --- |
| Môn học | Phân tích dữ liệu – **DS111.R12** |
| Nhóm | **Nhóm 11** |
| Giảng viên hướng dẫn | **Ths. Phạm Thế Sơn** |
| Sinh viên | **Lê Hoài Nam** – `24521104` – KHDL2024 |
| Sinh viên | **Võ Phan Kiều My** – `24521095` – KHDL2024 |

## 2. Tổng quan dự án

Repo chứa các notebook phục vụ bài toán phân tích dữ liệu sản phẩm trên sàn **Shopee**: hiểu cấu trúc dữ liệu, so sánh đặc điểm giữa các ngành hàng, kiểm tra độ tin cậy của các biến, sau đó xây dựng mô hình dự báo mức độ bán chạy của sản phẩm (`sold_count`) từ các thuộc tính như giá, giảm giá, đánh giá và ngành hàng.

Toàn bộ phân tích được thực hiện trên dữ liệu **snapshot theo thời gian** (mỗi sản phẩm có thể xuất hiện ở nhiều ngày chụp khác nhau).

## 3. Cấu trúc repo

| File | Mô tả |
| --- | --- |
| `EDA_Phân_tích_dữ_liệu_Nhóm_11.ipynb` | Phân tích khám phá dữ liệu (EDA): hiểu dữ liệu, so sánh ngành hàng, tương quan, nhóm giá, kiểm tra độ tin cậy và cấu trúc theo thời gian. |
| `MODELLING_Phân_tích_dữ_liệu_Nhóm_11.ipynb` | Xây dựng và đánh giá mô hình, phân tích feature importance, ablation study, counterfactual, calibration và hiệu năng theo ngành hàng. |
| `shopee_merged_all.xlsx` | Tập dữ liệu đã gộp (bản lưu trong repo; khi chạy notebook phải dùng bản trên Google Drive theo đường dẫn bên dưới). |

## 4. Dữ liệu

- Kích thước: **14.050 dòng × 24 cột**.
- Khoảng thời gian snapshot: **15/10/2026 – 20/11/2026**.
- **5 ngành hàng** (`keywords`): `ao_thun_nam`, `chuot_khong_day`, `laptop`, `sua`, `tai_nghe_khong_day`.
- Nhóm biến chính:
  - Định danh & thời gian: `id`, `name`, `snapshot_date`, `created_at_snapshot`.
  - Giá: `price`, `original_price`, `discount_rate`.
  - Đánh giá & mức độ quan tâm: `rating_average`, `review_count`, `favourite_count`, `like_count`, `rating_1` – `rating_5`.
  - Doanh số: `sold_count`.
  - Thuộc tính shop/sản phẩm: `seller_name`, `brand_name`, `category`, `shop_location`, `stock`, `keyword`.
- Do dữ liệu là snapshot lặp theo ngày, các notebook **khử trùng lặp theo `id`** và giữ lại snapshot gần nhất trước khi phân tích sản phẩm hoặc huấn luyện mô hình.

## 5. Môi trường chạy – BẮT BUỘC dùng Google Colab

> Các notebook được viết và kiểm chứng trên **Google Colab**, mount Google Drive và đọc dữ liệu trực tiếp từ Drive. Để **tái lập kết quả phải chạy trên Colab**; chạy local sẽ lỗi ở cell `drive.mount()` và đường dẫn dữ liệu.

Các bước tái lập:

1. Upload `shopee_merged_all.xlsx` vào **MyDrive** với đúng tên: `/content/drive/MyDrive/shopee_merged_all.xlsx`.
2. Mở từng notebook bằng Google Colab (`File > Upload notebook` hoặc mở từ Google Drive).
3. Chạy tuần tự từ trên xuống (`Runtime > Run all`). Máy chủ CPU là đủ; không bắt buộc GPU.
4. Các cell đầu tiên đều thực hiện:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   DATA_PATH = "/content/drive/MyDrive/shopee_merged_all.xlsx"
   df = pd.read_excel(DATA_PATH)
   ```
   Nếu chạy ngoài Colab, cần tự sửa `DATA_PATH` và bỏ cell mount (khuyến nghị giữ nguyên để tái lập đúng kết quả).

Thư viện sử dụng: `numpy`, `pandas`, `matplotlib`, `scipy.stats`, `scikit-learn` (có sẵn trong môi trường Colab).

## 6. Nguồn thu thập dữ liệu

Source code thu thập dữ liệu được tách thành một **repo độc lập**:

- Repository: <https://github.com/Hoainam4406/TAI_DATASET_SHOPEE.git>
- Nhánh: **`extention_chrome`**
- Dữ liệu được thu thập bằng công cụ mở rộng Chrome theo từng từ khóa, sau đó gộp thành `shopee_merged_all.xlsx`.

## 7. Tổng quan phương pháp

### 7.1. EDA

1. Khởi tạo, đọc dữ liệu và chuẩn hóa kiểu dữ liệu.
2. Data understanding: xem trước dữ liệu, kiểu dữ liệu & giá trị thiếu, thống kê mô tả, số giá trị khác nhau.
3. Chuẩn bị tập dữ liệu sản phẩm (snapshot cuối cùng cho mỗi `id`).
4. So sánh trung vị/độ phân tán doanh số giữa các ngành hàng (kèm boxplot trên thang log).
5. Tương quan Spearman (có bootstrap CI) giữa giá, doanh số và mức độ quan tâm.
6. Phân tích theo nhóm giá, kiểm định Kruskal–Wallis và so sánh `discount_rate` trước/sau mốc **09/11/2026**.
7. Phân tích doanh số theo phân vị giá trong từng ngành.
8. Kiểm tra độ tin cậy biến: mức độ làm tròn của `sold_count`, histogram `log10(sold_count + 1)`, tính nhất quán của `discount_rate` suy ra từ `price`/`original_price`.
9. Phân tích temporal: số ngày có dữ liệu, sản phẩm chỉ xuất hiện một lần, số dòng theo ngày, thay đổi `sold_count` giữa các snapshot liên tiếp, `discount_rate` trung bình theo ngày.

### 7.2. Modelling

- **Nhãn:** `target = log10(sold_count + 1)` (hồi quy trên thang log).
- **Chia tập:** train/test **80/20**, `stratify` theo `keywords`.
- **Tiền xử lý:** impute median (numeric) / most_frequent (categorical); feature `price_log`, `original_price_log`, `review_count_log`, `rating_average`, `discount_rate`, `keywords`, `brand_name`.
- **Mô hình so sánh:** baseline `DummyMedian`, `Ridge` (có/có không tương tác thủ công) và `ExtraTrees`; metric chính là **RMSE trên thang log**.
- **Phân tích sâu:**
  - Permutation importance trên tập test để đọc mức độ ảnh hưởng của từng feature.
  - Ablation study và counterfactual sensitivity cho `discount_rate` (biến có nhiễu/trùng lặp thông tin với giá).
  - So sánh mô hình có và không có `review_count`.
  - Kiểm tra tương tác giữa các biến số (additive Ridge vs. pairwise-interaction Ridge).
  - Calibration theo decile dự đoán, phân tích residual và hiệu năng theo từng ngành hàng.
  - Lặp lại chia tập với nhiều seed (`11, 23, 42, 57, 91`) để đánh giá độ ổn định.
  - So sánh nhóm feature "có thể can thiệp" (giá, rating, discount, ngành hàng, thương hiệu) với nhóm "mức độ phổ biến" (`review_count`).

## 8. Ghi chú quan trọng về notebook EDA

Theo ghi chú ngay trong notebook EDA: đây là notebook **tổng hợp sau nhiều notebook rời rạc**, nên **thứ tự các block không đại diện cho luồng tư duy giải quyết bài toán kinh doanh của nhóm**. Luồng tư duy và kết luận kinh doanh được trình bày trong báo cáo Word của nhóm.

## 9. Hạn chế & hướng phát triển

- `sold_count` do nền tảng làm tròn (nhiều giá trị là bội của 1.000) và `discount_rate` có thể không nhất quán với `price`/`original_price` → đã có các phân tích kiểm chứng trong EDA, nhưng cần thận trọng khi giải thích kết quả.
- Dữ liệu chỉ phủ 5 ngành hàng trong khung thời gian ngắn (~37 ngày), nên khả năng tổ quát hóa sang ngành/khoảng thời gian khác còn hạn chế.
- Các phân tích tương quan và mô hình dự báo mang tính **tương đối**, không khẳng định quan hệ nhân quả; các thí nghiệm ablation/counterfactual được dùng để kiểm tra tính nhạy cảm của mô hình thay vì kết luận nhân quả.
- Hướng mở rộng: thu thập thêm ngành hàng và thời gian quan sát dài hơn, bổ sung đặc trưng khuyến mãi/lịch và thử các mô hình xếp hạng hoặc gradient boosting khác.
