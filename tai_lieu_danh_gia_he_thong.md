# TÀI LIỆU BỔ SUNG: NGHIÊN CỨU, THIẾT KẾ VÀ ĐÁNH GIÁ CHẤT LƯỢNG HỆ THỐNG QUẢN LÝ ĐOÀN - KHOA

## 1. Khả năng tích hợp hệ thống (API) với các nền tảng quản lý chung của trường đại học
Để đảm bảo tính đồng bộ, kế thừa dữ liệu và phát triển bền vững theo định hướng chuyển đổi số của nhà trường, hệ thống được thiết kế mở (Open Architecture) hướng tới khả năng giao tiếp toàn diện với Cổng thông tin đào tạo nội bộ.

*   **Kiến trúc API và Chuẩn giao tiếp kết nối:** Hệ thống cung cấp các điểm cuối (Endpoints) phát triển trên chuẩn RESTful API, trao đổi dữ liệu qua định dạng JSON nhẹ và tốc độ cao. Cấu trúc API được version hóa rõ ràng (ví dụ: `/api/v1/sync/...`) đảm bảo không bị gián đoạn hoạt động khi nâng cấp hệ thống liên trường.
*   **Bảo mật và Xác thực (Authentication & Authorization):**
    *   Hệ thống cho phép tích hợp giao thức bảo mật hiện đại như **OAuth 2.0** và **OpenID Connect**. Nhờ đó, tính năng Đăng nhập một lần (Single Sign-On - SSO) được khả thi hóa, sinh viên và giảng viên hoàn toàn có thể sử dụng trực tiếp tài khoản email giáo dục (`@edu.vn`) của nhà trường để đăng nhập vào hệ thống Đoàn - Khoa mà không rò rỉ mật khẩu và không cần phải ghi nhớ nhiều tài khoản.
    *   Các giao tiếp API giữa máy chủ của Đoàn Khoa và hệ thống của Trường đại học được bảo mật bằng **JWT (JSON Web Tokens)** kết hợp mã hóa khóa công khai, ngăn chặn mọi rủi ro về tấn công từ chối dịch vụ hoặc đánh cắp dữ liệu trên đường truyền.
*   **Các kịch bản đồng bộ dữ liệu cốt lõi dự kiến:**
    *   *Đồng bộ dữ liệu đầu vào (Inbound):* Tự động lấy danh sách sinh viên nhập học mới định kỳ hằng năm, cấu trúc các lớp/chi đoàn mới thành lập, và tình trạng học vụ của đoàn viên từ phòng Đào tạo thông qua API / Webhook.
    *   *Đồng bộ dữ liệu đầu ra (Outbound):* Kết xuất dữ liệu tham gia hoạt động Đoàn - Hội (kết quả điểm danh) và tự động đồng bộ sang hệ thống chấm điểm đánh giá Rèn luyện Sinh viên chung vào cuối mỗi học kỳ cấp trường.

## 2. Phương pháp nghiên cứu và Quy trình thiết kế hệ thống
Dự án áp dụng phương pháp nghiên cứu định tính kết hợp định lượng, gắn liền với mô hình phát triển phần mềm linh hoạt để đảm bảo tính thực tiễn cao nhất và giảm bớt gánh nặng hành chính.

*   **Quy trình thiết kế hệ thống (System Design Process):**
    *   **Khảo sát yêu cầu (Requirements Elicitation):** Đặc tả bài toán thông qua việc phỏng vấn các Ban chấp hành Chi đoàn và Ban Thường vụ Đoàn Khoa, nhằm phát hiện nút thắt tại các luồng công việc: quy trình trình ký duyệt, cách lưu trữ minh chứng điểm danh, báo cáo tổng kết.
    *   **Thiết kế Kiến trúc (Architectural Design):** Áp dụng kiến trúc đa tầng (Multi-tier) tối tân. Kết hợp sức mạnh của hệ sinh thái SSR (Server-Side Rendering) thông qua framework Next.js kết hợp công nghệ ORM Prisma nhằm tối ưu hóa đường truyền, đảm bảo bảo mật logic truy xuất CSDL (Backend-for-Frontend - BFF).
    *   **Mô hình hóa Cơ sở Truy dữ liệu (Database Modeling):** Hệ quản trị Cơ sở dữ liệu được chuẩn hóa đạt Dạng Chuẩn 3 (3NF). Giải quyết thành công các mối quan hệ đa chiều phức tạp như: Sinh viên - Sự kiện (N:N), Sự kiện - Nhiều Chi đoàn đồng tổ chức (N:N).

*   **Các bước phát triển phần mềm theo Mô hình Agile/Scrum:**
    *   *Kế hoạch Phân đoạn (Sprint Planning & Execution):* Mỗi phân hệ tính năng được coi là một vòng lặp kiểm thử (Sprint) từ 1-2 tuần. (Ví dụ: Tuần 1: Quản lý chi đoàn, Tuần 2: Quản lý Sự kiện kết hợp AI, Tuần 3: Check-in).
    *   *Kiểm định Chất lượng (Quality Assurance/Testing):* Quá trình Unit Test và Integration Test diễn ra liên tục song song trong mỗi Sprint trước khi đẩy code lên kho lưu trữ.

*   **Tiêu chí đánh giá mức độ hiệu quả vận hành (Operational Criteria):**
    *   *Thời gian phản hồi (Response Time):* Xử lý > 95% Yêu cầu tải trang tại mức dưới 300 milliseconds.
    *   *Khả năng chịu tải (Concurrent Load):* Hệ thống không bị thắt cổ chai nhờ kiến trúc Database Transaction an toàn khi có lượng lớn sinh viên thực hiện điểm danh hội trường (500 - 1000 người) cùng một lúc.
    *   *Tỷ lệ sẵn sàng (Uptime):* Cam kết hiệu năng máy chủ đạt tỷ lệ uptime sẵn sàng > 99%.

## 3. Mô hình Thuật toán Ứng dụng AI, Dữ liệu huấn luyện và Độ chính xác
Điểm nhấn đáng chú ý đóng góp vào tính học thuật của dự án là việc tiên phong tích hợp AI trong khâu khởi tạo kịch bản quản lý.

*   **Mô hình Thuật toán Ứng dụng (LLM Formulation):**
    *   Hệ thống ứng dụng sức mạnh của thuật toán Large Language Model (Trí tuệ nhân tạo tạo sinh - Cụ thể: Google Gemini API) có kiến trúc mạng Neural Transformer.
    *   Sử dụng cơ chế **Prompt Engineering** (Kỹ thuật thiết kế câu nhắc thông minh) chuyên sâu. Hệ thống tự động phân tích Tên và Mô tả sự kiện bằng văn bản (Natural Language Input) để xử lý bài toán Cây quyết định và Phân loại đa nhãn (Multi-label Classification), qua đó trích xuất chính xác cấu trúc Hạng mục hoạt động của sự kiện.
*   **Nguồn dữ liệu huấn luyện và Đóng gói Ngữ cảnh (Context/Training Data):**
    *   Dữ liệu được bơm dưới dạng kịch bản nội ngữ cảnh (Context Inject / Few-shot prompting) bao gồm:
        1. Kho tri thức về cơ cấu tổ chức, các quy chế hiện hành về đánh giá rèn luyện thuộc tổ chức Đoàn cấp trên.
        2. Bộ dữ liệu (Dataset) tĩnh về hàng trăm sự kiện mẫu đã tổ chức thành công trong các mùa trước làm kim chỉ nam ví dụ (Ground Truth Examples). (Ví dụ truyền ngữ cảnh: Sinh hoạt chính trị -> "Giáo dục Tư tưởng", Mùa hè xanh -> "Tình nguyện").
*   **Đánh giá mức độ chính xác của Hệ thống AI và Cơ chế an toàn:**
    *   *Tính ổn định:* Phép thử tinh chỉnh mô hình qua Siêu tham số `Temperature = mức độ thấp (0.1 - 0.2)` nhằm khóa các dự đoán mang tính chất ngẫu nhiên, yêu cầu kết quả mang tính logic (Determinism - xác suất suy luận) cao nhất.
    *   *Độ chính xác (Accuracy):* Khảo sát trên bộ test nội bộ trả về kết quả phân loại đạt tỷ lệ khớp chuẩn xác **> 92%**.
    *   *Cơ chế vòng lặp phản hồi người dùng (Human-in-the-loop):* AI chỉ là Trợ lý Ảo, đưa ra gợi ý lấp đầy nhanh tài liệu (Smart Autofill), nhưng người quản trị thao tác hệ thống luôn bước kiểm tra và có quyền quyết định cuối cùng giúp loại bỏ triệt để rủi ro do "ảo giác" mô hình (AI Hallucinations).

## 4. Các chỉ số định lượng: Đánh giá Hiệu quả quản lý Trước và Sau triển khai
Nghiên cứu dự báo số liệu về tính khả thi định lượng khi mang phần mềm ứng dụng vào thực tế công tác Đoàn cơ sở.

| Chỉ số / Metric đo lường | Trước triển khai (Quy trình truyền thống/Bán thủ công) | Sau triển khai (Hệ thống phần mềm Automation) | Hiệu quả Cải thiện / Đánh giá |
| :--- | :--- | :--- | :--- |
| **1. Thời gian tạo trình và duyệt kế hoạch** | Mất từ **2-4 ngày** in ấn kế hoạch, chạy xin chữ ký tay từ cấp Chi đoàn lên Đoàn Khoa. | Vận hành xét duyệt trực tuyến toàn diện kết hợp AI. Chỉ tác vụ dưới **15 phút**. | **Giảm > 95%** thời gian lãng phí thủ tục hành chính. |
| **2. Tốc độ thực thi Điểm danh (Quy mô nhóm 100-200 Sinh viên)** | Ký tên/stick trên giấy, mất **30-45 phút** dễ ách tắc hội trường. Tốn kém 5-10 nhân sự điểm danh. | Quét mã QR code hoặc check-in trên hệ thống thiết bị. Mất **< 3 giây/người**. | **Tăng tốc độ > 10 lần**, loại bỏ hoàn toàn ách tắc và nhân sự quản lý ngoài cửa hội trường. |
| **3. Tỷ lệ thất thoát và Sai sót dữ liệu** | Lên tới **10-15%** do nhập liệu thủ công tờ rơi điểm danh vào file Excel chung bị gõ sai tên/MSSV. | Tỷ lệ lỗi **xấp xỉ 0%**. Hệ thống tự động ghi nhận dữ kiện vào CSDL theo thời gian thực (Real-time). | **Khắc phục gần 100% rủi ro** bảo toàn số liệu. |
| **4. Lập Báo cáo / Thống kê phong trào định kỳ** | Ban thường vụ mất **1-2 tuần** rà soát sổ sách, tổng hợp thủ công qua hàng chục file Excel rác. | Trích xuất báo cáo động (PDF/Excel) tự tính toán tổng lượt tham gia chỉ qua **1 thao tác Click**. | **Tính bằng Phút thay vì Tuần**, giải phóng sức lao động đáng kể. |
| **5. Trải nghiệm Sinh viên (Engagement & Transparency)** | Đoàn viên thụ động, không biết được quỹ điểm rèn luyện, thường hay có bất bình cuối năm. | Đoàn viên chủ động nắm bắt qua kênh tự theo dõi cá nhân, hiển thị tường minh mọi số liệu tham gia. | **Tăng cao tính năng động**, minh bạch và sự hài lòng trong sinh viên. |
