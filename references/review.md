# Bước 2 — Kiểm định Mù Đa Nhịp (`Review`)

Mục tiêu: kiểm định độc lập đề bài, tự giải chốt đáp án kiểm định, bắt lỗi lộ phương án/lộ lời dẫn và đề xuất nâng cấp phương án nhiễu theo đường sai thực tế. **Không sửa file đề và không xuất PDF ở bước này.**

## 1. Pha 1 — Kiểm định Mù Song Song bằng Helium (Chạy TRƯỚC khi Reviewer đọc đề/nguồn)

Để chống thiên kiến mỏ neo và tiết kiệm token model lớn, thực hiện pha mù trước khi Reviewer chính mở nội dung đề, bản đặc tả hay nguồn:

1. **Chuẩn bị 2 payload mù:**
   - **Payload 1B (`work/exam-options.md`):** Dùng trực tiếp `work/exam-options.md` từ bước Generate (nếu đang chạy lẻ Bước 2 trên đề có sẵn chưa tách file, viết script `.py` tạm cắt riêng các lựa chọn A/B/C/D hoặc mệnh đề Đúng/Sai sang `work/exam-options.md`). *Bỏ qua Nhịp 1B nếu đề 100% Tự luận / Trả lời ngắn.*
   - **Payload 1A (`scratch/blind_stems.md`):** Chạy script `.py` tạm (`sys.stdout.reconfigure(encoding='utf-8')`, không dùng `python -c` đa dòng) đọc `work/exam.md` (hoặc file đề được giao), giữ nguyên tiêu đề, hướng dẫn chung, lời dẫn, bảng, code và `[MÔ TẢ HÌNH]`; **xóa sạch 100%** mọi dòng lựa chọn `A/B/C/D` (giữ các mệnh đề Đúng/Sai cần xét) và xóa sạch mọi phần đáp án/lời giải nếu là đề có sẵn.
2. **Gọi song song 2 subagent `research` cách ly tuyệt đối:**
   *(Quy tắc cách ly: mỗi subagent chỉ được phép đọc duy nhất 1 file payload được truyền; cấm đọc `work/exam.md`, `work/exam-context.md`, tài liệu nguồn hay file của subagent kia. Fallback `"flash"` nếu môi trường không có tên Helium.)*
   - **Nhịp 1B — Đoán mù chỉ nhìn phương án (`Model: "Gemini Helium (Low)"`, khi có trắc nghiệm/Đúng-Sai):**
     - Đọc duy nhất `work/exam-options.md`.
     - Đánh giá khả năng đoán đúng hoặc loại trừ phương án chỉ dựa vào bề mặt (độ dài, cấu trúc, ký hiệu, độ chính xác số liệu, giọng văn, mức độ quả quyết, điều kiện, giao thành phần lặp nhiều…).
     - Chỉ đưa dự đoán khi có căn cứ; trả về theo từng câu: phương án dự đoán/loại trừ, mức tự tin (`Cao` / `Trung bình` / `Đoán mò`) và tín hiệu bề mặt. Reviewer lưu kết quả vào **`work/review-blind.md`**.
   - **Nhịp 1A — Giải mù tự luận hóa (`Model: "Gemini Helium (Medium)"`):**
     - Đọc duy nhất `scratch/blind_stems.md`.
     - Giải lần lượt từng câu/ý từ đầu đến cuối; trả về ngắn gọn **kết quả tự giải kèm tóm tắt phép tính/bước suy luận chính** (giữ nguyên vết tư duy để thu hoạch đường sai tự nhiên nếu giải lệch) và **cờ cảm nhận đề** (lời dẫn tự spoil lỗi/đáp án, dẫn chiếu slide/bài giảng, thiếu giả thiết/quy ước, đa nghĩa).
3. **Fallback & Dọn rác ngay:** Nếu môi trường không hỗ trợ `invoke_subagent`, Reviewer đọc riêng `work/exam-options.md` lập `work/review-blind.md` trước khi đọc đề/nguồn và ghi rõ giới hạn trong `work/review.md`. Ngay sau khi 2 subagent trả kết quả, **xóa sạch** `scratch/blind_stems.md` và script cắt tạm (`Zero-Clutter`).

## 2. Pha 2 — Thẩm định Chuyên môn & Kiểm chứng Độc lập (Reviewer chính)

Sau Pha 1, Reviewer mở đọc toàn bộ `work/exam.md`, `work/exam-context.md` (nếu có), toàn bộ tài liệu nguồn theo `sources.md` (bao gồm mở xem trực tiếp toàn bộ ảnh học thuật), `work/review-blind.md` và vết giải `1A`.

- **Xác định mục tiêu đánh giá:** Đối chiếu 2 dòng `**Mức khó:**` và `**Phạm vi:**` trên đề với `work/exam-context.md` và yêu cầu hiện tại (ưu tiên yêu cầu mới rõ ràng của người dùng). Dùng đúng thang hiệu chuẩn 1–5 trong `work/exam-context.md`; nếu thiếu nhưng đủ nguồn thì tái dựng theo `generate.md` và ghi lại vào `work/review.md`. Nếu thiếu nguồn, vẫn kiểm định nội dung nội tại và phân biệt rõ kết luận chưa đủ căn cứ.
- **Tự giải toàn đề & Kiểm chứng Python độc lập:**
  - Tự giải mọi câu/ý theo đúng điều kiện trên đề để lập **Đáp án tự giải kiểm định** (nếu kiểm định đề có sẵn đáp án, tự giải xong mới đối chiếu chênh lệch).
  - **Bắt buộc viết và chạy script `.py` kiểm chứng độc lập** (UTF-8, xóa sạch sau khi chạy) cho toàn bộ câu định lượng, đại số, giải tích, xác suất, truy vết CTDL/code, thuật toán và biên sai số $(d+1)\cdot 10^{-k} \le \delta_{\text{ngưỡng}}$.
  - Với các câu `1A` giải lệch đáp án chuẩn, phân loại rõ: *(i) đề thiếu dữ kiện/quy ước hoặc đa nghĩa*; hoặc *(ii) `1A` sập đúng bẫy chuyên môn tốt (lưu vết sai này để dùng ở Pha 3)*.
- **Chấm điểm `work/review-blind.md` (Nhịp 1B — `Options-Only Leakage Score`):**
  - Đối chiếu dự đoán `1B` với đáp án tự giải, tính tỷ lệ đoán trúng tổng $r_{\text{total}}$ và tách riêng các câu đoán trúng có tín hiệu bề mặt thật (`Cao`/`Trung bình`).
  - **Thang ngưỡng 3 tầng cho trắc nghiệm 4 lựa chọn** (mốc ngẫu nhiên 25%):
    - **$r_{\text{total}} \le 30\%$** và không có câu lộ tín hiệu bề mặt rõ $\to$ **Đạt tốt**.
    - **$30\% < r_{\text{total}} \le 45\%$** *(hoặc bất kỳ câu lẻ nào bị đoán trúng kèm đúng tín hiệu lộ)* $\to$ **Cảnh báo vàng** (yêu cầu sửa nhiễu riêng từng câu lộ).
    - **$r_{\text{total}} > 45\%$** *(hoặc $> 50\%$ khi $N < 15$)* $\to$ **Báo động đỏ** (lộ hệ thống, yêu cầu tái thiết kế phương án nhiễu diện rộng ở Revise).
  - **Câu Đúng/Sai (2 lựa chọn, mốc 50%):** Báo động đỏ khi **$> 65\%$** trên các mệnh đề đoán trúng có tín hiệu ngôn từ/hình thức.
- **Kiểm tra đầy đủ các chốt chặn chất lượng:**
  - **Đường tắt câu trắc nghiệm ghép (`Partial-Answer Leakage`) & Giải thích thừa:** Thử bỏ lần lượt từng thành phần mà câu chủ đích đánh giá — nếu phần còn lại đủ chọn duy nhất đáp án, chỉ ra lỗ hổng và hướng xử lý (chỉnh lời dẫn/bộ phương án nếu là mục tiêu đánh giá, hoặc rút gọn nếu chỉ là ý bổ trợ). Rà vế giải thích thừa trong phương án theo `generate.md`.
  - **`Anti-Spoiler` & Cấm dẫn chiếu tài liệu:** Bắt lỗi nghiêm mọi lời dẫn tự khai nguyên nhân lỗi/dòng code sai, tên hàm lộ ý đồ, câu trước giải hộ câu sau, in sẵn công thức cần nhớ, hoặc chứa cụm *"theo bài giảng/slide/giáo trình"*.
  - **Kháng Casio, Phong cách code trên lớp & Độ phủ `tutor-state`:** Bắt lỗi câu thuật toán chỉ hỏi nghiệm cuối khi được dùng máy tính; đối chiếu `Classroom Code & Notation Alignment`, đặc thù `Subject Profile` và độ phủ `subskill <= 3/5` + `Misconceptions`.
  - **Độ khó, Phạm vi, Thời lượng & Tính nguyên bản:** Đánh giá độ khó thực tế từng câu theo 5 trục tư duy (`generate.md` mục 2.1) và đối chiếu toàn đề với profile mục tiêu; kiểm tra phạm vi theo kiến thức thực cần để giải (không coi dạng bài mới ngoài ví dụ nguồn là lỗi); ước lượng thời lượng từ khối lượng bước giải thực tế của `1A`; đối chiếu chống trùng lặp với nguồn (chỉ rõ câu nguồn cụ thể) và với các lượt đề trước (`luot-1`, `luot-2`...).

## 3. Pha 3 — Đề xuất Nâng cấp Cụ thể & Xuất `work/review.md`

- **Nâng cấp nhiễu theo đường sai (`Error-Path Distractor Upgrade`):** Với mọi câu bị cờ `1B`, đường tắt câu ghép hoặc nhiễu yếu, ưu tiên dùng trực tiếp **nhánh suy luận sai thực tế của `1A`** kết hợp các đường sai tự nhiên/`Misconceptions` để ghi sẵn **nội dung 3 phương án nhiễu mới đồng dạng bề mặt** (kèm chú thích mỗi nhiễu ứng với đường sai nào). *Chưa cần xáo vị trí chữ cái A/B/C/D ở bước này — để Revise chốt 1 lần duy nhất.*
- **Viết lại lời dẫn trung tính (`Anti-Spoiler Rewrite`):** Ghi sẵn lời dẫn thay thế cho các câu bị spoil hoặc dẫn chiếu tài liệu.

Xuất **`work/review.md`** gồm 6 mục rõ ràng (không cần chép lại toàn đề hay lời giải dài; không đánh dấu "đạt" khi còn phần quan trọng chưa kiểm tra):
1. **Tổng quan & Bảng Tóm tắt Kiểm định Mù (`1A` / `1B`):** Phiên bản đề, mục tiêu đánh giá, giới hạn nguồn/công cụ; số câu `1A` khớp / lệch / gắn cờ; $r_{\text{total}}$ và trạng thái **Đạt tốt / Cảnh báo vàng / Báo động đỏ** của `1B` (hoặc ghi bỏ qua `1B` nếu 100% tự luận) kèm tóm tắt vấn đề xác minh từ `work/review-blind.md`.
2. **Nhận xét theo từng câu/ý/nhóm ngữ liệu** (kể cả `[MÔ TẢ HÌNH]`): Câu đạt ghi gọn; câu có vấn đề nêu vị trí, căn cứ (Python / `1A` / `1B` / nguồn), ảnh hưởng, mức khó từng câu theo thang 1–5 và **đề xuất sửa cụ thể** (bộ nhiễu đường sai mới / lời dẫn viết lại).
3. **Đáp án tự giải kiểm định** cho mọi câu/ý theo đúng dạng câu (tự luận/câu mở ghi kết quả, ý chính, tiêu chí chấp nhận và điểm theo ý nếu có; ghi rõ nếu thiếu dữ kiện hoặc đa đáp án ngoài chủ ý).
4. **Đánh giá toàn đề:** Cấu trúc, phạm vi & `tutor-state`, phong cách code trên lớp, độ khó thực chất so với profile mục tiêu, độ vừa sức thời lượng, tính nguyên bản và chất lượng phương án/biểu điểm.
5. **Danh sách ưu tiên xử lý cho Revise:** (1) Lỗi tính hợp lệ, sai đáp án, ngoài phạm vi, thiếu dữ kiện, Báo động đỏ `1B`, `Anti-Spoiler` / dẫn chiếu tài liệu $\to$ (2) Sửa nhiễu đường sai, Cảnh báo vàng `1B`, đường tắt câu ghép $\to$ (3) Gợi ý tinh chỉnh tùy chọn.
6. **Thang hiệu chuẩn tái dựng** *(chỉ khi `work/exam-context.md` thiếu thang)*.

Kiểm tra đã xóa sạch 100% file tạm (`scratch/*`, script `.py`). Nếu chạy lẻ Bước 2, bàn giao theo **Mục 5 của [SKILL.md](../SKILL.md)**.
