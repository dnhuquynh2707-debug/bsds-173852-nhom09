# Khai báo sử dụng AI

> Ví dụ đã điền: [AI_USAGE_DECLARATION.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/AI_USAGE_DECLARATION.md)

Nếu không dùng, thay toàn bộ bảng bằng câu: "Không sử dụng công cụ AI tạo sinh khi thực hiện bài nộp này."
| Công cụ và phiên bản | Ngày | Mục đích | Phần bị ảnh hưởng | Cách kiểm chứng | Sai sót đã phát hiện |
|---|---|---|---|---|---|
| Gemini | 15/09/2026 | Mình cần chọn đề tài môn Phương pháp thống kê. Có hướng nào liên quan đến giấc ngủ và sức khỏe tinh thần của sinh viên, đồng thời có dữ liệu công khai không? | Định hướng đề tài | Đối chiếu yêu cầu môn học và nguồn dữ liệu. | Một số hướng ban đầu quá rộng, khó xác định biến nghiên cứu. |
| ChatGPT – GPT-6, theo thông tin phiên sử dụng hiện tại; phiên bản lịch sử cần xác nhận | 15/09/2026 | Nếu nghiên cứu mối liên hệ giữa chất lượng giấc ngủ và trầm cảm ở sinh viên thì nên đặt câu hỏi nghiên cứu như thế nào? | Mục tiêu, câu hỏi nghiên cứu | Đánh giá khả năng trả lời bằng dữ liệu thống kê. | Cần xác định rõ biến kết quả và biến giải thích. |
| Gemini | 15/09/2026 | Ngoài giấc ngủ, những yếu tố nào thường được nghiên cứu cùng với tình trạng trầm cảm ở sinh viên? | Lựa chọn biến | Đối chiếu các bài báo đã công bố. | Một số yếu tố được gợi ý không có trong dữ liệu dự kiến. |
| ChatGPT | 15/09/2026 | Mình muốn đưa thêm áp lực học tập và áp lực tài chính vào đề tài. Bạn xem hướng này có hợp lý và có bị quá rộng không? | Phạm vi nghiên cứu | Kiểm tra khả năng đo lường các yếu tố. | Cần giới hạn phạm vi theo các biến có thể thu thập. |
| Gemini | 20/09/2026 | Tìm giúp mình các nghiên cứu về chất lượng giấc ngủ và triệu chứng trầm cảm ở sinh viên, ưu tiên bài có phương pháp thống kê rõ ràng. | Tổng quan tài liệu | Kiểm tra DOI và bài báo gốc. | Một số nghiên cứu không đúng đối tượng sinh viên. |
| ChatGPT | 20/09/2026 | Mình gửi bài báo này, bạn giải thích giúp mục tiêu, cỡ mẫu, biến nghiên cứu và phương pháp thống kê họ sử dụng. | Tổng quan nghiên cứu | Đọc đối chiếu nội dung bài báo. | Cần phân biệt kết quả nghiên cứu với nhận định trong phần thảo luận. |
| NotebookLM | 20/09/2026 | Tổng hợp các bài mình đã tải lên thành bảng gồm tác giả, năm, cỡ mẫu, biến và phương pháp phân tích. | Bảng tổng quan tài liệu | Mở lại tài liệu gốc để kiểm tra. | Một số thông tin trong bản tóm tắt còn thiếu. |
| ChatGPT | 20/09/2026 | Từ những nghiên cứu này, có điểm nào chưa được làm rõ để mình có thể phát triển thành hướng nghiên cứu riêng không? | Khoảng trống nghiên cứu | So sánh mục tiêu, đối tượng và hạn chế của các bài báo. | Không thể coi mọi gợi ý của AI là khoảng trống đã được xác nhận. |
| Gemini | 27/09/2026 | Tìm bộ dữ liệu công khai về trầm cảm ở sinh viên, có thông tin về PHQ-9, giấc ngủ và áp lực học tập. | Lựa chọn dữ liệu | Kiểm tra trang dữ liệu và tài liệu đi kèm. | Một số bộ dữ liệu không có đủ biến cần thiết. |
| ChatGPT | 27/09/2026 | Mình tìm được PHQ-9 Student Depression Dataset, bạn xem giúp dữ liệu này có phù hợp với hướng nghiên cứu không? | Lựa chọn bộ dữ liệu | Kiểm tra mô tả dữ liệu và cấu trúc các cột. | Cần hiểu rõ cách đo lường từng biến trước khi sử dụng. |
| ChatGPT | 27/09/2026 | Với bộ dữ liệu này, nên chọn biến nào làm biến phụ thuộc và biến nào làm biến độc lập? | Mô hình nghiên cứu | Đối chiếu câu hỏi nghiên cứu với dữ liệu thực tế. | Cần tránh chọn biến chỉ vì chúng có sẵn. |
| ChatGPT | 04/10/2026 | Giải thích giúp mình các cột trong bộ dữ liệu, đặc biệt là PHQ Severity, Sleep Quality và Study Pressure. | Khám phá dữ liệu | Đối chiếu tên biến với mô tả nguồn dữ liệu. | Một số tên biến chưa thể hiện đầy đủ ý nghĩa. |
| ChatGPT | 04/10/2026 | Các biến được mã hóa từ 1 đến 4 thì có phải biến định lượng không, hay chỉ là biến thứ bậc? | Phân loại biến | Kiểm tra bản chất thang đo và cách mã hóa. | Dễ nhầm mã số với giá trị định lượng thực sự. |
| ChatGPT | 04/10/2026 | Hướng dẫn mình kiểm tra dữ liệu thiếu, dòng trùng và giá trị
Chúng tôi chịu trách nhiệm hoàn toàn về bài nộp. Không đưa dữ liệu nhận diện được hoặc dữ liệu hạn chế truy cập vào công cụ AI.
