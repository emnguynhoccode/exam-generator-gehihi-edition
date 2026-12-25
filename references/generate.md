# Bước 1 — Tạo đề Markdown (`Generate`)

Đọc `sources.md` trước. Tạo đề theo thiết kế đã chốt trong `SKILL.md`.

## 1. Chốt thiết kế lượt tạo

Xác định tên học phần, loại đề, phạm vi, cấu trúc, thời lượng/điểm (nếu có), hình thức đáp án bản cuối, mức khó, công cụ được phép, **Subject Profile** (`Math`/`Physics`/`Hybrid`/`Theory`), quy ước code trên lớp và mục tiêu lỗ hổng từ `tutor-state` (nếu có). Lập phân bố chủ đề, kiểu suy luận và khối lượng theo tầm quan trọng trong nguồn; không ép mỗi chương có số câu bằng nhau.

Tính cả khối lượng xử lý ngữ liệu, dữ liệu và phần trả lời. Nếu dạng đánh giá cần tài nguyên ngoài văn bản, xác định khả năng mô phỏng hợp lệ bằng text hoặc trao đổi với người dùng — không tự biến thành câu lý thuyết khác bản chất. Chốt các lựa chọn suy ra từ nguồn theo `SKILL.md` và lưu vào `work/exam-context.md` (không chèn phân tích nguồn vào đề).

## 2. Độ khó & Hiệu chuẩn toàn thang 1–5

Dùng mức khó **1–5** đã chốt với người dùng (nếu chưa rõ, hỏi trong lượt chốt thiết kế; không tự áp mức mặc định).

| Mức | Khi có đề tham chiếu | Khi không có đề tham chiếu |
| :--- | :--- | :--- |
| **1** | **Ngang mức tham chiếu:** Khối lượng và phân bố độ khó tương đương mốc; không dễ hơn | **Mức chuẩn loại đề:** Kiểm tra hiểu kiến thức và vận dụng tình huống quen thuộc, có câu phân hóa; sinh viên ôn đủ hoàn thành phần lớn trong thời gian quy định |
| **2** | **Khó hơn một chút:** Tăng vừa phải câu hiểu bản chất, xét điều kiện hoặc thêm bước suy luận | **Nhỉnh hơn mức chuẩn:** Tăng vừa phải câu giải thích bản chất, xét điều kiện hoặc tình huống có biến đổi |
| **3** | **Khó hơn rõ rệt:** Nhiều câu kết hợp kiến thức, tự chọn phương pháp/mô hình và phân trường hợp | **Khó rõ rệt:** Nhiều câu kết hợp nội dung đã học, tự chọn phương pháp và phân trường hợp |
| **4** | **Khó hơn nhiều:** Phần lớn câu phân loại cao, tự tìm hướng giải hoặc lập luận nhiều bước | **Khó cao:** Phần lớn câu tự tìm hướng giải, tình huống ít quen thuộc hoặc lập luận nhiều bước |
| **5** | **Khó hơn rất nhiều / chặn 10:** Hầu hết câu phân loại nhóm tốt nhất, đòi hỏi tổng hợp và suy luận sâu | **Khó cao nhất / chặn 10:** Hầu hết câu đòi hỏi tổng hợp, suy luận sâu và vận dụng sáng tạo trong phạm vi |

### Nguyên tắc hiệu chuẩn
1. **Dựng đủ cả 5 mức cho lượt hiện tại** trước khi viết câu hỏi, theo 5 trục tư duy: *độ sâu suy luận*, *lựa chọn phương pháp*, *mức kết hợp kiến thức*, *độ mới của tình huống*, *xử lý điều kiện và trường hợp*. Khối lượng tính toán, số liệu xấu hay câu chữ rườm rà chỉ là yếu tố phụ — không dùng làm cách nâng khó; không tăng khó bằng sự mơ hồ hay kiến thức ngoài phạm vi.
2. **Khi có đề tham chiếu (1 hoặc nhiều đề):** Mốc mức 1 có thể lấy từ một đề hoặc **tổng hợp nhiều đề tham chiếu** theo lựa chọn đã chốt. Nếu người dùng yêu cầu lấy trung bình mà không chỉ định trọng số, dùng trọng số ngang nhau; tổng hợp theo yêu cầu tư duy và phân bố độ khó có xét khác biệt phạm vi/cấu trúc/thời lượng (không gán điểm khó tùy ý chia trung bình số học; hỏi làm rõ nếu có nhiều cách hiểu đáng kể). Không có mức dễ hơn mốc.
3. **Khi không có đề tham chiếu:** Dựng profile mức 1 từ mục tiêu học phần, phạm vi, tài liệu, bài tập và thời lượng (nếu có); ghi rõ căn cứ vào `work/exam-context.md`, không khẳng định tương đương đề thi thật.
4. **Phân biệt cặp mức liền kề:** Mỗi hai mức kề nhau phải có khác biệt thực chất về yêu cầu tư duy (không chỉ khác nhãn định tính).
5. **Profile toàn đề:** Mức mục tiêu chi phối profile chung; không ép mọi câu cùng mức (vẫn có câu nền và câu phân hóa phù hợp). Các mức là tương đối theo từng học phần.

## 3. Thiết kế câu hỏi, Chống bẫy & Phương án trắc nghiệm

Chủ động dùng kiến thức chuyên môn tạo câu hỏi mới về góc hỏi, quan hệ suy luận, dữ liệu hoặc cách kết hợp kiến thức — không giữ nguyên bộ khung câu nguồn rồi chỉ thay số hay diễn đạt lại.

- **Chống trùng lặp liên lượt (`Cross-run deduplication`):** Khi tạo lượt mới (`luot-2`, `luot-3`...) trong cùng thư mục `outputs/exams/<môn>/<loại-đề>/` đã có các lượt trước, đọc lướt đề lượt cũ để không lặp nguyên mẫu hàm số, ma trận nhân tỉ lệ hay bộ mệnh đề Đúng/Sai cũ.
- **Cấm dẫn chiếu tài liệu:** Tuyệt đối không dùng các cụm như *"theo bài giảng"*, *"theo slide"*, *"theo giáo trình"* trong câu hỏi.
- **Kháng máy tính cầm tay (`Calculator-resistance`):** Với học phần cho dùng Casio/Vinacal, khi kiểm tra thuật toán (Gauss, LU, Gauss-Jordan, chia đôi, dây cung, tiếp tuyến, lặp đơn, Jacobi, Gauss-Seidel...), tuyệt đối không chỉ hỏi nghiệm cuối tường minh; phải hỏi **trạng thái trung gian của thuật toán** (ma trận bậc thang/vectơ vế phải $\tilde{b}$, phần tử khử bước $k$, giá trị $x_k$, ngưỡng sai số tiên nghiệm/hậu nghiệm) hoặc gắn **tham số $m$**.
- **Chống lộ đáp án trong lời dẫn (`Anti-Spoiler` — bắt buộc mọi dạng câu):**
  - Không mô tả trước nguyên nhân lỗi, chỉ đích danh dòng code thiếu/sai vị trí, hay gợi ý hướng sửa trong lời dẫn.
  - Dùng tên hàm, biến trung tính đúng phong cách trên lớp (ví dụ `isBST`, `xoaChan`, không đặt `isBST_naive`, `buggySort`).
  - Không in sẵn công thức/bất đẳng thức thuộc phạm vi thí sinh phải tự nhớ vào lời dẫn (trừ khi đề gốc cũng cho sẵn); khi phương pháp có nhiều công thức đánh giá (sai số tiên nghiệm/hậu nghiệm, chuẩn hàng/cột...), chỉ gọi bằng **tên hoặc bản chất chuyên môn**.
  - Rà chéo giữa các ý (`a, b, c`) và giữa các phần của đề để câu trước không vô tình giải hộ câu sau. Nêu rõ quy ước khi quyết định cách hiểu (ví dụ: *"viết $\tilde{a}$ sao cho mọi chữ số giữ lại đều là chữ số đáng tin"*).
- **Thiết kế trắc nghiệm (4 tầng chất lượng):**
  1. **Đúng mục tiêu & không giải thích thừa:** Xác định rõ quyết định cần đánh giá trước khi viết lời dẫn và lựa chọn. Chỉ giữ phần giải thích trong phương án khi cần làm rõ nghĩa hoặc phân biệt các phương án cùng kết luận nhưng khác căn cứ/cơ chế/điều kiện (và lời dẫn phải yêu cầu xét đến sự khác biệt đó). Lược bỏ phần nhắc lại dữ kiện hoặc giải hộ bước suy luận.
  2. **3 Đường sai thực tế (`Error-Path Distractors`):** Xác định 3 lối rẽ sai phổ biến nhất khi tự giải tay (sai điều kiện biên/khởi tạo, nhầm dấu/thứ tự toán hạng, nhầm `<` vs `<=`, sót bước cuối, nhầm quy ước, hoặc lấy trực tiếp từ `Misconceptions` trong `tutor-state`), tính ra **kết quả thật của từng đường sai** theo đặc thù `Subject Profile` (`Math` / `Physics` / `Theory` / `Hybrid`).
  3. **Đồng dạng bề mặt (`Options-Only Safe`):** Các lựa chọn cùng cấp độ trả lời, tương xứng độ dài, cấu trúc ngữ pháp, mức độ rào đón, ký hiệu, đơn vị và độ chính xác. Tránh lựa chọn vô lý, trùng nghĩa, chứa nhau ngoài chủ ý; chỉ dùng từ tuyệt đối/có điều kiện khi có ý nghĩa chuyên môn. Không ép cân bằng chữ cái bằng cách làm hỏng câu.
  4. **Chống đường tắt trên lựa chọn ghép (`Partial-Answer Leakage`):** Khi phương án ghép nhiều thành phần, thiết kế để thí sinh phải xét từng thành phần mà câu chủ đích đánh giá (không để biết 1 vế là loại sạch 3 phương án kia); tránh lặp máy móc khung $2 \times 2$ cho mọi câu.
- **Tự luận, câu mở, lập trình & đề hỗn hợp:** Xác định rõ sản phẩm cần nộp, độ sâu, đầu vào/đầu ra/ràng buộc môi trường (không để ví dụ giải hộ nhiệm vụ) và cho phép nhiều cách giải hợp lệ; kiểm tra tổng điểm và quy tắc chọn câu.

## 4. Hình, bảng và nội dung có cấu trúc

Bảng và code viết trực tiếp bằng Markdown/text; công thức dùng cú pháp toán tương thích Markdown (chưa tạo LaTeX). Chỉ dùng hình khi cần cho nội dung/kỹ năng đánh giá; giữ mật độ câu cần đọc hình tương đương nguồn tham chiếu cấu trúc đã chốt. Đặt mô tả ngay sau lời dẫn câu (hoặc trước nhóm câu dùng chung hình):

```text
[MÔ TẢ HÌNH – CÂU <số câu hoặc nhóm câu>]
- Đối tượng và nhãn cần thể hiện: ...
- Bố trí, chiều, cấu trúc, quan hệ hoặc trục/tỷ lệ: ...
- Dữ liệu, ký hiệu và đơn vị cần ghi: ...
- Quy ước thể hiện cần thiết, nếu có: ...
[/MÔ TẢ HÌNH]
```

Mô tả đủ để người dàn trang dựng hình không phải tự giải bài; không ghi kết quả cần tìm, đường phụ lời giải hay dấu hiệu lộ đáp án; không tạo file hình ở bước này.

## 5. Tự rà soát & Xuất đầu ra sạch đáp án

1. **Tự giải & Kiểm chứng Python:** Tự giải từng câu ngay khi tạo (không gọi subagent ở bước này). Với mọi học phần định lượng, toán, khoa học tự nhiên, lập trình/CTDL hoặc kỹ thuật, **bắt buộc chạy 1 script `.py` tạm** (mở đầu `sys.stdout.reconfigure(encoding='utf-8')`, tuyệt đối không dùng `python -c "..."` đa dòng trên PowerShell) để xác minh kết quả số học, vết chạy thuật toán, điều kiện hội tụ, biên chữ số $(d + 1) \times 10^{-k} \le \delta_{\text{ngưỡng}}$ và giá trị thật của cả 3 đường sai nhiễu; **xóa sạch file `.py` tạm** ngay sau khi chạy xong.
2. **Tự soi dấu hiệu lộ & Độ khó thực tế:** Đọc riêng bộ phương án rồi đọc lại cùng lời dẫn để loại bỏ dấu hiệu đoán mù, đường tắt câu ghép và lỗi `Anti-Spoiler`. Đánh giá lại độ khó thực tế theo thang 1–5; nếu lệch profile mục tiêu, chỉnh câu hỏi theo 5 trục tư duy trước khi xuất.
3. **Xuất các tệp vào `work/`:**
   - **`work/exam.md`:** Chỉ gồm tiêu đề + `**Mức khó:** n/5` + `**Phạm vi:** ...` + hướng dẫn làm bài cần thiết, ngữ liệu, mô tả hình và toàn bộ câu hỏi. **Tuyệt đối không đưa đáp án, lời giải, dấu hiệu đáp án đúng, nguồn từng câu hay ghi chú bàn giao vào file này** (giữ đáp án tự kiểm tra ngoài phần bàn giao).
   - **`work/exam-options.md`** *(chỉ tạo khi đề có trắc nghiệm/Đúng-Sai)*: Trích xuất nguyên văn số/định danh câu/ý và toàn bộ phương án tương ứng (giữ nguyên thứ tự, công thức, định dạng), che sạch lời dẫn và đáp án; đối chiếu khớp 100% với `work/exam.md`.
   - **`work/exam-context.md`:** Bản đặc tả ngắn gọn để Reviewer và Reviser làm việc độc lập không cần lịch sử chat, gồm:
     - *Yêu cầu đã chốt:* học phần, loại đề, ngôn ngữ, phạm vi, Subject Profile, quy ước code/ký hiệu trên lớp, cấu trúc, thời lượng/điểm/công cụ, cách trình bày đáp án ở bản cuối, yêu cầu đặc biệt (kể cả quyết định người dùng giao tự quyết).
     - *Hiệu chuẩn độ khó:* mốc mức 1 (có/không đề tham chiếu, cách tổng hợp & trọng số nếu nhiều đề), thang 1–5 đã hiệu chuẩn, mức mục tiêu và profile phân bố mục tiêu.
     - *Nguồn:* đường dẫn tuyệt đối (hoặc bản sao trong `work/` + tên tệp gốc), vai trò, phạm vi đã đọc, phiên bản/kỳ thi.
     - *Ánh xạ lỗ hổng (nếu có `tutor-state`):* chỉ ghi `subskill <= 3/5 / loại Misconception → câu số mấy`.
     - *Giả định & điểm chưa xác minh* (nếu có).
     - **Vệ sinh ngữ cảnh:** Tuyệt đối không ghi lời giải, đáp án tự rà soát, phân bố mức khó thực tế hay nhãn mức khó từng câu do Generator tự chấm vào `work/exam-context.md`.

Nếu tạo nhiều đề trong một lượt, đặt tên riêng rõ ràng và bảo đảm độc lập giữa các đề (trừ khi người dùng yêu cầu mã đề tương đương). Nếu chạy lẻ Bước 1 (dừng ở Generate), bàn giao theo **Mục 5 của [SKILL.md](../SKILL.md)**.
