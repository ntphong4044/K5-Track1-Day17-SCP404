# K5-Track1-Day17-SCP404

Lab ngày 17 — Problem Interview. Danh sách thành viên: [TEAM.md](TEAM.md).

---

## 1. Case đã chọn

**Case 1 — AI Tutor: Chấm nhanh bài nộp**

Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: (1) Chấm sơ bộ theo từng tiêu chí của rubric, (2) Đánh dấu những chỗ chưa đạt ngay trong bài, (3) Gợi ý cách sửa cho từng chỗ, (4) Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

---

## 2. Problem Hypothesis Brief

Kết quả **Chặng 1** của nhóm — mở lại toàn bộ logic bị nén trong solution directive theo chuỗi:
`Solution → Change → Actor → Situation & Job → Pain → Evidence`.

### 2.1. Solution — Gỡ giải pháp khỏi hình thức cụ thể

- **Solution directive (nguyên văn):**
  > Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: (1) Chấm sơ bộ theo từng tiêu chí của rubric, (2) Đánh dấu những chỗ chưa đạt ngay trong bài, (3) Gợi ý cách sửa cho từng chỗ, (4) Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.
- **Các yếu tố giao diện / tính năng / công nghệ đang bị đóng khung:** *"AI Tutor ở cột bên cạnh"*, nút *"Nộp bài"*, hành động AI *"chấm sơ bộ"*, *"đánh dấu ngay trong bài"*, *"gợi ý cách sửa"*.
- **Capability trung tính (khả năng cần tạo ra khi bỏ tên tính năng và AI):**
  > Khả năng giúp người học tự đối chiếu bài làm hiện tại của mình với các tiêu chí đánh giá (rubric/checkpoint) của môn học để nhận diện cụ thể những điểm còn thiếu hoặc chưa đạt và kịp thời điều chỉnh trước khi gửi chấm điểm chính thức.

### 2.2. Change — Chuỗi thay đổi hành vi được kỳ vọng

`Solution` → **Học viên nhận ra cụ thể chỗ bài làm đang thiếu hoặc lệch so với tiêu chí ngay trước khi chốt nộp** → **Học viên chủ động dừng lại, dành thêm thời gian sửa bài và nộp bản hoàn thiện hơn thay vì nộp luôn bản nháp đầu** → `Outcome` *(Chất lượng bài nộp đầu vào tăng lên, học viên nắm vững tiêu chí lúc kiến thức còn tươi và giảm tải chấm các lỗi cơ bản lặp lại cho TA)*.

**Các thay đổi được kỳ vọng:**
1. **Nhận thức mới (Output tạo điều kiện):** Trước khi khóa sổ nộp bài, học viên biết chính xác phần nào trong bài chưa khớp hoặc còn sơ sài so với từng tiêu chí chấm thay vì tự đoán cảm tính.
2. **Hành vi phải thay đổi:** Học viên chấp nhận bỏ thêm thời gian và công sức đọc đối chiếu, sửa lại các chỗ chưa đạt trước hạn chót (deadline) thay vì bấm nộp vội cho xong.
3. **Kết quả kỳ vọng (Outcome nhóm chỉ có thể ảnh hưởng):** Bài nộp chính thức giảm hẳn các lỗi bỏ sót yêu cầu cơ bản; người học rút kinh nghiệm ngay khi mạch làm bài còn mới, đồng thời TA đỡ tốn công nhắc lại lỗi sơ đẳng.
> *Rủi ro chuỗi Change:* Nếu học viên luôn làm bài sát giờ khóa cổng nộp hoặc không có động lực sửa thêm (không thay đổi hành vi), giải pháp sẽ không tạo ra được Outcome.

### 2.3. Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Học viên** *(Trực tiếp dùng & phải thay đổi hành vi)* | Làm bài tập / bài lab / báo cáo theo đề bài và nộp lên hệ thống LMS trước hạn chót (deadline) | Không biết bài mình thiếu gì hoặc sai gì so với rubric/checkpoint cho đến khi nhận điểm; tự đọc lại dễ bỏ sót; chờ lâu mới có phản hồi nên mất cơ hội sửa khi kiến thức còn tươi | Kịp phát hiện chỗ thiếu/lệch để tự sửa ngay trước khi TA chấm thật, bảo vệ điểm số và hiểu sâu yêu cầu bài |
| **Trợ giảng — TA** *(Người chấm bài trực tiếp)* | Đọc từng bài nộp, đối chiếu với rubric để cho điểm và viết nhận xét | Mất nhiều thời gian đọc và lặp đi lặp lại việc trừ điểm cho cùng một nhóm lỗi bỏ sót yêu cầu cơ bản ở nhiều bài nộp | Nhận được bài nộp đã lọc bớt lỗi sơ đẳng, tiết kiệm thời gian để góp ý chuyên sâu hơn |
| **Giảng viên / Chương trình đào tạo** *(Chịu trách nhiệm chất lượng)* | Thiết kế đề bài, xây dựng rubric/checkpoint và đảm bảo chuẩn đầu ra | Học viên không đạt mục tiêu học tập dù đã nộp bài; phát sinh thắc mắc/phúc khảo điểm do học viên hiểu lệch ý rubric | Chất lượng bài làm thực chất tăng lên, giảm tranh cãi điểm số và nâng cao hiệu quả khóa học |

- **Actor nhóm chọn để điều tra trước:** **Học viên** đang theo khóa học có bài tập / bài lab phải nộp và được chấm theo rubric hoặc các checkpoint.
- **Vì sao chọn nhánh này thay vì actor khác:** Học viên vừa là người trực tiếp quyết định mắt xích hành vi quan trọng nhất (có dừng lại kiểm tra và sửa bài trước khi nộp hay không), vừa dễ tiếp cận phỏng vấn trực tiếp trong buổi Lab. Nếu học viên không gặp khó khăn khi tự kiểm soát yêu cầu hoặc luôn nộp sát giờ không kịp sửa, toàn bộ chuỗi `Change` sẽ gãy ngay từ đầu.

### 2.4. Situation & Job — Hoàn cảnh và việc người dùng đang cố hoàn thành

- **Tình huống bắt đầu:** Học viên vừa làm xong các phần của một bài tập / bài lab có chấm điểm và chuẩn bị nộp lên LMS trước deadline.
- **→ User muốn hoàn thành việc gì:** Đảm bảo bài làm của mình đã đáp ứng đầy đủ, đúng yêu cầu các checkpoint và tiêu chí chấm điểm trước khi chốt nộp.
- **→ Hiện tại họ làm như thế nào:** Mở đọc lại file đề bài (`README` / rubric), tự dò lại từng mục bằng mắt hoặc copy nhờ bạn bè / công cụ AI bên ngoài kiểm tra phụ.
- **→ Điểm bắt đầu gặp vướng mắc:** Bài tập/lab có nhiều checkpoint và tiêu chí mô tả khái quát; người làm bị "quen mắt" với bài mình vừa viết nên không thể tự đọc lại và kiểm soát hết bằng con mắt của người chấm.

- **Mô tả Situation & Job:**
  > Khi **vừa làm xong bản đầu tiên của bài tập/bài lab có chấm điểm và chuẩn bị nộp lên hệ thống trước deadline**, **học viên** đang cố **rà soát để chắc chắn bài làm đã đáp ứng hết các yêu cầu và tiêu chí chấm (rubric/checkpoint)** bằng cách **tự đọc dò lại đề bài, đối chiếu thủ công hoặc nhờ công cụ bên ngoài/bạn bè xem phụ**.

- **JTBD Hypothesis:**
  > Khi **chuẩn bị bấm nộp một bài tập có nhiều yêu cầu và tiêu chí chấm**, tôi muốn **biết chắc mình không bỏ sót tiêu chí nào hoặc chỗ nào chưa đạt mức kỳ vọng của người chấm**, để có thể **chỉnh sửa kịp thời ngay lúc kiến thức còn tươi và yên tâm nộp bài mà không bị mất điểm đáng tiếc**.

### 2.5. Pain — Hai cách giải thích cạnh tranh

- **Pain Hypothesis A (Điểm mù tự rà soát & độ phức tạp/mơ hồ của tiêu chí):**
  > Khi **vừa làm xong bài và tự kiểm tra lại trước lúc nộp**, **học viên** gặp khó khăn trong việc **xác định bài làm đã đáp ứng hết các tiêu chí chấm (rubric/checkpoint) hay chưa** vì **bài có nhiều yêu cầu chi tiết, tiêu chí mô tả khái quát và người viết bị quen mắt nên không nhìn được bài bằng con mắt người chấm**, dẫn đến **bỏ sót những lỗi lẽ ra tự sửa được ngay, chỉ phát hiện sau khi chờ lâu mới nhận điểm — lúc kiến thức đã nguội và không còn cơ hội/động lực sửa lại**.

- **Pain Hypothesis B — Cách giải thích cạnh tranh (Áp lực sát hạn deadline & chi phí công sức sửa bài):**
  > Khi **chuẩn bị nộp bài tập lên hệ thống**, **học viên** gặp khó khăn trong việc **đảm bảo bài làm khớp trọn vẹn với mọi tiêu chí chấm** vì **họ thường hoàn thành bài rất sát giờ deadline trong trạng thái cạn năng lượng và việc dò sửa lại từng phần tốn quá nhiều thời gian so với điểm số tăng thêm**, dẫn đến **họ chấp nhận nộp luôn bản "đủ có để nộp" mà bỏ qua bước đối chiếu kỹ theo rubric dù biết bài có thể còn thiếu sót**.

- **Giả thuyết nhóm chọn để điều tra trước:** **Pain Hypothesis A** *(đồng thời đặt câu hỏi kiểm chứng luôn yếu tố thời gian sát hạn của **Pain Hypothesis B**)*.
- **Lý do chọn:** Giả thuyết A là tiền đề sống còn của hướng giải pháp ban đầu (giả định rằng học viên *có thời gian* và *muốn kiểm tra/sửa bài*, chỉ là *không tự kiểm soát hết các tiêu chí*). Nếu thực tế rơi vào Giả thuyết B (luôn làm sát phút chót nên dù biết lỗi cũng không sửa kịp), can thiệp ở bước bấm nút "Nộp bài" sẽ thất bại và nhóm buộc phải đổi hướng.

### 2.6. Evidence Map — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn (Ủng hộ giả thuyết A) | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Học viên kể được lần nộp bài gần đây có hoàn thành trước deadline một khoảng thời gian và có dừng lại tìm cách kiểm tra bài trước khi nộp lên LMS. | Học viên luôn làm xong ở phút cuối cùng rồi bấm nộp vội cho kịp giờ (nghiêng sang Giả thuyết B), hoặc khóa học không công bố tiêu chí chấm trước khi nộp. |
| **Pain có ý nghĩa** | Học viên thừa nhận bài có nhiều yêu cầu/checkpoint nên không thể tự đọc lại và kiểm soát hết, hoặc đọc rubric vẫn phân vân không rõ làm vậy đã đạt chưa. | Học viên luôn hoàn toàn tự tin nắm chắc mọi yêu cầu chỉ sau vài phút đọc lướt và dự đoán rất sát điểm số thực tế. |
| **Workaround tồn tại** | Học viên đã chủ động xoay xở: tự lập checklist, gửi bài nhờ bạn xem hộ, hoặc phải copy đề + bài nhờ công cụ AI bên ngoài dò lại trước khi nộp. | Học viên không làm bất kỳ bước kiểm tra nào (kể cả đọc lại bài) dù vẫn còn dư nhiều thời gian trước deadline. |
| **Consequence tồn tại** | Từng bị trừ điểm vì lỗi bỏ sót yêu cầu mà nghĩ lại có thể phát hiện sớm; phải chờ lâu mới nhận phản hồi nên khi biết điểm thì kiến thức đã nguội, chỉ xem điểm rồi bỏ qua không sửa lại. | Hiếm khi bị trừ điểm do sót tiêu chí, hoặc phản hồi từ TA trả về đủ nhanh và cho phép nộp lại nên việc sót lỗi ban đầu không gây hậu quả gì. |
| **Pattern có lặp** | Tình trạng khó tự kiểm soát hết yêu cầu hoặc lấn cấn lúc nộp lặp lại ở nhiều bài tập/bài lab trong khóa học. | Chỉ xảy ra cá biệt một lần duy nhất do đề bài hôm đó bị lỗi diễn đạt. |

### 2.7. Chốt Problem Hypothesis & Solution Parking Lot

- **Problem Hypothesis nhóm mang sang Chặng 2:**
  > Học viên khi làm xong bài tập có nhiều tiêu chí/checkpoint thường không thể tự rà soát và chắc chắn mình đã đáp ứng hết yêu cầu bằng con mắt người chấm, dẫn đến việc phải tìm cách xoay xở kiểm tra thủ công hoặc chỉ phát hiện lỗi có thể sửa sớm sau khi nhận điểm — lúc kiến thức đã nguội và động lực sửa lại thấp hơn.
- **Điều gì phải đúng để giả thuyết đứng vững:**
  1. Học viên làm xong bài trước deadline đủ sớm để còn thời gian kiểm tra và chỉnh sửa bài.
  2. Học viên thực sự muốn kiểm tra bài theo tiêu chí/rubric nhưng cách tự đọc lại bằng mắt vẫn dễ bỏ sót (hoặc workaround hiện tại còn hạn chế).
  3. Việc phát hiện lỗi muộn sau khi chờ chấm gây thiệt hại thực tế (mất điểm đáng tiếc, nguội kiến thức nên không sửa lại).
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  - Đa số người được phỏng vấn luôn nộp sát giờ deadline nên không còn thời gian kiểm tra/sửa bài (**nghiêng sang Giả thuyết B**).
  - Người học luôn tự tin bài đã đủ yêu cầu khi nộp, workaround miễn phí hiện tại (như hỏi nhanh công cụ chat bên ngoài) đã giải quyết trọn vẹn mà không sót lỗi, hoặc phản hồi từ TA đến đủ nhanh nên việc không tự kiểm tra không gây vấn đề gì.

- **Solution Parking Lot (ít nhất 5 hướng giải quyết, có hướng không sử dụng AI):**

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | **Checklist tự kiểm (Self-check gate) gắn từng tiêu chí rubric** kèm ví dụ mẫu *"Đạt"* vs *"Chưa đạt"* ngay trên màn hình xác nhận nộp bài | **Không sử dụng AI** |
| 2 | **Đánh giá chéo nhanh (Quick Peer Review)** ghép cặp 2 học viên đã làm xong bài để dò chéo theo phiếu rubric rút gọn trước deadline | **Không sử dụng AI** |
| 3 | **Khung biểu mẫu nộp bài có cấu trúc (Structured Submission Template)** chia sẵn các mục bắt buộc khớp từng checkpoint để tránh nộp thiếu phần | **Không sử dụng AI** |
| 4 | **Trợ lý đối chiếu tiêu chí trước khi nộp**: rà bài làm với rubric/checkpoint, khoanh vùng mục còn thiếu hoặc sơ sài bằng câu hỏi gợi mở | **Có sử dụng AI** |
| 5 | **Công cụ phân rã đề bài & rubric lúc mới mở bài**: chuyển đề bài dài nhiều checkpoint thành danh sách kiểm tra rõ ràng ngay từ bước bắt đầu làm | **Có sử dụng AI** |

---

## 3. Conversation Guide

Kết quả **Chặng 2** — chuyển Evidence Map thành khung phỏng vấn tìm bằng chứng quá khứ mà không làm lộ giải pháp.

### 3.1. Chốt Big 3 — Ba điều quan trọng nhất cần học

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| **1** | **Quỹ thời gian & hành vi tự kiểm tra bài trước khi nộp** *(Câu hỏi "đáng sợ" phân định Giả thuyết A vs B)* | Lần nộp gần nhất học viên xong bài cách deadline bao lâu; họ thực sự làm gì theo trình tự nào từ lúc làm xong đến lúc nộp; dùng cách/workaround nào để kiểm tra và tốn bao lâu. | Học viên luôn làm sát nút deadline rồi bấm nộp vội không kịp xem lại *(nghiêng về Giả thuyết B)*, hoặc tự đọc lướt rất nhanh đã hoàn toàn chắc chắn đủ yêu cầu mà không cần hỗ trợ gì. |
| **2** | **Rào cản bỏ sót yêu cầu & hậu quả bị trừ điểm thực tế** | Câu chuyện cụ thể về chỗ khó kiểm soát nhất khi tự dò rubric/checkpoint; sự kiện từng bị trừ điểm hoặc nhận góp ý vì lỗi mà nghĩ lại lẽ ra có thể phát hiện sớm trước lúc nộp. | Học viên chưa từng bị mất điểm vì sót tiêu chí/lệch rubric, hoặc workaround hiện tại (ví dụ nhờ bạn bè / AI ngoài) đã dò chuẩn xác 100% không còn vướng mắc gì. |
| **3** | **Trải nghiệm chờ chấm & cách xử lý khi nhận phản hồi muộn** | Khoảng thời gian thực tế từ lúc nộp đến lúc nhận điểm/nhận xét; hành động thực tế của học viên khi đọc nhận xét (có mở bài ra sửa lại không hay chỉ xem điểm rồi bỏ qua, và vì sao). | Phản hồi từ TA trả về rất nhanh và học viên vẫn được sửa nộp lại ngay, nên việc không phát hiện lỗi trước lúc nộp không gây thiệt hại gì. |

### 3.2. Kịch bản phỏng vấn (Conversation Guide)

- **Tiêu chí tuyển người:**
  > Chúng tôi cần nói chuyện với người đã **trực tiếp làm và nộp ít nhất một bài tập / bài lab / báo cáo có chấm điểm theo yêu cầu hoặc rubric** trong vòng **14 ngày** gần đây.

- **Recruitment check** *(câu sàng lọc đúng đối tượng, không tính là evidence chính)*:
  > *"Trong khoảng 1–2 tuần gần đây, bạn có trực tiếp làm và nộp bài tập hoặc bài lab nào có chấm điểm lên hệ thống khóa học không? Đó là bài của môn/chương trình nào vậy?"*

- **Lời mở đầu và xin phép ghi âm** *(nêu mục đích học hỏi, không lộ giải pháp, không xin feedback tính năng)*:
  > *"Chào bạn, mình đang tìm hiểu về trải nghiệm làm và nộp bài tập thực tế của học viên trong các khóa học. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe câu chuyện thật đã diễn ra của bạn trong khoảng 10–15 phút. Mình xin phép ghi âm để ghi nhớ chính xác và bóc transcript phục vụ bài học, bản ghi tuyệt đối không chia sẻ công khai. Bạn có đồng ý không ạ?"*

- **Story opener (Mở câu chuyện neo vào lần gần nhất):**
  > *"Kể mình nghe về bài tập/bài lab gần nhất bạn vừa nộp — tính từ lúc bạn mở đề bài ra làm cho đến lúc bấm nộp bài lên hệ thống thì bạn đã làm những gì và theo thứ tự nào?"*

- **Big 3 Questions (Ba cụm câu hỏi chính nối trực tiếp với Big 3 — hỏi về quá khứ, không dẫn dắt):**

| # | Điều cần học (Big 3) | Câu hỏi chính sẽ dùng | Câu đào sâu (Probes theo ngữ cảnh) |
|---|---|---|---|
| **1** | **Quỹ thời gian & hành vi tự kiểm tra trước khi nộp** *(Câu hỏi "đáng sợ")* | *"Ở bài nộp gần nhất đó, bạn làm xong cách giờ deadline bao lâu, và trước khi bấm nộp chính thức bạn đã làm gì để kiểm tra lại bài của mình?"* | • *"Cụ thể bạn kiểm tra bằng cách nào? Mất bao lâu? Có đối chiếu lại từng mục trong đề/rubric không?"*<br>• *"Bạn có nhờ bạn bè hay dùng công cụ nào hỗ trợ kiểm tra không? Công cụ/người đó giúp được gì và có điểm nào còn hạn chế hay bỏ sót không?"* |
| **2** | **Rào cản bỏ sót & hậu quả bị trừ điểm vì lỗi phát hiện muộn** | *"Trong những lần nộp bài gần đây, có lần nào bạn nhận lại điểm hoặc nhận xét về một thiếu sót mà nghĩ lại lẽ ra mình có thể tự phát hiện trước lúc nộp không? Kể mình nghe lần đó đi."* | • *"Lần đó cụ thể lỗi bị sót là gì? Vì sao lúc kiểm tra trước khi nộp bạn lại chưa nhận ra điểm đó?"*<br>• *"Lúc vừa bấm nộp bài xong có phần nào trong bài mà bạn vẫn thấy chưa chắc chắn không?"* |
| **3** | **Độ trễ phản hồi & hành động sau khi nhận kết quả chấm** | *"Từ lúc bạn nộp bài đến lúc nhận được kết quả chấm và nhận xét thực tế mất bao lâu, và lần gần nhất nhận được nhận xét bạn đã làm gì tiếp theo với bài đó?"* | • *"Bạn có mở bài ra sửa lại theo nhận xét không, hay chỉ xem điểm rồi chuyển sang bài mới? Vì sao?"*<br>• *"Có lần nào trong lúc chờ chấm bạn phát hiện ra chỗ thiếu muốn sửa lại mà đã khóa cổng nộp chưa?"* |

- **Probe bank — Ngân hàng câu đào sâu (dùng linh hoạt theo câu chuyện):**
  - *"Lúc đó chuyện gì xảy ra tiếp theo?"*
  - *"Cụ thể bạn đã làm gì ở bước đó?"*
  - *"Vì sao bạn chọn cách đó?"*
  - *"Phần nào khó nhất hoặc tốn công nhất?"*
  - *"Bạn đã thử cách nào khác chưa?"*
  - *"Việc đó kéo theo hậu quả gì?"*
  - *"Lần gần nhất trước đó chuyện tương tự xảy ra là khi nào?"*

- **Ba phản xạ khi dữ liệu bắt đầu lệch:**

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen hoặc nói xã giao chiều lòng | **Deflect** | Cảm ơn ngắn gọn rồi quay lại hỏi về việc họ đã thực sự làm ở bài nộp gần nhất |
| Câu trả lời chung chung (*"thường thì..."*) hoặc lời hứa tương lai (*"sẽ dùng..."*) | **Anchor** | *"Lần gần nhất chuyện đó thực sự xảy ra là khi nào, ở bài tập nào?"* |
| Ý tưởng hoặc yêu cầu tính năng (feature request) | **Dig** | *"Điều đó giúp bạn giải quyết vướng mắc gì? Hiện tại khi chưa có nó thì bạn đang tự xử lý ra sao?"* |

- **Kết thúc:**
  > *"Cảm ơn bạn đã chia sẻ. Có chi tiết hay trải nghiệm nào quanh việc kiểm tra và nộp bài mà mình chưa kịp hỏi nhưng bạn muốn bổ sung không ạ?"*

### 3.3. Tự rà soát (Checklist Checkpoint 2), Phân công & Điều chỉnh Guide

- [x] Không có câu nào làm lộ solution directive (AI Tutor chấm sơ bộ ở cột bên cạnh).
- [x] Không hỏi ý kiến chủ quan hay dự đoán tương lai; loại bỏ câu mớm sẵn cảm xúc (*"Tự tin hay lo?"* ở bản nháp đầu).
- [x] Story opener đã neo trực tiếp vào lần nộp bài gần nhất.
- [x] Ba câu hỏi trục chính nối trực tiếp với Big 3 và có câu hỏi "đáng sợ" kiểm tra quỹ thời gian sát deadline.
- [x] Phân công đủ 3 thành viên phỏng vấn độc lập: **Nguyễn Tuấn Phong** (`2A202603712`), **Nguyễn Đức Hải** (`2A202603943`), **Nguyễn Tuấn Anh** (`2A202604089`).

**Nội dung đã rà soát và tinh chỉnh cho Conversation Guide:**

| Trước (Bản nháp đầu) | Sau (Bản hoàn thiện Checkpoint 2) | Lý do điều chỉnh |
|---|---|---|
| Trải thành 7 câu hỏi rời; câu 3 hỏi *"Lúc bấm nộp, anh/chị cảm thấy thế nào? Tự tin hay lo?"* | Gom thành **Story opener + 3 cụm Big 3 Questions** rõ trọng tâm; bỏ vế mớm cảm xúc *"Tự tin hay lo?"* và chuyển sang hỏi phần chưa chắc chắn thực tế | Tránh dẫn dắt cảm xúc (leading question) và giúp interviewer không bị đứt mạch sớm ở câu 3/7 trước khi kịp hỏi tới hậu quả |
| Chưa có tiêu chí tuyển người (mở đầu nói *"loại bài nào cũng được"*) và thiếu probe đào sâu khi user nhắc tới việc dùng công cụ ngoài | Thêm tiêu chí tuyển người nộp bài chấm theo yêu cầu/rubric trong **14 ngày** qua; bổ sung probe đào sâu giới hạn của workaround (*"Công cụ đó giúp được gì, có bỏ sót không?"*) | Đảm bảo tuyển đúng bối cảnh bài có tiêu chí chấm và khai thác kỹ rào cản của cách xoay xở hiện tại (rút kinh nghiệm từ lượt phỏng vấn đầu tiên) |

---

## 4. Insight Summary

Kết quả **Chặng 4** — tổng hợp bằng chứng thực tế từ 3 cuộc phỏng vấn độc lập và đối chiếu lại với giả thuyết ban đầu của nhóm.

### 4.1. Bảng gom bằng chứng từ 3 cuộc phỏng vấn

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| **Nguyễn Tuấn Phong** (`2A202603712`) | *"Những bài lab thường sẽ có rất nhiều checkpoint và nhiều yêu cầu. Mình không thể nào mà tự đọc lại và kiểm soát lại được hết. Thế nên là mình đã nhờ AI để kiểm tra lại xem là mình đã làm đúng theo yêu cầu của bài lab chưa."* ([2A202603712-transcript.md](interview/2A202603712-transcript.md)) | Khi bài tập có nhiều tiêu chí/checkpoint, học viên thực sự gặp rào cản quá tải khi tự rà soát bằng mắt và đã chủ động bỏ công dùng workaround (nhờ AI bên ngoài kiểm tra trước khi nộp lên LMS). Tuy nhiên chưa khai thác được liệu workaround này có còn bỏ sót lỗi gây mất điểm hay không. | **Ủng hộ một phần** (xác nhận pain tự rà soát và có workaround; chưa rõ phần hậu quả mất điểm & chờ chấm) |
| **Nguyễn Đức Hải** (`2A202603943`) | *"Trước khi nộp bài thì mình cũng sẽ hỏi các bạn cùng track với mình xem cái hướng đi, hướng làm của mình đang đúng chưa và cũng nhờ AI review lại câu từ để cho nó chỉn chu hơn ạ."* ([2A202603943-transcript.md](interview/2A202603943-transcript.md)) | Học viên không chỉ lo sót chi tiết mà còn không chắc chắn ở mức hướng đi tổng thể (hỏi bạn cùng track để xác nhận). Workaround AI hiện tại mới dừng ở mức trau chuốt câu từ, chưa rõ có đối chiếu từng tiêu chí rubric/checkpoint hay không. Cuộc phỏng vấn quá ngắn nên chưa khai thác được hậu quả và trải nghiệm chờ chấm. | **Ủng hộ một phần** (xác nhận sự không chắc chắn trước khi nộp và có workaround kép; chưa rõ phần hậu quả mất điểm & chờ chấm do phỏng vấn kết thúc sớm) |
| **Nguyễn Tuấn Anh** (`2A202604089`) | *"Khi mà mình làm xong thì mình sẽ sử dụng ChatGPT để kiểm tra lại và cũng đồng thời hỏi bạn bè xem kết quả mình làm là có đúng, có khớp với bạn bè hay không..."* — phát hiện lỗi *"thiếu nhân chia, thiếu số, thiếu dữ kiện"*; đồng thời tự nhận *"khi mà làm bài xong thì mình rất là lười kiểm tra lại bài"* và *"khi mà bài mình đúng rồi thì cô cũng không có gì feedback"*. ([2A202604089-transcript.md](interview/2A202604089-transcript.md)) | Người học thực sự dễ sót dữ kiện/lỗi cơ học và rất ngại tự dò lại thủ công sau khi làm bài căng thẳng. Tuy nhiên với bài tập tính toán có đáp số rõ ràng, workaround kết hợp (ChatGPT + hỏi bạn bè) đã giúp sửa đúng ngay trước lúc nộp nên không phát sinh nỗi đau nhận feedback muộn. | **Vừa ủng hộ một phần, vừa thách thức giả thuyết A** (xác nhận hành vi sót lỗi & dùng workaround, nhưng nghiêng về tâm lý ngại rà bài của Giả thuyết B và cho thấy bài định lượng ít gặp pain chờ rubric) |

### 4.2. Đối chiếu nhanh & Tổng hợp Insight của nhóm

**Bốn câu đối chiếu nhanh giữa 3 cuộc phỏng vấn:**
1. **Hành vi / cách xoay xở tạm (workaround) lặp lại ở ≥ 2 người:** Cả **3/3 người được hỏi** (vừa nộp bài vào ngày hôm trước) đều không tự dò bài thủ công một mình rồi nộp ngay mà chủ động dùng **công cụ AI bên ngoài** để kiểm tra/rà lại câu từ hoặc kết quả trước lúc nộp; đồng thời **2/3 người** (H01, P02) kết hợp **hỏi và đối chiếu chéo với bạn bè cùng lớp/cùng track** trước khi chốt nộp.
2. **Giả thuyết được ủng hộ vs bị thách thức / chưa ai nhắc tới:**
   - *Có tín hiệu ủng hộ:* Vế đầu của **Pain Hypothesis A** (bài có nhiều yêu cầu/checkpoint khiến người học khó tự đọc lại và kiểm soát hết — P01, H01) và một phần **Pain Hypothesis B** (thời gian làm bài ngắn gây tâm lý ngại/lười tự kiểm tra lại thủ công sau khi làm xong — P02).
   - *Chưa có bằng chứng / bị thách thức:* Vế sau của **Pain Hypothesis A** (bị trừ điểm oan và nhận phản hồi muộn khi kiến thức đã nguội) chưa được xác nhận ở P01, H01 (do phỏng vấn dừng sớm) và không xảy ra ở bài tập tính toán của P02 (do đã sửa đúng lỗi trước lúc nộp nên giảng viên không cần nhận xét thêm).
3. **Điều bất ngờ ngoài giả thuyết ban đầu:** (1) Người học đã tự hình thành thói quen kết hợp kép **"AI bên ngoài + hỏi bạn bè"** làm lưới an toàn trước khi nộp chứ không nộp "mù" hoàn toàn; (2) Nỗi lo trước lúc nộp không chỉ là "sót ý lẻ" mà còn là **"không chắc hướng đi/hướng làm tổng thể đã đúng chưa"** (nên mới phải hỏi bạn cùng track vì AI ngoài chỉ đang giúp chuốt câu từ — H01).
4. **Điều vẫn chỉ là giả định, cần kiểm tra tiếp ở Ngày 19:** Liệu bộ đôi workaround hiện tại (ChatGPT/Claude + hỏi bạn cùng khóa) có vẫn bỏ lọt các tiêu chí chấm chuyên biệt trong rubric của giảng viên/TA khiến học viên mất điểm thật hay không, và nỗi đau chờ chấm muộn thực tế nghiêm trọng đến mức nào.

**Tổng hợp 3 Insight cốt lõi:**

- **Insight 1:** Khi làm các bài tập có nhiều checkpoint hoặc chịu áp lực thời gian ngắn, người học khó (hoặc rất ngại) tự đọc dò thủ công từ đầu đến cuối nên đều tìm đến công cụ AI bên ngoài như một bước đệm rà soát trước lúc nộp — thể hiện qua chia sẻ nguyên văn: *"Những bài lab thường sẽ có rất nhiều checkpoint và nhiều yêu cầu. Mình không thể nào mà tự đọc lại và kiểm soát lại được hết. Thế nên là mình đã nhờ AI để kiểm tra lại xem là mình đã làm đúng theo yêu cầu của bài lab chưa"* (P01) và *"khi mà làm bài xong thì mình rất là lười kiểm tra lại bài cũng như là kết quả của mình làm"* (P02).
- **Insight 2:** Việc nhờ AI chung chung bên ngoài hiện chưa đủ tạo sự yên tâm trọn vẹn về mặt định hướng và độ chính xác, buộc người học phải kiểm chứng chéo thêm với bạn bè cùng lớp/cùng track trước khi chốt bài — thể hiện qua hành vi nguyên văn: *"Trước khi nộp bài thì mình cũng sẽ hỏi các bạn cùng track với mình xem cái hướng đi, hướng làm của mình đang đúng chưa và cũng nhờ AI review lại câu từ để cho nó chỉn chu hơn ạ"* (H01) và *"sử dụng ChatGPT để kiểm tra lại và cũng đồng thời hỏi bạn bè xem kết quả mình làm là có đúng, có khớp với bạn bè hay không, xong mình sẽ kết luận cuối cùng"* (P02).
- **Insight 3:** Độ gay gắt của vấn đề phụ thuộc rõ rệt vào dạng bài tập: với bài tính toán có đáp số đúng/sai cố định, workaround hiện tại (ChatGPT + dò đáp số bạn bè) đã giúp bắt sạch lỗi cơ học ngay trước khi nộp nên không phát sinh nỗi đau nhận phản hồi muộn — bằng chứng nguyên văn là người học đã tự phát hiện lỗi *"thiếu nhân chia, thiếu số, thiếu dữ kiện gây ra kết quả sai"* và sau khi nộp *"khi mà bài mình đúng rồi thì cô cũng không có gì feedback"* (P02).

- **Giả thuyết của nhóm:** **Chưa đủ bằng chứng** — Dù cả 3 cuộc phỏng vấn xác nhận người học khó/ngại tự rà soát bài một mình và phải dùng workaround trước khi nộp, nhóm chưa thu được bằng chứng về hậu quả mất điểm thực tế hay nỗi đau chờ chấm muộn (do 2 cuộc phỏng vấn bài lab kết thúc sớm ngay sau câu workaround và câu hỏi về công cụ còn bị dẫn dắt).
- **Ẩn số còn lại (cần kiểm chứng tiếp ở Ngày 19):**
  1. Với các bài lab/dự án mở chấm theo rubric định tính (không có đáp số cố định để so với bạn bè như môn tính toán), đã có trường hợp nào người học **dù đã nhờ AI ngoài + hỏi bạn mà vẫn bị TA trừ điểm vì lệch rubric** chưa?
  2. Điểm vướng thực sự cần giải quyết nằm ở khoảnh khắc **bấm nút "Nộp bài"** (rà sót tiêu chí cuối) hay ngay từ lúc **mới mở đề / đang làm giữa chừng** (xác nhận đi đúng hướng làm)?
  3. Độ trễ trả điểm thực tế của TA ảnh hưởng thế nào tới hành vi xem lại và sửa bài của học viên?

---

## 5. Reflection

### Nguyễn Tuấn Phong — 2A202603712

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   Người dùng xác nhận bài lab có nhiều checkpoint/yêu cầu nên bản thân không thể tự đọc lại và kiểm soát hết trước khi nộp, đồng thời đã chủ động dùng workaround là nhờ AI kiểm tra lại bài. Điều này cho thấy rào cản tự rà soát là có thật, nhưng xuất hiện thêm góc nhìn mới: người học đã tự dùng AI bên ngoài làm workaround nên cần kiểm tra kỹ hơn xem cách làm đó còn vướng mắc hay bỏ sót gì không.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   Câu *"Trong lúc bạn làm lab thì từ lúc mở bài ra cho đến lúc nộp bài thì bạn làm những gì và theo thứ tự nào?"* neo vào quy trình thực tế nên người được phỏng vấn kể được đầy đủ các bước: đọc README → làm checkpoint → kiểm tra → nộp LMS. Câu *"Trước khi nộp bài thì bạn có check lại bài không?"* mở ra được workaround đáng chú ý (nhờ AI kiểm tra), nhưng câu hỏi kèm vế *"hoặc là bạn có dùng các công cụ nào để hỗ trợ không?"* hơi gợi ý hướng công cụ, và mình đã kết thúc sớm ngay khi người dùng vừa nhắc tới workaround nên bỏ lỡ tín hiệu quan trọng nhất.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   Mình sẽ kéo dài cuộc trò chuyện để đào sâu ngay khi nghe thấy workaround nhờ AI: *"Lần gần nhất bạn nhờ AI kiểm tra cụ thể bạn đã đưa những gì vào? Có lần nào AI kiểm tra xong mà lúc nhận điểm vẫn bị sót yêu cầu không?"*, đồng thời hỏi bổ sung về hậu quả thực tế (từng bị trừ điểm chưa) và trải nghiệm chờ phản hồi từ người chấm.

### Nguyễn Đức Hải — 2A202603943

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   Người được phỏng vấn xác nhận quy trình làm bài tương tự các bạn khác (đọc README → làm checkpoint → nộp), nhưng xuất hiện một điểm mới: trước khi nộp, bạn không chỉ nhờ AI kiểm tra mà còn hỏi bạn cùng track để xác nhận **hướng đi, hướng làm** đã đúng chưa — tức là sự không chắc chắn không chỉ ở mức "thiếu sót chi tiết" mà còn ở mức "không biết mình đang đi đúng hướng hay không". Ngoài ra, việc nhờ AI cụ thể là để "review lại câu từ cho chỉn chu" — cho thấy workaround AI hiện tại mới dừng ở mức trau chuốt ngôn ngữ, chưa chắc đã đối chiếu từng tiêu chí rubric/checkpoint.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   Câu *"Trong lúc làm bài lab thì kể từ lúc bạn mở đề ra đến lúc bạn bấm nộp bài, bạn đã làm những gì và làm theo thứ tự nào?"* neo vào quy trình thực tế nên bạn kể được rõ các bước: đọc README → thực hiện checkpoint → kiểm tra cách nộp → submit. Câu *"Lúc trước khi nộp bài thì bạn có hỏi ai hoặc là dùng công cụ nào để kiểm tra lại bài làm?"* mở ra được hai workaround đáng chú ý (hỏi bạn cùng track + nhờ AI review câu từ). Tuy nhiên, câu hỏi này kèm vế mớm *"Ví dụ như là bạn có hỏi bạn bè, ChatGPT hay Claude không?"* — đây là **leading question** gợi ý sẵn công cụ. Ngoài ra, mình đã kết thúc cuộc phỏng vấn ngay sau khi bạn vừa nhắc tới workaround mà không đào sâu thêm — bỏ lỡ cơ hội hỏi về giới hạn của workaround và hậu quả thực tế.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   Mình sẽ kéo dài cuộc phỏng vấn để bao phủ cả 3 cụm Big 3 Questions. Ngay khi nghe bạn nhắc hỏi bạn cùng track và nhờ AI, mình sẽ đào sâu: *"Bạn cùng track kiểm tra giúp bạn bằng cách nào? Có lần nào cả bạn bè lẫn AI đều không phát hiện ra lỗi mà sau đó bạn bị trừ điểm không?"* và *"AI review câu từ cụ thể là review gì — chỉ chỉnh ngữ pháp hay bạn nhờ nó đối chiếu từng checkpoint?"*. Đồng thời mình sẽ bỏ vế mớm tên công cụ trong câu hỏi, thay bằng câu mở: *"Trước khi bấm nộp bạn đã làm gì để kiểm tra lại bài?"* và bổ sung hỏi về trải nghiệm chờ chấm cùng cách xử lý khi nhận phản hồi.

### Nguyễn Tuấn Anh — 2A202604089

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   Mình nhận ra hai điểm mới rất đáng giá: thứ nhất, lý do người học bỏ sót lỗi không hẳn chỉ vì "không có góc nhìn người chấm" như Giả thuyết A, mà vì sau khi làm bài áp lực trong thời gian ngắn thì họ *"rất lười kiểm tra lại bài"* thủ công. Thứ hai, ở các môn bài tập tính toán (như Kế toán quản trị), workaround hiện tại (kết hợp ChatGPT + dò kết quả với bạn bè) đã giúp họ bắt được lỗi thiếu số/thiếu dữ kiện ngay trước khi nộp và không còn gặp nỗi đau nhận feedback muộn từ giảng viên — nghĩa là bài toán của nhóm cần thu hẹp rõ vào các bài tự luận/dự án/lab mở chấm theo rubric định tính, nơi khó so đáp số chéo với bạn bè.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   Câu mở đầu hỏi thẳng về *"bài tập gần nhất bạn nộp ở trường đại học và nộp vào thời điểm nào"* cùng câu *"Bạn đã phát hiện và sửa được lỗi nào không?"* giúp bạn kể rõ bài môn Kế toán quản trị hôm trước và chỉ ra đúng lỗi cụ thể (thiếu nhân chia, thiếu dữ kiện). Tuy nhiên, mình đã mắc lỗi **dẫn dắt (leading question)** ở câu *"bạn có nhờ bạn bè hoặc sử dụng ChatGPT để kiểm tra bài làm không?"* vì mớm sẵn tên công cụ, và câu cuối hỏi *"muốn cải thiện gì cho lần tiếp theo"* hơi kéo về dự đoán tương lai thay vì đào sâu quá khứ (bỏ lỡ cơ hội hỏi xem có lần nào cả ChatGPT và bạn bè đều không phát hiện ra lỗi khiến bạn bị trừ điểm chưa).

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   Về đối tượng (*hỏi ai*): mình sẽ sàng lọc kỹ hơn để gặp người vừa nộp bài tự luận, báo cáo hoặc bài lab có rubric nhiều tiêu chí (thay vì bài toán có đáp số cố định trên lớp). Về câu hỏi (*hỏi gì*): mình sẽ thay câu mớm tên ChatGPT bằng câu mở *"Sau khi giải xong câu cuối đến lúc nộp bài cho cô, bạn đã làm những gì?"*, và đào sâu vào chi phí/thất bại của workaround (*"Mất bao lâu để dò cả ChatGPT lẫn bạn bè? Có lần nào hai bên lệch kết quả hoặc kiểm tra xong vẫn bị trừ điểm không?"*).

---

## 6. AI Support Log

| Người dùng AI | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Nguyễn Tuấn Phong | Claude Code tạo cấu trúc repo, soạn nháp Hypothesis Brief, Conversation Guide, điền Interview Record và Reflection từ transcript | Guide do AI soạn thiếu probe đào sâu, nhảy tắt một số bước ở Chặng 1 và thiếu mục Insight Summary; AI điền record đúng nội dung nhưng không tự đánh giá được chất lượng phỏng vấn | Sau phỏng vấn, nhóm tự đọc lại transcript để nhận ra điểm bỏ lỡ và đối chiếu lại với 4 Gate đánh giá của đề bài |
| Nguyễn Tuấn Anh | Công cụ AI chuyển âm thanh thành văn bản thô; Antigravity hỗ trợ chuẩn hóa Checkpoint 1 & 2, lọc bỏ mốc thời gian tạo file transcript và cấu trúc hóa Interview Record + Reflection từ lời thoại thật | Bản gỡ băng thô của công cụ speech-to-text còn dính mốc thời gian đầu dòng và chú thích phụ `(Trong audio nói "feedback")`; câu chữ gợi ý của AI dễ làm đẹp hóa cuộc phỏng vấn nếu không rà kỹ | Tự kiểm tra đối chiếu từng câu với file ghi âm gốc, giữ nguyên lời thoại tự nhiên của hai bên và thẳng thắn ghi nhận lỗi đặt câu hỏi dẫn dắt (mớm tên ChatGPT) trong Interview Record & Reflection |
| Nguyễn Đức Hải | Claude Code điền Interview Record, transcript và Reflection từ bản ghi chép transcript do người dùng cung cấp | AI điền nội dung đúng theo transcript nhưng không thể tự đánh giá chất lượng phỏng vấn hay phát hiện tín hiệu bị bỏ lỡ nếu không có thêm ngữ cảnh ngoài lời thoại | Tự đọc lại transcript và đối chiếu với Conversation Guide để nhận ra cuộc phỏng vấn quá ngắn, thiếu đào sâu workaround và chưa hỏi về hậu quả/chờ chấm |
