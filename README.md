# Track 1 - Day 17 — Finding and Validating Pain Points

## 1. Thông tin cá nhân và nhóm

- **MHV:** 2A202601587
- **Họ và tên:** Lê Hà Hải Vân
- **Tên nhóm:** Bàn 1
- **Thành viên nhóm:** 
Lê Hà Hải Vân - 2A202601587 
Lê Minh Khiêm - 2A202601645 
La Thị Thanh Tuyết - 2A202601589
- **Case đã chọn:** Case A — AI Tutor: Diagnostic Refresher

---

## 2. Problem Hypothesis Brief (Chặng 1)

### Solution directive (nguyên văn)
Thêm nút "Tôi vẫn chưa hiểu" vào bài học. Khi học viên bấm nút, AI Tutor sử dụng nội dung bài hiện tại, các câu trả lời gần đây và lịch sử học tập để: đặt 2–3 câu hỏi chẩn đoán ngắn, chọn một khái niệm nền để học viên ôn lại, tạo một phần giải thích ngắn, và đưa học viên trở về bài đang học.

### Capability trung tính
Phát hiện đúng lỗ hổng kiến thức nền đang cản learner, cung cấp một phương pháp ôn lại đúng lúc, đúng chỗ để họ tiếp tục bài học hiện tại mà không phải rời luồng học đi tìm nguồn khác.

### Actor được chọn điều tra trước
**Chọn điều tra trước:** Learner.

**Vì sao chọn nhánh này:** Đây là người trực tiếp bấm nút, trực tiếp chịu pain, và job "hiểu để học tiếp" tồn tại độc lập với feature — dễ tìm evidence trong 7 ngày gần đây nhất.

### Situation & Job
> Khi đang học một bài (video/đọc/bài tập) và gặp một khái niệm không hiểu, learner đang cố hoàn thành bài học đó mà không đứt mạch tiến độ, bằng cách hiện tại: đọc/tua lại nhiều lần, mở tab tìm Google/YouTube, hỏi group chat, hoặc bỏ qua học tiếp dù chưa hiểu.

**JTBD:** Khi tôi bị vướng ở một khái niệm nền chưa nắm chắc, tôi muốn nhanh chóng lấp đúng lỗ hổng đó, để có thể tiếp tục bài hiện tại mà không mất mạch hoặc phải tự đi tìm nơi khác.

### Pain — hai giả thuyết cạnh tranh

**A (thiếu kiến thức nền):** Learner khó tiếp tục vì không nhớ/chưa nắm khái niệm nền → phải tự tìm nơi khác (tốn công, không chắc đúng) hoặc học tiếp trong tình trạng không hiểu → giảm hiệu quả, nguy cơ bỏ dở.

**B (cách trình bày):** "Không hiểu" không phải vì thiếu nền, mà vì nội dung trình bày quá nhanh/cô đọng/thiếu ví dụ. Nếu đúng, việc "ôn khái niệm nền" giải sai vấn đề.

**Chọn điều tra trước: A** — toàn bộ solution directive chỉ hợp lý nếu A đúng.

### Problem Hypothesis
> Khi đang học và gặp khái niệm dựa trên kiến thức nền chưa vững, learner khó tiếp tục vì thiếu cách nhanh để lấp đúng lỗ hổng đó tại chỗ — phải tự tìm nơi khác (tốn công, không chắc đúng) hoặc học tiếp trong tình trạng không hiểu — dẫn đến giảm hiệu quả học và nguy cơ bỏ dở bài.

**Phải đúng để giả thuyết đứng vững:** Pain đến từ thiếu kiến thức nền (không phải cách trình bày); learner chủ động phản ứng khi gặp tình huống này; workaround hiện tại đủ tốn công; tình huống lặp lại đủ thường xuyên.

**Có thể làm sửa/bác bỏ:** Đa số nghiêng về Pain B; learner không có workaround/không thấy khó chịu; vướng mắc chỉ xảy ra ở 1 dạng bài hẹp chứ không phổ biến.

### Solution Parking Lot

| # | Hướng | AI / Không AI |
|---|---|---|
| 1 | Nút "chưa hiểu" → AI chẩn đoán + ôn khái niệm nền (directive gốc) | AI |
| 2 | Learner tự chọn loại vướng mắc rồi điều hướng đúng hướng | AI/rule-based |
| 3 | Prerequisite check trước khi vào bài | AI |
| 4 | Thư viện "giải thích lại theo cách khác" do giảng viên soạn sẵn | **Không AI** |
| 5 | Nút kết nối nhanh tới bạn học đang online / thread hỏi-đáp | Không AI |

---

## 3. Interview

Xem chi tiết Conversation Guide, Practice Reflection và file ghi âm tại [interview/](interview/) — cụ thể [interview/notes.md](interview/notes.md).

---

## 4. AI Support Log

**AI đã giúp:**
- Chặng 1: hỗ trợ dựng khung suy luận Solution → Change → Actor → Situation & Job → Pain → Evidence, và viết hai giả thuyết Pain cạnh tranh (A/B) dựa trên logic của solution directive.
- Chặng 2: gợi ý cách diễn đạt Big 3 Questions và nhiều phương án hỏi câu 1 (nguồn gốc vướng mắc) để tránh làm lộ giả thuyết A/B cho interviewee.
- Chặng 4: đọc transcript phỏng vấn thật (do người dùng cung cấp, đã có consent), tổ chức lại thành Interview Record có cấu trúc, và chỉ ra các khoảng trống trong buổi luyện (câu hỏi A/B chủ động và câu hỏi pattern bị bỏ sót) để đề xuất sửa guide.

**Điểm cần tự kiểm tra / có thể sai hoặc hời hợt:**
- Nhận định "nghiêng A" trong Interview Record là suy luận từ nội dung transcript, cần cả nhóm tự đọc lại transcript và xác nhận đồng ý với cách phân loại này hay không. **Đã kiểm chứng qua phỏng vấn thực tế**
- Các câu hỏi guide mới (ví dụ probe về chatbot nội bộ) chưa được thử nghiệm thật, chỉ là đề xuất dựa trên một buổi luyện duy nhất (n=1) — không nên coi là guide đã hoàn thiện.

**Tự sửa:** Xác minh nhận định nghiêng về solution A, thêm các guide question và probe bank.
