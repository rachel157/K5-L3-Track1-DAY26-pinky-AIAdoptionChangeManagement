# Memo Quyết Định · StudyBuddy AI (Nhóm Pinky)

- **Người nhận:** Giảng viên hướng dẫn (3 giảng viên phụ trách 2 lớp học phần lý thuyết K2022) và Trưởng khoa CNTT.
- **Phạm vi:** Công cụ **StudyBuddy AI** · Nhóm người dùng **50 sinh viên pilot K2022** · 3 workflow (`W1` Tra cứu có trích dẫn, `W2` Phản hồi bài tự luyện theo rubric, `W3` Báo lỗi & chuyển cấp ngoại lệ).
- **Tài liệu đối chiếu:** [`report/dashboard-v2.md`](dashboard-v2.md).

---

## Quyết định mở đầu: **SỬA** *(Đề xuất có điều kiện — chưa mở pilot đại trà)*

Nhóm đề xuất **SỬA** trước khi mở quyền truy cập cho 50 sinh viên lớp K2022. Đây là **đề xuất có điều kiện** (không phải kết luận đã đạt từ pilot thực tế), vì hiện tại chỉ có dữ liệu kiểm thử nội bộ MVP (`M1 = 85%`, chưa đạt ngưỡng `≥90%`) và các chỉ số vận hành lớp thật (`M3`, `M4`, `M5`) đang ở trạng thái **`Chưa đo`**. Nhóm chỉ chuyển sang **Tiếp tục vào Pilot 4 tuần** khi đạt đủ điều kiện cổng nghiệm thu Tuần 1.

---

### 1. Triệu chứng và nguyên nhân gốc

- **Triệu chứng:** Ở bước phản hồi bài tự luyện (`W2`) của StudyBuddy AI, kết quả kiểm thử nội bộ bản MVP trên `n = 20` bài tự luyện mẫu mới đạt **85% khớp tiêu chí rubric nháp (17/20 bài)** — còn **15% (3/20 bài)** bỏ sót yêu cầu đặc thù của môn học — thấp hơn ngưỡng **≥90%** mà 3 Giảng viên hướng dẫn yêu cầu. Đồng thời, trong rà soát quy trình `W1`–`W3`, các ca AI thiếu trích dẫn hoặc bị hỏi làm bài hộ chưa có tuyến chuyển cấp và người nhận chuẩn, tạo nguy cơ sinh viên ôn sai trọng tâm hoặc giảng viên phải tốn công đính chính.
- **Hai nguyên nhân gốc đang xử lý:**
  - **`A1` (Sẵn sàng & Tin cậy · `W2`):** Prompt đánh giá còn dùng tiêu chí chung, chưa khóa cứng **5 tiêu chí rubric bắt buộc** theo chủ đề (Rubric Checklist) và chưa qua vòng GV chấm nghiệm thu 20 ca góc cạnh (edge cases).
  - **`A2` (Workflow & Tin cậy · `W1`, `W2`, `W3`):** Thiếu ranh giới trách nhiệm Người–AI và chưa có luồng chuyển cấp ngoại lệ `W3` kèm SLA và đường lui khi AI thiếu căn cứ hoặc sai kiến thức.

### 2. Bằng chứng và vai trò của framework

- **Bằng chứng đi trước:** (a) Bộ kiểm thử nội bộ MVP trên `n = 20` bài mẫu từ ngân hàng bài ôn tập cũ đạt **17/20 (85%)** khớp tiêu chí nháp và **20/20 (100%)** trích dẫn đúng mục tài liệu — *hạn chế:* mẫu nội bộ do nhóm tự chấm nháp, chưa phải ca lớp thật; (b) Rà soát kiến trúc MVP và phản biện chuẩn bị với 3 GV (Day25) cho thấy thiếu cơ chế tự từ chối khi không có nguồn, thiếu quy trình QA mẫu và thiếu tuyến bàn giao `W3`.
- **Framework giúp thay đổi thiết kế ra sao:**
  - **Readiness Check** chỉ ra dự án *chưa đạt điều kiện nền* để mở lớp ngay → buộc thêm cổng nghiệm thu `M1 ≥ 90%` và review ẩn danh MSSV của IT/Security trước khi mở pilot.
  - **Mollick (`Just Me / Delegated / Automated`)** và **Chuỗi kiểm soát tin cậy (Trước–Trong–Sau)** định hình lại toàn bộ luồng TO-BE: giữ quyền khóa rubric, chấm điểm thật và đóng lỗi cốt lõi cho GV/TA (`Just Me`); giới hạn AI ở vai trò tạo gợi ý có trích dẫn (`Delegated`); tự động hóa ẩn danh MSSV & chặn yêu cầu làm hộ (`Automated`) kèm đường lui về `W3` và công tắc tạm dừng 30 phút.
  - Nhóm **chưa dùng ADKAR** vì chưa có dữ liệu hành vi thực tế của 50 SV (`Chưa đủ dữ liệu`), chỉ kích hoạt ADKAR nếu tỷ lệ tuân thủ thấp sau Tuần 2 pilot.

### 3. Can thiệp chính (khớp Khối A trong Dashboard)

1. **Xử lý `A1` (`W2`):** Dựng giao diện **Rubric Checklist** để 3 GV khóa 5 tiêu chí bắt buộc cho từng chủ đề; tinh chỉnh prompt và chạy nghiệm thu độc lập bởi GV trên bộ 20 ca edge cases.
   - *Phụ trách:* Võ Thị Phương Nhung (AI/ML) & Phạm Việt Hưng (Full-stack); nghiệm thu bởi 3 GV.
   - *Điều kiện hoàn thành:* Khóa đủ 5 tiêu chí/chủ đề và đạt `M1 ≥ 90%` (≥18/20 ca) trước Thứ Sáu Tuần 1.
2. **Xử lý `A2` (`W1`, `W2`, `W3`):** Bổ sung lớp ẩn danh MSSV và bộ lọc chặn làm bài hộ (Trước); bắt buộc AI tự từ chối khi thiếu trích dẫn hợp lệ (Trong); kích hoạt luồng phiếu chuyển cấp `W3` cho Trợ giảng/GV với **SLA ≤24 giờ làm việc**, QA mẫu **20 lượt/tuần** và **công tắc tạm dừng ≤30 phút** (Sau).
   - *Phụ trách:* Phạm Việt Hưng (luồng kỹ thuật & bảo mật) & Chu Mai Hồng (chốt SLA và quy trình QA với GV/TA).
   - *Điều kiện hoàn thành:* Vượt qua 3 kịch bản test (ca chuẩn, ca thiếu nguồn, ca AI trả sai nghe hợp lý), IT/Security duyệt ẩn danh MSSV và TA/GV xác nhận lịch trực SLA 24h.

### 4. Quyết định và căn cứ (khớp Khối B trong Dashboard)

- **Lý do chính chốt "SỬA":** Chỉ số cấp sản phẩm **`M1`** hiện đạt **85% (17/20 bài nội bộ)** — thấp hơn ngưỡng bắt buộc **`≥90%`** để mở lớp; đồng thời **`M3`** (sự cố an toàn/sai kiến thức cốt lõi), **`M4`** (tỷ lệ làm lại/đính chính) và **`M5`** (tỷ lệ đóng `W3` đúng SLA ≤24h) đang **`Chưa đo`** trên ca thật. Mặc dù `M2` đạt 100% trên 20 bài nội bộ, kết quả nội bộ này không đủ phủ định khoảng trống chất lượng của `M1` và việc thiếu dữ liệu vận hành lớp thật.
- **Điều kiện đổi quyết định:**
  - **Chuyển sang `TIẾP TỤC` vào Pilot 4 tuần (50 SV):** Khi đồng thời `M1 ≥ 90%` (GV chấm 20 ca edge cases), `M2 = 100%` nguồn hợp lệ, IT/Security duyệt ẩn danh MSSV và chốt SLA `W3`. Sau 4 tuần pilot, chỉ mở rộng cấp Khoa khi đồng thời `M1 ≥ 90%`, `M2 ≥ 98%`, `M3 = 0` ca nghiêm trọng, `M4 ≤ 10%` (giảm `≥30%` câu hỏi lặp lại) và `M5 ≥ 90%` trong 2 tuần liên tiếp. *(Luôn ưu tiên ngưỡng chất lượng & rủi ro cao hơn lượt dùng hay tốc độ).*
  - **Chuyển sang `DỪNG` ngay lập tức (≤30 phút):** Nếu phát sinh `≥1 ca` lộ PII/MSSV qua API, lỗi kiến thức cốt lõi lan rộng hoặc lọt làm bài hộ lặp lại (`M3`), hoặc `M2 < 90%`, hoặc `M1 < 80%` liên tiếp 2 tuần. Khi dừng: tắt học phần lỗi trên hệ thống, thông báo đính chính trên LMS, đưa 50 SV về kênh giải đáp thủ công của GV/TA và chỉ thử lại khi vá xong nguyên nhân gốc và GV chấm nghiệm thu lại đạt `≥90%`.

### 5. Việc tiếp theo có người chịu trách nhiệm

| STT | Việc cần làm | Người phụ trách | Thời hạn | Cách kiểm lại & Căn cứ chốt |
|---:|---|---|---|---|
| 1 | Chốt 5 tiêu chí rubric/chủ đề trên Rubric Checklist và bộ 20 ca edge cases | Võ Thị Phương Nhung (phối hợp 3 GV) | Thứ Tư Tuần 1 | 3 GV ký duyệt danh sách tiêu chí và chấm độc lập 20 ca (`M1 ≥ 90%`). |
| 2 | Hoàn thiện middleware ẩn danh MSSV, bộ lọc chặn làm hộ, tự từ chối khi thiếu nguồn, luồng `W3` và công tắc tạm dừng 30 phút | Phạm Việt Hưng | Thứ Năm Tuần 1 | Pass 3 kịch bản test (chuẩn / thiếu nguồn / trả sai) và nhận email xác nhận review ẩn danh từ IT/Security. |
| 3 | Đo baseline số câu hỏi cơ bản lặp lại gửi về GV/TA trong 1 tuần và chốt lịch trực SLA `W3` (≤24h) với Trợ giảng | Chu Mai Hồng (phối hợp 3 GV & TA) | Thứ Sáu Tuần 1 | Bảng số liệu baseline Tuần 1 (ẩn danh) + lịch trực SLA đã xác nhận để đối chiếu `M4`, `M5`. |
| 4 | Họp Gate mở pilot: đối chiếu đủ 4 điều kiện cổng Tuần 1 để chốt **Mở pilot 50 SV** hoặc **Tiếp tục sửa** | Chu Mai Hồng trình; **3 GV hướng dẫn** duyệt | Thứ Sáu Tuần 1 (17:00) | Biên bản nghiệm thu Gate Tuần 1; nếu mở pilot, lịch kiểm tra lại định kỳ vào Thứ Sáu hằng tuần trong 4 tuần (và mốc Ngày 30 / 60 / 90). |

---

### Khai báo sử dụng AI (theo `RULES.md`)

- **Đã dùng vào việc gì:** Nhóm sử dụng trợ lý AI để rà soát tính đầy đủ của cấu trúc `dashboard-v2.md` và `decision-memo.md` theo Rubric 100 điểm, gợi ý câu hỏi phản biện chéo cho các kịch bản ngoại lệ (ca thiếu nguồn, ca AI trả sai nghe hợp lý) và kiểm tra tính nhất quán giữa các mã `W#`, `A#`, `M#`.
- **Đã giữ / sửa gì:** Nhóm giữ khung bảng mạch lạc và các câu hỏi kiểm tra lỗ hổng bàn giao; tự điều chỉnh toàn bộ nội dung bám sát bối cảnh dự án StudyBuddy AI của nhóm Pinky, loại bỏ mọi con số giả lập và đánh dấu trung thực trạng thái `Chưa đo` cho các chỉ số chưa chạy pilot.
- **Cách kiểm lại:** Thành viên phụ trách QA (Võ Thị Phương Nhung) và Nhóm trưởng (Phạm Việt Hưng) đã đối chiếu lại toàn bộ số liệu (20 bài test nội bộ, 85% khớp nháp), đơn vị, mẫu số, ngưỡng quyết định và tính khớp giữa `TEAM.md`, `dashboard-v2.md` và `decision-memo.md` trước khi commit.
