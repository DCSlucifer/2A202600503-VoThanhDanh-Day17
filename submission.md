# Day 17 Submission

**Student:** Võ Thành Danh - 2A202600503
**Date:** 24/04/2026
**Product idea:** Xây dựng AI pre-sales chatbot agent cho VinFast để tư vấn xe điện, trả lời chính sách, xác định ý định mua, lưu contact và chuyển lead cho sales / showroom phù hợp.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Khách hàng đang cân nhắc mua xe điện sẽ đủ tin tưởng một AI pre-sales agent để tiếp tục hội thoại, nhận gợi ý xe phù hợp, và tự nguyện để lại contact khi câu trả lời rõ ràng, đúng nguồn và có bước tiếp theo cụ thể.

**In-Scope** (tối đa 3):
- [ ] **Tư vấn có kiểm soát bằng knowledge base chính thức** — test giả định: nếu AI trả lời đúng về dòng xe, budget, chính sách bảo hành, hậu mãi, trả góp và so sánh trong guardrail, khách sẽ tiếp tục hội thoại thay vì rời đi.
- [ ] **Xác định ý định mua và thu lead có cấu trúc** — test giả định: nếu AI hỏi đúng câu hỏi về budget, nhu cầu sử dụng, thời điểm mua, nhu cầu trả góp, khu vực và contact, đội sales sẽ nhận được lead tốt hơn so với lead thô.
- [ ] **Routing sang showroom / sales phù hợp** — test giả định: nếu khách được gợi ý showroom gần nhất và sales nhận được summary đầy đủ, khả năng follow-up nhanh và đúng ngữ cảnh sẽ tăng.

**Out-of-Scope:**
- Voice bot / tổng đài thoại — lý do bỏ: chưa cần để test giả định chính về tư vấn và qualification trên kênh chat.
- Tự động phê duyệt khoản vay hoặc tính lãi trả góp cá nhân hóa — lý do bỏ: rủi ro tài chính / pháp lý cao, cần đối tác tài chính và rule chính thức.
- Đặt cọc, thanh toán hoặc giữ xe trực tiếp trong chatbot — lý do bỏ: chưa cần cho MVP; nên chỉ đo qualified lead và handoff trước.
- CRM full-featured thay thế hệ thống hiện tại — lý do bỏ: MVP chỉ cần tạo lead summary và đẩy sang workflow hiện có.
- After-sales ticketing sau khi đã mua xe — lý do bỏ: khác workflow với pre-sales; dễ làm loãng phạm vi.
- So sánh real-time với mọi hãng xe điện trên thị trường — lý do bỏ: rủi ro sai thông tin cao; MVP chỉ dùng comparison matrix đã được phê duyệt.
- Cá nhân hóa sâu theo dữ liệu lịch sử khách hàng — lý do bỏ: cần quyền dữ liệu và tích hợp sâu, không cần để test giá trị đầu tiên.

**Non-Goals:**
- Không để AI đưa ra cam kết pháp lý cuối cùng về giá, khuyến mãi, bảo hành, trả góp hoặc khả năng được duyệt vay.
- Không để AI nói xấu đối thủ hoặc đưa ra so sánh không có nguồn / chưa được phê duyệt.
- Không thay thế hoàn toàn sales; AI chỉ xử lý pre-sales, qualification và handoff.
- Không trả lời ngoài phạm vi knowledge base chính thức nếu không có nguồn đủ tin cậy.

---

## 2. PRD Skeleton

### Problem Statement
> Đội digital sales / customer acquisition của VinFast đang gặp vấn đề phản hồi và phân loại lead inbound chưa đủ nhanh, nhất quán và có cấu trúc khi khách hỏi về xe điện, budget, trả góp, bảo hành, hậu mãi, so sánh và showroom — điều này có thể làm rơi rụng lead nóng trước khi sales kịp tư vấn.

### Target User
> **Business user:** Đội digital sales, CRM, contact center hoặc showroom sales của VinFast, chịu trách nhiệm chuyển inquiry digital thành lead đủ chuẩn để follow-up.
> **End user trong MVP:** Khách hàng cá nhân tại Việt Nam đang cân nhắc mua xe điện VinFast, chưa chắc chọn mẫu xe nào, cần hỏi thông tin trước khi để lại contact hoặc đến showroom.

### User Stories

**Story 1:**
> Với vai trò là khách hàng cá nhân đang cân nhắc mua xe điện, tôi muốn hỏi về dòng xe, budget, trả góp, bảo hành, hậu mãi và so sánh trong một cuộc chat, để tôi có thể hiểu mẫu xe nào phù hợp và quyết định có để lại contact / đi showroom hay không.

**Story 2:**
> Với vai trò là nhân viên sales hoặc CRM của VinFast, tôi muốn nhận một lead summary gồm nhu cầu, budget, mẫu xe quan tâm, thời điểm mua, khu vực, nhu cầu trả góp và lịch sử câu hỏi chính, để tôi có thể follow-up nhanh mà không phải hỏi lại từ đầu.

**Story 3:**
> Với vai trò là khách hàng có ý định đi xem xe, tôi muốn nhận gợi ý showroom / cửa hàng gần nhất dựa trên khu vực của mình, để tôi có thể chuyển từ tìm hiểu online sang tư vấn trực tiếp dễ hơn.

### AI-Specific

**Model Selection:**
- **Model:** LLM đa ngôn ngữ cấp enterprise hỗ trợ RAG, tool/function calling và classification; chưa khóa vendor cụ thể ở MVP.
- **Lý do chọn:** Use case cần tiếng Việt tốt, hiểu ngữ cảnh hội thoại dài, gọi được tool để tra knowledge base, store locator và lead form, đồng thời phải kiểm soát nguồn trả lời. RAG phù hợp hơn fine-tune trong MVP vì thông tin xe, giá, khuyến mãi, chính sách và showroom có thể thay đổi thường xuyên.
- **Trade-offs chấp nhận:** Có thể giới hạn phạm vi trả lời chỉ trong thông tin được phê duyệt; một số câu hỏi phức tạp sẽ bị chuyển sang sales thay vì AI tự xử lý; latency có thể cao hơn FAQ tĩnh nếu cần truy xuất nguồn.
- **Trade-offs không chấp nhận:** Hallucinate giá / khuyến mãi / bảo hành / điều kiện trả góp; đưa ra so sánh đối thủ không có nguồn; thu thập contact khi chưa có sự đồng ý; tự tạo cam kết bán hàng thay mặt VinFast.

**Data Requirements:**
- **Nguồn:**
  - Product catalog chính thức của VinFast: thông số xe, phiên bản, giá niêm yết nếu được phép dùng.
  - Chính sách bảo hành, hậu mãi, pin / sạc, dịch vụ sau bán.
  - Chính sách trả góp / tài chính ở mức thông tin tham khảo được phê duyệt.
  - Danh sách showroom / cửa hàng / đại lý / điểm dịch vụ và khu vực phục vụ.
  - Comparison matrix đã được legal / marketing phê duyệt cho các so sánh nội bộ VinFast và so sánh với đối thủ.
  - CRM lead schema: contact, khu vực, model interest, budget, purchase timeline, financing intent, consent status.
  - Chat transcript hoặc FAQ lịch sử nếu VinFast cho phép dùng để cải thiện intent taxonomy.
- **Owner:** Product Marketing và Legal sở hữu nội dung sản phẩm / chính sách; Sales / CRM sở hữu lead schema và routing rule; Retail Operations sở hữu dữ liệu showroom; Finance / Legal sở hữu nội dung trả góp.
- **Update frequency:**
  - Giá, khuyến mãi, chính sách: cập nhật ngay khi có thay đổi hoặc tối thiểu hằng ngày trong giai đoạn campaign.
  - Showroom / cửa hàng: cập nhật hằng tuần hoặc khi có thay đổi địa điểm.
  - Comparison matrix: cập nhật theo tháng hoặc khi có launch / thay đổi lớn từ đối thủ.
  - Transcript QA: review mẫu hằng tuần trong pilot.
- **Rủi ro data quality:** Dữ liệu giá / khuyến mãi lỗi thời; chính sách giữa các kênh không đồng nhất; comparison với đối thủ thiếu nguồn; store locator thiếu thông tin khu vực; transcript chứa dữ liệu cá nhân chưa được xử lý consent.

**Fallback UX:**
- **Chiến lược:** Kết hợp Expectation Management + Graceful Handover + Human-in-the-loop.
- **Trigger:** AI bị coi là không đủ tự tin khi:
  - confidence score của intent / answer grounding < 0.75;
  - không tìm thấy nguồn trong knowledge base đã phê duyệt;
  - câu hỏi liên quan đến giá cuối cùng, khuyến mãi hiện hành, điều kiện trả góp cá nhân, cam kết bảo hành, tranh chấp, khiếu nại hoặc so sánh nhạy cảm với đối thủ;
  - khách yêu cầu quyết định mua / tài chính mang tính cá nhân hóa;
  - vị trí của khách không đủ rõ để gợi ý showroom gần nhất;
  - người dùng nhập dữ liệu cá nhân nhưng chưa đồng ý điều khoản thu thập contact.
- **Hành động:**
  - AI không trả lời đoán. Hệ thống hiển thị: “Mình chưa đủ chắc để trả lời chính xác câu này. Mình có thể chuyển bạn cho tư vấn viên VinFast hoặc ghi nhận câu hỏi để sales phản hồi.”
  - Nếu câu hỏi vẫn nằm trong pre-sales, AI hỏi thêm 1 câu làm rõ.
  - Nếu rủi ro cao, AI tạo handoff summary và chuyển sang sales / contact center.
  - Với thông tin chính sách, AI hiển thị nguồn hoặc ghi rõ “thông tin tham khảo, cần xác nhận lại với tư vấn viên”.
- **User options:**
  - “Kết nối tư vấn viên”
  - “Để lại số điện thoại”
  - “Xem showroom gần nhất”
  - “Hỏi câu khác”
  - “Không đồng ý lưu thông tin liên hệ”
  - “Chỉnh lại khu vực / ngân sách / nhu cầu”

### Success Metrics
- **Primary metric:** Qualified next-step completion rate.
- **Cách đo:** Số hội thoại high-intent có đủ 4/6 thông tin quan trọng và hoàn thành ít nhất một bước tiếp theo có giá trị: để lại contact, chọn showroom gần nhất, hoặc yêu cầu sales gọi lại / tổng số hội thoại high-intent.
- **Ngưỡng thành công:** ≥ 25% hội thoại high-intent hoàn thành qualified next step trong 4 tuần pilot.
- **Timeframe đo lường:** 4 tuần đầu pilot, sau khi knowledge base và routing rule được kiểm duyệt.

**Secondary metrics:**
- Answer grounded rate ≥ 90% cho các câu trả lời có nguồn trong knowledge base.
- Sales acceptance rate ≥ 70% đối với lead summary được chuyển sang sales.
- Median handoff time từ lúc khách đồng ý để lại contact đến lúc lead xuất hiện trong workflow sales < 5 phút.
- Escalation correctness: ≥ 90% câu hỏi rủi ro cao được chuyển sang người thật thay vì AI tự trả lời.

### Dependencies & Constraints
- Cần knowledge base chính thức và có owner cập nhật.
- Cần rule rõ về thông tin nào AI được phép trả lời, thông tin nào bắt buộc handoff.
- Cần store locator hoặc danh sách showroom có cấu trúc.
- Cần CRM / lead capture endpoint hoặc workflow tạm thời để chuyển lead.
- Cần consent flow cho việc lưu contact và dữ liệu hội thoại.
- Cần legal review cho nội dung liên quan đến giá, khuyến mãi, bảo hành, trả góp và so sánh đối thủ.
- Cần dashboard đo conversion theo từng bước: inquiry → high-intent → qualified lead → sales follow-up → showroom / test drive nếu có dữ liệu.
- Không dùng dữ liệu cá nhân để training nếu chưa có cơ chế xin phép và xử lý dữ liệu phù hợp.

---

## 3. Hypothesis Table

### Hypothesis 1 — Tư vấn có kiểm soát bằng knowledge base chính thức
> “Chúng tôi tin rằng AI trả lời dựa trên knowledge base chính thức và gợi ý mẫu xe theo budget / use case sẽ giúp khách hàng cá nhân đang tìm hiểu xe điện hiểu lựa chọn phù hợp hơn và tiếp tục sang bước qualification.
> Chúng tôi sẽ biết mình đúng khi thấy ≥ 60% người dùng hỏi về sản phẩm / budget / so sánh tiếp tục trả lời ít nhất một câu qualification sau khi nhận tư vấn, trong vòng 4 tuần pilot.”

**Riskiest assumption:** Khách hàng sẽ tin và tiếp tục tương tác với AI nếu câu trả lời rõ, có nguồn và không quá chung chung.

**Cách test cheapest:** Dùng prototype chat hoặc Wizard-of-Oz MVP: AI draft câu trả lời từ knowledge base, người vận hành kiểm tra trước khi gửi, đo tỷ lệ khách tiếp tục trả lời câu qualification sau khi nhận tư vấn.

---

### Hypothesis 2 — Xác định ý định mua và thu lead có cấu trúc
> “Chúng tôi tin rằng flow qualification thông minh sẽ giúp đội digital sales / CRM nhận được lead có ngữ cảnh rõ hơn so với lead thô.
> Chúng tôi sẽ biết mình đúng khi thấy ≥ 30% hội thoại high-intent để lại contact có consent và hoàn thành ít nhất 4/6 trường lead quan trọng trong vòng 4 tuần pilot.”

**Riskiest assumption:** Khách hàng sẵn sàng để lại contact cho AI khi họ cảm thấy câu trả lời đủ hữu ích và bước tiếp theo rõ ràng.

**Cách test cheapest:** Sau 3–5 lượt hỏi đáp có giá trị, hiển thị form nhẹ để xin contact và hỏi thêm budget / khu vực / thời điểm mua; đo drop-off và field completion rate trước khi tích hợp CRM thật.

---

### Hypothesis 3 — Routing sang showroom / sales phù hợp
> “Chúng tôi tin rằng gợi ý showroom gần nhất và tạo handoff summary sẽ giúp sales follow-up nhanh hơn và giảm việc hỏi lại từ đầu.
> Chúng tôi sẽ biết mình đúng khi thấy ≥ 70% lead summary được sales đánh giá là đủ hữu ích để follow-up ngay, và median handoff time < 5 phút trong vòng 4 tuần pilot.”

**Riskiest assumption:** Lead summary do AI tạo đủ đúng và đủ ngắn để sales thật sự dùng, thay vì bỏ qua hoặc hỏi lại khách từ đầu.

**Cách test cheapest:** Trong pilot nhỏ, gửi lead summary qua Google Sheet / CRM sandbox / Slack nội bộ cho một nhóm sales thử nghiệm, yêu cầu họ đánh giá “dùng được ngay / cần hỏi lại nhiều / không dùng được” sau mỗi lead.

---

## 4. PMF Scorecard

**Aha Moment:**
> Một khách đang phân vân mua xe điện hỏi về ngân sách / nhu cầu sử dụng / trả góp / so sánh, nhận được gợi ý 1–2 mẫu VinFast phù hợp kèm giải thích rõ ràng, sau đó tự nguyện để lại contact hoặc chọn showroom gần nhất để được tư vấn tiếp.

**Actionable Metric:**
> **Qualified next-step completion rate** = số hội thoại high-intent đạt Aha Moment và hoàn thành một bước tiếp theo có giá trị / tổng số hội thoại high-intent.
> Một “qualified next step” chỉ được tính khi có ít nhất 4/6 trường: contact có consent, model interest, budget range, location, purchase timeline, financing intent.

**PMF Method:**
> **Giai đoạn MVP:** Aha Moment tracking.
> **Ngưỡng thành công:** ≥ 25% hội thoại high-intent đạt qualified next step trong 4 tuần pilot.
> **Giai đoạn sau pilot:** Sean Ellis Test với nhóm sales / CRM nội bộ và một nhóm khách đã dùng agent. Tín hiệu PMF ban đầu: > 40% người dùng trả lời “Very disappointed” nếu agent không còn tồn tại trong workflow pre-sales.

**Vanity Metrics tôi sẽ không dùng:**
- Tổng số lượt chat.
- Tổng số tin nhắn AI trả lời.
- Số lượt truy cập widget.
- Thời lượng hội thoại trung bình nếu không tạo lead đủ chuẩn.
- Số lượt hỏi về từng mẫu xe nhưng không có next step.
- “AI answered rate” nếu không đo grounded answer và conversion sang lead.

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**
1. **Scope creep: bản đầu cố làm quá nhiều việc cùng lúc — tư vấn mọi dòng xe, so sánh mọi đối thủ, hậu mãi, trả góp, định vị cửa hàng, CRM và contact center.**
   **Action:** Accept.
   **Lý do:** MVP chỉ giữ 3 phần bắt buộc: tư vấn có kiểm soát, qualification/contact capture, và routing/handoff. Các phần như voice bot, payment, CRM đầy đủ và after-sales ticketing được chuyển sang Out-of-Scope.

2. **Fallback UX ban đầu chưa đủ mạnh cho các câu hỏi rủi ro cao như giá, khuyến mãi, trả góp, bảo hành và so sánh đối thủ.**
   **Action:** Accept.
   **Lý do:** Đây là các vùng có rủi ro pháp lý và niềm tin thương hiệu. Bản B bổ sung trigger cụ thể: confidence < 0.75, không có nguồn trong knowledge base, câu hỏi nhạy cảm, thiếu consent hoặc thiếu vị trí.

3. **Metric ban đầu dễ rơi vào vanity metric nếu chỉ đo số lượt chat hoặc số câu AI trả lời.**
   **Action:** Accept.
   **Lý do:** Bản B chuyển sang đo Qualified next-step completion rate, tức là chỉ tính giá trị khi khách high-intent hoàn thành bước có ích cho sales: để lại contact, chọn showroom hoặc yêu cầu tư vấn.

4. **Hypothesis yếu nhất là giả định khách sẽ để lại contact cho AI.**
   **Action:** Partial.
   **Lý do:** Giữ giả định này vì nó là core của sản phẩm, nhưng không build full trước. Cách test rẻ nhất là prototype hoặc Wizard-of-Oz để đo drop-off trước khi tích hợp CRM thật.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Version A đang là “chatbot trả lời tất cả về VinFast”. Version B được cắt lại thành “AI pre-sales agent có guardrail, đo khả năng biến inquiry thành qualified lead”. Thay đổi này làm MVP hẹp hơn, nhưng đo được giá trị kinh doanh rõ hơn và giảm rủi ro AI trả lời sai.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary, PRD, Hypothesis, PMF] đang yếu nhất?

> **Fallback UX và Measurement** là hai phần yếu nhất. Fallback UX khó vì sản phẩm chạm vào thông tin nhạy cảm như giá, khuyến mãi, trả góp, bảo hành và so sánh đối thủ. Measurement cũng còn rủi ro vì chưa có dữ liệu funnel thật từ VinFast để biết ngưỡng 25% qualified next-step completion có thực tế hay không.

Open questions muốn giải đáp tiếp:
1. VinFast hiện đang đo lead quality và lead-to-test-drive / lead-to-showroom như thế nào?
2. Những loại câu hỏi nào sales muốn AI tự trả lời, và loại nào bắt buộc chuyển sang người thật?
3. Knowledge base chính thức có thể được cập nhật theo thời gian thực đến mức nào?
4. Khách hàng có sẵn sàng chia sẻ số điện thoại sau bao nhiêu lượt tương tác với AI?
5. Success metric đầu tiên nên tối ưu cho qualified lead, test-drive booking hay showroom visit?
