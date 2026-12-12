# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** Pinky
- **Nhóm trưởng:** Phạm Việt Hưng (`2A202603370`) · GitHub: [`rachel157`](https://github.com/rachel157)
- **Tình huống thực tế:** **StudyBuddy AI** — agent hỗ trợ sinh viên ôn tập, giải thích bài có trích dẫn giáo trình gốc và phản hồi bài tự luyện theo rubric của giảng viên (tiếp nối giai đoạn chuẩn bị pilot 4 tuần cho 50 sinh viên K2022).

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Phạm Việt Hưng | 2A202603370 | Nhóm trưởng · Giữ Workflow & Kỹ thuật | Quản lý fork chung của nhóm; khóa phạm vi `W1`–`W3`; dựng sơ đồ AS-IS/TO-BE, phân công người–AI (Mollick), cơ chế bàn giao/đường lui kỹ thuật (ẩn danh MSSV, chặn làm bài hộ, tắt khẩn cấp 30 phút) và cập nhật `README.md`. |
| 2 | Chu Mai Hồng | 2A202603377 | Điều phối & Đo lường–Quyết định | Điều phối tiến độ 120 phút; quét 5 vùng và lập Readiness Check; thiết kế Khối B (`M1`–`M5`), lộ trình 30–60–90 ngày, luật quyết định Tiếp tục/Sửa/Dừng và viết `report/decision-memo.md`. |
| 3 | Võ Thị Phương Nhung | 2A202603918 | Bằng chứng & QA | Tổng hợp bằng chứng kiểm thử nội bộ (20 bài tự luyện mẫu, 85% khớp tiêu chí nháp); xác định nguyên nhân gốc `A1`–`A2`; thiết kế Chuỗi kiểm soát tin cậy 3 thời điểm (Trước–Trong–Sau) và phản biện chéo truy vết `A#` → `M#` → Memo. |

## INDIVIDUAL — Đóng góp của từng thành viên

### PhamVietHung-2A202603370

- **Công việc đã làm:** Fork và quản lý repo chung `K5-L3-Track1-DAY26-pinky-AIAdoptionChangeManagement`; khóa phạm vi 3 workflow (`W1`, `W2`, `W3`) và quy tắc đơn vị quan sát; thiết kế bảng so sánh AS-IS/TO-BE, phân tách ranh giới `Just Me / Delegated / Automated` cho StudyBuddy AI, thiết kế cơ chế đường lui kỹ thuật (từ chối khi thiếu trích dẫn, ẩn danh MSSV trước khi gọi LLM, công tắc tạm dừng 30 phút) và rà soát liên kết tệp trong repo.
- **Minh chứng:** `TEAM.md`, `README.md`, mục Phạm vi, AS-IS/TO-BE và Cơ chế bàn giao–kiểm soát kỹ thuật trong [`report/dashboard-v2.md`](report/dashboard-v2.md).
- **Điều đã học:** Có công cụ AI chạy được ở bản MVP không đồng nghĩa với việc quy trình học tập đã thay đổi; mọi điểm bàn giao và ngoại lệ (AI thiếu căn cứ hoặc sai kiến thức) phải có người nhận, SLA và đường lui kỹ thuật rõ ràng ngay từ khâu thiết kế.

### ChuMaiHong-2A202603377

- **Công việc đã làm:** Điều phối nhóm theo 3 chặng 120 phút; thực hiện quét 5 vùng và áp dụng Readiness Check để đánh giá điều kiện mở pilot; xây dựng Khối B gồm 5 chỉ số 2 cấp (`M1`–`M5`) có công thức, mẫu số, baseline/kế hoạch đo, ngưỡng và hành động khi xấu; thiết lập lộ trình 30–60–90 ngày và soạn thảo bản cuối [`report/decision-memo.md`](report/decision-memo.md) thống nhất quyết định **Sửa (đề xuất có điều kiện)**. Vai trò là điều phối/measurement owner, triệu tập Gate và kích hoạt runbook theo phân quyền; không tự phê duyệt rubric, kiến thức, PII/SSO hoặc mở rộng cấp Khoa.
- **Minh chứng:** Khối B, Lộ trình 30–60–90 ngày, Luật quyết định trong [`report/dashboard-v2.md`](report/dashboard-v2.md) và toàn văn [`report/decision-memo.md`](report/decision-memo.md).
- **Điều đã học:** Cách xây dựng luật quyết định ưu tiên chất lượng và rủi ro cao hơn lượt sử dụng hay tốc độ, đồng thời hiểu rõ ranh giới giữa kết luận dựa trên dữ liệu đã đo với đề xuất có điều kiện khi chưa có dữ liệu pilot thực tế.

### VoThiPhuongNhung-2A202603918

- **Công việc đã làm:** Rà soát và chuẩn hóa bằng chứng từ bộ 20 bài tự luyện mẫu MVP (17/20 bài khớp tiêu chí nháp, 3/20 bài lệch/thiếu yêu cầu đặc thù), tách bạch rõ phần đã đo nội bộ với phần chưa đo ngoài lớp học; chốt 2 nguyên nhân gốc `A1`, `A2` trong Khối A; thiết kế chuỗi kiểm soát tin cậy ở 3 thời điểm (Trước–Khi có đầu ra–Sau khi dùng) và thực hiện phản biện chéo đối chiếu từng mã `A#` → `M#` → Memo trước khi nộp.
- **Minh chứng:** Quét 5 vùng, Khối A và Kiểm soát tin cậy 3 thời điểm trong [`report/dashboard-v2.md`](report/dashboard-v2.md), cùng phần rà soát nhất quán số liệu với [`report/decision-memo.md`](report/decision-memo.md).
- **Điều đã học:** Không dùng tên framework để thay thế bằng chứng và không biến kết quả kiểm thử nội bộ thành khẳng định thành công của pilot; kiểm soát tin cậy phải gắn với người chịu trách nhiệm cụ thể và ngưỡng kích hoạt hành động đo lại được.
