---
name: exam-generator
description: >-
  Tạo, kiểm định mù đa nhịp, sửa và xuất PDF cho đề thi tham khảo giữa kỳ, cuối kỳ hoặc đề luyện tập
  từ tài liệu học phần (Markdown/text, PDF, ảnh) hoặc hệ sinh thái học tập
  (`Tóm tắt/<Tên_Môn>.md`, `Tóm tắt/source/summary-context.md`, `Tóm tắt/source/tutor-state-<Tên_Môn>.md`).
  Mặc định chạy trọn gói 4 bước (Generate → Review → Revise → Export PDF) trong một lần gọi bằng subagent
  độc lập (dùng Helium cho kiểm định mù 1A/1B & Mini-1B), đồng thời hỗ trợ gọi lẻ từng bước để tiết kiệm quota.
  Hỗ trợ trắc nghiệm, tự luận và đề hỗn hợp với độ khó từ mức 1 đến mức 5 (chặn 10).
---

# Exam Generator

Tạo và hoàn thiện đề tham khảo từ tài liệu học phần hoặc bản tóm tắt/hồ sơ lỗ hổng trong hệ sinh thái học tập, không yêu cầu file cấu hình riêng theo môn. Hướng dẫn và tên file dùng chung cho mọi môn; ngôn ngữ đề theo yêu cầu hoặc tài liệu, mặc định tiếng Việt nếu không rõ.

## 1. Chế độ chạy & Chọn bước

- **Mặc định khi người dùng yêu cầu tạo đề:** Chạy trọn gói **Generate → Review → Revise → Export PDF** trong một lần gọi skill.
- **Chạy lẻ từng bước:** Nếu người dùng chỉ yêu cầu một bước cụ thể (ví dụ chỉ kiểm định, chỉ sửa đề, chỉ xuất PDF, hoặc *"chỉ tạo đề Markdown"*), chỉ thực hiện đúng bước đó với đầu vào tương ứng.
- Đường dẫn ở cột đầu ra tính tương đối theo **thư mục của lượt tạo**; chỉ tạo tệp và thư mục cần cho các bước được thực hiện.

| Bước | Tài liệu cần đọc | Đầu ra của bước |
| :--- | :--- | :--- |
| **1. Generate** | [sources.md](references/sources.md), [generate.md](references/generate.md) | `work/exam.md` *(không đáp án)*, `work/exam-context.md`, và `work/exam-options.md` *(nếu có trắc nghiệm/Đúng-Sai)* |
| **2. Review** | [sources.md](references/sources.md), [review.md](references/review.md) *(tra [generate.md](references/generate.md) khi cần tiêu chí)* | `work/review.md` *(gồm đáp án tự giải + kiểm định)* và `work/review-blind.md` *(nếu có trắc nghiệm/Đúng-Sai)* |
| **3. Revise** | [revise.md](references/revise.md) *(tra [sources.md](references/sources.md), [generate.md](references/generate.md) khi cần)* | `exam-final.md` |
| **4. Export PDF** | [export-pdf.md](references/export-pdf.md) | `exam.pdf` và mã nguồn trong `build/` |

## 2. Điều phối Quy trình & Phân bổ Model

Trong chế độ trọn gói, **Agent cha** chốt thiết kế với người dùng, trực tiếp thực hiện **Generate**, rồi điều phối các subagent độc lập cho đến khi có `exam.pdf` đã kiểm tra trực quan:

1. **Generate (Agent cha):** Chốt yêu cầu, soạn đề sạch đáp án, chạy Python kiểm chứng số học/thuật toán và hoàn tất các tệp `work/` trước khi gọi Reviewer.
2. **Review (Subagent Reviewer độc lập):** Khởi tạo subagent mới (`TypeName: "self"`, ngữ cảnh trắng — không kế thừa lịch sử hội thoại cha; chỉ bàn giao nhiệm vụ, đường dẫn tệp đầu vào/đầu ra và tài liệu hướng dẫn bước).
   - Trước khi đọc đề bài, đặc tả hay nguồn, Reviewer gọi song song tối đa **2 subagent chỉ đọc (`TypeName: "research"`) chạy model nhẹ Helium** để kiểm định mù:
     - **Nhịp 1B (`Model: "Gemini Helium (Low)"`)**: đọc duy nhất `work/exam-options.md` $\to$ `work/review-blind.md` *(bỏ qua nếu đề 100% tự luận/trả lời ngắn)*.
     - **Nhịp 1A (`Model: "Gemini Helium (Medium)"`)**: đọc duy nhất bản đề tự luận hóa `scratch/blind_stems.md` để giải mở, thu hoạch đường sai tự nhiên và gắn cờ spoil/mơ hồ.
     - *(Nếu môi trường không có tên model Helium, dùng fallback `"flash"`.)*
   - Sau đó Reviewer chính đọc `work/exam.md`, `work/exam-context.md`, nguồn, `work/review-blind.md` và vết `1A` để tự giải toàn đề, kiểm chứng Python độc lập và xuất `work/review.md`. Agent cha kiểm tra báo cáo áp dụng đúng bản đề trước khi chuyển bước.
3. **Revise & Export PDF (Subagent Reviser độc lập):** Khởi tạo một subagent `TypeName: "self"` mới (ngữ cảnh trắng) với `work/exam.md`, `work/exam-context.md`, `work/review.md` và nguồn cần thiết.
   - Thực hiện `revise.md` (kèm kiểm tra hồi quy Python và **`Mini-1B`** bằng 1 subagent `research` `Model: "Gemini Helium (Low)"` khi sửa nội dung $\ge 3$ câu trắc nghiệm hoặc đề từng Báo động đỏ ở `1B`) để chốt `exam-final.md`.
   - Cùng Reviser chuyển sang `export-pdf.md` để dựng hình, biên dịch, kiểm tra trực quan từng trang và bàn giao `exam.pdf`. Agent cha nghiệm thu đầu ra và bàn giao cho người dùng.

- **Bảo đảm truy cập & fallback:** Nếu cần sao chép tệp đính kèm vào `work/` để subagent đọc được, ghi rõ đường dẫn bản sao cùng tên tệp gốc trong `work/exam-context.md`. Nếu môi trường không hỗ trợ subagent độc lập hoặc một bước không thể hoàn tất, giữ lại các kết quả dùng được và báo rõ bước/giới hạn còn thiếu.
- **Ranh giới bước:** 3 bước đầu chỉ xuất Markdown/text (hình vẽ ghi bằng block `[MÔ TẢ HÌNH]`). Chỉ `Export PDF` mới dựng hình và dàn trang; tuyệt đối không giải bài, đánh giá độ khó hay sửa nội dung chuyên môn ở bước PDF.

## 3. Nhận Đầu vào & Chốt Thiết kế

- **Không tự dò nguồn ngoài:** Chỉ dùng tệp, thư mục hoặc đường dẫn người dùng cung cấp/chỉ định (hoặc chuyển tiếp từ `summary` / `socratic-study-bridge`). Nếu chưa có nguồn để tạo đề, dùng `ask_question` hỏi nguồn (tài liệu môn học / bản tóm tắt `summary` / kết hợp `summary` + `tutor-state-*.md`). Không tự tạo hay sửa thư mục tài liệu gốc.
- **Xem trực tiếp hình ảnh:** Mở và xem trực tiếp toàn bộ ảnh học thuật liên quan (ảnh riêng hoặc ảnh nhúng/liên kết trong Markdown, đường dẫn tương đối tính từ thư mục file `.md`) trước khi tạo đề hoặc kiểm định. Không dùng OCR/chú thích thay thế việc xem ảnh; nếu không đọc được phải báo rõ, không tự đoán dữ kiện.
- **Chốt thiết kế linh hoạt trong 1 lượt:** Đọc yêu cầu, ngữ cảnh và tài liệu để phân tách phần người dùng đã quyết định/giao tự quyết với phần cần chốt. Với phần còn lại, **đề xuất ngắn gọn phương án có căn cứ** (loại đề, phạm vi, cấu trúc, cách dùng nguồn) gộp cùng các câu hỏi còn thiếu — đặc biệt là **mức khó 1–5** (không tự áp mức mặc định khi người dùng chưa chọn) — để người dùng xác nhận hoặc điều chỉnh nhanh mà không cần đọc lại nguồn. Không dùng biểu mẫu cứng và không hỏi lại thông tin đã có; chờ xác nhận trước khi tạo đề nếu còn quyết định chưa chốt.
- **Thứ tự ưu tiên:** Yêu cầu hiện tại của người dùng $\to$ yêu cầu đã chốt cho lượt đang làm $\to$ bằng chứng từ tài liệu. Không mang mặc định của môn này sang môn khác; hỏi đúng điểm mâu thuẫn nếu các yêu cầu xung đột.

## 4. Hợp đồng Đầu ra, Thư mục & `Zero-Clutter`

- **Tiêu đề & Thông tin đề chính thức:**
  - Tiêu đề chỉ gồm `ĐỀ THI THAM KHẢO GIỮA KỲ <TÊN HỌC PHẦN>`, `ĐỀ THI THAM KHẢO CUỐI KỲ <TÊN HỌC PHẦN>` hoặc `ĐỀ LUYỆN TẬP <TÊN HỌC PHẦN>`.
  - Ngay dưới tiêu đề, trình bày cố định 2 dòng căn lề trái với nhãn in đậm:
    - `**Mức khó:** n/5` *(chỉ ghi `n/5`, không kèm mô tả định tính)*
    - `**Phạm vi:** <mô tả ngắn gọn theo cấu trúc nội dung học phần>`
  - Đổi mẫu tiêu đề và 2 nhãn tương ứng khi đề dùng ngôn ngữ khác tiếng Việt. Giữ nguyên 2 dòng này xuyên suốt từ `work/exam.md` qua `exam-final.md` đến `exam.pdf`. Không tự thêm mã môn, trường, năm học, mã đề, lời giới thiệu hay tuyên bố kiểm định trừ khi người dùng yêu cầu rõ.
- **Cách ly đáp án & Vệ sinh ngữ cảnh:**
  - `work/exam.md` chỉ chứa tiêu đề, 2 dòng thông tin chính thức, hướng dẫn làm bài cần thiết, ngữ liệu, mô tả hình và câu hỏi — **tuyệt đối không chứa đáp án, lời giải hay ghi chú bàn giao**.
  - `work/exam-context.md` lưu đặc tả thiết kế, Subject Profile, quy ước code/ký hiệu trên lớp, thang hiệu chuẩn 1–5, đường dẫn nguồn và ánh xạ khái quát câu hỏi $\to$ lỗ hổng `tutor-state` (nếu có) — **không chứa đáp án, lời giải hay nhãn mức khó thực tế do Generator tự chấm**.
- **Cấu trúc thư mục lượt tạo:** Lưu tại nơi người dùng chỉ định; nếu chưa có thì dùng folder output của chat (nếu có) hoặc `outputs/exams/<môn>/<loại-đề>/<lượt>/` trong workspace được phép ghi. Mỗi lượt có thư mục riêng, không ghi đè lượt khác:

```text
outputs/exams/<môn>/<loại-đề>/<lượt>/
├── exam-final.md           # Bản đề hoàn chỉnh (kèm đáp án theo cấu hình)
├── exam.pdf                # Bản PDF cuối cùng đã nghiệm thu trực quan
├── work/                   # Hồ sơ trung gian Generate & Review
│   ├── exam.md             # Bản đề nháp sạch đáp án
│   ├── exam-context.md     # Bản đặc tả lượt tạo (sạch thiên kiến)
│   ├── exam-options.md     # Chỉ chứa phương án trắc nghiệm/Đúng-Sai (nếu có)
│   ├── review-blind.md     # Báo cáo đoán mù Nhịp 1B (nếu có)
│   └── review.md           # Đáp án tự giải & báo cáo kiểm định
└── build/                  # Chỉ giữ mã nguồn .tex/.typ và hình vector dựng sẵn (nếu tách file)
```

- **Chính sách dọn rác bắt buộc (`Zero-Clutter Policy`):** Sau khi chạy script Python kiểm toán/cắt đề hoặc sau khi biên dịch và nghiệm thu PDF, **xóa sạch 100%** các tệp tạm/rác: `*.aux`, `*.log`, `*.out`, `*.toc`, `*.synctex.gz`, `*.fls`, `*.fdb_latexmk`, mọi script `.py` tạm, ảnh `.png` preview QA, và file tạm trong `scratch/` (`blind_stems.md`, `mini_options.md`).

## 5. Bàn giao Cuối phiên & Chuyển tiếp Hệ sinh thái

Khi hoàn tất phiên, gửi link clickable tới các đầu ra chính, nêu ngắn gọn giới hạn còn ảnh hưởng (nếu có; giữ mọi ghi chú kỹ thuật ngoài file đề) và thực hiện 2 việc sau:

1. **In khối `📋 Lệnh Copy tiếp theo`** điền sẵn đường dẫn `@[...]` thực tế:
   - *Khi đã hoàn tất trọn gói (hoặc xong Revise / Export PDF):*
     ```text
     # 1. Chữa câu sai & kiểm tra tư duy không lộ đáp án (socratic-study-bridge):
     /socratic-study-bridge Chữa câu sai và kiểm tra tư duy từ đề @[.../exam-final.md] và ngữ cảnh @[.../work/exam-context.md]

     # 2. Cập nhật bẫy/dạng bài mới vào bản Tóm tắt môn học (nếu môn có dùng summary):
     /summary Chạy Bước 2 cập nhật @[Tóm tắt/<Tên_Tài_Liệu>.md] theo ngữ cảnh @[Tóm tắt/source/summary-context.md]: bổ sung bẫy/dạng bài mới từ đề @[.../exam-final.md]

     # 3. Tạo đề lượt mới (luot-N+1) chống trùng lặp với lượt này:
     /exam-generator Tạo đề lượt mới từ ngữ cảnh @[.../work/exam-context.md] (đối chiếu chống trùng lặp với @[.../exam-final.md])
     ```
   - *Khi chạy lẻ 1 bước (chỉ Generate hoặc chỉ Review hoặc chỉ Revise):* In lệnh chạy đúng bước kế tiếp (Review / Revise / Export PDF) với đường dẫn thực tế trong `work/` hoặc thư mục lượt.
2. **Hỏi nhanh bằng `ask_question`** (chỉ 1 câu gọn để người dùng chọn bước kế tiếp bằng 1 cú bấm; không tự chạy khi chưa chọn):
   - *"Hoàn tất! Bạn muốn làm gì tiếp theo?"*
     1. `Chữa đề & kiểm tra tư duy từng câu bằng gia sư Socratic (socratic-study-bridge)`
     2. `Cập nhật bẫy/dạng bài mới từ đề này vào bản Tóm tắt (summary Bước 2)`
     3. `Chạy tiếp bước kế tiếp / Tạo thêm lượt đề mới`
     4. `Kết thúc tại đây`
   - Nếu chọn **(1)** đọc `socratic-study-bridge/SKILL.md` (Chế độ 2); chọn **(2)** đọc `summary/SKILL.md` & `references/step2-revise-append.md`; chọn **(3)** tiếp tục đúng yêu cầu; chọn **(4)** dừng gọn nhẹ.
