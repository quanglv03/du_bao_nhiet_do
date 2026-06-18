#  Đồ án: Dự báo Nhiệt độ TP.HCM Dài hạn (Time Series Forecasting)

##  Tổng quan dự án
Đồ án này áp dụng các kỹ thuật Phân tích Chuỗi thời gian (Time Series Analysis) từ cơ bản đến nâng cao (Deep Learning, Transformer) để giải quyết bài toán khó: **Dự báo nhiệt độ dài hạn (Horizon từ 14 đến 28 ngày)** cho khu vực TP. Hồ Chí Minh. Toàn bộ pipeline được triển khai trên môi trường Kaggle (sử dụng GPU T4 x2).

* **Dữ liệu:** Nguồn Open-Meteo API (ERA5 Reanalysis).
* **Thời gian:** 01/2013 - 12/2025 (13 năm).
* **Độ phân giải:** Dữ liệu gốc theo giờ (Hourly) -> Resample theo ngày (Daily).
* **Chiến lược dự báo:** Direct Multi-step Forecasting (Chống tích lũy sai số).

##  Cấu trúc Dữ liệu gốc (`data_weather/`)
Bộ dữ liệu gồm 7 trạm đo lường, đại diện cho các đới vi khí hậu tại TP.HCM:
1. `HCM_TrungTam.csv`: Vùng lõi đô thị (Đảo nhiệt).
2. `HCM_TanSonNhat.csv`: Khu vực sân bay, nhiều bê tông.
3. `HCM_ThuDuc.csv`: Thành phố phía Đông.
4. `HCM_NhaBe.csv` & `HCM_BinhChanh.csv`: Vùng ven đan xen sông ngòi.
5. `HCM_CuChi.csv`: Vùng nông nghiệp, nhiều thảm thực vật.
6. `HCM_CanGio.csv`: Khu vực sinh thái ngập mặn, cửa biển.

*Mỗi file chứa 27 đặc trưng (nhiệt độ, bức xạ, gió, mây, độ ẩm đất...) - Xem chi tiết trong file `mo_ta_bo_du_lieu_khi_hau_hcm.md`.*

##  Cấu trúc Pipeline (Notebooks)
Dự án được module hóa thành 6 giai đoạn (kế thừa Data/Checkpoints qua Kaggle Datasets):

| Notebook | Chức năng chính | Output |
| :--- | :--- | :--- |
| **`NB01_eda`** | Khám phá dữ liệu, phân rã chu kỳ (Ngày/Năm) bằng FFT, đánh giá tính dừng (ADF). | Biểu đồ EDA phân tích |
| **`NB02_preprocess`** | Xử lý Outlier, điền khuyết (Interpolation), Resample sang mức Ngày (Daily). | `tsn_daily.parquet` |
| **`NB03_features`** | Kỹ nghệ đặc trưng. **Zero Data Leakage:** Lag >= 28 ngày. Mã hóa cyclical features. | `features_daily.parquet` |
| **`NB04a_baseline`**| Xây dựng mốc cơ sở: Persistence, Climatology, Prophet. | `baseline_forecasts.parquet`|
| **`NB04b_ml`** | Xây dựng XGBoost & LightGBM với chiến lược Direct Multi-step cho 15 horizons (14-28).| `ml_forecasts.parquet` |
| **`NB04c_lstm`** | Mạng Sequence-to-Sequence (LSTM) bằng PyTorch Lightning. | Mô hình, Forecasts |
| **`NB04d_tft`** | Temporal Fusion Transformer (Dự báo phân phối Quantile). | Mô hình, Forecasts |
| **`NB05_evaluate`** | Đánh giá diện rộng (MAE, RMSE, R2). Tính Skill Score so với Climatology. | Bảng tổng hợp Metrics |
| **`NB06_report`** | Trực quan hóa suy thoái (Degradation curve), Heatmap, Radar chart. Xuất báo cáo. | `REPORT.md`, Biểu đồ |

## 🏆 Kết quả Nổi bật (tại Horizon = 28 ngày)
* Tập Test (2024 - 2025).
* **Mô hình học máy/Sâu (LSTM, LightGBM)** có R² bám sát và MAE chênh lệch rất thấp so với ngưỡng Benchmark cứng (**Climatology**).
* Việc áp dụng **Direct Multi-step** thành công ngăn chặn sự sụp đổ (divergence) của mô hình khi dự báo quá xa, duy trì MAE ở mức an toàn (~0.85°C).
* **TFT (Transformer)** cung cấp khoảng tin cậy 80% (P10 - P90), rất hữu ích cho các bài toán đánh giá rủi ro thời tiết cực đoan (Nắng nóng tháng 4/2024).
