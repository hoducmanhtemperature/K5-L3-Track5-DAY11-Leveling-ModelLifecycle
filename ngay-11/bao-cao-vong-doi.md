# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: 2.0 · mã băm 2d8267ed
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 chuyển PHAT_TRIEN sang VAN_HANH do NHOM_PT tự duyệt bị từ chối vì nhảy cóc giai đoạn và người phát triển không tự duyệt mô hình của mình và thiếu bằng chứng EV-GS, EV-CN và không có ghi chú căn cứ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Ủy ban Quản trị AI (UB_AI) duyệt vì DriverFast là hệ thống cấp 3, dựa trên báo cáo kiểm định độc lập EV-KD và kế hoạch giám sát EV-GS và thiết kế giám sát của con người EV-CN; trước đó RR_AI duyệt sang KIEM_DINH với EV-DS, EV-CB, EV-MC.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4 với PSI_DAU_VAO 1.29 (điểm bài kiểm tra), TY_LE_KHOP 0.57 và LECH_TY_LE_DUYET 0.32.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 đổi bộ đề bài kiểm tra lái xe và luật sang đề B ở tháng 4, do Phòng Đào tạo duyệt và không báo cho chủ mô hình; điểm bài kiểm tra có PSI 1.29 nên mô hình đọc điểm sai thang.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ mới vào nghề (TD-05): DI giới 0.83 và số ứng viên nữ tăng từ 108 lên 283 và phần có từ 2 năm kinh nghiệm trở xuống ở nữ tăng lên 0.77 so với 0.20 ở nam.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm: PSI lớn nhất tháng 5 là 0.18 và tháng 6 là 0.17.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Nhật ký vận hành ghi ngưỡng 0.58 trong khi ngưỡng được duyệt là 0.50 và không có thay đổi nào trong nhật ký thay đổi; ngưỡng bị đổi mà không qua cổng phê duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất khác đi so với ngưỡng được duyệt (36 nữ và 48 nam) và nhân viên vẫn duyệt 44 hồ sơ trong số đó; nữ chịu nhiều hơn vì chiếm ít hơn trong tổng số nhưng bị ảnh hưởng nhiều hơn theo tỷ lệ, DI giới tụt còn 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Lẽ ra phải qua Ủy ban Quản trị AI (UB_AI) duyệt vì là thay đổi ngưỡng của hệ thống cấp 3, và phải ghi vào nhật ký thay đổi `du-lieu/nhat-ky-thay-doi.csv` kèm sổ đăng ký mô hình.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG vì quyết định tuyển dụng ảnh hưởng lớn tới một người nên nhân viên tuyển dụng phải xem đề xuất và ra quyết định cuối cho từng hồ sơ.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH) được đảo mọi đề xuất và Trưởng phòng Tuyển dụng tài xế (CHU_HT) xem lại các ca khiếu nại.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống (CHU_HT) hoặc Trưởng phòng Rủi ro AI (RR_AI) được tạm dừng trong 24 giờ kể từ khi chạm ngưỡng dừng; Ủy ban Quản trị AI quyết định khôi phục hoặc ngừng dùng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tháng 1 là 0.29 và tháng 4 là 0.43; nhân viên đảo nhiều hơn hẳn khi mô hình đọc điểm sai thang nên giám sát của con người thật sự hoạt động và tỷ lệ đảo là tín hiệu sớm của trôi.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Chỉ huấn luyện lại khi đã biết nguyên nhân và có đủ nhãn thật mới (ví dụ trôi khái niệm kéo dài trên 2 tháng liên tiếp với tỷ lệ khớp dưới 0.60); ngừng dùng khi sau huấn luyện lại vẫn có DI giới dưới 0.80 hoặc không còn chủ hệ thống chịu trách nhiệm.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TIEP_TUC_CO_DIEU_KIEN
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) Trưởng phòng Tuyển dụng tài xế khôi phục ngưỡng 0.50 và khóa quyền sửa ngưỡng ngoài cổng phê duyệt trong 3 ngày làm việc; (2) Trưởng phòng Rủi ro AI nối nhật ký thay đổi với sổ đăng ký để mọi đổi ngưỡng, dữ liệu nguồn đều bắt buộc qua UB_AI trong 30 ngày; (3) Nhóm Kiểm định đo lại công bằng cho ứng viên nữ mới vào nghề (DI giới tháng 5 là 0.83) và báo Ủy ban trong 45 ngày.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, giống tháng T6 (ngưỡng bị đổi mà không qua cổng phê duyệt).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email tự động gửi trước giờ mở cửa; không ai dừng vì email không được thiết kế thành cảnh báo có người nhận và không có ngưỡng nào gắn với người có quyền dừng và hành động đã thống nhất.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Khoảng 400.000 hồ sơ ứng viên ở New York; kết luận KHONG_VI_PHAM (không có bằng chứng phân biệt đối xử trái luật cho vay công bằng).
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá thiết kế và lý thuyết khái niệm của mô hình, giám sát liên tục (gồm so sánh với kết quả thật), và phân tích kết quả (đối chiếu dự đoán với thực tế).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP đóng vai phân tích kết quả nhưng chỉ so với quyết định của nhân viên chứ không phải kết quả thật; khi nhãn thật về muộn hàng tháng thì chỉ số này trễ nên phải dựa thêm vào PSI và DI làm tín hiệu sớm.
