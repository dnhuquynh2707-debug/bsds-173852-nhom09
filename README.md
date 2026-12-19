# Phân tích mối liên hệ giữa các yếu tố nhân khẩu học và tâm lý – xã hội với mức độ triệu chứng trầm cảm ở sinh viên bằng hồi quy Logistic thứ bậc

## 1. Mục tiêu dự án
1.1. Bối cảnh bài toán y sinh
- Sức khỏe tâm thần ở sinh viên là một vấn đề đáng quan tâm do nhóm đối tượng này thường phải đối mặt với nhiều yếu tố áp lực liên quan đến học tập, tài chính và đời sống cá nhân. Các yếu tố này có thể có mối liên hệ với mức độ xuất hiện các triệu chứng trầm cảm.
- Trong nghiên cứu này, nhóm sử dụng thang đo PHQ-9 (Patient Health Questionnaire-9) để phân loại mức độ triệu chứng trầm cảm thành năm mức: tối thiểu, nhẹ, trung bình, trung bình nặng và nặng.
- Thay vì tập trung vào việc xây dựng một thuật toán phân loại nhằm tối đa hóa độ chính xác dự đoán, dự án hướng đến phân tích mối liên hệ giữa các yếu tố nhân khẩu học, chất lượng giấc ngủ, áp lực học tập, áp lực tài chính và mức độ triệu chứng trầm cảm.
1.2. Mục tiêu nghiên cứu
- Mục tiêu tổng quát:
  + Phân tích mối liên hệ giữa các yếu tố nhân khẩu học và tâm lý – xã hội với mức độ triệu chứng trầm cảm ở sinh viên bằng phương pháp hồi quy Logistic thứ bậc.
- Mục tiêu cụ thể:
  + Mô tả đặc điểm của mẫu nghiên cứu và phân bố các biến được lựa chọn.
  + Phân tích mối liên hệ giữa từng yếu tố độc lập với mức độ triệu chứng trầm cảm.
  + Xây dựng mô hình hồi quy Logistic thứ bậc để đánh giá đồng thời mối liên hệ giữa các yếu tố.
  + Kiểm tra giả định proportional odds và đánh giá mức độ phù hợp của mô hình.
  + So sánh các mô hình có cấu trúc biến giải thích khác nhau nhằm đánh giá giá trị bổ sung của từng nhóm yếu tố.
  + Thực hiện phân tích độ nhạy để đánh giá tính ổn định của kết quả.
1.3. Câu hỏi nghiên cứu
- Các yếu tố tuổi, giới tính, chất lượng giấc ngủ, áp lực học tập và áp lực tài chính có mối liên hệ như thế nào với mức độ triệu chứng trầm cảm ở sinh viên?
## 2. Mô tả dữ liệu
2.1. Nguồn gốc dữ liệu
- Nghiên cứu sử dụng bộ dữ liệu công khai:
  + PHQ-9 Student Depression Dataset – Version 6
  + Tác giả: Md Abdullah Ibne Aziz Miraz, Snaholata Mondal và Shahriar Ahmed.
  + Nền tảng lưu trữ: Mendeley Data.
  +  Năm công bố: 2025.
  + Phiên bản: 6.
  + DOI: 10.17632/kkzjk253cy.6.
  + Đường dẫn: https://data.mendeley.com/datasets/kkzjk253cy/6

2.2. Quy mô và đặc điểm dữ liệu
- Bộ dữ liệu gồm 682 quan sát và 16 biến, chứa thông tin khảo sát của sinh viên trong độ tuổi từ 17 đến 26.
- Các nhóm thông tin chính bao gồm:
  + Đặc điểm nhân khẩu học: tuổi và giới tính.
  + Các câu trả lời thuộc thang đo PHQ-9.
  + Tổng điểm PHQ-9 và mức độ triệu chứng trầm cảm.
  + Các yếu tố tâm lý – xã hội: chất lượng giấc ngủ, áp lực học tập và áp lực tài chính.
  + Biến kết quả PHQ_Severity được chia thành năm mức.
2.3. Kiểm tra chất lượng dữ liệu
- Qua kiểm tra ban đầu:
  + Tổng số quan sát: 682.
  + Tổng số biến: 16.
  + Không phát hiện giá trị thiếu.
  + Có 3 bản ghi trùng lặp hoàn toàn.
- Do bộ dữ liệu không cung cấp mã định danh người tham gia, nhóm chưa thể xác định các bản ghi trùng là dữ liệu nhập lặp hay những người tham gia khác nhau có câu trả lời giống hệt nhau. Vì vậy, nhóm giữ lại toàn bộ 682 quan sát trong phân tích chính và dự kiến thực hiện phân tích độ nhạy khi loại các bản ghi trùng.
2.4. Giấy phép và quyền sử dụng
- Bộ dữ liệu được phân phối theo giấy phép Creative Commons Attribution 4.0 International (CC BY 4.0).
- Khi sử dụng, nhóm thực hiện trích dẫn nguồn dữ liệu và ghi nhận tác giả theo yêu cầu của giấy phép.
- Dữ liệu công khai đã được mô tả là loại bỏ thông tin nhận dạng cá nhân. Nhóm chỉ sử dụng dữ liệu cho mục đích học tập và nghiên cứu thống kê.]

## 3. Quy trình làm việc
Dữ liệu thô → `notebooks/01_cleaning` → `02_eda` → `03_inference` → `reports/`.
3.1. Môi trường thực hiện
- Toàn bộ quá trình lập trình và phân tích dữ liệu được thực hiện trên Google Colab, một môi trường lập trình Python trực tuyến dựa trên Jupyter Notebook.
- Google Colab cho phép viết, thực thi mã Python, hiển thị bảng dữ liệu và biểu đồ trực tiếp trên trình duyệt mà không cần cài đặt môi trường Python trên máy tính cá nhân.
- Notebook được lưu trữ trên Google Drive để thuận tiện cho việc quản lý, chỉnh sửa và chia sẻ giữa các thành viên trong nhóm.
3.2. Cấu trúc notebook
- Nhóm tổ chức nội dung phân tích trong một notebook chính:PHQ9_Statistical_Analysis.ipynb.

| Phần | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 1. Introduction | Giới thiệu đề tài, mục tiêu và câu hỏi nghiên cứu | Đang hoàn thiện |
| 2. Import Libraries | Khai báo các thư viện Python | Đang thực hiện |
| 3. Data Loading | Đọc dữ liệu CSV | Đang thực hiện |
| 4. Data Preprocessing | Kiểm tra, xử lý và mã hóa dữ liệu | Đã thực hiện trên Excel, đang tái hiện bằng Python |
| 5. Descriptive Statistics | Thống kê mô tả và trực quan hóa dữ liệu | Đã thực hiện trên jamovi, đang tái hiện bằng Python |
| 6. Association Analysis | Phân tích tương quan Spearman và kiểm định Chi-square | Chưa thực hiện |
| 7. Ordinal Logistic Regression | Xây dựng mô hình hồi quy Logistic thứ bậc | Chưa thực hiện |
| 8. Model Evaluation | Kiểm tra giả định và đánh giá mô hình | Chưa thực hiện |
| 9. Conclusion | Tổng hợp kết quả và kết luận | Chưa thực hiện |
3.2. Các bước phân tích
- Bước 1. Kiểm tra và xử lý dữ liệu
  + Đọc dữ liệu CSV bằng thư viện pandas.
  + Kiểm tra kích thước và cấu trúc dữ liệu.
  + Kiểm tra dữ liệu thiếu, bản ghi trùng và giá trị bất thường.
  + Chuẩn hóa tên các cột.
  + Mã hóa các biến phân loại và biến thứ bậc.
  + Xác định biến phụ thuộc và biến độc lập.
  + Loại các biến có nguy cơ gây rò rỉ thông tin khỏi tập biến giải thích.

- Bước 2. Thống kê mô tả và khám phá dữ liệu
  + Thống kê mô tả biến tuổi.
  + Tính tần số và tỷ lệ phần trăm của các biến phân loại.
  + Xây dựng bảng phân bố mức độ triệu chứng trầm cảm.
  + Trực quan hóa dữ liệu bằng biểu đồ.
  + Nhận xét đặc điểm chung của mẫu nghiên cứu.

- Bước 3. Phân tích thống kê suy luận
  + Sử dụng tương quan Spearman để khảo sát mối liên hệ giữa các biến thứ bậc và biến kết quả.
  + Sử dụng kiểm định Chi-square để khảo sát mối liên hệ giữa giới tính và mức độ triệu chứng trầm cảm.
  + Xây dựng mô hình hồi quy Logistic thứ bậc.
  + Kiểm tra giả định proportional odds.
  + Đánh giá độ phù hợp của mô hình và diễn giải các hệ số hồi quy, OR, khoảng tin cậy 95% và p-value.
  + So sánh các mô hình có cấu trúc biến giải thích khác nhau.
  + Thực hiện phân tích độ nhạy khi phù hợp.

- Bước 4. Tổng hợp và báo cáo kết quả
+ Tổng hợp bảng và biểu đồ từ kết quả phân tích.
+ Trình bày kết quả thống kê.
+ Đối chiếu với các nghiên cứu trước.
+ Thảo luận hạn chế và ý nghĩa của kết quả.
+ Hoàn thiện báo cáo và tài liệu trình bày.]

## 4. Cài đặt và thực thi
Cần Python 3.12 trở lên và Git (hoặc dùng GitHub Codespaces). Chạy được trên Windows, macOS, Linux.

```bash
python run.py setup       # cài đặt, chạy một lần
python run.py data        # lấy hoặc sinh dữ liệu
python run.py analysis    # chạy notebook theo thứ tự
python run.py check       # kiểm tra theo mốc trong project.yml; thêm M1..M4 để chọn mốc
python run.py report      # sinh báo cáo tiến độ
```

Kết quả mỗi mục kiểm tra là `ĐẠT`, `LỖI` hoặc `CHƯA KIỂM TRA`.

## 5. Giới hạn của nghiên cứu
5.1. Giới hạn về dữ liệu
- Cỡ mẫu gồm 682 quan sát, do đó khả năng khái quát kết quả còn phụ thuộc vào tính đại diện của mẫu.
- Để đảm bảo an toàn thông tin bộ không có định danh người khảo sát nên gặp khó khăn trong việc xác minh các bản ghi trùng lặp.
- Các thông tin về giấc ngủ, áp lực học tập và áp lực tài chính được thu thập thông qua khảo sát, có thể chịu ảnh hưởng của sai lệch tự báo cáo.
- Cơ cấu giới tính trong mẫu chưa cân bằng, với nam giới chiếm tỷ lệ cao hơn nữ giới.
5.2. Giới hạn về phương pháp
- Nghiên cứu sử dụng dữ liệu khảo sát có sẵn, do đó không thể xác định quan hệ nhân quả giữa các yếu tố và mức độ triệu chứng trầm cảm.
- Kết quả hồi quy thể hiện mối liên hệ thống kê sau khi điều chỉnh các biến trong mô hình, không đồng nghĩa với tác động nhân quả.
- Mô hình hồi quy Logistic thứ bậc yêu cầu kiểm tra giả định proportional odds. Nếu giả định không được đáp ứng, cần xem xét phương pháp thay thế phù hợp.
- Các biến tâm lý – xã hội được sử dụng theo cách phân loại có sẵn trong bộ dữ liệu, vì vậy kết quả phụ thuộc vào cách định nghĩa và mã hóa các nhóm này.

5.3. Giới hạn về phạm vi ứng dụng
- Kết quả chỉ phản ánh mối liên hệ trong bộ dữ liệu được phân tích, không đại diện mặc nhiên cho toàn bộ sinh viên.
- PHQ-9 là công cụ sàng lọc triệu chứng, không thay thế quy trình chẩn đoán lâm sàng.
- Mô hình nghiên cứu không được sử dụng như một công cụ chẩn đoán hoặc thay thế đánh giá của chuyên gia sức khỏe tâm thần.]

## Lộ trình nộp

| Mốc | Tuần | Biểu mẫu và sản phẩm |
|---|---|---|
| M1 | 4 | `01` bản ý tưởng |
| M2 | 8 | `01`, `02`, `03`, `05`, kế hoạch `04`, sàng lọc đạo đức `07` phần A |
| M3 | 12 | Cập nhật `04`, `05`; nháp `06` |
| M4 | 15 | `06`, `07` đầy đủ, `08`, khai báo AI, sổ tuyên bố |

Trường cần điền có dạng `[ĐIỀN Mx: ...]`, trong đó `Mx` là mốc phải hoàn thành. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

Xem [CONTRIBUTING.md](CONTRIBUTING.md), [rubric](docs/RUBRIC.md) và [checklist nộp bài](docs/SUBMISSION_CHECKLIST.md).

## Chuyển dự án thành case study
Điền `reports/case_study/`, rồi chạy `python run.py export`. Script từ chối nếu thiếu: đồng ý công bố của mọi thành viên; dữ liệu được phép phân phối lại; `python run.py check M4` đạt toàn bộ; giảng viên duyệt. Dự án không bắt buộc trở thành case study.

Mã ghi hình và kết quả phải lấy đường dẫn từ `src/paths.py` (`FIGURES`, `REPORT`) để chạy được trong gói đã xuất.

## Giấy phép
Mã nguồn của mẫu: MIT (`LICENSE`). Biểu mẫu và tài liệu: CC BY 4.0 (`LICENSE-docs`). Chi tiết: [LICENSE_NOTES.md](LICENSE_NOTES.md).
