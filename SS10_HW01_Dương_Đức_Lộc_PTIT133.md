# BÀI 1: PHÂN TÍCH & LỰA CHỌN CHIẾN LƯỢC TÀI LIỆU HÓA

---

## 1. ĐÁP ÁN LỰA CHỌN
**PHƯƠNG ÁN B:** Khởi tạo workspace trong **Antigravity**, index toàn bộ thư mục `Guai-api` và sử dụng prompt đóng vai trò **System Analyst** để quét tự động toàn bộ luồng xử lý từ endpoint `/api/v1/checkout` qua các lớp bảo mật và service.

---

## 2. PHÂN TÍCH LÝ DO LỰA CHỌN PHƯƠNG ÁN B
Phương án B là phương án tối ưu nhất vì nó khai thác triệt để sức mạnh cốt lõi của công cụ Antigravity (đặc biệt từ phiên bản 1.23+) so với các công cụ hỗ trợ code thông thường:

*   **Khả năng hiểu toàn bộ Workspace (Full-codebase/Workspace Indexing):** 
    Antigravity không chỉ đọc các file đơn lẻ mà thực hiện phân tích cú pháp (parsing), lập chỉ mục (indexing) toàn bộ cấu trúc dự án. Điều này giúp AI nắm bắt được mối quan hệ giữa các thành phần khác nhau trong hệ thống (Controller, Service, Repository, Security Filter) một cách nhất quán.
*   **Tự động phân tích luồng đi của dữ liệu (Call Graph & Dependency Traversal):** 
    Khi nhận yêu cầu phân tích từ endpoint `/api/v1/checkout`, Antigravity có khả năng tự động lần theo luồng gọi hàm (Call Graph). Nó tự động đi từ cấu hình định tuyến (Routing) $\rightarrow$ JWT Security Filter (kiểm tra quyền truy cập) $\rightarrow$ Controller (nhận request) $\rightarrow$ Service (xử lý nghiệp vụ thanh toán) $\rightarrow$ Repository (truy vấn cơ sở dữ liệu), giúp bao quát toàn bộ logic nghiệp vụ mà không cần sự can thiệp thủ công từ người dùng.
*   **Giảm thiểu tối đa việc mất mát ngữ cảnh (Zero Context Loss):** 
    Bằng việc tự động truy xuất các định nghĩa lớp, kiểu dữ liệu, các lớp ngoại lệ (Exceptions) liên quan trên toàn bộ dự án, Antigravity đảm bảo tài liệu SRS phản ánh chính xác 100% logic đang chạy dưới code, bao gồm cả các trường hợp biên hoặc xử lý lỗi ngầm định.
*   **Sử dụng kỹ thuật Prompt Role-play kết hợp định dạng đầu ra chuẩn hóa (Structured Output):**
    Prompt yêu cầu AI đóng vai là **System Analyst** giúp định hình tư duy phân tích của mô hình (tập trung vào nghiệp vụ, luồng đi của dữ liệu và các điều kiện hơn là giải thích mã nguồn thuần túy). Yêu cầu xuất ra định dạng SRS chuẩn (Pre-conditions, Main flow, Exceptions) giúp kết quả có thể sử dụng ngay lập tức cho tài liệu nghiệp vụ mà không cần chỉnh sửa nhiều.

---

## 3. PHÂN TÍCH LỖ HỔNG LOGIC VÀ RỦI RO CỦA CÁC PHƯƠNG ÁN CÒN LẠI

### 3.1. Phương án A (Bôi đen từng đoạn và dùng GitHub Copilot Chat trong VSCode)
*   **Rủi ro thất thoát ngữ cảnh rất lớn (Severe Context Loss):** 
    GitHub Copilot Chat khi hoạt động theo cách bôi đen từng đoạn code (inline/selection context) sẽ chỉ nhận diện được đoạn code được chọn. Nó hoàn toàn không biết gì về mối liên kết giữa đoạn code đó với các file khác (ví dụ: Service gọi Repository nào, Filter nào đang bảo vệ Controller này).
*   **Gánh nặng tổng hợp thủ công (High Manual Overhead):** 
    Người dùng phải tự mình đi qua từng file, bôi đen, nhận giải thích, sau đó tự chắp vá và xâu chuỗi thông tin. Quá trình này rất dễ dẫn đến sai lệch logic nghiệp vụ do sự hiểu lầm của người dùng khi ghép nối các phần lại với nhau.
*   **Lệch hướng mục tiêu tài liệu (Technical explain vs. Business logic):** 
    Copilot Chat khi giải thích đoạn code ngắn thường tập trung vào khía cạnh kỹ thuật (cú pháp Java, cách dùng thư viện) thay vì cung cấp cái nhìn tổng quan về luồng nghiệp vụ (Business Flow) hay các điều kiện cần có (Pre-conditions) để thực hiện thanh toán.

### 3.2. Phương án C (Copy thủ công 5 file dán vào Web ChatGPT/Gemini)
*   **Rủi ro từ việc lựa chọn chủ quan (Cherry-picking bias):** 
    Khi tự chọn 5 file code để copy, người dùng đã giả định rằng logic thanh toán chỉ nằm ở 5 file đó. Trong thực tế, các luồng phức tạp như thanh toán có thể phụ thuộc vào các file cấu hình Spring Security, các Class Exception Handler dùng chung, các DTO hoặc Entity định nghĩa trạng thái đơn hàng. Bỏ sót bất kỳ file nào cũng dẫn đến tài liệu SRS bị thiếu hoặc sai lệch thông tin nghiêm trọng.
*   **Mất dấu các tham chiếu ngoài (Broken references):** 
    Khi dán code vào cửa sổ chat web, mô hình ngôn ngữ lớn (LLM) không thể thực hiện chức năng "Go to definition" (tìm đến định nghĩa) đối với các thư viện hoặc class khác nằm ngoài 5 file này. Do đó, nếu trong service có gọi một helper class hoặc một service trung gian khác, mô hình sẽ phải "đoán mò" logic của class đó, dẫn đến hiện tượng ảo giác (hallucination).
*   **Hạn chế về khả năng cập nhật (Lack of maintainability):** 
    Mỗi khi mã nguồn được cập nhật hoặc chỉnh sửa, quy trình copy-paste thủ công phải được thực hiện lại từ đầu, rất tốn thời gian và dễ xảy ra sai sót do nhầm lẫn phiên bản.
