# 05. Kế hoạch phân tích thống kê (SAP)

> Ví dụ đã điền: [05_STATISTICAL_ANALYSIS_PLAN.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/05_STATISTICAL_ANALYSIS_PLAN.md)

| Mục đích | Định trước phân tích để tránh p-hacking |
|---|---|
| Chuẩn đầu ra | CLO3, CLO4, CLO5 |
| Hạn | M2 (tuần 8), **trước** phân tích chính thức; thay đổi ghi ở M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Biến và phương pháp
**Biến kết cục** (tên cột, kiểu, đơn vị)
- Biến kết cục: PHQ_Severity.
- Kiểu biến: biến phân loại thứ bậc (ordinal categorical variable), gồm 5 mức:
1 : Minimal.
2 : Mild.
3 : Moderate.
4 : Moderately severe.
5 : Severe.
- Các mức được sắp xếp theo thứ tự tăng dần về mức độ triệu chứng trầm cảm.
- Biến này không có đơn vị đo riêng; được phân loại dựa trên tổng điểm PHQ-9 theo quy tắc của bộ dữ liệu.
- PHQ-9 là công cụ sàng lọc và đánh giá mức độ triệu chứng, không được xem là chẩn đoán lâm sàng trong nghiên cứu này.
**Biến giải thích và gây nhiễu** (lý do chọn)
- Các biến giải thích dự kiến:

| Tên biến | Kiểu biến | Lý do lựa chọn |
| :--- | :--- | :--- |
| `Age` | Định lượng | Xem xét sự khác biệt về mức độ triệu chứng theo độ tuổi. |
| `Gender` | Phân loại | Xem xét mối liên hệ giữa giới tính và mức độ triệu chứng. |
| `Sleep Quality` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa chất lượng giấc ngủ và mức độ triệu chứng. |
| `Study Pressure` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa áp lực học tập và mức độ triệu chứng. |
| `Financial Pressure` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa áp lực tài chính và mức độ triệu chứng. |
- Age và Gender được xem là các yếu tố nhân khẩu học cần đưa vào mô hình để điều chỉnh khi phân tích các yếu tố tâm lý – xã hội.
- Sleep Quality, Study Pressure và Financial Pressure là các yếu tố tâm lý – xã hội được lựa chọn theo mục tiêu nghiên cứu và các biến có sẵn trong bộ dữ liệu.
- Các biến phân loại được mã hóa theo đúng nhãn và thứ tự giá trị trong dữ liệu gốc. Với biến thứ bậc, cần kiểm tra thứ tự mã hóa trước khi đưa vào mô hình.
- Không đưa PHQ_Total và các biến câu hỏi thành phần PHQ1–PHQ9 vào nhóm biến giải thích vì chúng trực tiếp tham gia xác định PHQ_Severity, có thể gây rò rỉ thông tin và làm sai lệch diễn giải.
- Sleep Quality có nội dung liên quan đến triệu chứng ngủ trong câu hỏi PHQ-9. Vì vậy, nhóm sẽ xem xét khả năng chồng lấp nội dung khi diễn giải và thực hiện phân tích độ nhạy khi loại biến này khỏi mô hình.
- Do dữ liệu là dữ liệu quan sát cắt ngang, các kết quả chỉ được diễn giải là mối liên hệ thống kê, không kết luận quan hệ nhân quả.
**Phương pháp chính** (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy)
1. Thống kê mô tả
- Biến định lượng Age: trình bày trung bình và độ lệch chuẩn nếu phân phối phù hợp; đồng thời có thể trình bày trung vị và khoảng tứ phân vị nếu phân phối lệch.
- Biến phân loại: trình bày tần số và tỷ lệ phần trăm.
- Trình bày phân bố của 5 mức PHQ_Severity bằng bảng và biểu đồ.
2. Phân tích mối liên hệ ban đầu
- Sử dụng bảng chéo và kiểm định Chi-square và Kiểm định tương quan hạng Spearman để khảo sát mối liên hệ giữa các biến phân loại.
- Nếu tần số kỳ vọng trong các ô quá nhỏ, xem xét kiểm định Fisher hoặc phương pháp phù hợp.
- Với biến định lượng Age, khảo sát sự khác biệt giữa các nhóm PHQ_Severity bằng phương pháp phù hợp với phân phối dữ liệu.
- Kết quả phân tích ban đầu mang tính mô tả và thăm dò, không dùng p-value đơn biến làm tiêu chí duy nhất để quyết định đưa biến vào mô hình.
3. Phân tích chính: hồi quy Logistic thứ bậc (Ordinal Logistic Regression)
- Biến phụ thuộc: PHQ_Severity.
- Biến độc lập: Age, Gender, Sleep Quality, Study Pressure, Financial Pressure.
- Mục tiêu: đánh giá mối liên hệ giữa các yếu tố giải thích và khả năng thuộc nhóm có mức độ triệu chứng trầm cảm cao hơn.
- Trình bày hệ số hồi quy, odds ratio (OR), khoảng tin cậy 95% và p-value.
- Sử dụng mức ý nghĩa thống kê hai phía α = 0,05.
- Diễn giải OR theo chiều mã hóa của biến kết cục và quy ước của mô hình. OR lớn hơn 1 thể hiện odds thuộc nhóm mức độ cao hơn tăng, nếu mô hình được thiết lập theo quy ước đó.
- Không chỉ dựa vào p-value; cần xem xét độ lớn hiệu ứng, khoảng tin cậy và ý nghĩa thực tiễn.
**Giả định và cách kiểm tra** (độc lập, phân phối, phương sai, tỷ lệ nguy cơ)
- Tính độc lập của quan sát: mỗi dòng dữ liệu được xem là một quan sát độc lập. Kiểm tra dữ liệu trùng lặp và cấu trúc dữ liệu trước khi phân tích. Nếu có thông tin cho thấy nhiều quan sát thuộc cùng một cá nhân hoặc cụm, cần xem xét ảnh hưởng đến giả định độc lập.
- Thứ tự của biến kết cục: xác nhận PHQ_Severity có đúng thứ tự từ Minimal đến Severe trước khi xây dựng mô hình.
- Giả định proportional odds (tỷ lệ odds): kiểm tra giả định rằng ảnh hưởng của biến giải thích là nhất quán qua các ngưỡng phân chia của biến kết cục. Nếu không thỏa mãn, không diễn giải mô hình như mô hình proportional odds thông thường mà không có lưu ý.
- Đa cộng tuyến: kiểm tra tương quan giữa các biến giải thích và chỉ số VIF hoặc phương pháp phù hợp. Nếu có đa cộng tuyến đáng kể, xem xét lại cách đưa biến vào mô hình và ghi rõ quyết định.
- Dạng quan hệ của biến tuổi: kiểm tra tính phù hợp của giả định tuyến tính trên thang log-odds đối với Age. Nếu không phù hợp, xem xét biểu diễn biến tuổi bằng dạng phù hợp hơn và ghi nhận thay đổi.
- Tần số các nhóm: kiểm tra số lượng quan sát ở từng mức kết cục và các nhóm biến giải thích để phát hiện nhóm quá ít quan sát hoặc nguy cơ ước lượng không ổn định.
- Phân phối chuẩn và phương sai đồng nhất: không phải là giả định bắt buộc của hồi quy Logistic thứ bậc. Các kiểm tra này chỉ được thực hiện khi cần dùng những phương pháp thống kê khác có yêu cầu tương ứng.
## Cỡ mẫu và dự phòng
**Cỡ mẫu và lực kiểm định** (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)
- Cỡ mẫu theo nguồn dữ liệu: 682 quan sát.
- Đây là cỡ mẫu có sẵn của bộ dữ liệu, không phải cỡ mẫu được nhóm tuyển chọn trực tiếp.
- Mức ý nghĩa thống kê dự kiến: α = 0,05, kiểm định hai phía.
- Do nghiên cứu sử dụng dữ liệu thứ cấp có cỡ mẫu cố định, nhóm không đặt mục tiêu tuyển thêm mẫu để đạt lực kiểm định mong muốn.
- Không tính lực kiểm định hậu nghiệm dựa trên p-value của mô hình đã chạy. Nhóm tập trung báo cáo khoảng tin cậy 95%, độ chính xác của ước lượng và những giới hạn liên quan đến cỡ mẫu.
- Đặc biệt chú ý đến nhóm Severe có số quan sát ít hơn các nhóm còn lại, vì điều này có thể ảnh hưởng đến độ ổn định của ước lượng mô hình.
**Phân tích thay thế và độ nhạy** (phương án khi vi phạm giả định)
- Nếu giả định proportional odds không được đáp ứng, xem xét sử dụng hồi quy Logistic thứ bậc tổng quát hoặc hồi quy Logistic đa thức.
- Nếu mô hình không hội tụ hoặc kết quả không ổn định, kiểm tra lại cách mã hóa biến, tần số các nhóm và đa cộng tuyến.
- Thực hiện phân tích độ nhạy bằng cách so sánh mô hình có và không có biến `Sleep Quality`.
- Mọi thay đổi phương pháp đều được ghi nhận và giải thích trong báo cáo.
**Đa so sánh** (cách kiểm soát)
- Phân tích chính được xác định trước là một mô hình hồi quy Logistic thứ bậc với 5 biến giải thích đã nêu.
- Mức ý nghĩa α = 0,05 được áp dụng cho các kiểm định trong mô hình chính.
- Các phân tích đơn biến và phân tích độ nhạy được xem là phân tích hỗ trợ, không thay thế kết quả của mô hình chính.
- Khi thực hiện nhiều kiểm định thăm dò giữa các biến, nhóm xem xét điều chỉnh p-value bằng phương pháp Holm để hạn chế sai lầm loại I do đa so sánh.
- Phân biệt rõ kết quả phân tích chính và kết quả thăm dò trong báo cáo; không lựa chọn hoặc chỉ trình bày những kết quả có ý nghĩa thống kê
## Thay đổi so với kế hoạch
**Thay đổi và lý do** (ngày, nội dung, lý do; không sửa đè kế hoạch cũ)
- **2026-12-01 (M3):** Bổ sung mô hình **Partial Proportional Odds (PPO)** sau khi kiểm định Brant cho thấy giả định đường song song (Proportional Odds) của mô hình PO ban đầu bị vi phạm ở cấp độ toàn mô hình (Omnibus χ²(15) = 33,445; p = 0,0041), cụ thể tại hai biến `Gender` (p = 0,0182) và `Financial_Pressure_code` (p = 0,0316).
  - *Lý do:* Cho phép hệ số của hai biến vi phạm thay đổi theo từng ngưỡng mức độ trầm cảm, trong khi vẫn giữ hệ số chung cho các biến còn lại. Kết quả Likelihood Ratio Test (PPO vs. PO) cho thấy mô hình PPO cải thiện độ phù hợp có ý nghĩa thống kê (χ²(12) = 40,3404; p = 0,000063; AIC giảm từ 1704,419 xuống 1688,079).
- **2026-12-01 (M3):** Bổ sung kiểm tra độ nhạy của mô hình sau khi loại bỏ 3 bản ghi trùng hoàn toàn (N = 682 xuống N = 679) để kiểm chứng tính ổn định của kết quả.]
## Tiêu chí đạt
- Phương pháp khớp thiết kế và kiểu dữ liệu.
- Thay đổi sau M2 được ghi riêng.
## Lỗi thường gặp
- Chọn kiểm định sau khi xem p-value.
- Tính lực kiểm định hậu nghiệm từ chính kết quả.
