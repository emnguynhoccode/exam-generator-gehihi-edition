# Bước 3 — Sửa đề Markdown & Chốt bản cuối (`Revise`)

## 1. Đọc và xác minh

Đọc `work/exam.md` (hoặc bản đề được chỉ định), `work/review.md` (hoặc phản hồi trực tiếp của người dùng), `work/exam-context.md` và tài liệu nguồn cần thiết để xác minh. Nếu có nhiều phiên bản đề/báo cáo, đối chiếu số câu và nội dung để khớp đúng bản. Thiếu đề hoặc chưa rõ yêu cầu sửa thì hỏi phần thiếu; khi thiếu nguồn, xử lý phần đủ căn cứ và báo rõ phần phụ thuộc chưa làm được.

## 2. Sửa có căn cứ & Đồng bộ toàn đề

- **Xác minh trước khi sửa:** Kiểm tra lại từng nhận xét và **đáp án tự giải** trong `work/review.md` dựa trên đề và nguồn; bác nhận xét sai hoặc thiếu chứng cứ. Giữ các câu tốt; gợi ý tùy chọn chỉ áp dụng khi cải thiện rõ và không đổi yêu cầu đã chốt.
- **Bảo toàn thiết kế & độ khó:** Giữ phạm vi, số câu/ý, cấu trúc, điểm số, hình thức đáp án và profile độ khó đã chốt (trừ điều chỉnh người dùng yêu cầu). Khi sửa hoặc thay câu, giữ đúng vai trò của câu trong phân bố chủ đề và thang độ khó — **không làm câu dễ hơn chỉ để né lỗi**.
- **Áp dụng đồng bộ các chốt chặn chất lượng:**
  - Áp dụng đề xuất **`Anti-Spoiler`**, loại bỏ cụm dẫn chiếu tài liệu (*"theo slide/bài giảng/giáo trình"*), và giữ sát phong cách code/ký hiệu thực hành trên lớp (`Classroom Code & Notation Alignment`).
  - Thay phương án nhiễu yếu/bị cờ lộ bằng **bộ nhiễu 3 đường sai đồng dạng bề mặt** (từ `work/review.md`), xử lý dứt điểm lỗi đường tắt câu trắc nghiệm ghép (`partial-answer leakage`) và lược giải thích thừa theo `generate.md` & `review.md`. Với bẫy lý thuyết tinh tế (như làm tròn số kết hợp kiểm tra độ tin cậy chữ số cuối), diễn đạt lời dẫn tường minh để tránh ngộ nhận.
  - **Hoán vị & cân bằng chữ cái A/B/C/D đúng 1 lần duy nhất:** Sau khi chốt xong toàn bộ nội dung các phương án, xáo vị trí đáp án hợp lý (ví dụ xấp xỉ 5A–5B–5C–5D cho 20 câu) để tránh lặp mẫu đáp án với các lượt trước.
  - Cập nhật đồng bộ ngữ liệu dùng chung, bảng/code, `[MÔ TẢ HÌNH]`, đánh số lại và mọi tham chiếu liên quan. Với tự luận/câu mở, hoàn thiện cả ý chính và tiêu chí chấp nhận nhiều cách giải hợp lệ.

## 3. Kiểm tra Hồi quy, `Mini-1B` và Xuất `exam-final.md`

1. **Tự giải lại & Kiểm tra hồi quy Python (`Regression Check`):**
   - Đối chiếu với `work/review.md` bảo đảm không sót lỗi đã xác minh; tự giải/đánh giá lại toàn bộ câu thay đổi và phần phụ thuộc để chốt đáp án cuối.
   - Với mọi câu có thay đổi số liệu, hàm số/công thức, đoạn code hoặc phương án nhiễu, **bắt buộc chạy script `.py` hồi quy** (`sys.stdout.reconfigure(encoding='utf-8')`, không dùng `python -c` đa dòng) xác nhận duy nhất 1 đáp án đúng, các nhiễu đôi một phân biệt và khớp bảng đáp án cuối đề; **xóa sạch file `.py` tạm** sau khi chạy.
2. **Kiểm tra lại chống đoán mù (`Mini-1B` bằng Helium):**
   - Nếu trong lượt sửa này có **$\ge 3$ câu trắc nghiệm thay đổi nội dung phương án** hoặc đề từng bị **Báo động đỏ** ở Nhịp 1B, xuất riêng phần lựa chọn (đã che đề & đáp án, sau khi xáo chữ cái) của các câu vừa sửa ra `scratch/mini_options.md` và gọi nhanh **1 subagent chỉ đọc (`TypeName: "research"`, `Model: "Gemini Helium (Low)"`; fallback `"flash"`)** chạy `Mini-1B` (cấm đọc file ngoài `scratch/`).
   - Cân chỉnh ngay bề mặt phương án của câu nào vẫn bị đoán trúng kèm tín hiệu lộ, sau đó **xóa sạch `scratch/mini_options.md`** (`Zero-Clutter`).
3. **Đánh giá lại độ khó & Xuất `exam-final.md`:**
   - Dùng thang hiệu chuẩn và profile mục tiêu trong `work/exam-context.md` (hoặc `work/review.md` nếu thiếu context) kiểm tra lại độ khó thực tế của câu thay đổi và phân bố toàn đề.
   - Xuất **`exam-final.md`** hoàn chỉnh ngay tại **thư mục gốc của lượt tạo**, bảo toàn đúng tiêu đề và 2 dòng chính thức `**Mức khó:** n/5`, `**Phạm vi:** ...` (cập nhật khi yêu cầu đổi), loại bỏ mọi ghi chú bàn giao nội bộ và giữ nguyên các block `[MÔ TẢ HÌNH]` tại đúng câu.
   - **Phần đáp án cuối `exam-final.md`:** Mặc định đặt **BẢNG ĐÁP ÁN** cho phần khách quan (số câu/ý và đáp án) và **GỢI Ý ĐÁP ÁN** ngắn cho tự luận/câu mở (kết quả, ý chính, tiêu chí chấp nhận, điểm theo ý nếu có; không viết lời giải dài). Nếu người dùng yêu cầu chỉ giao đề, tách riêng đáp án hoặc thêm lời giải chi tiết, làm đúng yêu cầu đó. Đọc lại toàn bộ `exam-final.md` để đối chiếu số câu và đồng bộ đáp án.
   - Giữ nguyên bản cũ nếu sửa tiếp từ một `exam-final.md` đã có (tạo tên phiên bản rõ ràng trừ khi người dùng yêu cầu ghi đè). Chỉ cập nhật `work/exam-context.md` khi quyết định lượt thay đổi. Báo ngắn ngoài file đề các nhận xét bị bác hoặc phần chưa xử lý được.

Trong quy trình trọn gói, cùng Reviser **chuyển tiếp ngay sang [export-pdf.md](export-pdf.md)** để dựng hình và xuất `exam.pdf`. Khi chạy lẻ bước `Revise`, bàn giao theo **Mục 5 của [SKILL.md](../SKILL.md)**.
