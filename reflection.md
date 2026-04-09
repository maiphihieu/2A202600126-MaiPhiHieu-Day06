# BÁO CÁO CÁ NHÂN - DỰ ÁN HR COPILOT

**Họ và tên:** Mai Phi Hiếu  
**MSSV:** 2A202600126  
**Nhiệm vụ đảm nhiệm:** Chat UI & Guardrail ngoài phạm vi  

---

## 1. Đóng góp vào dự án (Contributions)

Trong bản vẽ kiến trúc và phân công luồng công việc của dự án **HR Copilot**, chức trách của tôi là trực tiếp triển khai giao diện người dùng (Front-end) và tích hợp các cơ chế bảo vệ, kiểm soát phản hồi của AI (Guardrails). Cụ thể, tôi đã hoàn thiện những hạng mục sau:

### 1.1. Phát triển Giao diện Trò chuyện (Chat UI) & Landing Page
- **Xây dựng `page.tsx` (Landing Page):** Lên bố cục và phát triển trang chủ đón tiếp người dùng với giao diện thu hút, định hướng người dùng vào các tính năng chính của hệ thống.
- **Phát triển `chat/page.tsx`:** Hoàn thiện giao diện cửa sổ chat chính kết nối trực tiếp với AI. Trong đó, tôi đã lập trình tích hợp:
  - **Chế độ Dark Mode:** Tối ưu hóa trải nghiệm thị giác cho người dùng khi sử dụng phần mềm trong nhiều điều kiện ánh sáng.
  - **Citation Viewer Modal:** Xây dựng modal xem tài liệu trích dẫn. Khi AI trả lời và có trích nguồn dữ liệu (từ RAG), người dùng có thể nhấp vào để kiểm chứng trực tiếp file chính sách nội bộ.
  - **Suggested Questions:** Tính năng gợi ý câu hỏi thông minh giúp nhân viên biết cách bắt đầu cuộc hội thoại một cách tự nhiên.

### 1.2. Thiết lập hệ thống kiểm soát ngoại luồng (Guardrails)
- **Phát triển Tool `reject_out_of_scope`:** Để ngăn chặn tình trạng chatbot trả lời lan man hoặc bị lạm dụng cho các mục đích không thuộc lĩnh vực Nhân sự (HR), tôi đã viết cấu hình nhận diện ngữ cảnh lạc đề (detect off-topic) để AI tự chối từ khéo léo và ném ra cảnh báo **"LỖI NGOÀI LUỒNG"**.

### 1.3. Xây dựng Logic hiển thị phản hồi động (Dynamic Response Rendering)
- Xử lý mượt mà luồng kết quả từ Backend trả về Frontend bằng cách lập trình các điều kiện hiển thị phân tầng (thay đổi màu sắc và UI components tùy theo state của AI):
  - **Fallback/Error (Màu đỏ):** Hiển thị nổi bật các lỗi ngoài luồng hoặc khi AI từ chối trả lời.
  - **Escalated (Màu vàng):** Định dạng riêng cho các phản hồi mang tính chất "chuyển tiếp tác vụ" (chuyển câu hỏi khó/lập ticket sang cho HR Admin thật xử lý).
  - **Bình thường:** Giao diện phản hồi văn bản rõ ràng cho các câu hỏi tra cứu thông thường.

---

## 2. Reflection Cá Nhân (Phản tỉnh & Đúc kết)

### Bài học kinh nghiệm & Quá trình học hỏi
Thông qua những công việc đảm nhận, tôi đã học hỏi được rất nhiều về **Conversational UI/UX** (Thiết kế giao diện hội thoại). Một hệ thống AI giỏi không chỉ nằm ở mô hình hay, mà còn ở cách phần mềm "giao tiếp" và điều hướng kỳ vọng của người dùng. 
Bằng việc làm tính năng `Citation Viewer` và `Suggested Questions`, tôi thấu hiểu việc minh bạch hóa nguồn dữ liệu (Explainability) quan trọng ra sao đối với một hệ thống nội bộ doanh nghiệp.

### Khó khăn & Cách giải quyết
- **Khó khăn:** Một trong những rào cản lớn nhất là đồng bộ hóa trạng thái (state) giữa front-end và chuỗi tư duy của LangGraph (Agent) ở back-end. Việc bóc tách được đúng "Cảnh báo Lỗi" hay "Ticket Escalated" từ khối text sinh ra tự do của LLM để gán class CSS màu (Đỏ/Vàng) đôi lúc gặp rủi ro nếu AI thay đổi cách nói.
- **Giải pháp:** Tôi đã kết hợp với backend set các keyword cứng hoặc flag trạng thái (is_fallback, is_escalated) ngay trong logic của tool `reject_out_of_scope` và tool `escalate_to_hr`, giúp frontend chỉ việc bắt cờ (flag) boolean để render UI vô cùng chính xác, thay vì phải regex trên string phức tạp.

### Kết luận
Trải nghiệm xây dựng UI và Guardrails cho một Agentic Workflow mang lại cho tôi tầm nhìn trực quan về kỹ thuật **AI Safety**. Dự án HR Copilot thực sự là một cơ hội tuyệt vời để tôi nắm vững cách tích hợp nền tảng LLM vào các ứng dụng Web truyền thống, tạo ra những sản phẩm có tính năng bảo mật bối cảnh mạnh mẽ và thao tác UX liền mạch!
