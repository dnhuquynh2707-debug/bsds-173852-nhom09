# 01. Câu hỏi lâm sàng

> Ví dụ đã điền: [01_CLINICAL_QUESTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/01_CLINICAL_QUESTION_TEMPLATE.md)

| Mục đích | Chuyển vấn đề y sinh thành câu hỏi trả lời được |
|---|---|
| Chuẩn đầu ra | CLO1 |
| Hạn | Ý tưởng M1 (tuần 4); hoàn thiện M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)
- Sức khỏe tâm thần ở sinh viên là một vấn đề đáng quan tâm do sinh viên thường phải đối mặt với nhiều áp lực trong quá trình học tập và sinh hoạt. Những yếu tố như chất lượng giấc ngủ, áp lực học tập, áp lực tài chính và đặc điểm nhân khẩu học có thể có mối liên hệ với mức độ xuất hiện các triệu chứng trầm cảm.
- Thang đo PHQ-9 (Patient Health Questionnaire-9) là công cụ được sử dụng để đánh giá mức độ triệu chứng trầm cảm thông qua chín câu hỏi. Tổng điểm PHQ-9 có thể được phân thành năm mức độ: tối thiểu, nhẹ, trung bình, trung bình nặng và nặng.
- Một số nghiên cứu trước đây đã sử dụng bộ dữ liệu PHQ-9 để xây dựng các mô hình học máy nhằm phân loại hoặc dự đoán mức độ triệu chứng trầm cảm. Tuy nhiên, bên cạnh khả năng phân loại, việc phân tích mối liên hệ giữa các yếu tố nhân khẩu học, tâm lý – xã hội với mức độ triệu chứng trầm cảm cũng có ý nghĩa quan trọng.
- Vì vậy, nghiên cứu này tập trung sử dụng phương pháp hồi quy Logistic thứ bậc để đánh giá mối liên hệ giữa các yếu tố được lựa chọn với mức độ triệu chứng trầm cảm, đồng thời kiểm tra các giả định thống kê và đánh giá mức độ phù hợp của mô hình.]
**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)
- Sinh viên: Có thêm thông tin tham khảo về mối liên hệ giữa các yếu tố trong học tập, sinh hoạt và mức độ triệu chứng trầm cảm.
- Nhà trường và bộ phận hỗ trợ sinh viên: Có thêm cơ sở tham khảo khi xây dựng các hoạt động hỗ trợ sức khỏe tinh thần, cải thiện môi trường học tập và nâng cao nhận thức về sức khỏe tâm thần.
- Nhân viên y tế và chuyên gia tâm lý: Có thể tham khảo kết quả nghiên cứu trong việc tìm hiểu các yếu tố liên quan đến triệu chứng trầm cảm ở nhóm sinh viên.
- Nhà nghiên cứu: Có thêm một hướng tiếp cận thống kê để phân tích dữ liệu sức khỏe tâm thần có kết quả phân loại theo thứ bậc.
## Câu hỏi
**Quần thể** (đối tượng và tiêu chí chọn, loại)
- Đối tượng nghiên cứu là sinh viên được ghi nhận trong bộ dữ liệu PHQ-9 Student Depression Dataset phiên bản 6.
- Cỡ mẫu phân tích ban đầu: 682 quan sát.
- Độ tuổi ghi nhận trong dữ liệu: từ 17 đến 26 tuổi.
- Đối tượng được đưa vào phân tích là các quan sát có thông tin về tuổi, giới tính, chất lượng giấc ngủ, áp lực học tập, áp lực tài chính và mức độ triệu chứng trầm cảm.
- Nghiên cứu sử dụng dữ liệu thứ cấp đã được thu thập, không tiến hành tuyển chọn hoặc khảo sát người tham gia mới.
- Do bộ dữ liệu không cung cấp đầy đủ thông tin về quy trình tuyển mẫu và tiêu chí loại trừ ban đầu, nhóm không tự đặt thêm các tiêu chí chọn mẫu ngoài những thông tin có thể xác định từ dữ liệu.
**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)
- Nghiên cứu không có can thiệp điều trị. Các yếu tố được xem xét như những biến phơi nhiễm hoặc yếu tố giải thích gồm:
    + Tuổi (Age): tuổi của người tham gia, tính bằng năm.
    +  Giới tính (Gender): giới tính được ghi nhận trong bộ dữ liệu.
    + Chất lượng giấc ngủ (Sleep Quality): được phân thành bốn mức Good, Average, Bad và Worst.
    + Áp lực học tập (Study Pressure): được phân thành bốn mức Good, Average, Bad và Worst.
    + Áp lực tài chính (Financial Pressure): được phân thành bốn mức Good, Average, Bad và Worst.
- Các biến phân loại được sử dụng theo thứ tự mã hóa và ý nghĩa nhóm đã xác định trong quá trình xử lý dữ liệu. Đối với các biến có thứ bậc, nhóm sẽ xem xét cách đưa vào mô hình phù hợp để tránh giả định rằng khoảng cách giữa các mức là bằng nhau.
**So sánh** (nhóm hoặc phương pháp tham chiếu)
- Nghiên cứu so sánh mức độ triệu chứng trầm cảm giữa các nhóm có đặc điểm phơi nhiễm khác nhau.
- Các nhóm tham chiếu dự kiến:
    + Giới tính: Nam là nhóm tham chiếu.
    + Chất lượng giấc ngủ: Good là nhóm tham chiếu.
    + Áp lực học tập: Good là nhóm tham chiếu.
    + Áp lực tài chính: Good là nhóm tham chiếu.
    + Tuổi: được xem xét như biến định lượng.
- Các nhóm còn lại được so sánh với nhóm tham chiếu tương ứng để đánh giá mối liên hệ với mức độ triệu chứng trầm cảm.
**Kết cục** (biến đo, đơn vị, thời điểm)
- Kết cục chính là mức độ triệu chứng trầm cảm được ghi nhận qua biến PHQ_Severity, xây dựng từ tổng điểm thang đo PHQ-9.
- Biến kết quả có năm mức thứ bậc:
Biến kết quả có năm mức thứ bậc:

| Mã hóa | Mức độ triệu chứng | Khoảng điểm PHQ-9 |
| :---: | :--- | :---: |
| 1 | Minimal – Tối thiểu | 0–4 |
| 2 | Mild – Nhẹ | 5–9 |
| 3 | Moderate – Trung bình | 10–14 |
| 4 | Moderately severe – Trung bình nặng | 15–19 |
| 5 | Severe – Nặng | 20–27 |
- Công cụ đo lường: PHQ-9.
- Đơn vị kết quả: mức độ thứ bậc gồm năm nhóm; tổng điểm PHQ-9 được tính theo thang điểm từ 0 đến 27.
- Thời điểm: sử dụng kết quả khảo sát được ghi nhận trong bộ dữ liệu có sẵn.
Lưu ý: PHQ-9 đánh giá mức độ triệu chứng thông qua công cụ sàng lọc, không thay thế chẩn đoán lâm sàng về trầm cảm..
**Câu hỏi nghiên cứu** (một câu hỏi chính)
- Các yếu tố nhân khẩu học (tuổi, giới tính) và tâm lý – xã hội (chất lượng giấc ngủ, áp lực học tập, áp lực tài chính) có mối liên hệ như thế nào với mức độ triệu chứng trầm cảm ở sinh viên được ghi nhận trong bộ dữ liệu PHQ-9, khi phân tích bằng mô hình hồi quy Logistic thứ bậc?

## Giả thuyết và tác động
**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)
Nghiên cứu sử dụng mô hình hồi quy Logistic thứ bậc để đánh giá mối liên hệ giữa các yếu tố độc lập và mức độ triệu chứng trầm cảm.
Gọi các hệ số hồi quy tương ứng với các yếu tố giải thích là:
$$\beta_{\text{Age}},\ \beta_{\text{Gender}},\ \beta_{\text{Sleep}},\ \beta_{\text{Study}},\ \beta_{\text{Financial}}$$
Giả thuyết không (H0): Sau khi điều chỉnh đồng thời các yếu tố trong mô hình, các yếu tố nhân khẩu học và tâm lý – xã hội được lựa chọn không có mối liên hệ thống kê với mức độ triệu chứng trầm cảm.
$$
H_0: \beta_{\text{Age}} = \beta_{\text{Gender}} = \beta_{\text{Sleep}} = \beta_{\text{Study}} = \beta_{\text{Financial}} = 0
$$
Giả thuyết đối (Ha): Có ít nhất một hệ số hồi quy khác 0, cho thấy ít nhất một yếu tố được đưa vào mô hình có mối liên hệ thống kê với mức độ triệu chứng trầm cảm sau khi điều chỉnh các yếu tố còn lại.
$$
H_a: \text{Có ít nhất một } \beta_j \neq 0
$$
Mức ý nghĩa thống kê dự kiến:
$$
\alpha = 0{,}05
$$
- Đối với từng yếu tố, nhóm tiếp tục xem xét hệ số hồi quy, tỷ số odds (OR), khoảng tin cậy 95% và p-value để đánh giá chiều hướng, mức độ và ý nghĩa thống kê của mối liên hệ]
**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)
- Nghiên cứu kỳ vọng:
    + Xác định được những yếu tố có mối liên hệ thống kê với mức độ triệu chứng trầm cảm trong bộ dữ liệu.
    + Đánh giá chiều hướng và mức độ liên hệ của từng yếu tố sau khi điều chỉnh các yếu tố còn lại.
    + Làm rõ khả năng sử dụng hồi quy Logistic thứ bậc trong phân tích kết quả sức khỏe tâm thần có nhiều mức độ được sắp xếp theo thứ tự.
    + Bổ sung góc nhìn phân tích thống kê bên cạnh các nghiên cứu trước tập trung chủ yếu vào bài toán phân loại bằng học máy.
    + Cung cấp thông tin tham khảo cho các nghiên cứu tiếp theo về sức khỏe tâm thần ở sinh viên.
    + Kết quả chỉ phản ánh mối liên hệ thống kê trong bộ dữ liệu được phân tích, không chứng minh quan hệ nhân quả và không được sử dụng để chẩn đoán trầm cảm cho từng cá nhân.]
## Tiêu chí đạt

- Câu hỏi có đủ quần thể, phép đo, so sánh, kết cục.
- Giả thuyết hoặc đại lượng ước lượng kiểm tra được.

## Lỗi thường gặp

- Câu hỏi quá rộng.
- Dùng ngôn ngữ nhân quả cho thiết kế quan sát.
