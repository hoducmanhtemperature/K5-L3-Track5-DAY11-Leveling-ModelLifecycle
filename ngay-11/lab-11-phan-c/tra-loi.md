# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4, chênh `+0.214`.
- Độ chính xác ước lượng và thật của tháng đó: Ước lượng `0.780`, thật `0.566`.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Quan hệ giữa điểm và nhãn không còn ổn định sau khi đổi sang đề B ở `TD-03`; xác suất hiệu chỉnh từ T1 không còn đại diện cho T4.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không. CBPE ước lượng hiệu năng từ điểm và nhãn thay thế, không xác thực cấu hình đã được duyệt; ở T6 nó ước lượng `0.698` so với thật `0.664`, còn kiểm chữ ký mới từ chối ngưỡng `0.58`.

## 2 · Conformal

- q̂: `0.6767` (làm tròn 3 chữ số: `0.677`).
- Tháng độ phủ thấp nhất và độ phủ: T4, `0.741`.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ, `0.848` so với nam `0.911`.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Bảo đảm cần dữ liệu mới hoán đổi được với T1; đổi sang đề B làm phân phối/quan hệ điểm–nhãn thay đổi, nên độ phủ T4 giảm dưới `0.90`. Bảo đảm chung cũng không đảm bảo độ phủ riêng cho từng giới.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Tập dự đoán có hai nhãn, báo hồ sơ không đủ chắc và cần chuyển người xét.

## 3 · Ký số

- Tháng bị từ chối chạy: T6, vì nhật ký dùng `0.58` trong khi cấu hình ký duyệt là `0.50`.
- Số quyết định bị lật: `84` quyết định ở T6.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Sửa `0.50` thành `0.58` mà không ký lại làm HMAC sai; hệ thống từ chối chạy ở mọi tháng. Khôi phục file đã ký thì chữ ký hợp lệ trở lại và riêng T6 vẫn bị từ chối vì ngưỡng không khớp.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Chữ ký bất đối xứng cho phép xác minh danh tính người ký bằng khóa công khai mà không chia sẻ bí mật ký; nhật ký minh bạch còn ghi nhận tuyên bố đã ký.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: Hằng tháng dùng CBPE làm tín hiệu sớm khi nhãn trễ, nhưng đối chiếu với nhãn thật khi về vì giả định hiệu chỉnh/không trôi khái niệm có thể sai; dùng conformal để chuyển ca bất định cho người, nhưng theo dõi độ phủ vì bảo đảm cần tính hoán đổi và không bảo đảm công bằng theo từng nhóm; chỉ nạp mô hình và ngưỡng có chữ ký hợp lệ, nhưng chữ ký chỉ chứng minh tính toàn vẹn/nguồn gốc chứ không chứng minh mô hình tốt hay công bằng.
