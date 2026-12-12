# Memo Quyết Định · StudyBuddy AI (Nhóm Pinky)

- **Người nhận:** Giảng viên hướng dẫn (3 giảng viên phụ trách 2 lớp học phần lý thuyết K2022) và Trưởng khoa CNTT.
- **Phạm vi:** Công cụ **StudyBuddy AI** · Nhóm người dùng **50 sinh viên pilot K2022** · 3 workflow (`W1` Tra cứu có trích dẫn, `W2` Phản hồi bài tự luyện theo rubric, `W3` Báo lỗi & chuyển cấp ngoại lệ).
- **Tài liệu đối chiếu:** [`report/dashboard-v2.md`](dashboard-v2.md).

---

## Quyết định mở đầu: **SỬA** *(Đề xuất có điều kiện — chưa mở pilot đại trà)*

Nhóm đề xuất **SỬA** trước khi mở quyền truy cập cho 50 sinh viên lớp K2022. Đây là **đề xuất có điều kiện** (không phải kết luận đã đạt từ pilot thực tế): bằng chứng `17/20 = 85%` hiện là kiểm thử nội bộ do nhóm tự chấm nháp, còn baseline nghiệm thu độc lập của 3 GV và các chỉ số vận hành lớp thật (`M3`, `M4`, `M5`) đều **`Chưa đo`**. Nhóm chỉ chuyển sang **Tiếp tục vào Pilot 4 tuần** khi đạt đủ bốn cổng được mã hóa dưới đây.

---

### 1. Triệu chứng và nguyên nhân gốc

- **Triệu chứng chính đã đo:** Ở `W2`, kiểm thử nội bộ MVP trên `n = 20` bài mẫu đạt **85% khớp rubric nháp (17/20)**; đây là nhóm tự chấm nháp, chưa phải nghiệm thu độc lập của 3 GV nên không được dùng như kết quả pilot.
- **Rủi ro quy trình cần kiểm chứng:** Rà soát `W1`–`W3` cho thấy ca thiếu trích dẫn hoặc bị hỏi làm bài hộ chưa có tuyến chuyển cấp và người nhận chuẩn; dữ liệu lớp thật về hậu quả này vẫn **Chưa đo**.
- **Hai nguyên nhân gốc đang xử lý:**
  - **`A1` (Sẵn sàng & Tin cậy · `W2`):** Prompt đánh giá còn dùng tiêu chí chung, chưa khóa cứng **5 tiêu chí rubric bắt buộc** theo chủ đề (Rubric Checklist) và chưa qua vòng GV chấm nghiệm thu 20 ca góc cạnh (edge cases).
  - **`A2` (Workflow & Tin cậy · `W1`, `W2`, `W3`):** Thiếu ranh giới trách nhiệm Người–AI và chưa có luồng chuyển cấp ngoại lệ `W3` kèm SLA và đường lui khi AI thiếu căn cứ hoặc sai kiến thức.

### 2. Bằng chứng và vai trò của framework

- **Bằng chứng đi trước:** (a) Bộ kiểm thử nội bộ MVP gồm `n = 20` bài mẫu đạt **17/20 (85%)** khớp tiêu chí nháp và **20/20 lượt phản hồi (100%)** có trích dẫn đúng mục tài liệu; mẫu này do nhóm tự chấm nháp, chỉ là bằng chứng thăm dò, chưa phải nghiệm thu độc lập hay ca lớp thật; (b) Rà soát kiến trúc MVP và phản biện chuẩn bị với 3 GV (Day25) cho thấy thiếu cơ chế tự từ chối khi không có nguồn, thiếu quy trình QA mẫu và thiếu tuyến bàn giao `W3`.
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

- **Lý do chính chốt "SỬA":** Chỉ số cấp sản phẩm **`M1`** mới chỉ có **17/20 = 85%** ở mức bằng chứng thăm dò nội bộ — dưới ngưỡng bắt buộc **`≥90%`** để mở lớp, và chưa có baseline chính thức từ 3 GV chấm độc lập; đồng thời **`M3`** (sự cố an toàn/sai kiến thức cốt lõi), **`M4`** (tỷ lệ ca làm lại/đính chính) và **`M5`** (tỷ lệ đóng `W3` đúng SLA) đang **`Chưa đo`** trên ca thật. Mặc dù `M2` đạt 100% trên 20 lượt phản hồi nội bộ, kết quả nội bộ này không đủ phủ định khoảng trống chất lượng của `M1` hay việc thiếu dữ liệu vận hành lớp thật.
- **Điều kiện đổi quyết định:**
  - **Bốn cổng trước khi mở pilot — đều phải đạt:** **G1 Chất lượng:** 3 GV chấm độc lập bộ 20 ca edge cases, `M1 ≥90%` (ít nhất 18/20 theo quy tắc chấm đã khóa); **G2 Nguồn:** `M2 =100%` trên 20 lượt phản hồi kiểm định, không bịa nguồn; **G3 Bảo mật:** IT/Security duyệt ẩn danh MSSV/PII và 3 kịch bản test; **G4 Vận hành:** phiếu `W3`, lịch trực và SLA chính `≤24 giờ làm việc` hoạt động, có kiểm thử escalation `≤12 giờ làm việc` sau quá hạn. Nếu thiếu bất kỳ cổng nào, trạng thái vẫn là **SỬA**, chưa mở pilot.
  - **Chuyển sang `TIẾP TỤC` vào Pilot 4 tuần (50 SV):** Chỉ sau khi G1–G4 đạt. Sau 4 tuần pilot, chỉ mở rộng cấp Khoa khi đồng thời `M1 ≥90%`, `M2 ≥98%`, `M3` không có ca S1, `M4 ≤10%` và giảm `≥30%` câu hỏi lặp lại so với baseline đã khóa, `M5 ≥90%` trong 2 tuần liên tiếp. *(Luôn ưu tiên ngưỡng chất lượng & rủi ro cao hơn lượt dùng hay tốc độ).*
  - **Chuyển sang `DỪNG` ngay lập tức (≤30 phút):** Nếu có bất kỳ ca M3-S1 (lộ PII/MSSV, lọt làm bài hộ hoặc sai kiến thức cốt lõi lan rộng), hoặc `M2 <90%`, hoặc `M1 <80%` liên tiếp 2 tuần. Chu Mai Hồng kích hoạt runbook; Phạm Việt Hưng tắt kỹ thuật; 3 GV xác nhận nội dung mở lại. Khi dừng: đính chính trên LMS, đưa 50 SV về kênh thủ công và chỉ thử lại sau khi vá nguyên nhân gốc, có timestamp xử lý và GV nghiệm thu lại ≥90%.

### 5. Việc tiếp theo có người chịu trách nhiệm

| STT | Việc cần làm | Người phụ trách | Thời hạn | Cách kiểm lại & Căn cứ chốt |
|---:|---|---|---|---|
| 1 | Chốt 5 tiêu chí rubric/chủ đề trên Rubric Checklist và bộ 20 ca edge cases | Võ Thị Phương Nhung (phối hợp 3 GV) | Thứ Tư Tuần 1 | 3 GV ký duyệt danh sách tiêu chí và chấm độc lập 20 ca (`M1 ≥ 90%`). |
| 2 | Hoàn thiện middleware ẩn danh MSSV, bộ lọc chặn làm hộ, tự từ chối khi thiếu nguồn, luồng `W3` và công tắc tạm dừng 30 phút | Phạm Việt Hưng | Thứ Năm Tuần 1 | Pass 3 kịch bản test (chuẩn / thiếu nguồn / trả sai) và nhận email xác nhận review ẩn danh từ IT/Security. |
| 3 | Đo baseline số câu hỏi cơ bản lặp lại gửi về GV/TA trong 1 tuần; khóa định nghĩa/dedup theo SV ẩn danh–chủ đề–24 giờ; chốt lịch trực SLA `W3` (≤24 giờ làm việc) với Trợ giảng | Chu Mai Hồng (phối hợp 3 GV & TA) | Thứ Sáu Tuần 1 | Bảng baseline ẩn danh có tổng số câu hợp lệ, số câu lặp và quy tắc loại trùng; lịch trực và quy tắc escalation ≤12 giờ làm việc sau quá hạn để đối chiếu `M4`, `M5`. |
| 4 | Họp Gate mở pilot: đối chiếu **G1 M1**, **G2 M2**, **G3 IT/Security**, **G4 W3/SLA** để chốt **Mở pilot 50 SV** hoặc **Tiếp tục sửa** | Chu Mai Hồng triệu tập và trình; **3 GV hướng dẫn** duyệt chất lượng, **IT/Security** duyệt bảo mật | Thứ Sáu Tuần 1 (17:00) | Biên bản có từng gate, giá trị/mẫu số, chữ ký hoặc xác nhận của đúng vai trò; nếu mở pilot, lịch kiểm tra thứ Sáu hằng tuần trong 4 tuần và mốc Ngày 30/60/90. |

---

### Khai báo sử dụng AI (theo `RULES.md`)

- **Đã dùng vào việc gì:** Nhóm sử dụng trợ lý AI để rà soát tính đầy đủ của cấu trúc `dashboard-v2.md` và `decision-memo.md` theo Rubric 100 điểm, gợi ý câu hỏi phản biện chéo cho các kịch bản ngoại lệ (ca thiếu nguồn, ca AI trả sai nghe hợp lý) và kiểm tra tính nhất quán giữa các mã `W#`, `A#`, `M#`.
- **Đã giữ / sửa gì:** Nhóm giữ khung bảng mạch lạc và các câu hỏi kiểm tra lỗ hổng bàn giao; tự điều chỉnh toàn bộ nội dung bám sát bối cảnh dự án StudyBuddy AI của nhóm Pinky, loại bỏ mọi con số giả lập và đánh dấu trung thực trạng thái `Chưa đo` cho các chỉ số chưa chạy pilot.
- **Cách kiểm lại:** Thành viên phụ trách QA (Võ Thị Phương Nhung) và Nhóm trưởng (Phạm Việt Hưng) đã đối chiếu lại toàn bộ số liệu (20 bài test nội bộ, 85% khớp nháp), đơn vị, mẫu số, ngưỡng quyết định và tính khớp giữa `TEAM.md`, `dashboard-v2.md` và `decision-memo.md` trước khi commit.
