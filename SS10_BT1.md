# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

**1. Đáp án lựa chọn:**
Phương án tối ưu nhất là: **Phương án B**.

**2. Phân tích lý do chọn Phương án B:**
* **Khả năng nắm bắt toàn bộ ngữ cảnh (Full Context Awareness):** Antigravity với khả năng index toàn bộ workspace cho phép AI có cái nhìn tổng quan về hệ thống. Nó hiểu được bức tranh toàn cảnh và mối liên hệ mật thiết giữa các thành phần khác nhau như Controller, Service, Repository và Security Filter mà không bị giới hạn ở một file đơn lẻ.
* **Tự động theo vết luồng thực thi (Tracing & Navigation):** Sức mạnh thực sự của một AI Agent (như Antigravity) nằm ở khả năng phân tích độc lập. Từ một điểm bắt đầu (endpoint `/api/v1/checkout`), nó có thể tự động dò theo luồng gọi hàm đi qua các tầng của ứng dụng để xây dựng lại logic nghiệp vụ từ đầu đến cuối một cách chính xác.
* **Tối ưu hóa năng suất và tính tự động cao:** Thay vì phải bóc tách, đọc và sao chép thủ công, người dùng chỉ cần cung cấp một prompt rõ ràng với yêu cầu về vai trò (System Analyst) và cấu trúc (SRS, Pre-conditions, Main flow, Exceptions). AI tự thực hiện các bước thu thập mã nguồn và trực tiếp tổng hợp thành tài liệu hoàn chỉnh.

**3. Phân tích lỗ hổng logic và rủi ro của hai phương án còn lại:**

* **Phương án A (Mở và hỏi Copilot từng file trong VSCode):**
    * **Thất thoát ngữ cảnh (Context Loss) nghiêm trọng:** Việc bôi đen và hỏi từng đoạn code chỉ mang lại những giải thích cục bộ, rời rạc (chỉ biết hàm đó làm gì mà không biết nó nằm ở bước nào trong quy trình tổng thể).
    * **Gánh nặng tổng hợp thuộc về con người:** Sau khi AI giải thích 5-6 đoạn khác nhau, người dùng vẫn phải tự "lắp ghép" chúng lại để thành một tài liệu mạch lạc. Quá trình này cực kỳ tốn thời gian và dễ dẫn đến sai lệch, đặc biệt với các logic phức tạp đan chéo nhau.

* **Phương án C (Copy thủ công 5 file vào giao diện Web chat):**
    * **Giới hạn về Context Window và Attention Degradation:** Dù các mô hình hiện tại có context lớn, việc nhồi nhét nhiều file code gộp lại một chỗ dễ khiến mô hình AI bị "trôi" hoặc suy giảm độ tập trung ở phần giữa của prompt, dẫn tới bỏ sót các chi tiết nghiệp vụ hoặc Exception quan trọng.
    * **Điểm mù dữ liệu (Blind spot):** Phương án này phụ thuộc vào việc con người tự xác định đúng và đủ "5 file code". Nếu trong quá trình xử lý có gọi đến một `Enum`, một hàm `Utility`, hoặc một service thứ 6 nào đó mà người dùng quên copy vào, AI sẽ không có thông tin, dẫn tới việc dự đoán sai (Hallucination) hoặc mô tả không đầy đủ đặc tả logic.
    * **Khó khăn trong việc cập nhật:** Việc sao chép thủ công tạo ra các phiên bản mã nguồn tĩnh ở khung chat. Mỗi khi code có sự thay đổi hoặc cập nhật, người dùng buộc phải thực hiện lại chuỗi thao tác copy-paste cồng kềnh.
