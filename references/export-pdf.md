# Bước 4 — Dàn trang & Xuất PDF (`Export PDF`)

## 1. Giới hạn công việc

Trong quy trình trọn gói, chạy nối tiếp ngay sau `revise.md` trên `exam-final.md` vừa chốt. Khi gọi lẻ, xuất từ bản Markdown người dùng chỉ định (không bắt buộc có báo cáo kiểm định); xác định đúng phiên bản trước khi xuất.

**Bảo toàn tuyệt đối nội dung chuyên môn:** Không đọc lại nguồn để kiểm định, không giải bài, không chấm lại đáp án, không đánh giá độ khó và không sửa câu hỏi. Giữ nguyên văn tiêu đề, 2 dòng thông tin `**Mức khó:**` và `**Phạm vi:**`, chữ, dữ kiện, công thức, ký hiệu, câu/ý, ngữ liệu, code, thứ tự lựa chọn, điểm và phần đáp án (không tự thêm đáp án nếu nguồn không có). Chỉ chuyển đổi định dạng tương đương, dựng hình theo `[MÔ TẢ HÌNH]` và điều chỉnh bố cục; báo riêng nghi vấn nội dung hoặc phần mô tả hình mơ hồ, không tự sửa.

## 2. Công cụ & Phông chữ (Đa nền tảng)

Chủ động phát hiện công cụ có sẵn trong môi trường hiện tại — không phụ thuộc cố định vào hệ điều hành hay một đường dẫn cài đặt cứng, và **không tự cài đặt phần mềm hệ thống hay thay đổi cấu hình máy người dùng**:

1. **Ưu tiên TeX engine (`lualatex` hoặc `xelatex`):** Gọi với cờ `-interaction=nonstopmode -halt-on-error` để tránh treo chờ nhập lệnh.
2. **Fallback chủ động:** Nếu TeX engine không có hoặc gặp lỗi không khắc phục được, tự tìm và dùng công cụ dựng PDF khả dụng sẵn trong môi trường (như `typst` + `pandoc`) với điều kiện bảo toàn đầy đủ Unicode, công thức toán, phông chữ, hình, bảng và bố cục tương đương. Nếu không có công cụ nào đạt yêu cầu, giữ lại Markdown và tệp trung gian dùng được, báo rõ giới hạn và không tuyên bố xuất thành công.
3. **Phông chữ:**
   - Ưu tiên **Times New Roman** cho văn bản và **New Computer Modern Math** cho công thức; mã chương trình dùng phông đơn cách rõ ràng giữ nguyên thụt lề; nhãn hình dùng phông tương ứng. Nếu phông ưu tiên không khả dụng trên máy hiện tại, tự chọn phông thay thế tương thích Unicode/toán và báo ngắn lựa chọn.
   - *Lưu ý kỹ thuật LaTeX (`fontspec` / `unicode-math`):* Khi dùng gói `newcomputermodern` (nhất là trên MiKTeX/Windows), khai báo toán trực tiếp bằng tên tệp `\setmathfont{NewCMMath-Book.otf}` (dự phòng `texgyretermes-math.otf` hoặc `latinmodern-math.otf`) thay vì tên họ phông để tránh lỗi không tìm thấy phông ngoài thư mục hệ thống.
   - *Lưu ý kỹ thuật Typst (`Pandoc + Typst`):* Đặt fallback phông toán cho toàn văn bản để tránh nhảy ngầm sang phông khác:
     ```typst
     #set text(font: ("New Computer Modern", "New Computer Modern Math"), size: 11pt, lang: "vi")
     ```

## 3. Chuyển đổi, Hình vẽ & Bố cục tối giản A4

- **Hình vẽ:** Ưu tiên đồ họa vector (TikZ, CeTZ, SVG/PDF) dựng trung thành 100% nhãn, chiều, cấu trúc, trục, tỷ lệ và số liệu trong block `[MÔ TẢ HÌNH]`; thay hoàn toàn block text tại đúng vị trí. Không bổ sung kết quả, đường phụ lời giải, dấu hiệu lộ đáp án hay hình trang trí.
- **Ký hiệu & Bảng:** Bảo toàn nguyên vẹn dấu tiếng Việt/Unicode, chỉ số, số mũ, vectơ, đơn vị, công thức hóa học, ký hiệu chuyên ngành, mã chương trình và cấu trúc bảng; không "chuẩn hóa" làm đổi ý nghĩa hoặc đổi số liệu để ép vừa trang.
- **Bố cục chuẩn đề thi A4:**
  - Tối giản như đề thi thực tế; không thêm trang bìa, logo, tên trường, ghi chú AI hay khoảng trống làm bài dài không có trong nguồn.
  - Dưới tiêu đề, trình bày 2 dòng `**Mức khó:**` và `**Phạm vi:**` (hoặc nhãn tương ứng ngôn ngữ đề) **căn lề trái, mỗi thông tin một dòng**, giữ in đậm nhãn.
  - Nhãn câu đặt ở dòng riêng dạng `Câu n.`, nội dung câu bắt đầu ở dòng kế tiếp (không chèn dòng trắng bắt buộc giữa nhãn và nội dung).
  - Bốn lựa chọn ngắn ưu tiên: cùng một dòng $\to$ hai cột hai hàng (A–B trên, C–D dưới) $\to$ mỗi lựa chọn một dòng theo chiều rộng thực tế; không đổi thứ tự lựa chọn để vừa cột.
  - Phần đáp án đầu tiên (nếu có) bắt đầu ở trang mới sau toàn bộ đề, giữ đúng thứ tự BẢNG ĐÁP ÁN / GỢI Ý ĐÁP ÁN / LỜI GIẢI.
- **6 quy tắc kỹ thuật chống lỗi biên dịch & tràn trang:**
  1. **Chống mồ côi & tách ma trận (`needspace` phân tầng):** Dùng `\usepackage{needspace}` với `\needspace{7\baselineskip}` trước tiêu đề Phần, `\needspace{6\baselineskip}` trước câu trắc nghiệm thường, và `\needspace{11\baselineskip}` (hoặc `\newpage`) trước câu có ma trận $3 \times 3$ hay câu Đúng/Sai 5–6 mệnh đề.
  2. **Khoảng trống quanh display math:** Khi cần thu gọn khoảng cách quanh `\[ ... \]` để tránh tràn 1–2 dòng sang trang phụ, **bắt buộc bọc** `\setlength{\abovedisplayskip}{...}` và `\setlength{\belowdisplayskip}{...}` trong `\AtBeginDocument{...}` (đặt ngoài sẽ bị `amsmath` ghi đè).
  3. **Bảng đáp án nhiều chữ:** Dùng `\usepackage{tabularx}` với cột `X` tự co giãn (`\begin{tabularx}{\textwidth}{... X}`) để tránh `Overfull \hbox`.
  4. **Chống lỗi `FancyVerb` với khối code:** Tuyệt đối không đặt `\begin{Verbatim}`, `\begin{lstlisting}`, `\begin{minted}` (hay môi trường bọc chúng) bên trong đối số của một macro LaTeX; luôn mở môi trường danh sách trực tiếp ở cấp ngoài cho câu/ý chứa code.
  5. **Ma trận bổ sung `[A | b]`:** Trong LaTeX dùng `\left[\begin{array}{ccc|c} ... \end{array}\right]` để đường gạch đứng liền mạch; trong Typst chèn `augment: #<số_cột_trước_vạch>` vào `mat(delim: "[", ...)`.
  6. **Script build/QA trên Windows/PowerShell:** Luôn ghi vào file `.py` tạm mở đầu bằng `sys.stdout.reconfigure(encoding='utf-8')`, tuyệt đối không dùng `python -c "..."` đa dòng dễ lỗi encoding/quote.

## 4. Nghiệm thu trực quan, Dọn rác & Bàn giao

Render và **quan sát trực tiếp từng trang của chính tệp `exam.pdf`** vừa xuất (đọc trực tiếp file PDF hoặc chuyển sang ảnh PNG bằng `pdftoppm` / `pymupdf` để xem từng trang) và đối chiếu 4 điểm với Markdown:
1. Đủ phần, câu/ý, ngữ liệu, lựa chọn, bảng/code, tiêu đề + `Mức khó` + `Phạm vi`, và đáp án; đúng thứ tự, số liệu, ký hiệu.
2. Mọi block `[MÔ TẢ HÌNH]` đều đã thành hình dựng đúng mô tả tại đúng vị trí.
3. Không lỗi phông, mất dấu, vỡ công thức, chữ cắt, nhãn chồng, tràn lề hay ngắt trang xấu.
4. Đáp án (nếu có) khớp nguồn, nằm sau toàn đề, bắt đầu trang mới và không lọt vào phần đề.

Nếu có lỗi dàn trang, sửa trong tệp trung gian (không sửa Markdown đầu vào), biên dịch lại và kiểm tra cả các trang sau bị ảnh hưởng bởi dồn trang. Nếu không thể quan sát trực quan PDF, nêu rõ giới hạn kiểm tra.

**Hậu kỳ & `Zero-Clutter Policy`:**
- Lưu **`exam.pdf`** ngay tại **thư mục gốc của lượt tạo** (hoặc đường dẫn người dùng chỉ định).
- Giữ mã nguồn sạch (`.tex` / `.typ`) và tài nguyên hình dựng (nếu tách file) trong thư mục con **`build/`** của lượt đó.
- **Xóa sạch 100% file rác/tạm** ngay sau khi nghiệm thu xong: `*.aux`, `*.log`, `*.out`, `*.toc`, `*.synctex.gz`, `*.fls`, `*.fdb_latexmk`, các file `.py` tạm, `temp_*.typ` và toàn bộ ảnh `.png` preview QA.
- Bàn giao theo **Mục 5 của [SKILL.md](../SKILL.md)**.
