# Báo cáo cuối

Tối đa 3.000 từ, không tính phụ lục.

**Đề tài:** Phân tích các yếu tố ảnh hưởng đến mức độ triệu chứng trầm cảm ở sinh viên bằng phương pháp hồi quy Logistic thứ bậc  
**Nhóm thực hiện:** Đỗ Thị Thuỳ (202414580), Đinh Thị Như Quỳnh (202414568)  
**Giảng viên hướng dẫn:** TS. Trần Anh Vũ, Th.S. Hoàng Quang Huy — Đại học Bách khoa Hà Nội

---

## Tóm tắt

Nghiên cứu này phân tích mối liên hệ giữa các yếu tố nhân khẩu học (tuổi, giới tính), chất lượng giấc ngủ, áp lực học tập và áp lực tài chính với mức độ triệu chứng trầm cảm (thang đo PHQ-9) trên bộ dữ liệu $N = 682$ sinh viên. Bằng phương pháp hồi quy Logistic thứ bậc kết hợp kiểm định Brant, nghiên cứu phát hiện giả định *Proportional Odds* bị vi phạm ở cấp độ toàn mô hình ($\chi^2(15) = 33{,}445;\ p = 0{,}0041$), cụ thể tại biến giới tính và áp lực tài chính. Do đó, mô hình mở rộng *Partial Proportional Odds* (PPO) được lựa chọn làm mô hình chính. Kết quả cho thấy áp lực học tập có mối liên hệ mạnh nhất ($OR = 18{,}578$ ở mức Worst; $p < 0{,}001$), tiếp theo là chất lượng giấc ngủ ($OR = 12{,}909$ ở mức Worst; $p < 0{,}001$) và áp lực tài chính (thay đổi theo ngưỡng phân loại). Độ tuổi không có ý nghĩa thống kê ($OR = 1{,}021$; KTC 95%: $0{,}971$–$1{,}074$; $p = 0{,}420$), trong khi giới tính chỉ khác biệt có ý nghĩa tại ngưỡng $Y > 3$ ($OR = 0{,}645$; KTC 95%: $0{,}418$–$0{,}996$; $p = 0{,}048$). Phân tích độ nhạy ($n = 679$) khẳng định mô hình PPO ổn định với mức thay đổi $OR$ tối đa đều dưới 5%.

**Từ khóa:** PHQ-9, trầm cảm sinh viên, hồi quy Logistic thứ bậc, Partial Proportional Odds, kiểm định Brant, thống kê đa biến.

---

## Đặt vấn đề

### Bối cảnh nghiên cứu

Sức khỏe tinh thần của sinh viên đại học đang trở thành vấn đề đáng quan tâm trong bối cảnh áp lực học tập, tài chính và thói quen sinh hoạt ngày càng phức tạp. Các nghiên cứu trước đây trên cùng bộ dữ liệu chủ yếu tập trung vào phân loại và dự đoán mức độ trầm cảm bằng các thuật toán học máy hoặc tăng cường dữ liệu. Khác với các nghiên cứu trên, đề tài hiện tại tập trung phân tích mối liên hệ giữa các yếu tố cá nhân và tâm lý – xã hội với mức độ triệu chứng trầm cảm bằng hồi quy Logistic thứ bậc. Việc kiểm định giả định *Proportional Odds* và sử dụng *Partial Proportional Odds* giúp xem xét liệu mối liên hệ của các yếu tố có đồng nhất giữa các ngưỡng phân loại hay không.

### Câu hỏi và giả thuyết nghiên cứu

* **Câu hỏi tổng quát (RQ0):** Các yếu tố nhân khẩu học (tuổi, giới tính), chất lượng giấc ngủ, áp lực học tập và áp lực tài chính có mối liên hệ thống kê như thế nào với mức độ nghiêm trọng của triệu chứng trầm cảm (`PHQ_Severity`) ở sinh viên?
* **Các câu hỏi cụ thể (RQ1–RQ5):** Khi kiểm soát các yếu tố còn lại, các biến sau có mối liên hệ độc lập với mức độ triệu chứng trầm cảm hay không?
  * **RQ1:** Chất lượng giấc ngủ (`Sleep_Quality`)
  * **RQ2:** Áp lực học tập (`Study_Pressure`)
  * **RQ3:** Áp lực tài chính (`Financial_Pressure`)
  * **RQ4:** Độ tuổi (`Age`)
  * **RQ5:** Giới tính (`Gender`)

Với mỗi yếu tố, giả thuyết không $H_0$ phát biểu không có mối liên hệ độc lập có ý nghĩa thống kê ($OR = 1$), còn đối thuyết $H_1$ phát biểu có mối liên hệ độc lập ($OR \neq 1$).

---

## Phương pháp

### Thiết kế nghiên cứu

Nghiên cứu sử dụng thiết kế cắt ngang phân tích trên dữ liệu thứ cấp. Mục tiêu là lượng hóa mối liên hệ thống kê giữa các biến giải thích và mức độ triệu chứng trầm cảm, không nhằm thiết lập quan hệ nhân quả.

### Dữ liệu và tiền xử lý

Nguồn dữ liệu là *PHQ-9 Student Depression Dataset* (Miraz et al., 2025) gồm 682 quan sát và 16 biến. Qua kiểm tra, dữ liệu không có giá trị thiếu. Phát hiện 3 cặp bản ghi trùng hoàn toàn (249–267, 542–632, 585–639). Do không có mã định danh người tham gia, nhóm giữ nguyên 682 quan sát cho phân tích chính và thực hiện phân tích độ nhạy khi loại bỏ 3 bản ghi trùng ($n = 679$).

Để tránh rò rỉ thông tin (*Data Leakage / Tautology*), 9 câu hỏi thành phần PHQ-9 và tổng điểm `PHQ_Total` không được đưa vào làm biến độc lập. Sáu biến còn lại được mã hóa như sau:

| Biến | Mã hóa | Ý nghĩa |
| :--- | :--- | :--- |
| `Age` | Giữ nguyên số tuổi | Tuổi người tham gia (17–26) |
| `Gender` | Male = 0; Female = 1 | 0: Nam; 1: Nữ |
| `PHQ_Severity` | 1 = Minimal; 2 = Mild; 3 = Moderate; 4 = Mod. severe; 5 = Severe | Mức độ triệu chứng từ tối thiểu đến nghiêm trọng |
| `Sleep_Quality` | 1 = Good; 2 = Average; 3 = Bad; 4 = Worst | Chất lượng giấc ngủ từ tốt nhất đến kém nhất |
| `Study_Pressure` | 1 = Good; 2 = Average; 3 = Bad; 4 = Worst | Mức áp lực học tập từ thấp đến cao |
| `Financial_Pressure` | 1 = Good; 2 = Average; 3 = Bad; 4 = Worst | Mức áp lực tài chính từ thấp đến cao |

### Phương pháp phân tích

1. **Thống kê mô tả:** Tần số, tỷ lệ phần trăm cho biến phân loại; trung bình, độ lệch chuẩn và trung vị cho biến tuổi.
2. **Phân tích mối liên hệ ban đầu:** Sử dụng tương quan thứ hạng Spearman ($\rho$) cho các biến số/thứ bậc và kiểm định Chi-square ($\chi^2$) kèm cỡ hiệu ứng Cramér's $V$ cho biến giới tính.
3. **Hồi quy Logistic thứ bậc và PPO:** Kiểm tra đa cộng tuyến bằng VIF và Tolerance. Xây dựng mô hình *Proportional Odds* (PO) cho biến phụ thuộc 5 mức ($Y \in \{1,2,3,4,5\}$) với 4 ngưỡng phân chia:

$$\ln\left(\frac{P(Y > k \mid X)}{P(Y \le k \mid X)}\right) = \alpha_k + X\beta, \quad k = 1, 2, 3, 4$$

Giả định đồng nhất hệ số $\beta$ qua các ngưỡng được kiểm tra bằng kiểm định Brant (1990). Nếu $p < 0{,}05$, nhóm mở rộng sang mô hình *Partial Proportional Odds* (PPO) (Peterson & Harrell, 1990), cho phép các biến vi phạm có hệ số $\beta_k$ thay đổi theo từng ngưỡng.

4. **Phân tích độ nhạy:** So sánh kết quả mô hình PPO giữa $n = 682$ và $n = 679$ (ngưỡng ổn định: mức thay đổi tuyệt đối tối đa của $OR < 5\%$).

---

## Kết quả

### Thống kê mô tả

Mẫu nghiên cứu gồm $N = 682$ sinh viên, độ tuổi từ 17 đến 26 (trung bình $21{,}4 \pm 2{,}86$, trung vị 21). Nam giới chiếm 61,3% (418 người), nữ giới chiếm 38,7% (264 người).

* **Mức độ trầm cảm (`PHQ_Severity`):** Minimal 30,2% (206), Mild 22,7% (155), Moderate 18,8% (128), Moderately severe 18,3% (125), Severe 10,0% (68).
* **Chất lượng giấc ngủ (`Sleep_Quality`):** Good 34,9% (238), Average 31,5% (215), Bad 21,0% (143), Worst 12,6% (86).
* **Áp lực học tập (`Study_Pressure`):** Average 31,1% (212), Good 26,7% (182), Bad 26,5% (181), Worst 15,7% (107).
* **Áp lực tài chính (`Financial_Pressure`):** Average 32,6% (222), Good 26,7% (182), Bad 25,5% (174), Worst 15,2% (104).

### Mối liên hệ ban đầu (Spearman và Chi-square)

**Ma trận tương quan thứ hạng Spearman ($N = 682$, $df = 680$):**

| Biến | Age | PHQ_Severity | Sleep_Quality | Study_Pressure | Financial_Pressure |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Age` | — | | | | |
| `PHQ_Severity` | 0,033 ($p=0{,}397$) | — | | | |
| `Sleep_Quality` | -0,018 ($p=0{,}639$) | 0,521\*\*\* ($p<0{,}001$) | — | | |
| `Study_Pressure` | 0,036 ($p=0{,}350$) | 0,554\*\*\* ($p<0{,}001$) | 0,292\*\*\* ($p<0{,}001$) | — | |
| `Financial_Pressure` | 0,045 ($p=0{,}240$) | 0,405\*\*\* ($p<0{,}001$) | 0,233\*\*\* ($p<0{,}001$) | 0,238\*\*\* ($p<0{,}001$) | — |

*Ghi chú: \* $p < 0{,}05$, \*\* $p < 0{,}01$, \*\*\* $p < 0{,}001$.*

Ba yếu tố áp lực học tập ($\rho = 0{,}554$), chất lượng giấc ngủ ($\rho = 0{,}521$) và áp lực tài chính ($\rho = 0{,}405$) đều tương quan thuận mức trung bình với `PHQ_Severity` ($p < 0{,}001$). Tuổi không có tương quan có ý nghĩa ($p = 0{,}397$). Các biến độc lập chỉ tương quan thuận yếu với nhau ($\rho$ từ 0,233 đến 0,292).

**Bảng chéo giữa giới tính và mức độ trầm cảm (Chi-square):**

| Giới tính | Mức 1 | Mức 2 | Mức 3 | Mức 4 | Mức 5 | Tổng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 (Nam) | 142 (34,0%) | 83 (19,9%) | 72 (17,2%) | 81 (19,4%) | 40 (9,6%) | 418 |
| 1 (Nữ) | 64 (24,2%) | 72 (27,3%) | 56 (21,2%) | 44 (16,7%) | 28 (10,6%) | 264 |
| **Tổng** | **206 (30,2%)** | **155 (22,7%)** | **128 (18,8%)** | **125 (18,3%)** | **68 (10,0%)** | **682** |

Kết quả kiểm định: $\chi^2 = 11{,}180$, $df = 4$, $p = 0{,}025$; Cramér's $V = 0{,}128$ (khác biệt có ý nghĩa thống kê nhưng mức độ liên kết yếu).

### Mô hình PO và kiểm định giả định Brant

* **Kiểm tra đa cộng tuyến:** VIF dao động từ 1,01 đến 1,03 ($< 5$), Tolerance từ 0,974 đến 0,995 ($> 0{,}1$) — không có đa cộng tuyến nghiêm trọng.
* **Độ phù hợp mô hình PO:** Deviance = 1674,4; AIC = 1704,4; McFadden pseudo-$R^2$ = 0,210.
* **Cỡ hiệu ứng mô hình PO ($OR$ và KTC 95%):**
  * **Age:** $OR = 1{,}015$ (KTC 95%: 0,966–1,067; $p = 0{,}549$).
  * **Gender (Nữ vs Nam):** $OR = 0{,}983$ (KTC 95%: 0,733–1,319; $p = 0{,}909$).
  * **Sleep Quality (vs Good):** Mức 2: $OR = 2{,}339$ (1,630–3,357; $p < 0{,}001$); Mức 3: $OR = 5{,}452$ (3,578–8,310; $p < 0{,}001$); Mức 4: $OR = 12{,}652$ (7,520–21,288; $p < 0{,}001$).
  * **Study Pressure (vs Good):** Mức 2: $OR = 2{,}521$ (1,696–3,748; $p < 0{,}001$); Mức 3: $OR = 6{,}378$ (4,187–9,716; $p < 0{,}001$); Mức 4: $OR = 17{,}871$ (10,631–30,040; $p < 0{,}001$).
  * **Financial Pressure (vs Good):** Mức 2: $OR = 1{,}442$ (0,985–2,113; $p = 0{,}060$); Mức 3: $OR = 2{,}986$ (1,994–4,472; $p < 0{,}001$); Mức 4: $OR = 5{,}440$ (3,320–8,915; $p < 0{,}001$).
* **Kiểm định Brant:** Tổng thể vi phạm giả định Proportional Odds ($\chi^2(15) = 33{,}445;\ p = 0{,}0041$). Xét từng biến: `Gender` ($p = 0{,}0182$) và `Financial_Pressure` ($p = 0{,}0316$) vi phạm; `Age` ($p = 0{,}3596$), `Sleep_Quality` ($p = 0{,}2141$) và `Study_Pressure` ($p = 0{,}0846$) thỏa mãn.

### Mô hình Partial Proportional Odds (PPO)

Mô hình PPO cho phép hệ số của `Gender` và `Financial_Pressure` thay đổi theo từng ngưỡng phân chia. So với PO, PPO có Log-Likelihood cao hơn ($-817{,}039$ so với $-837{,}210$) và AIC thấp hơn ($1688{,}079$ so với $1704{,}419$). Kiểm định Likelihood Ratio cho thấy PPO cải thiện mô hình có ý nghĩa thống kê ($\chi^2(12) = 40{,}340;\ p < 0{,}001$).

| Biến (RQ) | Kết quả PPO ($OR$; KTC 95%; $p$-value) | QĐ $H_0$ | Đối chiếu $H_1$ |
| :--- | :--- | :--- | :--- |
| **Chất lượng giấc ngủ (RQ1)** | Avg: 2,342; Bad: 5,403; Worst: 12,909 (đều $p < 0{,}001$) | Bác bỏ $H_0$ | Ủng hộ $H_1$: Ngủ càng kém thì odds trầm cảm tăng mạnh. |
| **Áp lực học tập (RQ2)** | Avg: 2,483; Bad: 6,287; Worst: 18,578 (đều $p < 0{,}001$) | Bác bỏ $H_0$ | Ủng hộ $H_1$: Tác động mạnh nhất; áp lực cao làm tăng rõ odds. |
| **Áp lực tài chính (RQ3)** | $Y>1$: Avg 1,366 ($p=0{,}184$), Bad 3,189\*\*\*, Worst 2,249 ($p=0{,}021$); $Y>2$: Avg 1,188 ($p=0{,}494$), Bad 3,498\*\*\*, Worst 5,889\*\*\*; $Y>3$: Avg 1,986 ($p=0{,}040$), Bad 4,544\*\*\*; $Y>4$: Worst 9,637 (KTC 95%: 3,127–29,695; $p<0{,}001$) | Bác bỏ $H_0$ (theo ngưỡng) | Ủng hộ $H_1$ (phụ thuộc ngưỡng): Bad/Worst tăng odds có ý nghĩa; Average chỉ có ý nghĩa tại $Y > 3$. |
| **Độ tuổi (RQ4)** | $OR = 1{,}021$ (KTC 95%: 0,971–1,074; $p = 0{,}420$) | Không bác bỏ $H_0$ | Chưa ủng hộ $H_1$: Không có liên hệ độc lập có ý nghĩa. |
| **Giới tính (RQ5)** | $Y>1$: 1,384 ($p=0{,}122$); $Y>2$: 0,893 ($p=0{,}566$); $Y>3$: 0,645 (KTC 95%: 0,418–0,996; $p=0{,}048$) | Bác bỏ một phần | Không khác biệt ở ngưỡng thấp, nhưng tại $Y > 3$ nữ có odds thấp hơn nam. |

### Phân tích độ nhạy ($n = 682$ so với $n = 679$)

| Biến | OR(682) | p(682) | OR(679) | p(679) | $\Delta$OR | Kết luận |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Age | 1,015 | 0,567 | 1,015 | 0,555 | 0,0% | Ổn định |
| Gender | 0,974 | 0,857 | 0,963 | 0,801 | 1,1% | Ổn định |
| Sleep | 2,339 | $< 0{,}001$ | 2,332 | $< 0{,}001$ | 0,3% | Ổn định |
| Study | 2,592 | $< 0{,}001$ | 2,581 | $< 0{,}001$ | 0,4% | Ổn định |
| Financial | 1,780 | $< 0{,}001$ | 1,784 | $< 0{,}001$ | 0,2% | Ổn định |

Mức thay đổi tuyệt đối tối đa của $OR$ trên mọi hệ số PPO đều dưới 5% (`Study_Pressure` lớn nhất 3,42%, `Age` nhỏ nhất 0,28%), chứng tỏ kết quả mô hình PPO ổn định khi loại bỏ 3 bản ghi trùng lặp.

---

## Bàn luận

### Diễn giải kết quả và đối chiếu nghiên cứu trước

Trong nhóm yếu tố tâm lý – sinh hoạt, áp lực học tập là yếu tố có mối liên hệ mạnh nhất với mức độ triệu chứng trầm cảm, tiếp theo là chất lượng giấc ngủ và áp lực tài chính. Việc chuyển từ PO sang PPO giúp làm rõ rằng mối liên hệ của áp lực tài chính và giới tính không đồng nhất ở mọi ngưỡng phân loại: sự chênh lệch theo áp lực tài chính trở nên rõ rệt nhất ở ngưỡng nặng ($Y > 3$, $Y > 4$), còn sự khác biệt giữa nam và nữ chỉ xuất hiện tại ngưỡng $Y > 3$. Độ tuổi không có liên hệ độc lập có ý nghĩa thống kê.

| Nguồn đăng tải | Hướng tiếp cận chính | Kết quả / Mục tiêu nổi bật |
| :--- | :--- | :--- |
| *Unisda Journal of Math. and Comp. Sci.* | Phân loại và dự đoán bằng học máy | So sánh 5 thuật toán; XGBoost đạt Accuracy 78,10%, Macro-F1 ~0,77 |
| *Frontiers in Digital Health* | Tăng cường dữ liệu cho phân loại | Cải thiện hiệu quả phân loại và duy trì tính hợp lệ tâm lý của dữ liệu tổng hợp |

Do mục tiêu và chỉ số đánh giá khác nhau, nghiên cứu không so sánh trực tiếp $OR$ của PPO với Accuracy hoặc F1-score của các mô hình học máy, mà bổ sung góc nhìn suy diễn thống kê và diễn giải tác động theo từng ngưỡng.

### Giới hạn nghiên cứu

1. Dữ liệu sử dụng là dữ liệu thứ cấp và thiết kế quan sát cắt ngang, không kiểm soát được quy trình thu thập và không cho phép khẳng định quan hệ nhân quả.
2. Mẫu sinh viên từ một bộ dữ liệu có thể hạn chế khả năng khái quát cho toàn bộ sinh viên ngoài mẫu.
3. Mô hình hiện mới tập trung vào 5 biến chính, chưa bao gồm các yếu tố bảo vệ hay nguy cơ khác như hoạt động thể chất, hỗ trợ xã hội hay tiền sử sức khỏe tâm thần.

### Đạo đức nghiên cứu và bảo mật dữ liệu

Bộ dữ liệu là dữ liệu thứ cấp công khai trên Mendeley Data (Miraz et al., 2025) và đã được ẩn danh hoàn toàn, không chứa thông tin định danh cá nhân (PII). Nghiên cứu cam kết không tái nhận diện đối tượng, sử dụng kết quả đúng mục đích học thuật và không diễn giải tỷ số chênh ($OR$) của thang đo sàng lọc PHQ-9 như chẩn đoán lâm sàng cá nhân.

### Khuyến nghị

Nhà trường và bộ phận hỗ trợ sinh viên nên ưu tiên các chương trình quản lý áp lực học tập, truyền thông cải thiện **chất lượng giấc ngủ**, đồng thời duy trì chính sách hỗ trợ **tài chính** cho nhóm sinh viên khó khăn.

---

## Tài liệu tham khảo

1. M. A. I. A. Miraz, S. Mondal, and S. Ahmed, "PHQ-9 Student Depression Dataset," *Mendeley Data*, V6, Oct. 2025. DOI: `https://doi.org/10.17632/kkzjk253cy.6`
2. R. Brant, "Assessing proportionality in the proportional odds model for ordinal logistic regression," *Biometrics*, vol. 46, no. 4, pp. 1171–1178, 1990. DOI: `https://doi.org/10.2307/2532457`
3. B. Peterson and F. E. Harrell Jr., "Partial proportional odds models for ordinal response variables," *Journal of the Royal Statistical Society: Series C (Applied Statistics)*, vol. 39, no. 2, pp. 205–217, 1990. DOI: `https://doi.org/10.2307/2347760`
