# 07. Đánh giá đạo đức

> Ví dụ đã điền: [07_ETHICAL_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/07_ETHICAL_REVIEW_TEMPLATE.md)

| Mục đích | Sàng lọc sớm quyền dùng dữ liệu, rồi đánh giá đầy đủ |
|---|---|
| Chuẩn đầu ra | CLO7 |
| Hạn | Phần A: M2; phần B: M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Phần A. Sàng lọc

**Có dữ liệu về người không** (loại dữ liệu)
- Không có, chỉ có dữ liệu về các biến về nhân khẩu, chất lượng giấc ngủ, áp lực học tập và tài chính. Không thấy có dữ liệu về người trong bộ dữ liệu mà nhóm đi phân tích.

**Quyền sử dụng và chấp thuận** (giấy phép, hội đồng đạo đức, chấp thuận tham gia)
- Nhóm sử dụng bộ dữ liệu công khai PHQ-9 Student Depression Dataset (DOI: 10.17632/kkzjk253cy.6) cho mục đích học tập và nghiên cứu. Nhóm cần tuân thủ điều kiện sử dụng và giấy phép do nguồn dữ liệu quy định. Do sử dụng dữ liệu thứ cấp, nhóm không trực tiếp tuyển người tham gia hoặc thu thập sự đồng thuận mới. Thông tin về phê duyệt đạo đức và đồng thuận của nghiên cứu gốc: chưa xác minh được từ thông tin hiện có.

**Nguy cơ định danh** (biến có thể tái định danh và cách xử lý)
- Dữ liệu có các biến nhân khẩu học và thông tin sức khỏe tâm thần, có thể tạo ra nguy cơ nhận diện gián tiếp khi kết hợp nhiều biến. 
- Nhóm không sử dụng thông tin định danh trực tiếp; không tìm cách xác định danh tính người tham gia; chỉ phân tích và báo cáo kết quả tổng hợp. Không công khai dữ liệu cá nhân hoặc các bản ghi riêng lẻ lên GitHub.

## Phần B. Đánh giá đầy đủ

**Riêng tư và bảo mật** (biện pháp đã thực hiện theo quy định áp dụng)
- Sử dụng bộ dữ liệu công khai PHQ-9 đã được ẩn danh hoàn toàn, không chứa thông tin định danh cá nhân (tên, mã số sinh viên, liên hệ). Không công khai các bản ghi riêng lẻ hoặc dữ liệu gốc chứa thông tin nhạy cảm lên GitHub; toàn bộ phân tích được thực hiện trên tệp tổng hợp.

**Công bằng và sai lệch** (kết quả theo phân nhóm, giới hạn cỡ mẫu phân nhóm)

- Mô hình đã đưa biến giới tính và độ tuổi vào phân tích để kiểm tra sự khác biệt theo phân nhóm. Tuy nhiên, dữ liệu có thể còn thiên lệch do thu thập thuận tiện trên một nhóm sinh viên nhất định và giả định đường song song bị vi phạm ở biến giới tính và áp lực tài chính (đã khắc phục một phần bằng mô hình PPO). Cỡ mẫu ở một số phân nhóm mức độ trầm cảm nặng còn nhỏ nên cần thận trọng khi khái quát hóa.

**An toàn khi triển khai** (vai trò hỗ trợ, giám sát của người chuyên môn)

- Kết quả nghiên cứu và mô hình chỉ đóng vai trò tham khảo, hỗ trợ sàng lọc ban đầu yếu tố nguy cơ, hoàn toàn không thay thế chẩn đoán lâm sàng. Mọi ứng dụng thực tế liên quan đến đánh giá và can thiệp trầm cảm đều phải có sự giám sát và đánh giá trực tiếp từ bác sĩ hoặc chuyên gia tâm lý.

## Tiêu chí đạt

- Phần A hoàn thành trước khi phân tích dữ liệu về người.

## Lỗi thường gặp

- Cho rằng bỏ tên là đã ẩn danh.
- Kết luận công bằng từ phân nhóm quá nhỏ.
