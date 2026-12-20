# 04. Kế hoạch tái lập

> Ví dụ đã điền: [04_REPRODUCIBILITY_PLAN_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/04_REPRODUCIBILITY_PLAN_TEMPLATE.md)

| Mục đích | Bảo đảm người khác chạy lại được từ dữ liệu thô |
|---|---|
| Chuẩn đầu ra | CLO6 |
| Hạn | Kế hoạch M2; cập nhật M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Quản lý

**Quy ước nhánh và commit** (theo CONTRIBUTING hoặc quy ước riêng)
- Sử dụng Git để quản lý mã nguồn và lịch sử chỉnh sửa.
- Nhánh main chứa phiên bản ổn định của dự án.
- Mỗi thành viên tạo nhánh riêng theo cấu trúc feature/ten-noi-dung, ví dụ: feature/data-cleaning, feature/ordinal-regression.
- Sau khi hoàn thành, thành viên tạo Pull Request để nhóm kiểm tra trước khi hợp nhất vào main.
- Quy ước commit:
    + data: thay đổi liên quan đến dữ liệu và từ điển dữ liệu.
    + analysis: bổ sung hoặc chỉnh sửa phân tích thống kê.
    + docs: cập nhật tài liệu.
    + fix: sửa lỗi.
    + test: bổ sung hoặc sửa kiểm tra.
-Mỗi commit cần mô tả ngắn gọn, đúng nội dung thay đổi. Không đưa dữ liệu cá nhân, mật khẩu hoặc tệp môi trường chứa thông tin nhạy cảm lên Git.
**Môi trường** (phiên bản Python, tệp khoá phiên bản)
- Ngôn ngữ phân tích: Python.
- Môi trường thực hiện: Google Colab hoặc môi trường Python cài đặt trên máy tính.
- Phiên bản Python và các thư viện sử dụng phải được ghi nhận trong quá trình phân tích.
- Các thư viện dự kiến gồm: pandas, numpy, scipy, statsmodels, scikit-learn, matplotlib, seaborn.
- Lưu danh sách phiên bản thư viện đã sử dụng trong requirements.txt để người khác có thể cài đặt lại môi trường.
- Lệnh cài đặt môi trường: pip install -r requirements.txt
- Không phụ thuộc vào các thư viện hoặc tệp chỉ tồn tại trên máy cá nhân mà không được ghi nhận trong repository.
**Từ điển dữ liệu** (vị trí và người cập nhật; xem data/data_dictionary.csv)
- Từ điển dữ liệu được lưu tại data/data_dictionary.csv.
- Nội dung cần mô tả đầy đủ tên biến, ý nghĩa, kiểu dữ liệu, các giá trị có thể nhận, cách mã hóa và vai trò của biến trong phân tích.
- Các biến dự kiến sử dụng gồm: Age, Gender, Sleep Quality, Study Pressure, Financial Pressure và PHQ_Severity.
- Biến phụ thuộc PHQ_Severity cần được mã hóa theo đúng thứ tự mức độ từ Minimal đến Severe để phù hợp với hồi quy Logistic thứ bậc.
- Không sử dụng PHQ_Total hoặc các biến PHQ1–PHQ9 làm biến độc lập để giải thích PHQ_Severity, do các biến này có liên quan trực tiếp đến việc xác định mức độ PHQ-9.
- Người phụ trách xử lý dữ liệu cập nhật từ điển khi có thay đổi. Các thành viên kiểm tra sự thống nhất giữa từ điển dữ liệu, tên cột trong dữ liệu và mã phân tích.
- Không đưa dữ liệu bệnh nhân, dữ liệu hạn chế truy cập hoặc thông tin định danh cá nhân lên GitHub.

## Thực thi

**Trình tự chạy** (lệnh và notebook theo thứ tự)
    Quy trình tái lập dự kiến được thực hiện theo thứ tự:
- Chuẩn bị dữ liệu đầu vào theo nguồn dữ liệu đã công bố. Dữ liệu gốc được lưu riêng trong thư mục data/raw/; không chỉnh sửa trực tiếp dữ liệu gốc.
- Chạy notebook kiểm tra dữ liệu để xác định số quan sát, số biến, kiểu dữ liệu, giá trị thiếu và bản ghi trùng lặp.
- Chạy notebook xử lý dữ liệu để thực hiện các bước làm sạch và mã hóa biến bằng mã nguồn.
- Chạy notebook thống kê mô tả để tổng hợp đặc điểm dữ liệu và phân bố các biến nghiên cứu.
- Chạy notebook hồi quy Logistic thứ bậc để phân tích mối liên hệ giữa các yếu tố nhân khẩu học, tâm lý – xã hội và mức độ triệu chứng trầm cảm.
- Kiểm tra giả định proportional odds và đánh giá mức độ phù hợp của mô hình.
- Tổng hợp hệ số hồi quy, odds ratio, khoảng tin cậy 95%, p-value và các kết quả đánh giá mô hình.
- Xuất các bảng và biểu đồ phục vụ báo cáo vào thư mục outputs/.
- Tên notebook và thứ tự thực tế sẽ được ghi thống nhất trong README.md. Người chạy lại phải thực hiện từ đầu theo đúng trình tự, không phụ thuộc vào các biến hoặc kết quả còn lưu từ phiên chạy trước.
- Trước khi nộp, nhóm thực hiện lệnh kiểm tra theo yêu cầu: python run.py check M4
- Nhóm kiểm tra kết quả, sửa toàn bộ mục được báo lỗi và giải thích các mục chưa kiểm tra trong báo cáo tiến độ M4.
**Hạt giống ngẫu nhiên** (mặc định 42)
- Sử dụng giá trị hạt giống ngẫu nhiên mặc định là 42 đối với các bước phân tích có yếu tố ngẫu nhiên.
- Khai báo hạt giống ở đầu notebook:
import random
import numpy as np

SEED = 42
random.seed(SEED)
np.random.seed(SEED)
- Đối với các thư viện hoặc thuật toán có tham số random_state, sử dụng cùng giá trị 42 khi phù hợp.
- Ghi nhận các bước có sử dụng yếu tố ngẫu nhiên để bảo đảm khả năng đối chiếu kết quả giữa các lần chạy.
**Kết quả chạy lại trên máy sạch** (ai chạy, ngày, kết quả, khác biệt)

[Bạn cùng lớp chạy thử, 13/12/2026, kết quả đúng ]

## Tiêu chí đạt
- Chạy lại được trên môi trường mới; nhóm từ 2 người thì do người không viết mã thực hiện.
## Lỗi thường gặp
- Sửa dữ liệu bằng tay ngoài mã.
- Đường dẫn tuyệt đối trên máy cá nhân.
