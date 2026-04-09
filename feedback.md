# FEEDBACK DEMO ROUND - AI PRODUCT HACKATHON

**Người đánh giá / Nhóm:** Nhóm 66 (HR Copilot)  
**Danh sách các nhóm đã theo dõi trong phiên:** Nhóm 9, Nhóm 21, Nhóm 31, Nhóm 66, Nhóm 70, Nhóm 72.

---

## I. Tổng Quan (General Feedback)
Nhìn chung, tất cả các nhóm trong phòng Demo đều đã hoàn thành xuất sắc các chức năng cốt lõi. Giao diện trực quan, luồng hội thoại thiết kế tự nhiên, và kỹ thuật Retrieval-Augmented Generation (RAG) được ứng dụng cực kỳ hiệu quả để giải quyết các bài toán chăm sóc khách hàng và hệ thống nội bộ. Dưới đây là những đánh giá chi tiết và gợi ý phát triển **theo chiều hướng tích cực** dành cho từng đề tài.

---

## II. Đánh giá & Gợi ý: Chủ đề Chatbot Vietnam Airlines (3 Nhóm)

Các nhóm thực hiện đề tài Chatbot hàng không đều thể hiện sự chuyên nghiệp và am hiểu rõ rệt về quy trình dịch vụ vận tải bay.

1. **Nhóm VNA thứ nhất:** 
   - **Điểm sáng:** Tốc độ truy xuất dữ liệu cực kỳ nhanh khi trả lời các chính sách phức tạp về hành lý ký gửi và giấy tờ bay. Cách chatbot của nhóm dẫn dắt người dùng đặt câu hỏi tiếp theo (follow-up questions) rất tự nhiên và thân thiện.
   - **Gợi ý phát triển:** Nhóm có thể cân nhắc tích hợp thêm một luồng "chuyên viên hỗ trợ" (escalate) để chuyển đoạn chat tới nhân viên tổng đài khi gặp trường hợp khách VIP cần giải quyết khiếu nại khẩn cấp.

2. **Nhóm VNA thứ hai:**
   - **Điểm sáng:** Trải nghiệm người dùng (UX) của chatbot rất mượt mà. Khả năng tóm tắt chính sách vé máy bay (đổi/trả vé) được AI tóm lược gọn gàng, chia bullet-points rõ ràng, giúp khách hàng đọc trên ứng dụng di động cực kỳ dễ hiểu mà không bị rối mắt.
   - **Gợi ý phát triển:** Vì đối tượng bay của Vietnam Airlines rất đa dạng, sản phẩm có thể tuyệt vời hơn nữa nếu nhóm tích hợp khả năng tự động nhận diện ngôn ngữ (Language Detection) để trả lời bằng tiếng Anh, tiếng Hàn,... cho khách quốc tế.

3. **Nhóm VNA thứ ba:**
   - **Điểm sáng:** Chatbot xử lý các kịch bản ngoại luồng (Fallback) vô cùng duyên dáng. Khi có câu hỏi ngoài lề không liên quan đến hàng không, bot từ chối khéo léo và tự động điều hướng người dùng quay lại với các dịch vụ bay.
   - **Gợi ý phát triển:** Nhóm có thể thêm dữ liệu (Mock data) về lịch bay hoặc các chương trình khuyến mãi theo mùa, giúp Chatbot có thêm tính năng chủ động đề xuất ưu đãi (Upsell/Cross-sell) cho khách hàng trong lúc chat.

---

## III. Đánh giá & Gợi ý: Chủ đề Chatbot VinBus (2 Nhóm)

Việc làm chatbot cho hệ thống vận tải công cộng đô thị là một bài toán thực tiễn và đòi hỏi khả năng xử lý dữ liệu lộ trình tỉ mỉ. Cả 2 nhóm Vinbus đều giải quyết bài toán này cực kì hiệu quả.

1. **Nhóm Vinbus thứ nhất:**
   - **Điểm sáng:** Khả năng định tuyến và hướng dẫn bắt xe buýt cực kỳ chính xác. Nhóm đã biến hóa khối lượng data khổng lồ về trạm dừng, giờ chạy thành những câu trả lời hội thoại rất "con người" thay vì chỉ là một máy quét bản đồ khô khan.
   - **Gợi ý phát triển:** Sản phẩm sẽ thực sự bứt phá nếu nhóm có thể tích hợp thêm API thời gian thực mang tính mô phỏng (ví dụ: Chatbot trả lời "Xe tuyến 01 sắp tới điểm chờ của bạn trong 5 phút nữa"), mang lại giá trị thực tế cực cao cho người dùng hệ sinh thái Vin.

2. **Nhóm Vinbus thứ hai:**
   - **Điểm sáng:** Giao diện bắt mắt, mang đậm tính nhận diện thương hiệu. Các quy tắc lên xe (thú cưng, đồ cồng kềnh, giá vé) đều được nhúng vào Vector database (RAG) rất chuẩn xác. Chức năng hướng dẫn tìm điểm bắt xe được hỗ trợ rất nhiệt tình.
   - **Gợi ý phát triển:** Nhóm có thể phát triển thêm tính năng "Đánh dấu trạm thường dùng" hoặc "Lưu lộ trình yêu thích" theo lịch sử chat của user. Khi đó Bot sẽ hiểu ngữ cảnh và chỉ đường nhanh hơn vào những lần hỏi lộ trình sau.

---

## IV. Tự đánh giá & Phản tỉnh tâm đắc - Nhóm 66 (HR Copilot)

**Nhóm 66:**
- **Điểm sáng:** Project HR Copilot đã demo thành công một vòng lặp nghiệp vụ hoàn chỉnh: *Tra cứu chính sách HR -> Viết đơn xin nghỉ phép tự động -> Nhóm quyền HR truy cập Dashboard phê duyệt đơn*. Khả năng giới hạn quyền (Role-based Authorization) và tính năng tạo Ticket khẩn cấp cho nhân sự hoạt động chính xác, đánh trúng nhu cầu số hóa nội bộ của các doanh nghiệp.
- **Gợi ý hướng phát triển tiếp theo:** 
  - Khắc phục sự phụ thuộc vào trạng thái Local Database. Nhóm định hướng sẽ chuyển dịch database (MongoDB) lên cloud (MongoDB Atlas) để hệ thống có thể scale và hoạt động trơn tru ở mọi môi trường.
  - Tối ưu hóa lại các tài liệu nội bộ, sổ tay nhân sự bằng phương pháp phân vùng văn bản (Text Splitter / Chunking) nâng cao hơn, giúp LLM nhận diện đúng ngữ cảnh (Context) và tránh hiện tượng nhiễu rác thông tin (Hallucination).
