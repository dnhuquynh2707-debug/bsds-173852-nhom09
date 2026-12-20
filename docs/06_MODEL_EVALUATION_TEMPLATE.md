# 06. Đánh giá kết quả và mô hình

> Ví dụ đã điền: [06_MODEL_EVALUATION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/06_MODEL_EVALUATION_TEMPLATE.md)

| Mục đích | Đánh giá hiệu năng, bất định và rủi ro lâm sàng. Phạm vi: đồng thuận phép đo, xét nghiệm chẩn đoán, hồi quy tuyến tính, logistic, sống còn; **không gồm học máy** |
|---|---|
| Chuẩn đầu ra | CLO4, CLO5 |
| Hạn | Nháp M3 (tuần 12); hoàn thiện M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Hiệu năng

**Chỉ số phù hợp** (ví dụ độ chệch và giới hạn đồng thuận; Se, Sp, PPV, NPV, AUC; RMSE, R²; tỷ số nguy cơ)

- **Mô hình:** Hồi quy Logistic thứ bậc (*Ordinal Logistic Regression*, link `logit`) dự đoán mức độ nghiêm trọng trầm cảm `PHQ_Severity_code` (5 mức: `1 = Minimal` đến `5 = Severe`) từ 5 yếu tố: `Age`, `Gender_code`, `Sleep_Quality_code`, `Study_Pressure_code`, và `Financial_Pressure_code` trên mẫu $N = 682$.
- **Chỉ số đánh giá chính:** Tỷ số chênh tích lũy (**Odds Ratio – OR**) kèm **p-value**, cùng các chỉ số phù hợp tổng thể của mô hình (**Deviance**, **AIC**, **McFadden's Pseudo $R^2$**, và kiểm định tỷ số hợp lý **$\chi^2$**) được trình bày trong các bảng `reports/figures/jamovi_03_model_fit.png`, `reports/figures/jamovi_03_coefficients.png`, và `reports/figures/jamovi_03_thresholds.png`.
- *Lưu ý:* Mô hình được đánh giá trên chính tập dữ liệu khớp nhằm mục đích **suy diễn thống kê** (tách bạch tác động độc lập của từng yếu tố), chưa đánh giá hiệu năng dự báo ngoài mẫu (*out-of-sample*).

**Bất định** (khoảng tin cậy 95% cho mỗi chỉ số, cách tính)

- Tất cả các **Odds Ratio (OR)** đều được báo cáo kèm **khoảng tin cậy 95% (95% CI)**, tính theo phương pháp xấp xỉ Wald từ sai số chuẩn của hệ số hồi quy: $\text{CI}_{95\%} = \exp(\hat{\beta} \pm 1.96 \times \text{SE})$.
- **Kết quả chính từ mô hình (`jamovi_03_coefficients.png`):**
  - `Age`: OR = 1.015 (95% CI: 0.966–1.067, p = .549) — chưa có ý nghĩa thống kê.
  - `Gender (1 – 0)`: OR = 0.983 (95% CI: 0.733–1.319, p = .909) — chưa có ý nghĩa thống kê.
  - `Sleep_Quality_code` (so với mức 1): mức 2: OR = 2.339 (1.630–3.357, p < .001); mức 3: OR = 5.452 (3.578–8.310, p < .001); mức 4: OR = 12.652 (7.520–21.288, p < .001).
  - `Study_Pressure_code` (so với mức 1): mức 2: OR = 2.521 (1.696–3.748, p < .001); mức 3: OR = 6.378 (4.187–9.716, p < .001); mức 4: OR = 17.871 (10.631–30.040, p < .001).
  - `Financial_Pressure_code`: xem đầy đủ khoảng tin cậy 95% của từng mức tại `reports/figures/jamovi_03_coefficients.png`.

**Chẩn đoán giả định** (đồ thị, kiểm tra và kết luận)

1. **Kiểm tra dữ liệu & chống rò rỉ biến:** $N = 682$, 0 ô thiếu, tất cả 6 biến đúng kiểu `int64` và đúng miền giá trị; không đưa `PHQ_Total` hay các câu hỏi thành phần PHQ-9 vào mô hình.
2. **Tần suất ô (*Cell Sparsity*):** Tất cả 4 biến phân loại đều `OK` (`Cells_Expected_<5_% = 0.0%`, kỳ vọng nhỏ nhất là `8.57` ở `Sleep_Quality_code`).
3. **Đa cộng tuyến (*VIF & Condition Number*):** `Condition Number = 1.49` (< 30) và mọi `VIF < 5` (`jamovi_03_collinearity.png`) → **Đạt**, không có đa cộng tuyến.
4. **Giả định đường song song (*Proportional Odds*):** So sánh OR qua 4 ngưỡng nhị phân `Y > 1`, `Y > 2`, `Y > 3`, `Y > 4` (`jamovi_03_proportional_odds.png`): 4 biến `Age`, `Sleep_Quality_code`, `Study_Pressure_code`, `Financial_Pressure_code` đều **Đạt** (tỷ lệ chênh OR giữa các ngưỡng < 2.0). Riêng `Gender` có dấu hiệu lệch nhẹ giữa ngưỡng `Y > 1` (OR = 1.538) và `Y > 3` (OR = 0.653), tuy nhiên biến này không có ý nghĩa thống kê trong mô hình chính (p = .909).
5. **Phân tích độ nhạy (*Sensitivity Analysis*):** Loại bỏ đúng 3 dòng trùng lặp hoàn toàn từ dữ liệu gốc `data/raw/PHQ-9_Dataset_5th.csv` ($n = 682$ so với $n = 679$, `jamovi_03_sensitivity.png`): toàn bộ hệ số đều **Ổn định** (|Δ OR| từ 0.0% đến 1.1%), không làm thay đổi kết luận chính.
## Rủi ro

**Hiệu chuẩn** (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do)

Không áp dụng — Mô hình hồi quy logistic thứ bậc (*Ordinal Logistic Regression*) trong dự án này được xây dựng nhằm mục đích **suy diễn thống kê** (ước lượng và so sánh *Odds Ratio* để tách bạch tác động độc lập của từng yếu tố nguy cơ như giấc ngủ, áp lực học tập, áp lực tài chính), **không phải mô hình dự báo xác suất cá thể** để triển khai sàng lọc trực tiếp trên lâm sàng, do đó chưa đánh giá đường cong hiệu chuẩn (*calibration plot*) hay kiểm định Hosmer–Lemeshow trên tập kiểm thử độc lập.

**Hệ quả của sai lầm** (âm tính giả, dương tính giả hoặc sai số đo trong bối cảnh lâm sàng)

- **Âm tính giả (*False Negative*):** Bỏ sót sinh viên thực sự có nguy cơ trầm cảm từ vừa đến nặng (`PHQ_Severity_code` ≥ 3), dẫn đến việc không kịp thời tư vấn hoặc hỗ trợ tâm lý sớm. Đây là sai lầm đáng ngại hơn trong bối cảnh sàng lọc sức khỏe tâm thần.
- **Dương tính giả (*False Positive*):** Phân loại nhầm sinh viên bình thường hoặc chỉ căng thẳng nhất thời vào nhóm nguy cơ cao, có thể gây lo lắng không cần thiết, tâm lý kỳ thị nhẹ hoặc làm quá tải nguồn lực tư vấn tâm lý học đường.
- **Sai số đo (*Measurement Error*):** Toàn bộ biến đầu vào (giấc ngủ, áp lực học tập, áp lực tài chính) và biến đầu ra (thang đo PHQ-9) đều thu thập qua **tự khai báo (*self-report*)**, dễ phát sinh thiên lệch hồi tưởng (*recall bias*) hoặc trả lời theo mong muốn xã hội (*social desirability bias*).

**Giới hạn** (phạm vi không được suy rộng)

- **Không suy diễn nhân quả:** Đây là nghiên cứu **cắt ngang (*cross-sectional*)**, chỉ chứng minh được mối liên hệ thống kê (ví dụ: ngủ kém và áp lực học tập cao đi kèm với mức trầm cảm cao hơn), **không khẳng định** đâu là nguyên nhân và đâu là hệ quả (chiều tác động ngược hoàn toàn có thể xảy ra: trầm cảm làm sinh viên mất ngủ và cảm thấy áp lực hơn).
- **Giới hạn về đối tượng và phạm vi:** Dữ liệu chỉ phản ánh nhóm sinh viên trong bộ khảo sát ($N = 682$, độ tuổi 17–26), **không được suy rộng** cho cộng đồng người lớn tuổi, bệnh nhân lâm sàng hoặc các nhóm dân số khác.
- **Giới hạn mô hình:** Đánh giá hiện tại được thực hiện trên chính dữ liệu dùng để khớp mô hình (*in-sample*); riêng biến `Gender` có dấu hiệu lệch nhẹ giả định đường song song giữa ngưỡng `Y > 1` và `Y > 3` (tuy không có ý nghĩa thống kê với `p = .909`).
- **Không thay thế chẩn đoán y khoa:** PHQ-9 là công cụ **sàng lọc**, không thể thay thế đánh giá chẩn đoán chính thức từ bác sĩ hoặc chuyên gia tâm lý lâm sàng.

## Tiêu chí đạt

- Mọi chỉ số chính có khoảng tin cậy hoặc nêu lý do không có.

## Lỗi thường gặp

- Chỉ báo p-value.
- Đánh giá mô hình trên chính dữ liệu khớp mà không nói rõ.
