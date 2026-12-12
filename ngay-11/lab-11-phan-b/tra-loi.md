# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối đầu vào tháng t giống tập kiểm định | Phân phối đầu vào tháng t khác tập kiểm định | 0.01 | Một phía |
| Đặc trưng × tháng | Phân phối đặc trưng trong tháng giống lúc kiểm định | Phân phối đặc trưng trong tháng khác lúc kiểm định | 0.05 | Một phía |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ duyệt ổn định ở mức p0 = 0.593 | Tỷ lệ duyệt dịch chuyển tăng hoặc giảm khỏi p0 | 0.05 | Hai phía |
| DI giới tính tháng t | DI giới tính tháng t bằng mức kiểm định 0.91 | DI giới tính tháng t giảm xuống dưới 0.91 | 0.05 | Một phía |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Lỏng (rất lỏng) vì phân vị 99 của PSI lớn nhất dưới H0 ở n = 800 chỉ là 0.019, tức là ngưỡng 0.10 cao gấp hơn 5 lần ngưỡng nhiễu lấy mẫu ngẫu nhiên.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn (0.017, 0.014, 0.017, 0.012); dùng hệ số 1/N vì bootstrap giữ cố định tập gốc M = 977 hồ sơ và chỉ rút lại mẫu tháng N = 800.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau vì p-value chỉ cho biết xác suất nhiễu rất thấp (0.0005) chứ không đo độ lớn thực tế; ở T4 PSI lớn nhất lên tới 1.286 (lệch thang điểm bài kiểm tra), trong khi T6 PSI lớn nhất chỉ là 0.173 (thay đổi vừa ở số năm kinh nghiệm).

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe
- Vì sao ô đó nhiều khả năng là báo động sai: Vì p = 3.06e-02 chỉ nhỏ hơn 0.05 một chút, không vượt qua ngưỡng Bonferroni (0.00208) hay BH; khi kiểm 24 ô cùng lúc với α = 0.05, kỳ vọng có 1.2 báo động sai ngẫu nhiên và xác suất có ít nhất một báo động sai lên tới 71%.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107
- Báo động không nối được với thay đổi nào trong nhật ký: Q01503 ở T2 (ước lượng bắt đầu Q01494)
- Giải thích bằng ARL0: Với thiết kế k = 0.5, h = 5.0, khi quá trình ổn định thì độ dài chạy trung bình ARL0 khoảng 465 quan sát cho mỗi phía; trên chuỗi 4.800 quyết định chắc chắn xuất hiện các báo động sai ngẫu nhiên như ở T2 mà không ứng với thay đổi thực tế nào.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4, T6
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Không kết luận "đạt" chỉ vì DI điểm trên 0.80 khi KTC 95% vẫn chứa 0.80 (như T1, T2, T3, T5); cần gộp dữ liệu nhiều tháng (ví dụ gộp 4 tháng để đạt khoảng 362 hồ sơ nữ) hoặc theo dõi lũy kế song song với báo cáo KTC 95%.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp chung 4.800 quyết định của 6 tháng làm che lấp trôi cục bộ từng tháng (như T4 PSI = 1.29). [3] Chạy 240 phép kiểm định với ngưỡng p < 0.05 mà không hiệu chỉnh đa kiểm định khiến kỳ vọng báo động sai lên tới 12 phép/kỳ. [5] Khoe DI tăng từ 0.91 lên 0.99 là nhờ cập nhật mô hình nhưng thực chất KTC 95% ở T1 và T3 đều rộng và chứa 0.80 (nhiễu cỡ mẫu nhỏ n ≈ 100 nữ). [6] Đặt ngưỡng PSI = 0.25 sau khi đã nhìn đủ 6 tháng là hành vi HARKing, hợp thức hóa việc bỏ qua cảnh báo. [8] Không đặc trưng đầu vào nào vượt ngưỡng không chứng minh độ chính xác giữ nguyên, vì còn có thể xảy ra trôi khái niệm hoặc thay đổi ngưỡng không duyệt (như T6). [10] p = 0.03 ở phân phối loại xe là p-value nhỏ nhưng chưa hiệu chỉnh đa kiểm định và không đo độ lớn tác động, không đủ căn cứ dừng mô hình.

## 6 · Bài đọc số thật: Epic Sepsis Model (không tính điểm)

- Bảng nhầm lẫn (đơn vị lượt nhập viện): TP `843`, FN `1.709`, FP `6.128`, TN `29.775`.
- Độ nhạy: `843/2.552 = 33,0%`; PPV: `843/6.971 = 12,1%`; độ đặc hiệu: `29.775/35.903 = 83,0%`; cần xem khoảng `6.971/843 = 8,3` cảnh báo để bắt một ca thật.
- Nhãn thời điểm khởi phát dựa một phần vào chẩn đoán/can thiệp của bác sĩ và mã ICD-9. Những hành động lâm sàng gần thời điểm đó có thể rò rỉ thông tin về nhãn vào đặc trưng, làm AUC phát triển cao hơn hiệu năng dự báo trước khi bác sĩ can thiệp.
- Tính AUC theo từng giờ coi các giờ của cùng một lượt nhập viện như quan sát độc lập và lặp lại nhiều lần; bệnh nhân nằm viện lâu bị tính trọng số lớn hơn, còn tương quan trong cùng bệnh nhân làm sai số chuẩn quá nhỏ.
- Tỷ lệ cảnh báo tăng `43%` trong khi số bệnh nhân giảm `35%` sẽ hiện thành đổi tỷ lệ cảnh báo theo thời gian; có thể theo dõi chuỗi này bằng CUSUM để phát hiện thay đổi kéo dài. Đây là tín hiệu về tải cảnh báo, tự nó chưa chứng minh mô hình hỏng nếu chưa có nhãn kết quả.

## 7 · Thực hành Epic và COVID-19 (không tính điểm)

- Tuần `−21`: `953/10.159 = 9,38%`; tuần `+21`: `1.363/6.634 = 20,55%`. Chênh lệch `+11,16` điểm phần trăm; KTC 95% Wald cho chênh lệch là `[10,04; 12,29]` điểm phần trăm, không chứa 0.
- Gộp sáu tuần đầu làm nền (`p₀ = 0,0899`), tính `z = (p_t − p₀)/sqrt(p₀(1−p₀)/n_t)` rồi CUSUM một phía `S_t = max(0, S_(t−1) + z_t − 0,5)`, ngưỡng `h = 5`: báo động đầu tiên ở tuần `+7` (CUSUM ≈ `5,79`). Việc Michigan dừng cảnh báo vào tháng 4/2020 cho thấy tín hiệu tải cảnh báo cần được nối với hành động vận hành.
- Đếm bệnh-nhân-ngày giả định độc lập dù nhiều ngày thuộc cùng người bệnh. Tương quan dương trong cùng bệnh nhân làm sai số chuẩn thực lớn hơn sai số chuẩn tính như độc lập; do đó p-value tính ngây thơ nhỏ hơn p-value phù hợp với cụm bệnh nhân.
- Tỷ lệ cảnh báo là chỉ số tải vận hành. Nó sẽ báo thay đổi khi số cảnh báo tăng dù lượng bệnh nhân giảm, nhưng không đủ để kết luận mô hình hỏng nếu thiếu nhãn kết quả.

## 8 · Suy luận về ngưỡng 4/5 (không tính điểm)

- Quy tắc 4/5 là ngưỡng sàng lọc, không phải phép kiểm định ý nghĩa thống kê. KTC 95% của DI cho thấy ở T1 và T5 còn chứa `0,80`, nên điểm DI đơn lẻ chưa đủ để kết luận đạt hay vi phạm; cần xem cỡ mẫu, khoảng tin cậy và tác động thực tế.
- Kể cả theo giả định bài tập khi Uniform Guidelines bị hủy, rủi ro disparate impact theo Title VII vẫn còn; NYC Local Law 144 và EU AI Act cũng đặt nghĩa vụ riêng. Bỏ phép đo DI sẽ làm CaseCo mất khả năng phát hiện bất lợi và chứng minh việc giám sát.
- Đề xuất cho Ủy ban: “Giữ `DI = 0,80` làm ngưỡng sàng lọc nội bộ, bắt buộc xem KTC 95%, cỡ mẫu và mức tác động theo nhóm, rồi để Pháp chế rà lại theo luật tại từng thị trường trước khi chốt quyết định.”
