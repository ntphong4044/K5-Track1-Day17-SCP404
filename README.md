# K5-Track1-Day17-SCP404

Lab ngày 17 — Problem Interview. Danh sách thành viên: [TEAM.md](TEAM.md).

> Các mục đánh dấu _(chưa điền)_ cần nhóm bổ sung bằng nội dung thật của mình.

## 1. Case đã chọn

**Case 1 — AI Tutor: Chấm nhanh bài nộp**

Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: (1) Chấm sơ bộ theo từng tiêu chí của rubric, (2) Đánh dấu những chỗ chưa đạt ngay trong bài, (3) Gợi ý cách sửa cho từng chỗ, (4) Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

## 2. Problem Hypothesis Brief

Kết quả Chặng 1 của nhóm — reverse từ Solution về Pain.

| Mục | Nội dung |
|---|---|
| Solution (ý tưởng ban đầu) | AI đọc bài làm + rubric, chấm sơ bộ theo từng tiêu chí, đánh dấu chỗ chưa đạt và gợi ý sửa trước khi TA chấm chính thức |
| Actor (ai gặp vấn đề) | Học viên đang theo khóa học có bài tập phải nộp và được chấm theo rubric |
| Situation (trong tình huống nào) | Khi vừa làm xong bài và chuẩn bị nộp, nhưng không chắc bài mình đã đáp ứng hết các tiêu chí chấm hay chưa |
| Pain (khó khăn — không chứa tên tính năng) | Không biết bài mình thiếu gì hoặc sai gì so với rubric cho đến khi nhận điểm; muốn tự kiểm tra nhưng dễ bỏ sót vì không nhìn bài bằng con mắt người chấm; phải chờ lâu mới có phản hồi nên mất cơ hội sửa khi kiến thức còn tươi |
| Evidence (bằng chứng nào xác nhận hoặc bác bỏ) | Người được phỏng vấn kể lại: có tự kiểm tra bài trước khi nộp không, từng bị trừ điểm vì lỗi mình có thể phát hiện sớm chưa, cảm thấy thế nào trong lúc chờ kết quả chấm |

**Giả thuyết:** Học viên khi nộp bài tập thường không chắc mình đã đáp ứng hết các tiêu chí chấm, và chỉ phát hiện lỗi có thể sửa được sau khi nhận điểm — lúc đó kiến thức đã nguội và động lực sửa thấp hơn.

**Giả thuyết bị bác bỏ nếu:** Phần lớn người được phỏng vấn cho biết họ luôn tự tin bài đã đủ yêu cầu khi nộp, hoặc phản hồi từ TA đến đủ nhanh nên việc không tự kiểm tra không gây vấn đề gì.

## 3. Conversation Guide (phiên bản cuối)

> **Lưu ý:** Bản này là bản **trước phỏng vấn**. Bảng "Nội dung đã sửa sau phỏng vấn" ở cuối mục này cần nhóm điền sau khi thực hành xong.

### Big 3 — ba điều cần học

1. **Hành vi tự kiểm tra bài:** Học viên có làm gì để kiểm tra bài trước khi nộp không? Nếu có, kiểm tra bằng cách nào và mất bao lâu?
2. **Nỗi đau giữa nộp và nhận phản hồi:** Họ cảm thấy thế nào sau khi bấm nộp? Có lo lắng về điểm không? Đã từng bị trừ điểm vì lỗi có thể phát hiện trước chưa?
3. **Cách xử lý hiện tại khi nhận phản hồi:** Khi nhận kết quả chấm, họ làm gì với nhận xét đó? Có sửa lại không, hay bỏ qua?

### Mở đầu và xin phép ghi âm

> "Chào anh/chị, em đang tìm hiểu về trải nghiệm nộp bài tập của mọi người — bài trên lớp, bài online, loại nào cũng được. Không có câu trả lời đúng hay sai, em chỉ muốn nghe câu chuyện thật của anh/chị. Cuộc trò chuyện khoảng 10–15 phút. Em xin phép ghi âm để ghi nhớ chính xác hơn, bản ghi chỉ dùng cho bài học và không chia sẻ công khai. Anh/chị có đồng ý không ạ?"

### Câu hỏi chính (hỏi về quá khứ, không làm lộ giải pháp)

| # | Câu hỏi | Big 3 | Câu đào sâu |
|---|---|---|---|
| 1 | Bài tập gần nhất anh/chị nộp là bài gì, môn gì? Kể cho em nghe lúc đó đi. | 1 | Bài đó nộp online hay nộp giấy? Làm mất bao lâu? Có deadline không? |
| 2 | Trước khi bấm nộp, anh/chị có làm gì để kiểm tra lại bài không? | 1 | Kiểm tra bằng cách nào? Mất bao lâu? Có đọc lại rubric / yêu cầu đề không? |
| 3 | Lúc bấm nộp, anh/chị cảm thấy thế nào? Tự tin hay lo? | 2 | Lo về điều gì cụ thể? Có chỗ nào trong bài mà lúc nộp đã thấy không chắc chưa? |
| 4 | Có lần nào anh/chị bị trừ điểm hoặc nhận nhận xét về một lỗi mà nghĩ lại thì mình có thể phát hiện trước? | 2 | Lần đó lỗi gì? Anh/chị cảm thấy thế nào khi đọc nhận xét? |
| 5 | Từ lúc nộp đến lúc nhận điểm thường bao lâu? Trong thời gian chờ anh/chị có nghĩ về bài không? | 2 | Có bao giờ muốn sửa lại nhưng không được vì đã nộp rồi không? |
| 6 | Khi nhận kết quả chấm, anh/chị thường làm gì với phần nhận xét? | 3 | Có sửa lại bài không? Hay chỉ xem điểm rồi thôi? Vì sao? |
| 7 | Anh/chị có nhờ ai xem bài trước khi nộp không — bạn bè, anh chị, hoặc công cụ gì? | 3 | Người đó / công cụ đó giúp được gì? Có hạn chế gì không? |

### Kết thúc

> "Cảm ơn anh/chị đã chia sẻ. Có điều gì anh/chị muốn bổ sung mà em chưa hỏi không ạ?"

### Nội dung đã sửa sau phỏng vấn

| Trước | Sau | Lý do |
|---|---|---|
| _(nhóm điền sau khi phỏng vấn xong)_ | | |

## 4. Practice Reflection

### Nguyễn Tuấn Phong — 2A202603712

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   Câu "Trong lúc bạn làm lab thì từ lúc mở bài ra cho đến lúc nộp bài thì bạn làm những gì và theo thứ tự nào?" — câu này neo vào quy trình thực tế nên người được phỏng vấn kể được đầy đủ các bước: đọc README → làm checkpoint → kiểm tra → nộp LMS. Câu "Trước khi nộp bài thì bạn có check lại bài không?" cũng mở ra được workaround đáng chú ý (nhờ AI kiểm tra).

2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   Cuộc phỏng vấn quá ngắn — chỉ hỏi được khoảng 3/7 câu trong Conversation Guide và kết thúc sớm ngay khi người được phỏng vấn vừa nhắc đến workaround (nhờ AI). Lẽ ra cần đào sâu: "AI giúp bạn kiểm tra như thế nào? Có lần nào AI bỏ sót không? Có bao giờ bạn vẫn bị trừ điểm dù đã nhờ AI kiểm tra?" Ngoài ra chưa hỏi được về hậu quả (bị trừ điểm) và trải nghiệm chờ phản hồi — hai mảnh quan trọng để xác nhận pain.

3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   _(nhóm điền sau khi tổng hợp cả 3 cuộc phỏng vấn)_

### Nguyễn Đức Hải — 2A202603943

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
   _(chưa điền)_
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
   _(chưa điền)_
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?
   _(chưa điền)_

### Nguyễn Tuấn Anh — 2A202604089

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
   _(chưa điền)_
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
   _(chưa điền)_
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?
   _(chưa điền)_

## 5. AI Support Log

| Người dùng AI | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|
| Nguyễn Tuấn Phong | Claude Code tạo cấu trúc repo, soạn nháp Hypothesis Brief, Conversation Guide, điền Interview Record và Reflection từ transcript | Guide do AI soạn thiếu probe đào sâu; AI điền record đúng nội dung nhưng không tự đánh giá được chất lượng phỏng vấn | Sau phỏng vấn, nhóm bổ sung probe vào guide; tự đọc lại transcript để nhận ra điểm cần cải thiện |
