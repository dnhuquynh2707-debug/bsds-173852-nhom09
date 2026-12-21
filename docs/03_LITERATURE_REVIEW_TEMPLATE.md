# 03. Tổng quan y văn

> Ví dụ đã điền: [03_LITERATURE_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/03_LITERATURE_REVIEW_TEMPLATE.md)

| Mục đích | Tổng hợp bằng chứng với trích dẫn đã kiểm chứng |
|---|---|
| Chuẩn đầu ra | CLO1, CLO7 |
| Hạn | M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Tìm kiếm

**Chiến lược tìm kiếm** (từ khoá, toán tử Boolean, cơ sở dữ liệu, ngày tìm)
- Từ khóa chính: student depression, depressive symptoms, university students, PHQ-9, sleep quality, academic stress, financial stress, social support.
- Toán tử Boolean:
  - AND: kết hợp các nhóm từ khóa, ví dụ student AND depression AND sleep quality.
  - OR: mở rộng từ khóa đồng nghĩa, ví dụ depression OR depressive symptoms.
  - NOT: loại trừ những chủ đề không phù hợp khi cần thiết.
- Cơ sở dữ liệu: Google Scholar, PubMed, Semantic Scholar và Mendeley Data.
- Thời gian tìm kiếm: từ ngày 15/9/2026.
- Tiêu chí lựa chọn: ưu tiên nghiên cứu trên sinh viên hoặc người trẻ, có đánh giá triệu chứng trầm cảm bằng PHQ-9, DASS hoặc thang đo phù hợp; có thông tin về các yếu tố liên quan và phương pháp phân tích thống kê.

**Công cụ AI đã dùng** (công cụ, mục đích; ghi vào prompts/)
Chat GPT giúp tìm chủ đề liên quan, NotebookLM để đọc và phân tích báo, Gemini để tìm kiếm thêm kiến thức liên quan.

**Cách kiểm chứng trích dẫn** (đối chiếu thủ công tác giả, năm, DOI, số liệu gốc)
- Nhóm thực hiện kiểm chứng theo các bước:
1. Truy cập bài báo hoặc trang dữ liệu gốc, ưu tiên trang nhà xuất bản, PubMed và kho dữ liệu chính thức.
2. Đối chiếu tên tác giả, năm xuất bản, tên bài báo và DOI.
3. Đọc phần phương pháp để xác định thiết kế nghiên cứu, cỡ mẫu và phương pháp thống kê.
4. Đối chiếu trực tiếp bảng kết quả để kiểm tra OR/AOR, β, khoảng tin cậy 95%, p-value và các chỉ số liên quan.
5. Không tự suy diễn chỉ số mà bài báo không công bố; ghi rõ “Không báo cáo” hoặc “Chưa xác minh”.

## Bằng chứng

**Ma trận bằng chứng** (bảng: Tác giả/Năm, Thiết kế, Cỡ mẫu, Phương pháp, Kết quả chính, Hạn chế, DOI)
| STT | Tác giả/Năm | Thiết kế nghiên cứu | Cỡ mẫu | Phương pháp thống kê | Kết quả chính | Hạn chế | DOI |
| :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | Hoteit et al. (2024) | Nghiên cứu cắt ngang về sức khỏe tâm thần và lối sống của sinh viên trong đại dịch COVID-19 | 329 | Thống kê mô tả, phân tích hai biến, hồi quy logistic đa biến | Nghiên cứu đánh giá các vấn đề sức khỏe tâm thần, bao gồm triệu chứng trầm cảm bằng PHQ-9, lo âu bằng BAI và stress bằng PSS-10; xem xét mối liên hệ với đặc điểm cá nhân và lối sống. | Khảo sát trong bối cảnh COVID-19; phạm vi mẫu và phương pháp lấy mẫu hạn chế khả năng khái quát hóa. | `10.1371/journal.pone.0302265` |
| 2 | Heumann et al. (2024) – C19 GSWS | Nghiên cứu cắt ngang tại 5 trường đại học ở Đức | 6.996 | Thống kê mô tả, hồi quy logistic đa biến | Tỷ lệ triệu chứng trầm cảm khoảng 29%, lo âu 32%. Khó khăn tài chính và thiếu người đáng tin cậy có liên quan đến các triệu chứng tâm lý. Người có bệnh nền có odds báo cáo triệu chứng trầm cảm cao hơn (OR đến 1,98; KTC 95%: 1,01–3,88). | Dữ liệu thu thập trong giai đoạn COVID-19; sử dụng PHQ-2 và CES-D-8 nên không hoàn toàn tương đương với nghiên cứu dùng PHQ-9 đầy đủ. | `10.3389/fpubh.2024.1459501` |
| 3 | Su et al. (2024) | Bài mô tả bộ dữ liệu (Data Descriptor) về đánh giá tâm lý và thời gian phản hồi | 24.292 | Thống kê mô tả, phân tích các thang đo và thời gian phản hồi | Bộ dữ liệu có PHQ-9, GAD-7, ISI và PSS. Phân bố mức PHQ-9 được ghi nhận trong bảng dữ liệu: tối thiểu 69,51%; nhẹ 25,07%; vừa 3,94%; vừa-nặng 1,08%; nặng 0,40%. | Bài chủ yếu giới thiệu bộ dữ liệu, không phải nghiên cứu hồi quy xác định các yếu tố liên quan đến trầm cảm. Cần kiểm tra các biến giải thích có sẵn trước khi tái phân tích. | `10.1038/s41597-024-03888-8` |
| 4 | Syeed et al. (2024) | Công bố bộ dữ liệu sức khỏe tâm thần của sinh viên Bangladesh | 2.028 | Bài công bố dữ liệu; nhóm nghiên cứu có thể thực hiện mô tả, tương quan hoặc hồi quy trên dữ liệu gốc | Bộ dữ liệu có các thang đo PHQ-9, GAD-7 và PSS-10, thu thập từ sinh viên thuộc 15 trường đại học. | Không nên coi tương quan và hồi quy là phương pháp tác giả đã thực hiện nếu chưa xác nhận trong bài gốc. Cần kiểm tra codebook và cách mã hóa biến. | `10.6084/m9.figshare.25771164` |
| 5 | Hossain et al. (2022) | Nghiên cứu cắt ngang về sức khỏe tâm lý sinh viên sau thời gian đóng cửa trường đại học kéo dài tại Bangladesh | 465 mẫu phân tích | Chi-square, hồi quy logistic đa biến | Tỷ lệ trầm cảm 54,6% và lo âu 53,5%. Sinh viên trường tư so với trường công có AOR = 2,009 (KTC 95%: 1,207–3,344; p = 0,007). Sống xa gia đình có AOR = 1,577 (KTC 95%: 1,019–2,439; p = 0,041). | Khảo sát trực tuyến và trong bối cảnh COVID-19; cần lưu ý số người tham gia ban đầu khác với số mẫu cuối cùng được phân tích. | `10.1371/journal.pgph.0000315` |
| 6 | Nahar et al. (2023) | Bài công bố bộ dữ liệu về tỷ lệ và yếu tố liên quan đến vấn đề sức khỏe tâm thần ở nữ sinh viên Bangladesh | 451 | Thống kê mô tả, Chi-square và phân tích các thang đo | Trầm cảm 204/451 (45,23%); lo âu 312/451 (69,18%); cô đơn 252/451 (55,88%). Sử dụng PHQ-9, GAD-7 và UCLA-3. | Chỉ khảo sát nữ sinh viên nên không thể đánh giá sự khác biệt giữa hai giới. Đây là bài công bố dữ liệu, không nên nhầm các tỷ lệ mô tả với kết quả hồi quy. | `10.1016/j.dib.2023.109203` |
| 7 | Miraz et al. (2025) | Bản ghi bộ dữ liệu PHQ-9 Student Depression Dataset | 682 | Chưa có mô hình phân tích yếu tố liên quan được công bố trong bản ghi; có thể tái phân tích bằng thống kê mô tả, tương quan và hồi quy | Bộ dữ liệu gồm điểm PHQ-9 và các biến nhân khẩu học, tâm lý – xã hội. Biến kết quả có thể được phân loại thành 5 mức độ nghiêm trọng của triệu chứng trầm cảm. | Đây là bản ghi dữ liệu, không phải bài nghiên cứu độc lập đã công bố kết quả hồi quy. Cần kiểm tra nguồn gốc, cách đo lường và mã hóa các biến độc lập. | `10.17632/kkzjk253cy.6` |
| 8 | Worsley et al. (2024) | Nghiên cứu cắt ngang về các yếu tố học tập và ngoài học tập liên quan đến khó khăn sức khỏe tâm thần | 3.817 | Hồi quy phân cấp, hệ số hồi quy β và mức tăng R² (ΔR²) | Bảng dữ liệu hiện tại ghi điểm trầm cảm trung bình 10,95 ± 6,33 và R² = 0,46. Nghiên cứu xem xét vai trò của các yếu tố học tập, nhận diện xã hội và cô lập xã hội. | Nghiên cứu đã xét nhiều nhóm yếu tố trong bối cảnh COVID-19. Các con số đóng góp phương sai của từng nhóm cần đối chiếu bảng hồi quy gốc trước khi trích dẫn chính thức. | `10.3389/fpubh.2024.1441176` |
| 9 | Al-Amin et al. (2025) | Nghiên cứu cắt ngang về các yếu tố ảnh hưởng đến sức khỏe tâm thần sinh viên tại Bangladesh | Chưa xác minh chắc chắn cỡ mẫu phân tích cuối cùng | Thống kê mô tả, hồi quy logistic nhị phân | Tỷ lệ trầm cảm nhẹ 39,8%, nặng 8,3%. Giới nữ có COR = 0,591 (p = 0,023) trong phân tích thô. | Chưa xác định chính xác cỡ mẫu cuối cùng và các AOR. COR là OR thô, không phải hệ số đã điều chỉnh các yếu tố gây nhiễu. | `10.1136/bmjopen-2024-097745` |
| 10 | Huynh et al. (2025) | Nghiên cứu cắt ngang về tỷ lệ và yếu tố liên quan đến vấn đề sức khỏe tâm thần ở sinh viên Việt Nam thuộc các khối ngành | 572 | Hồi quy tuyến tính, ICC và thống kê mô tả | Tỷ lệ trầm cảm 33,4%, lo âu 47,4%, stress 28,3%. Các yếu tố được báo cáo gồm không tập thể dục thường xuyên (β = 2,15; p = 0,037), không hài lòng quan hệ gia đình (β = 8,42; p = 0,023) và không hài lòng cố vấn học tập (β = 16,08; p < 0,001). | Phạm vi mẫu tại một số cơ sở đào tạo, chưa đại diện toàn bộ sinh viên Việt Nam. Cần xem bảng hồi quy gốc để xác định chính xác biến kết quả tương ứng với từng hệ số β. | `10.4103/ijcm.ijcm_810_24` |
| 11 | Liu et al. (2023) | Nghiên cứu cắt ngang về mối liên hệ giữa stress học tập và trầm cảm ở sinh viên đại học | 700 | Phân tích trung gian chuỗi và điều tiết | Stress học tập có liên quan đến trầm cảm thông qua cảm xúc tiêu cực và chất lượng giấc ngủ. Hỗ trợ xã hội đóng vai trò điều tiết mối liên hệ giữa cảm xúc tiêu cực và chất lượng giấc ngủ. | Thiết kế cắt ngang không xác định được quan hệ nhân quả. Mô hình trung gian phức tạp, cần thận trọng khi diễn giải các tỷ lệ tác động gián tiếp. | `10.1016/j.actpsy.2023.104014` |
| 12 | Kożybska et al. (2025) | Nghiên cứu cắt ngang tại 3 trường đại học công lập ở Ba Lan | 1.008 | Thống kê mô tả, kiểm định so sánh nhóm, tương quan và hồi quy tuyến tính từng bước | 28,57% sinh viên có triệu chứng trầm cảm ít nhất ở mức nhẹ theo BDI-I. Cô đơn, tuổi, năm học, giới tính, thời gian sử dụng màn hình và hoạt động xã hội có liên quan đến điểm trầm cảm. Mô hình cuối cùng giải thích gần 30% phương sai điểm BDI-I. | Dữ liệu thu thập năm 2018; sử dụng BDI-I thay vì PHQ-9 nên không thể so sánh trực tiếp mức độ trầm cảm giữa hai thang đo. | `10.1038/s41598-025-27728-w` |
| 13 | Pham et al. (2019), Việt Nam | Cắt ngang; sinh viên Y khoa Đại học Y Hà Nội | 494 | Chi-square; hồi quy Poisson đa biến, PR và KTC 95% | Tỷ lệ trầm cảm tự báo cáo 15,2%. Gánh nặng tài chính liên quan đến trầm cảm (PR = 1,95; KTC 95%: 1,39–2,73). Động lực học tập không tự chủ cũng có liên quan (PR = 2,62; KTC 95%: 1,68–4,07). | Chỉ nghiên cứu sinh viên Y khoa; dữ liệu cá nhân không công khai do hạn chế đạo đức. | `https://doi.org/10.1371/journal.pone.0221432` |
| 14 | Nomura et al. (2022), Nhật Bản | Theo dõi dọc hai thời điểm, cách nhau khoảng một năm | 872\* | Hồi quy Logistic đa biến; OR và KTC 95% | Trong nhóm chưa có triệu chứng trầm cảm mức vừa tại thời điểm đầu, 103/872 sinh viên (11,8%) xuất hiện triệu chứng mức vừa ở thời điểm sau. Bất ổn tài chính (OR = 3,10; KTC 95%: 1,49–6,48) và lo ngại về kết quả học tập (OR = 3,49; KTC 95%: 1,71–7,15) là các yếu tố liên quan. | Chỉ một trường đại học; dữ liệu trong đại dịch; kết quả trầm cảm được phân thành nhị phân khi hồi quy. | `10.3389/fpsyg.2022.863300` |
| 15 | Venguidesvarane et al. (2026), Ấn Độ | Cắt ngang; sinh viên các ngành sức khỏe | 470 | Tương quan Pearson; hồi quy tuyến tính đa biến; VIF; phân tích trung gian Bootstrap 5.000 lần; phân tích độ nhạy | Áp lực cảm nhận (β = 0,43; p < 0,001) và chất lượng giấc ngủ kém (β = 0,39; p < 0,001) là các yếu tố liên quan độc lập nổi bật với điểm PHQ-9. Chất lượng giấc ngủ giải thích 12,7% mối liên hệ giữa áp lực và triệu chứng trầm cảm. | Nghiên cứu cắt ngang tại một trường; loại trừ người có tiền sử bệnh tâm thần; chưa có tính đại diện rộng. | `10.1186/s12982-026-02938-3` |
| 16 | Yeo et al. (2024), Singapore | Cắt ngang lặp lại qua hai khóa sinh viên năm 2020 và 2021 | 15.177 | Chi-square/Fisher; hồi quy Logistic thứ bậc; kiểm định Brant, Score, LR và Wald; sau đó hồi quy Logistic đa thức | Nghiên cứu sử dụng PHQ-9 phân loại mức độ trầm cảm. Kiểm định hậu ước lượng cho thấy giả định parallel lines không phù hợp; nhóm tác giả chuyển sang mô hình Logistic đa thức để phân tích các yếu tố liên quan. | Không công khai dữ liệu gốc; sinh viên mới nhập học tại một trường; kết quả chịu ảnh hưởng bối cảnh COVID-19. | `10.1186/s12889-024-17866-7` |
**Khoảng trống** (điều y văn chưa trả lời)
- Qua việc tổng hợp các tài liệu, nhóm nhận thấy:
    + Nhiều nghiên cứu đã đề cập đến mối liên hệ giữa triệu chứng trầm cảm với áp lực học tập, chất lượng giấc ngủ, hỗ trợ xã hội và các yếu tố cá nhân.
    + Các nghiên cứu sử dụng nhiều phương pháp khác nhau như hồi quy tuyến tính, logistic nhị phân, hồi quy đa thức và hồi quy thứ bậc.
    + Một số nghiên cứu chỉ tập trung vào tỷ lệ hiện mắc hoặc phân tích từng yếu tố riêng lẻ, chưa làm rõ mối liên hệ đồng thời giữa nhiều nhóm yếu tố.
    + Chưa có nhiều phân tích khai thác trực tiếp bộ dữ liệu PHQ-9 đã lựa chọn để đánh giá đồng thời các yếu tố nhân khẩu học và tâm lý – xã hội theo từng mức độ triệu chứng trầm cảm.
- Từ đó, nhóm định hướng nghiên cứu: Phân tích mối liên hệ giữa các yếu tố nhân khẩu học và tâm lý – xã hội với mức độ triệu chứng trầm cảm ở sinh viên bằng hồi quy Logistic thứ bậc.
- Nghiên cứu dự kiến sử dụng mức độ triệu chứng trầm cảm gồm 5 mức làm biến phụ thuộc; các yếu tố như tuổi, giới tính, chất lượng giấc ngủ, áp lực học tập và áp lực tài chính làm biến độc lập. Nhóm sẽ kiểm tra giả định proportional odds trước khi diễn giải kết quả.
## Tiêu chí đạt
- 100% trích dẫn đã mở nguồn gốc để kiểm tra.
- Có DOI khi tài liệu có DOI.
## Lỗi thường gặp
- Chép trích dẫn do AI sinh ra.
- Trích số liệu từ tóm tắt mà không đọc bài.
