# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án: **Phương án B**

---

## 1. Lý do chọn Phương án B

- **Index toàn bộ mã nguồn (Full-codebase awareness):** Antigravity index toàn bộ thư mục Guai-api, cho phép AI có cái nhìn xuyên suốt từ Controller → Service → Repository → JWT Security Filter. Không bị giới hạn bởi cửa sổ ngữ cảnh hẹp như khi mở từng file riêng lẻ.

- **Prompt duy nhất, output hoàn chỉnh:** Chỉ cần một prompt duy nhất với vai trò "System Analyst" và chỉ thị rõ ràng, AI có thể tổng hợp toàn bộ luồng `/api/v1/checkout` thành một tài liệu SRS Use Case có cấu trúc (Pre-conditions, Main flow, Exceptions) mà không cần can thiệp thủ công nhiều lần.

- **Không thất thoát ngữ cảnh (Zero context loss):** Vì toàn bộ dependency graph được index trong cùng một workspace, AI hiểu được mối quan hệ giữa `CheckoutController` → `CheckoutService` → `CartRepository`/`OrderRepository` → `JwtAuthenticationFilter`. Không bị mất kết nối giữa các tầng.

- **Tiết kiệm thời gian & công sức:** So với Phương án A (mở từng file, copy-paste từng đoạn) và Phương án C (copy thủ công 5 file), Phương án B tự động hóa hoàn toàn việc thu thập ngữ cảnh, giảm thiểu thao tác thủ công dễ sai sót.

- **Tận dụng sức mạnh Session 10 (Multi-file Context Reasoning):** Antigravity v1.23+ cho phép reasoning xuyên file, đây chính là kỹ năng cốt lõi của Session 10 — khả năng kết nối logic nghiệp vụ trải dài qua nhiều tầng kiến trúc.

---

## 2. Phân tích lỗ hổng của Phương án A (VSCode + Copilot Chat)

- **Context loss nghiêm trọng:** Mỗi lần mở một file là một phiên Copilot Chat riêng biệt. AI không nhớ đoạn code ở file trước đó. Người dùng phải thủ công nhắc lại ngữ cảnh hoặc copy-paste nội dung file trước vào prompt — dẫn đến thất thoát thông tin và tốn thời gian.

- **Thiếu khả năng kết nối cross-layer:** Copilot Chat chỉ thấy một file tại một thời điểm. Không thể suy luận rằng `CheckoutController` gọi `CheckoutService`, service gọi `CartRepository`, và `JwtAuthenticationFilter` kiểm tra token trước đó — vì các file này nằm rải rác ở các package khác nhau.

- **Rủi ro bỏ sót logic quan trọng:** Người dùng có thể quên mở một file liên quan (ví dụ: `JwtAuthenticationFilter`), dẫn đến tài liệu SRS thiếu hoàn toàn phần xử lý bảo mật. Việc dựa vào trí nhớ của người dùng để xác định "file nào liên quan" là không đáng tin cậy.

- **Output rời rạc, cần tổng hợp thủ công:** Mỗi lần chat chỉ trả về giải thích cho một đoạn code. Người dùng phải tự tổng hợp 5-6 đoạn giải thích rời rạc thành một tài liệu SRS hoàn chỉnh — đây chính là nguồn gốc của sai sót và mâu thuẫn nội bộ.

---

## 3. Phân tích lỗ hổng của Phương án C (Copy thủ công → ChatGPT/Gemini)

- **Context loss do giới hạn cửa sổ token:** Copy thủ công 5 file Java có thể vượt quá giới hạn context window. Nếu phải cắt bớt, người dùng vô tình bỏ qua logic quan trọng (ví dụ phần JWT filter hoặc exception handling).

- **Thiếu khả năng truy vết dependency:** ChatGPT/Gemini chỉ thấy nội dung được dán vào, không thể tự động khám phá các file phụ thuộc khác (DTO, Entity, Utility classes) mà người dùng có thể không biết để copy. Dẫn đến tài liệu SRS thiếu các ràng buộc dữ liệu quan trọng.

- **Rủi ro sai sót khi copy thủ công:** Con người dễ copy thiếu dòng code, copy sai file, hoặc copy phiên bản cũ của code (khi có nhiều version). Đây là lỗi phổ biến và khó phát hiện.

- **Không có cơ chế xác minh:** Khi dán code vào web ChatGPT/Gemini, không có cách nào để AI kiểm tra rằng "đây có phải là phiên bản mới nhất của code hay không". Ngược lại, Antigravity (Phương án B) luôn đọc trực tiếp từ filesystem -> đảm bảo tính chính xác.

- **Không tận dụng được kỹ năng Session 10:** Phương án C hoàn toàn thủ công, không học được kỹ năng sử dụng công cụ AI chuyên biệt (Antigravity) để tự động hóa việc phân tích multi-file, multi-layer — đây chính là mục tiêu đào tạo của Session 10.
