# Dashboard Hành Động v2 · StudyBuddy AI (Nhóm Pinky)

> **Trạng thái hiện tại:** Giai đoạn hoàn thiện MVP trước khi mở pilot có kiểm soát 4 tuần (50 sinh viên K2022).  
> **Quyết định hiện tại:** **SỬA (Đề xuất có điều kiện)** — chưa mở rộng và chưa cấp quyền đại trà; hoàn thiện chuẩn hóa rubric đạt ngưỡng nghiệm thu `M1 ≥ 90%` và cơ chế chuyển cấp `W3` trước khi mở pilot. Xem tóm tắt điều hành tại [`decision-memo.md`](decision-memo.md).

---

## 1. Phạm vi và triệu chứng (P1, P2)

### 1.1. Khóa phạm vi

- **Công cụ AI:** **StudyBuddy AI** (MVP agent hỗ trợ ôn tập, truy xuất và giải thích kiến thức có trích dẫn giáo trình/slide gốc, đồng thời phản hồi bài tự luyện không tính điểm theo Rubric Checklist của giảng viên).
- **Nhóm người dùng chính:** **50 sinh viên lớp thử nghiệm K2022** thuộc 2 lớp học phần lý thuyết CNTT.
- **Phân biệt vai trò liên quan:**
  - *Người quyết định mở pilot / mở rộng:* Giảng viên hướng dẫn (cấp lớp học phần) và Trưởng khoa CNTT (cấp Khoa).
  - *Người sở hữu dữ liệu & tiêu chí:* 3 Giảng viên hướng dẫn (cung cấp giáo trình, slide, 5 tiêu chí rubric bắt buộc).
  - *Người nhận ca chuyển cấp ngoại lệ:* Trợ giảng (tầng 1) và Giảng viên hướng dẫn (tầng 2).
  - *Người giữ cửa bảo mật & quy chế:* Trung tâm CNTT & Bảo mật (IT/Security) và Phòng Đào tạo.
- **Mục tiêu nghiệp vụ:** Giúp sinh viên tự phát hiện và sửa đúng lỗi sai theo tiêu chí môn học trước khi nộp bài chính thức, giảm câu hỏi lý thuyết cơ bản lặp lại gửi về giảng viên/trợ giảng mà không làm phát sinh lỗi kiến thức hoặc gian lận học thuật. *(Không lấy số lượt chat AI làm mục tiêu cuối).*

### 1.2. Ba workflow trong phạm vi (`W1`–`W3`)

| Trường | `W1` · Tra cứu & giải thích khái niệm có trích dẫn | `W2` · Phản hồi bài tự luyện theo Rubric Checklist | `W3` · Báo lỗi & chuyển cấp ca ngoại lệ / ngoài phạm vi |
|---|---|---|---|
| **Điểm bắt đầu** | Sinh viên gặp vướng mắc lý thuyết khi tự ôn tập và gửi câu hỏi vào StudyBuddy AI. | Sinh viên hoàn thành bản nháp bài tự luyện (không tính điểm) và gửi lên để đối chiếu tiêu chí môn học. | Hệ thống không tìm thấy căn cứ trong học liệu, hoặc sinh viên gắn cờ "sai/thiếu căn cứ" sau phản hồi của `W1`/`W2`. |
| **Đầu vào** | Câu hỏi lý thuyết đã ẩn danh MSSV + kho slide/giáo trình chính thức của học phần do GV cung cấp. | Bản nháp bài tự luyện đã ẩn danh + bộ 5 tiêu chí rubric bắt buộc theo chủ đề của GV. | Câu hỏi/bản nháp đã ẩn danh + câu trả lời AI (nếu có) + lý do báo lỗi/ngoại lệ. |
| **Các bước chính hiện tại (AS-IS)** | SV gửi câu hỏi → AI tìm kiếm trong tài liệu và sinh câu trả lời kèm trích dẫn → SV tự đọc và tự phán đoán đúng/sai (chưa có nút chặn khi thiếu nguồn). | SV dán bài nháp → AI đối chiếu prompt rubric nháp và trả nhận xét → SV tự sửa bài (chưa có Rubric Checklist khóa cứng 5 tiêu chí bắt buộc từ GV). | Hiện **chưa có luồng chuẩn**: khi AI trả lời chung chung hoặc lệch yêu cầu đặc thù, SV tự bỏ qua công cụ hoặc nhắn rời rạc cho GV/TA qua email/chat không kèm ngữ cảnh. |
| **Đầu ra & điểm kết thúc** | Câu trả lời giải thích có trích dẫn mục/trang giáo trình hợp lệ; ca kết thúc khi SV xác nhận đã hiểu hoặc chuyển sang `W3`. | Bảng gợi ý sửa bài theo 5 tiêu chí rubric (không viết hộ bài hoàn chỉnh); ca kết thúc khi SV nhận gợi ý hoặc chuyển sang `W3`. | Phản hồi chốt kiến thức từ Trợ giảng/GV trong thời hạn SLA và cập nhật vào danh sách lỗi cần sửa prompt/test; ca kết thúc khi trạng thái phiếu = `Đã đóng`. |
| **Ngoài phạm vi** | Câu hỏi thuộc môn học khác; bài kiểm tra/thi đang diễn ra; dữ liệu cá nhân chưa ẩn danh. | Chấm điểm chính thức tính vào điểm môn học; yêu cầu "giải hộ toàn bộ bài tập/viết bài nộp thay". | Khiếu nại điểm thi chính thức; yêu cầu hỗ trợ kỹ thuật hạ tầng ngoài StudyBuddy AI (chuyển trực tiếp IT/Phòng Đào tạo). |

### 1.3. Triệu chứng quan sát được & Đơn vị quan sát

- **Triệu chứng quan sát được:** Trong đợt kiểm thử nội bộ bản MVP trước khi mở pilot (trên bộ `n = 20` bài tự luyện mẫu trích từ ngân hàng bài ôn tập cũ của môn học, bước phản hồi bài tự luyện `W2`), StudyBuddy AI mới đạt **85% mức khớp tiêu chí rubric nháp (17/20 bài)** — còn **15% (3/20 bài)** bỏ sót yêu cầu đặc thù của môn học (quy ước trình bày hoặc ràng buộc số liệu) hoặc nhận xét chung chung — chưa đạt ngưỡng nghiệm thu **≥90%** của 3 Giảng viên hướng dẫn. Đồng thời, trong rà soát luồng `W1`–`W3` trước pilot, các ca thiếu trích dẫn hoặc lệch yêu cầu đặc thù chưa có tuyến chuyển cấp chuẩn, dẫn tới rủi ro sinh viên ôn sai trọng tâm hoặc giảng viên phải tốn công đính chính. *(Trạng thái dữ liệu lớp thật: `Chưa đo`, vì chưa mở pilot cho 50 sinh viên).*
- **Đơn vị quan sát:**
  - Với `W1`, `W3`: **1 lượt tương tác hợp lệ** (từ lúc sinh viên gửi câu hỏi/gắn cờ đến khi đóng phiên hoặc đóng phiếu chuyển cấp).
  - Với `W2`: **1 bài tự luyện nộp nháp hợp lệ** (1 lần sinh viên nộp bản nháp bài tự luyện để nhận phản hồi theo rubric).
- **Quy tắc đưa vào / loại ra:**
  - *Đưa vào:* Lượt hỏi và bài tự luyện của 50 sinh viên lớp pilot K2022 trong khung 4 tuần pilot; riêng giai đoạn tiền pilot sử dụng bộ 20 bài tự luyện mẫu chuẩn hóa của môn học.
  - *Loại ra:* Các lượt kiểm thử kỹ thuật của nhóm phát triển (gắn cờ `dev_test`); câu hỏi trùng lặp nguyên văn do cùng một phiên gửi lại trong vòng 5 phút (chỉ tính 1 lần); bài chấm điểm chính thức/thi cử. Các ca ngoại lệ kiến thức cốt lõi được gắn nhãn riêng để theo dõi ở `W3` và `M3`, không gộp lẫn vào tỷ lệ trung bình.

---

## 2. Chẩn đoán năm vùng và chọn framework (C1, C2, C3)

### 2.1. Quét năm vùng

| Vùng | Trạng thái | Tín hiệu đã thấy | Điều chưa biết / Cần đo thêm |
|---|---|---|---|
| **1. Sẵn sàng** | `Có tín hiệu` | Đã có bản MVP và bộ 20 bài test nội bộ (85% khớp nháp), nhưng 3 GV chưa khóa cứng 5 tiêu chí rubric bắt buộc trên hệ thống và Trung tâm CNTT (IT/Security) chưa review luồng ẩn danh MSSV trước khi nối SSO. | Thời gian thực tế để GV cấu hình Rubric Checklist cho mỗi chủ đề mới; khả năng chịu tải khi 50 SV truy cập đồng thời trước kỳ thi. |
| **2. Workflow** | `Có tín hiệu` | Rà soát thiết kế MVP cho thấy `W1`/`W2` chưa có bộ lọc chặn trước yêu cầu làm bài hộ và `W3` chưa có điểm bàn giao chính thức, gói thông tin tối thiểu hay SLA cho Trợ giảng/GV. | Tần suất phát sinh ca ngoại lệ thực tế trên lớp 50 SV và thời gian xử lý trung bình của Trợ giảng/GV cho từng ca `W3`. |
| **3. Con người** | `Chưa đủ dữ liệu` | Qua trao đổi chuẩn bị với 3 GV (tư liệu Day25), GV lo ngại phải đính chính nếu AI lệch rubric và dự báo SV có thể ngại dùng vì sợ bị nghi gian lận học thuật. | Mức độ sẵn sàng, kỹ năng đặt câu hỏi và tỷ lệ tuân thủ quy tắc *"AI gợi ý – không làm hộ"* thực tế của 50 SV (chưa mở pilot nên chưa quan sát được). |
| **4. Tin cậy** | `Có tín hiệu` | 3/20 bài test nội bộ (15%) bỏ sót yêu cầu đặc thù môn học; chưa có quy trình hậu kiểm mẫu 20 lượt/tuần của GV và chưa vận hành thử công tắc tạm dừng 30 phút khi xảy ra lỗi cốt lõi. | Tỷ lệ trích dẫn sai/thiếu căn cứ khi gặp câu hỏi thực tế đa dạng của SV (hiện mới kiểm 20 bài mẫu nội bộ đạt 100% trích dẫn). |
| **5. Đo lường** | `Có tín hiệu` | Mới có một số đo kỹ thuật nội bộ (85% khớp tiêu chí nháp trên 20 bài); chưa có bộ chỉ số 2 cấp (sản phẩm + workflow), chưa có baseline số câu hỏi cơ bản lặp lại gửi về GV/TA và chưa có luật quyết định định lượng. | Baseline số câu hỏi cơ bản lặp lại/tuần và tỷ lệ làm lại trước khi triển khai StudyBuddy AI (sẽ đo trong Tuần 1 tiền pilot). |

### 2.2. Lý do chọn và không chọn framework (C3)

| Framework | Quyết định | Lý do chọn / không chọn | Tác động trực tiếp lên thiết kế can thiệp |
|---|---|---|---|
| **Readiness Check** | **Chọn** | Dự án đang ở cổng chuyển từ MVP sang pilot 50 SV; cần đánh giá 3 nhóm (mục tiêu, điều kiện nền, khả năng duy trì) để biết đã đủ điều kiện mở lớp hay phải sửa nền trước. | Chốt trạng thái **chưa đạt cổng mở pilot** (mục tiêu rõ nhưng điều kiện nền chưa đạt: `M1 = 85% < 90%`, chưa xong review ẩn danh MSSV) → buộc chèn mốc nghiệm thu 20 ca edge cases trước ngày mở lớp. |
| **Chuỗi kiểm soát tin cậy (Trước–Trong–Sau)** | **Chọn** | Nguyên nhân trực tiếp nằm ở 15% ca lệch rubric và nguy cơ lọt câu trả lời thiếu căn cứ hoặc làm bài hộ mà không có người chặn. | Thiết kế đủ 3 lớp kiểm soát: khóa Rubric Checklist + ẩn danh MSSV (Trước), bắt buộc trích dẫn & từ chối khi thiếu nguồn (Trong), QA mẫu 20 lượt/tuần + tạm dừng 30 phút (Sau). |
| **Mollick (`Just Me / Delegated / Automated`)** | **Chọn** | Cần vạch ranh giới trách nhiệm rõ giữa AI, sinh viên và giảng viên/trợ giảng trong `W1`–`W3` để tránh AI tự quyết các ca có tác động học thuật cao. | Tách rõ: chốt rubric/chấm điểm thật/đóng lỗi kiến thức cốt lõi là `Just Me`; gợi ý ôn tập & đối chiếu nháp là `Delegated`; ẩn danh MSSV & chặn yêu cầu làm hộ là `Automated` có đường lui. |
| **ADKAR** | **Chưa chọn ở giai đoạn này** | Vùng Con người đang ở trạng thái `Chưa đủ dữ liệu` (chưa mở pilot 50 SV nên không có căn cứ chấm 1–5 cho từng bậc ADKAR). | Không bịa điểm ADKAR; thay vào đó gắn điều kiện kích hoạt: nếu sau Tuần 2 pilot tỷ lệ tuân thủ luồng mới thấp dù chất lượng AI đạt ngưỡng, nhóm mới khảo sát và chấm ADKAR để can thiệp đúng bậc. |

---

## 3. Khối A · Chẩn đoán và can thiệp (C2, C3, T1, D1)

| Mã | Triệu chứng & Vùng / Workflow | Bằng chứng & Giới hạn (Giải thích thay thế đã xét) | Nguyên nhân gốc | Framework & Can thiệp chính | Owner & Điều kiện hoàn thành (DoD) | Chỉ số liên kết |
|---|---|---|---|---|---|---|
| **`A1`** | 3/20 bài tự luyện mẫu (15%) bị bỏ sót yêu cầu đặc thù môn học, chưa đạt ngưỡng ≥90% của GV.<br>*Vùng:* Sẵn sàng, Tin cậy · *Workflow:* `W2` | **Bằng chứng:** Kết quả kiểm thử nội bộ MVP trên `n = 20` bài tự luyện mẫu từ ngân hàng bài ôn tập cũ (17/20 đạt tiêu chí nháp = 85%; 3/20 thiếu yêu cầu đặc thù).<br>**Giới hạn:** Mẫu nội bộ do nhóm chấm nháp, chưa có 3 GV chấm độc lập.<br>**Giải thích thay thế đã xét:** Có thể do câu hỏi đầu vào của bài mẫu chưa rõ — cần kiểm tra lại cùng GV khi xây 20 ca edge cases. | Prompt đánh giá hiện tại dùng tiêu chí chung, **chưa khóa cứng 5 tiêu chí rubric bắt buộc theo từng chủ đề của giảng viên** (Rubric Checklist) và chưa qua vòng nghiệm thu edge cases trước khi mở lớp. | **Readiness Check + Kiểm soát tin cậy:** Xây giao diện cấu hình **Rubric Checklist** cho 3 GV khóa 5 tiêu chí bắt buộc/chủ đề; chuẩn hóa bộ 20 ca góc cạnh (edge cases) để GV chấm nghiệm thu độc lập trước khi cấp quyền pilot. | **Owner:** Võ Thị Phương Nhung (AI/ML) & Phạm Việt Hưng (Full-stack); nghiệm thu bởi 3 GV hướng dẫn.<br>**DoD:** 5 tiêu chí rubric/chủ đề được khóa trên hệ thống và GV chấm đạt `M1 ≥ 90%` (≥18/20 ca) trước Thứ Sáu Tuần 1. | `M1`, `M2`, `M4` |
| **`A2`** | Các ca AI thiếu căn cứ, mâu thuẫn giáo trình hoặc bị hỏi làm bài hộ chưa có điểm chặn, người nhận và SLA xử lý.<br>*Vùng:* Workflow, Tin cậy · *Workflow:* `W1`, `W2`, `W3` | **Bằng chứng:** Rà soát kiến trúc MVP và hồ sơ phản biện của 3 GV (Day25) xác nhận chưa có cơ chế tự từ chối khi thiếu trích dẫn, chưa có luồng chuyển cấp kèm ngữ cảnh cho Trợ giảng/GV và chưa có kịch bản tạm dừng 30 phút.<br>**Giới hạn:** Chưa có log sự cố thực tế trên lớp vì chưa mở pilot. | **Thiếu phân ranh giới trách nhiệm Người–AI và tuyến bàn giao ngoại lệ (`W3`)**, khiến lỗi đầu ra hoặc yêu cầu ngoài phạm vi không được chặn trước và không có người chịu trách nhiệm đóng lỗi. | **Mollick + Kiểm soát tin cậy:** Áp dụng phân công `Just Me / Delegated / Automated`; thêm bộ lọc chặn làm bài hộ & tự từ chối khi thiếu nguồn giáo trình; kích hoạt luồng chuyển cấp `W3` kèm SLA ≤24h cho Trợ giảng/GV và công tắc tạm dừng 30 phút. | **Owner:** Phạm Việt Hưng (xây luồng kỹ thuật) & Chu Mai Hồng (chốt SLA với GV/TA).<br>**DoD:** Hoàn tất test 3 kịch bản (chuẩn, thiếu dữ liệu, AI trả sai nghe hợp lý); IT/Security duyệt ẩn danh MSSV; 3 GV & Trợ giảng xác nhận lịch trực SLA 24h. | `M2`, `M3`, `M4`, `M5` |

---

## 4. Thiết kế Workflow AS-IS / TO-BE, Phân công Người–AI và Kiểm soát (T1, T2)

### 4.1. So sánh AS-IS và TO-BE (cùng đơn vị quan sát)

| Workflow | AS-IS (Trước can thiệp) | TO-BE (Sau can thiệp — nối `A1`, `A2`) |
|---|---|---|
| **`W1` · Tra cứu & giải thích khái niệm**<br>*(Đơn vị: 1 lượt tương tác hợp lệ)* | SV nhập câu hỏi → AI tìm trong slide/giáo trình và luôn sinh câu trả lời → SV tự đọc; nếu AI thiếu căn cứ hoặc trả lời chung chung, SV không có nút báo lỗi chuẩn. | SV nhập câu hỏi → **[Automated]** Hệ thống ẩn danh MSSV & lọc yêu cầu ngoài phạm vi/thi cử → **[Delegated]** AI truy xuất giáo trình hiệu lực; **chỉ sinh lời giải khi tìm thấy trích dẫn hợp lệ** (nếu không đủ căn cứ, tự động từ chối và gợi ý chuyển `W3`) → SV xem lời giải + link trang slide, xác nhận hiểu hoặc bấm **"Báo sai / Chuyển Trợ giảng (`W3`)"**. |
| **`W2` · Phản hồi bài tự luyện theo rubric**<br>*(Đơn vị: 1 bài tự luyện nộp nháp hợp lệ)* | SV dán bản nháp → AI chấm bằng prompt rubric nháp cố định → 3/20 bài mẫu bỏ sót yêu cầu đặc thù; không có lớp chặn rõ ràng nếu SV yêu cầu viết hộ bài hoàn chỉnh. | Trước tuần học, **[Just Me]** GV khóa 5 tiêu chí bắt buộc trên **Rubric Checklist** → SV nộp bài nháp → **[Automated]** Ẩn danh MSSV & chặn yêu cầu "làm hộ toàn bài" → **[Delegated]** AI đối chiếu từng mục trong 5 tiêu chí rubric, chỉ ra mục đạt/chưa đạt kèm trích dẫn tài liệu và câu hỏi gợi mở → **[Just Me]** SV tự sửa bài và chịu trách nhiệm nộp bài chính thức; GV hậu kiểm mẫu 20 bài/tuần. |
| **`W3` · Báo lỗi & chuyển cấp ngoại lệ**<br>*(Đơn vị: 1 lượt chuyển cấp hợp lệ)* | Chưa có luồng chính thức; SV nhắn rời rạc qua email/chat không kèm ngữ cảnh hoặc tự ôn theo câu trả lời sai; không có người theo dõi đóng lỗi. | Kích hoạt tự động (AI thiếu căn cứ) hoặc thủ công (SV bấm báo lỗi) → Hệ thống tạo phiếu `W3` chứa gói thông tin tối thiểu (câu hỏi ẩn danh, phản hồi AI, nguồn đối chiếu, mã chủ đề) → **[Just Me · Tầng 1]** Trợ giảng phản hồi trong **≤24 giờ làm việc**; nếu là lỗi kiến thức cốt lõi hoặc tranh chấp rubric, chuyển **[Just Me · Tầng 2]** Giảng viên hướng dẫn chốt trong **≤24 giờ** và Kỹ sư AI cập nhật bộ test hồi quy. |

### 4.2. Ranh giới Người–AI (Mollick) — Tách tạo nháp với phê duyệt

| Hạng mục công việc | Phân loại Mollick | Ai thực hiện / Ai chịu trách nhiệm cuối | Quy tắc ranh giới & Đường lui |
|---|---|---|---|
| Khóa 5 tiêu chí rubric, duyệt bộ 20 bài nghiệm thu, chấm điểm chính thức, chốt lỗi kiến thức cốt lõi | **`Just Me`** | Giảng viên hướng dẫn (chịu trách nhiệm cuối) | Không giao AI tự suy diễn tiêu chí chấm hoặc chấm điểm tính vào điểm môn học. |
| Giải thích khái niệm kèm trích dẫn (`W1`) và nhận xét nháp theo 5 tiêu chí rubric (`W2`) | **`Delegated`** | AI tạo nháp gợi ý; SV tự kiểm & sửa bài; GV hậu kiểm mẫu 20 lượt/tuần | AI chỉ tạo gợi ý/nháp có trích dẫn, **không phê duyệt** kết quả cuối; thiếu trích dẫn phải từ chối và chuyển `W3`. |
| Ẩn danh MSSV trước khi gọi LLM, lọc từ khóa yêu cầu "giải hộ toàn bài", chặn truy cập trong giờ thi | **`Automated`** | Hệ thống backend (Owner: Phạm Việt Hưng) | Rủi ro thấp, luật tường minh; nếu bộ lọc báo nhầm (false positive), SV bấm nút gửi ngoại lệ sang `W3` để Trợ giảng xử lý thủ công. |

### 4.3. Kiểm soát tin cậy ở 3 thời điểm & Tuyến bàn giao (T2)

| Thời điểm | Cơ chế kiểm soát | Owner | Dấu hiệu theo dõi | Đường lui khi AI lỗi / không đủ căn cứ |
|---|---|---|---|---|
| **1. Trước khi AI xử lý** | (a) Khóa phiên bản giáo trình/slide và 5 tiêu chí Rubric Checklist theo từng tuần học; (b) Middleware ẩn danh MSSV/PII trước khi gọi LLM API; (c) Bộ lọc chặn yêu cầu làm hộ toàn bài và khóa công cụ trong khung giờ kiểm tra/thi. | Phạm Việt Hưng (kỹ thuật) & 3 GV (học liệu/rubric) | Log phiên bản học liệu đang hiệu lực; `0` trường PII lọt qua lớp ẩn danh trong log kiểm tra. | Nếu chủ đề chưa được GV khóa Rubric Checklist → tạm khóa chế độ `W2` của chủ đề đó, hiển thị thông báo quay về bảng rubric PDF thủ công. |
| **2. Khi có đầu ra AI** | (a) Kiểm tra bắt buộc có trích dẫn chương/trang thuộc kho học liệu hiệu lực; (b) Hiển thị cảnh báo *"Gợi ý tham khảo – cần đối chiếu giáo trình"* và nút **"Báo sai / Chuyển Trợ giảng"** ngay dưới mỗi câu trả lời. | Võ Thị Phương Nhung (AI/ML) | Tỷ lệ trích dẫn hợp lệ (`M2`); tỷ lệ ca bị hệ thống tự từ chối do thiếu căn cứ. | **Ca thiếu dữ liệu:** AI trả thông báo từ chối chuẩn + mở sẵn phiếu chuyển `W3`. **Ca AI trả sai nghe hợp lý:** SV gắn cờ chuyển `W3` để Trợ giảng/GV xác minh, không để ca tự trôi qua. |
| **3. Sau khi dùng đầu ra** | (a) 3 GV chấm QA ngẫu nhiên **20 lượt/tuần** theo rubric chuẩn; (b) Đóng lỗi `W3` trong SLA 24h và đưa ca lỗi vào bộ test hồi quy; (c) **Công tắc tạm dừng 30 phút** khi phát hiện lỗi sai kiến thức cốt lõi hoặc sự cố bảo mật. | Chu Mai Hồng (điều phối QA & quyết định tạm dừng), 3 GV (QA), Võ Thị Phương Nhung (cập nhật bộ test) | `M1`, `M3`, `M4`, `M5` hằng tuần; thời gian tắt tính năng khi có sự cố (`≤30 phút`). | Khi kích hoạt tạm dừng 30 phút: tắt chế độ trả lời tự động của học phần bị lỗi, gửi thông báo đính chính tới 50 SV qua LMS và quay về kênh giải đáp thủ công của GV/TA cho đến khi bộ test đạt lại `≥90%`. |

**Quy chuẩn bàn giao `W3`:**
- *Điều kiện kích hoạt:* AI không tìm được trích dẫn hợp lệ, SV gắn cờ sai/mơ hồ, hoặc bộ lọc chặn nhầm.
- *Người chuyển → Người nhận:* Sinh viên / Hệ thống → Trợ giảng (Tầng 1) → Giảng viên hướng dẫn (Tầng 2, nếu lỗi kiến thức cốt lõi).
- *Gói thông tin tối thiểu:* Mã chủ đề, câu hỏi/bài nháp đã ẩn danh, câu trả lời AI, mục rubric/trang giáo trình nghi sai.
- *Thời hạn (SLA) & Phương án quá hạn:* Tầng 1 phản hồi trong **≤24 giờ làm việc**; quá 24 giờ hệ thống tự nhắc và đẩy lên Nhóm trưởng (Chu Mai Hồng) + Giảng viên hướng dẫn xử lý trong **≤12 giờ kế tiếp**.

---

## 5. Lộ trình triển khai đề xuất 30–60–90 ngày (T3)

*(Đây là mốc triển khai đề xuất sau khi được phê duyệt, không phải hạn nộp bài lab).*

| Chặng | Việc phải xong | Người phụ trách chính | Dữ liệu cần xem tại mốc | Điều kiện qua mốc (Gate) | Hành động nếu không qua mốc |
|---|---|---|---|---|---|
| **0–30 ngày**<br>*(Khóa nền & Chạy pilot 4 tuần với 50 SV)* | • Tuần 1: 3 GV khóa 5 tiêu chí rubric/chủ đề; dựng Rubric Checklist & luồng `W3`; đo baseline câu hỏi cơ bản lặp lại của lớp; IT/Security duyệt ẩn danh MSSV.<br>• Tuần 2–4: Onboarding 30 phút cho 50 SV và chạy pilot có kiểm soát, QA 20 lượt/tuần. | **Phạm Việt Hưng** (kỹ thuật & ẩn danh), **Võ Thị Phương Nhung** (bộ 20 edge cases), **Chu Mai Hồng** (điều phối & báo cáo tuần), **3 GV** (nghiệm thu). | `M1` trên 20 ca edge cases trước mở lớp; log ẩn danh IT/Security; chuỗi dữ liệu `M1`–`M5` của Tuần 1–3 pilot. | • **Gate mở pilot (Cuối Tuần 1):** `M1 ≥ 90%` do GV chấm + IT duyệt ẩn danh + chốt SLA `W3`.<br>• **Gate cuối Ngày 30:** Hoàn thành đủ 4 tuần đo pilot, không có sự cố bảo mật/liêm chính nghiêm trọng (`M3 = 0`). | Nếu chưa qua Gate Tuần 1: **chưa mở pilot**, lùi ngày mở lớp để sửa prompt/rubric và kiểm lại. Nếu lỗi nghiêm trọng trong pilot: kích hoạt tạm dừng 30 phút và chuyển về hỗ trợ thủ công. |
| **31–60 ngày**<br>*(Ổn định chất lượng & Tối ưu hành vi)* | • Tổng kết số liệu 4 tuần pilot; xử lý các điểm vướng ở `W2`/`W3`.<br>• Nếu tỷ lệ tuân thủ luồng mới thấp dù `M1 ≥ 90%`, tiến hành khảo sát ADKAR theo nhóm SV để chỉnh onboarding/hướng dẫn.<br>• Hoàn thiện tích hợp SSO trên môi trường staging với IT/Security. | **Chu Mai Hồng** (tổng kết & khảo sát), **Võ Thị Phương Nhung** (tinh chỉnh theo lỗi QA), **Phạm Việt Hưng** (SSO staging). | Báo cáo 4 tuần `M1`–`M5`; tỷ lệ giảm câu hỏi lặp lại so với baseline; kết quả review SSO của IT/Security; phản hồi Phòng Đào tạo. | Đồng thời đạt `M1 ≥ 90%`, `M2 ≥ 98%`, `M3 = 0`, `M4 ≤ 10%`, `M5 ≥ 90%` trong 2 tuần liên tiếp; IT/Security ký xác nhận SSO staging. | Giữ nguyên quy mô pilot 50 SV (không mở rộng); chỉ định rõ nguyên nhân lỗi (rubric, trích dẫn hay hành vi), sửa trong 2 tuần và đo lại; nếu vẫn không đạt sau 2 vòng sửa → **Dừng**. |
| **61–90 ngày**<br>*(Đánh giá giá trị & Quyết định mở rộng)* | • Trình hồ sơ tổng kết giá trị nghiệp vụ, chi phí vận hành và phân công người duy trì lâu dài (GV, TA, IT) lên Trưởng khoa CNTT & Phòng Đào tạo.<br>• Chốt quyết định mở rộng sang học phần khác hoặc đóng dự án. | **Chu Mai Hồng** (lập hồ sơ tổng kết), **Trưởng khoa CNTT** (người quyết định cấp Khoa), **Phòng Đào tạo** (thẩm định quy chế). | So sánh trước–sau `M4` (tỷ lệ làm lại & giảm câu hỏi lặp lại); độ ổn định `M1`–`M5`; năng lực đáp ứng SLA của TA/GV khi nhân rộng. | Đạt đủ 5 ngưỡng `M1`–`M5`, có bằng chứng giảm tải câu hỏi lặp lại `≥30%` so với baseline và có cam kết nhân sự vận hành (TA/GV/IT) cho học kỳ mới. | Không mở rộng đại trà; chuyển về trạng thái **Sửa phạm vi** (chỉ giữ lại `W1` tra cứu có trích dẫn nếu `W2` chưa ổn định) hoặc **Dừng hẳn** và bàn giao báo cáo bài học kinh nghiệm cho Khoa. |

---

## 6. Khối B · Đo lường và Luật quyết định (D1, D2, D3)

### 6.1. Bảng chỉ số 2 cấp (`M1`–`M5`)

| Mã & Tên chỉ số | Cấp đo & Nối `A#` | Công thức & Đơn vị | Baseline & Trạng thái | Target & Ngưỡng cảnh báo | Dữ liệu đo (Cách tái kiểm) | Owner & Hành động cụ thể nếu xấu |
|---|---|---|---|---|---|---|
| **`M1` · Tỷ lệ phản hồi bài tự luyện đạt chuẩn rubric** | **Cấp sản phẩm**<br>*(Nối `A1`)* | `(Số bài tự luyện mẫu đạt 5/5 tiêu chí rubric bắt buộc theo GV chấm độc lập / Tổng số bài trong mẫu kiểm định) × 100%`. Đơn vị: `%` (mẫu `n ≥ 20` bài/tuần; nếu `n = 0` ghi `N/A`, không ghi `0%`). | **85% (17/20 bài)** — *Đã đo nội bộ MVP* trên ngân hàng bài ôn tập cũ.<br>Trên ca lớp thật: **`Chưa đo`** (đo từ Tuần 1 pilot bởi 3 GV). | **Target:** `≥90%`.<br>**Cảnh báo Sửa:** `80% – <90%`.<br>**Ngưỡng Dừng `W2`:** `<80%` trong 2 tuần liên tiếp. | Phiếu chấm QA độc lập của 3 GV trên 20 bài chọn ngẫu nhiên phân tầng theo chủ đề/tuần (ẩn danh SV). | **Owner:** Võ Thị Phương Nhung.<br>**Hành động:** Nếu `<90%`, chưa mở pilot (hoặc tạm dừng `W2` của chủ đề lỗi), rà lại 5 tiêu chí Rubric Checklist với GV, bổ sung ca lỗi vào bộ test và chấm lại trước khi mở lại. |
| **`M2` · Tỷ lệ phản hồi có trích dẫn giáo trình hợp lệ** | **Cấp sản phẩm**<br>*(Nối `A1`, `A2`)* | `(Số lượt trả lời W1/W2 dẫn đúng mục/trang tài liệu hiệu lực và không bịa nguồn / Tổng số lượt kiểm định) × 100%`. Đơn vị: `%` (`n = 20` lượt/tuần). | **100% (20/20 bài)** — *Đã đo nội bộ MVP*.<br>Trên ca lớp thật: **`Chưa đo`** (đo hằng tuần từ Tuần 1 pilot). | **Target:** `≥98%` (và `0%` trích dẫn bịa đặt).<br>**Cảnh báo Sửa:** `90% – <98%`.<br>**Ngưỡng Dừng:** `<90%` hoặc phát hiện bịa nguồn hệ thống. | Log trích dẫn tự động (ẩn danh) đối chiếu kho tài liệu hiệu lực + kiểm mẫu 20 lượt/tuần của GV/QA. | **Owner:** Võ Thị Phương Nhung & Phạm Việt Hưng.<br>**Hành động:** Nếu `<98%`, nâng ngưỡng độ tin cậy truy xuất (retrieval threshold) để AI tự từ chối mạnh tay hơn; nếu `<90%`, kích hoạt tạm dừng 30 phút và kiểm lại chỉ mục tài liệu. |
| **`M3` · Số sự cố an toàn học thuật / sai kiến thức cốt lõi nghiêm trọng** | **Cấp sản phẩm (An toàn–Tin cậy)**<br>*(Nối `A2`)* | Đếm số sự cố/tuần thuộc 3 loại: (1) lọt yêu cầu giải hộ toàn bài, (2) sai kiến thức cốt lõi gây hiểu nhầm hàng loạt, (3) lọt PII/MSSV qua API. Đơn vị: `số ca/tuần`. | **`Chưa đo`** (chưa mở pilot; thiết lập logging ẩn danh & nút báo lỗi trước Thứ Sáu Tuần 1, Owner: Phạm Việt Hưng). | **Target:** `0 ca` lọt PII/làm bài hộ nghiêm trọng; `≤1 ca/tuần` sai kiến thức cốt lõi và được xử lý/tạm khóa trong `≤30 phút`. | Nhật ký gắn cờ `W3`, báo cáo QA của GV, và log kiểm tra bộ lọc ẩn danh/chặn làm hộ (hằng tuần). | **Owner:** Chu Mai Hồng & Phạm Việt Hưng.<br>**Hành động:** Nếu có `≥1 ca` lọt PII hoặc lỗi kiến thức cốt lõi lan rộng → **tạm dừng hệ thống trong ≤30 phút**, đính chính trên LMS, vá lỗi và chỉ mở lại sau khi kiểm thử đạt. |
| **`M4` · Tỷ lệ ca phải làm lại / GV phải đính chính sau khi SV dùng AI** | **Cấp workflow**<br>*(Nối `A1`, `A2`)* | `(Số ca W1/W2 mà SV phải hỏi lại/làm lại hoặc GV phải đính chính do gợi ý AI thiếu/sai / Tổng số lượt tương tác hợp lệ trong tuần) × 100%`. Kèm chỉ số phụ: số câu hỏi cơ bản lặp lại gửi về GV/TA (so với tuần baseline). Đơn vị: `%` và `số câu/tuần`. | **`Chưa đo`** (kế hoạch đo baseline số câu hỏi cơ bản lặp lại gửi về GV/TA trong **Tuần 1** trước khi mở lớp, Owner: Chu Mai Hồng & 3 GV). | **Target:** `≤10%` ca làm lại/đính chính và giảm `≥30%` câu hỏi cơ bản lặp lại so với tuần baseline.<br>**Cảnh báo Sửa:** `>10%`. | Thống kê phiếu `W3` gắn nhãn "lỗi AI", ghi chú đính chính của 3 GV/TA trên lớp và tổng số lượt tương tác hợp lệ (hằng tuần). | **Owner:** Chu Mai Hồng.<br>**Hành động:** Nếu `>10%`, khoanh vùng đúng chủ đề gây đính chính nhiều nhất, tạm thu hẹp phạm vi về chỉ các chủ đề đã chuẩn hóa tốt, cập nhật Rubric Checklist và hướng dẫn SV. |
| **`M5` · Tỷ lệ ca chuyển cấp `W3` được đóng đúng SLA (≤24h)** | **Cấp workflow**<br>*(Nối `A2`)* | `(Số phiếu W3 có phản hồi chốt từ TA/GV trong ≤24 giờ làm việc / Tổng số phiếu W3 phát sinh trong tuần) × 100%`. Đơn vị: `%` (nếu tổng phiếu = 0 ghi `N/A`, không ghi `0%`). | **`Chưa đo`** (luồng `W3` mới thiết kế; bắt đầu ghi nhận ngay ngày đầu Tuần 2 pilot, Owner: Chu Mai Hồng). | **Target:** `≥90%`.<br>**Cảnh báo Sửa:** `75% – <90%`.<br>**Ngưỡng thu hẹp:** `<75%`. | Bảng theo dõi phiếu `W3` (thời điểm mở – thời điểm đóng, không chứa PII), rà soát cuối mỗi tuần. | **Owner:** Chu Mai Hồng & Trợ giảng.<br>**Hành động:** Nếu `<90%`, phân bổ lại lịch trực TA theo khung giờ cao điểm trước hạn nộp bài; nếu `<75%`, giới hạn khung giờ mở `W2` hoặc thu hẹp chủ đề để không tồn đọng ca lỗi. |

### 6.2. Nguyên tắc so sánh trước–sau và chống bóp méo số liệu

- **Tách đầu ra AI thô với đầu ra đã qua người kiểm:** `M1` và `M2` đo chất lượng đầu ra AI trước khi SV tự sửa hoặc GV đính chính; `M4` đo tác động thực tế lên công sức làm lại của SV/GV trong quy trình.
- **Giữ nguyên định nghĩa và quy tắc loại trừ giữa các kỳ:** Không đổi mẫu số hay bỏ bớt chủ đề khó để kéo tỷ lệ `M1` lên. Mọi ca ngoại lệ kiến thức cốt lõi đều hiển thị riêng ở `M3`.
- **Trung thực với trạng thái `Chưa đo`:** Các chỉ số `M3`, `M4`, `M5` và giá trị thực tế lớp học của `M1`, `M2` hiện đều đánh dấu rõ là `Chưa đo` vì chưa chạy pilot; tuyệt đối không lấy kết quả 20 bài test nội bộ để khẳng định pilot đã thành công.

### 6.3. Luật quyết định Tiếp tục / Sửa / Dừng (D3)

Áp dụng theo **thứ tự ưu tiên từ cao xuống thấp** (kiểm tra hằng tuần trong pilot và tại các mốc Ngày 30 / 60 / 90):

| Thứ tự ưu tiên | Quyết định | Điều kiện kích hoạt (Chỉ số / Sự cố) | Hành động bắt buộc & Đường lui | Người thực hiện & Mốc kiểm lại |
|---:|---|---|---|---|
| **1 (Cao nhất)** | **DỪNG** | Xảy ra bất kỳ điều kiện nào: **(a)** `≥1 ca` lộ PII/MSSV qua LLM API (`M3`); **(b)** lỗi sai kiến thức cốt lõi lan rộng hoặc lọt làm bài hộ hệ thống lặp lại (`M3`); **(c)** `M2 < 90%` hoặc `M1 < 80%` liên tiếp 2 tuần. | Tạm dừng toàn bộ hoặc học phần bị ảnh hưởng trong **≤30 phút**; gửi thông báo đính chính trên LMS; chuyển toàn bộ 50 SV về kênh ôn tập & giải đáp thủ công với GV/TA. Chỉ xem xét thử lại khi khắc phục xong nguyên nhân gốc và GV chấm nghiệm thu lại bộ 20 ca đạt `≥90%`. | **Chu Mai Hồng** (kích hoạt) & **Phạm Việt Hưng** (tắt hệ thống); báo **Trưởng khoa CNTT** & **3 GV**. Kiểm lại sau khi hoàn tất báo cáo sự cố (tối đa 5 ngày làm việc). |
| **2** | **SỬA** *(Trạng thái hiện tại)* | Không vi phạm điều kiện Dừng, nhưng **(a)** chưa đủ dữ liệu lớp thật (`M3`–`M5` đang `Chưa đo`) hoặc **(b)** bất kỳ chỉ số nào dưới target: `80% ≤ M1 < 90%`, `90% ≤ M2 < 98%`, `M4 > 10%`, hoặc `M5 < 90%`. | **Không mở rộng.** Trước pilot: hoãn mở lớp để khóa 5 tiêu chí rubric và đưa `M1` từ 85% lên `≥90%`. Trong pilot: giữ nguyên nhóm 50 SV (hoặc thu hẹp chủ đề), tinh chỉnh Rubric Checklist/prompt/lịch trực `W3`. | **Võ Thị Phương Nhung** (AI/QA) & **Phạm Việt Hưng** (workflow/kỹ thuật), **Chu Mai Hồng** (điều phối). Đo lại sau **1 tuần** (hoặc trước Thứ Sáu Tuần 1 đối với Gate mở pilot). |
| **3** | **TIẾP TỤC** | • **Tiếp tục vào Pilot (50 SV):** Đạt đồng thời `M1 ≥ 90%` (GV chấm 20 ca edge cases), `M2 = 100%` nguồn hợp lệ, IT/Security duyệt ẩn danh và chốt SLA `W3`.<br>• **Tiếp tục mở rộng (Sau Ngày 60–90):** Đạt đồng thời `M1 ≥ 90%`, `M2 ≥ 98%`, `M3 = 0` ca nghiêm trọng, `M4 ≤ 10%` (giảm `≥30%` câu hỏi lặp lại), `M5 ≥ 90%` trong 2 tuần liên tiếp và có nhân sự vận hành. | Mở pilot có kiểm soát 4 tuần cho 50 SV (ở Gate 1) hoặc trình **Trưởng khoa CNTT** phê duyệt mở rộng sang học phần mới (ở Gate 60–90 ngày). | **Giảng viên hướng dẫn** (duyệt mở pilot cấp lớp) / **Trưởng khoa CNTT** (duyệt mở rộng cấp Khoa). Kiểm tra lại định kỳ hằng tuần trong pilot. |

> **Quy tắc xử lý khi chỉ số mâu thuẫn:** Nếu lượt sử dụng hoặc tốc độ phản hồi tăng cao nhưng chất lượng/rủi ro không đạt (`M1 < 90%`, `M2 < 98%`, `M3 > 0` ca nghiêm trọng, hoặc `M4 > 10%`), **luôn ưu tiên ngưỡng chất lượng và an toàn (`M1`, `M2`, `M3`, `M4`) cao hơn lượt dùng hay tốc độ** — tuyệt đối không mở rộng chỉ vì sinh viên dùng nhiều.
