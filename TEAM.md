# TEAM · Track 5 · Day 11

- **Tên nhóm:** Leveling
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi:** Tự rà soát theo tiêu chí `RUBRIC.md`

## Thành viên

Trên fork công khai, dùng tên GitHub và ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @hoducmanhtemperature | Hồ Đức Mạnh | 2A202603609 | Hoàn thành Chu trình 1–3 (`cong-phe-duyet.csv`, `tai-hien.csv`, `nguong.csv`), Lab 11 Phần A (đăng ký mô hình 2.0, giám sát 6 tháng, điều tra T6, `bao-cao-vong-doi.md`, `lab-11.md`), Lab 11 Phần B (`kiem_dinh.py tat-ca`, `tra-loi.md`), Capstone (`ma-tran-kiem-soat.csv`, mục Vòng đời mô hình trong `charter-v0.md`) và tự kiểm `labkit` |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 2 · Tái hiện quyết định | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 3 · Ngưỡng | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Lab 11 | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoducmanhtemperature

- Việc đã làm: Thiết kế 5 cổng phê duyệt và bộ 8 vật tái hiện quyết định; vận hành trọn vẹn sổ đăng ký DriverFast 2.0 qua cổng kiểm định và vận hành; lập bảng ngưỡng và nhật ký giám sát 6 tháng; điều tra sự cố T4 (đổi đề B không báo) và T6 (đổi ngưỡng 0.58 không duyệt); hoàn thiện Phần B kiểm định giả thuyết (PSI, đa kiểm định, CUSUM, lực kiểm định DI, monitoring theatre) và ma trận kiểm soát vòng đời cho Capstone.
- Điều học được: Kiểm định trước phát hành chỉ có giá trị tại thời điểm huấn luyện; sau khi lên production cần bộ ngưỡng gắn với người có quyền dừng và hành động cụ thể, kết hợp sổ đăng ký mô hình + nhật ký thay đổi để phân biệt trôi dữ liệu (T4) với thay đổi không được duyệt (T6), và dùng kiểm định giả thuyết thống kê (bootstrap, CUSUM, KTC 95%) để tránh bị đánh lừa bởi nhiễu cỡ mẫu nhỏ hay monitoring theatre.
