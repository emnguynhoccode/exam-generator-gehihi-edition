# Exam Generator

A reusable AI agent skill for generating, blind-reviewing, revising, and exporting reference exams from course materials or integrated study notes.

Exam Generator supports midterm exams, final exams, and standalone practice sets across multiple subjects and formats (multiple-choice, true/false, short-answer, essay, programming, and mixed exams) without requiring per-subject configuration files.

## What This Skill Does

By default, invoking the skill runs the full **Generate → Review → Revise → Export PDF** pipeline in a single request using isolated subagents, while still supporting single-step execution when requested:

1. **Generate** — Creates an answer-free draft exam (`work/exam.md`), a bias-free specification (`work/exam-context.md`), and an options-only payload (`work/exam-options.md` for MCQs/True-False) using anti-spoiler stems, calculator-resistant algorithm questions, classroom code/notation alignment, error-path distractors, cross-run deduplication, and Python verification.
2. **Review** — Runs an isolated Reviewer subagent with a parallel two-pass blind review powered by lightweight **Helium** subagents (`1A` blind open-ended solving to harvest realistic error paths + `1B` options-only cue-leakage auditing saved to `work/review-blind.md`), followed by independent Python verification, partial-answer leakage checks on multi-part MCQs, independent answer key generation, and concrete distractor/stem rewrite proposals in `work/review.md`.
3. **Revise** — Runs an isolated Reviser subagent to verify findings and answer keys, apply error-path distractors and anti-spoiler fixes, shuffle MCQ letters once, run Python regression checks (plus `Mini-1B` Helium cue-leakage re-checks when 3+ MCQs change), and finalize `exam-final.md`.
4. **Export PDF** — Faithfully typesets `exam-final.md` into `exam.pdf` (auto-detecting available tools such as LuaLaTeX, XeLaTeX, or Typst without modifying system installations), visually inspects every page, and cleans up all temporary build artifacts (`Zero-Clutter Policy`).

## Supported Inputs & Ecosystem Integration

- Course materials: Markdown/text, PDFs, images, lecture slides, exercises, question banks, and one or multiple reference exams.
- Integrated study ecosystem (optional):
  - `summary`: `Tóm tắt/<Course>.md` + `Tóm tắt/source/summary-context.md` (with `Math` / `Physics` / `Theory` / `Hybrid` subject profiles).
  - `socratic-study-bridge`: `Tóm tắt/source/tutor-state-<Course>.md` (targeting weak `subskill <= 3/5` and recorded `Misconceptions`).

## Cài đặt & Cập nhật Skill (Installation & Update)

### Cài đặt trên máy mới

Clone repo vào thư mục skills toàn cục của Antigravity:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/emnguynhoccode/exam-generator-gehihi-edition.git "$env:USERPROFILE\.gemini\config\skills\exam-generator"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/emnguynhoccode/exam-generator-gehihi-edition.git ~/.gemini/config/skills/exam-generator
  ```

*(Tùy chọn: nếu chỉ muốn dùng riêng cho một dự án, clone vào `<workspace>/.agent/skills/exam-generator`.)*

### Cập nhật skill về sau

- **Windows (PowerShell):**
  ```powershell
  git -C "$env:USERPROFILE\.gemini\config\skills\exam-generator" pull
  ```
- **macOS / Linux:**
  ```bash
  git -C ~/.gemini/config/skills/exam-generator pull
  ```

## Cài đặt & Cập nhật Bộ công cụ (Cho máy chưa có)

Skill tách rõ 2 nhóm công cụ:

- **Bắt buộc (Generate / Review / Revise + kiểm chứng số học):** `Git` và `Python 3` (kèm `sympy`, `numpy`).
- **Xuất PDF & Nghiệm thu trực quan (`Export PDF`):** Chọn **1 trong 2 nhánh** (ưu tiên **LaTeX: `lualatex`/`xelatex`**, hoặc dùng nhánh nhẹ/dự phòng **Typst + Pandoc**) kèm `pymupdf` (hoặc `pdftoppm`).

### 1) Git, Python 3 và thư viện Python (`sympy`, `numpy`, `pymupdf`)

- **Windows (PowerShell với `winget`):**
  ```powershell
  winget install --id Git.Git -e
  winget install --id Python.Python.3.12 -e
  ```
  Đóng và mở lại PowerShell, sau đó cài thư viện Python:
  ```powershell
  python -m pip install --upgrade pip sympy numpy pymupdf
  ```
- **macOS (Homebrew):**
  ```bash
  brew install git python
  python3 -m pip install --upgrade pip sympy numpy pymupdf
  ```
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update && sudo apt install -y git python3 python3-pip poppler-utils
  python3 -m pip install --upgrade pip sympy numpy pymupdf
  ```

### 2) Trình xuất PDF (chọn 1 trong 2, hoặc cài cả 2 để có fallback)

#### Nhánh A — Ưu tiên LaTeX (`lualatex` / `xelatex`)

- **Windows — MiKTeX:**
  ```powershell
  winget install --id MiKTeX.MiKTeX -e
  ```
  Mở **MiKTeX Console** → Settings → chọn **Always install missing packages on-the-fly**, hoặc cài trước các gói hay dùng:
  ```powershell
  mpm --install=fontspec unicode-math newcomputermodern needspace tabularx pgf listings fancyvrb babel-vietnamese polyglossia
  ```
- **Windows — TeX Live:**
  ```powershell
  winget install --id TeXLive.TeXLive -e
  ```
  Mở lại terminal rồi cập nhật và cài gói:
  ```powershell
  tlmgr update --self --all
  tlmgr install fontspec unicode-math newcomputermodern needspace tabularx pgf listings fancyvrb babel-vietnamese polyglossia
  ```
- **macOS:**
  ```bash
  brew install --cask mactex        # bản đầy đủ (hoặc mactex-no-gui cho bản gọn)
  sudo tlmgr update --self --all
  ```
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt install -y texlive-luatex texlive-xetex texlive-latex-extra texlive-fonts-extra texlive-lang-other
  ```

#### Nhánh B — Nhẹ, cài nhanh / Dự phòng (`Typst + Pandoc`)

- **Windows:**
  ```powershell
  winget install --id Typst.Typst -e
  winget install --id JohnMacFarlane.Pandoc -e
  ```
- **macOS:**
  ```bash
  brew install typst pandoc
  ```
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt install -y pandoc
  ```
  Với `typst`, tải binary mới nhất từ [GitHub Releases của Typst](https://github.com/typst/typst/releases) (hoặc cài qua Rust: `cargo install --locked typst-cli`).

### 3) Duyệt ảnh PDF (Visual QA) & Phông chữ

- **Công cụ chuyển PDF → PNG để nghiệm thu từng trang:** `pymupdf` đã cài ở mục 1. Nếu muốn dùng thêm `pdftoppm` (Poppler):
  - Windows: `winget install --id oschwartz10612.Poppler -e`
  - macOS: `brew install poppler`
  - Linux: `sudo apt install -y poppler-utils` *(đã gồm ở mục 1)*
- **Phông chữ khuyến nghị:**
  - **Times New Roman** *(có sẵn trên Windows/macOS; trên Linux có thể dùng `fonts-liberation` hoặc `fonts-texgyre`)*
  - **New Computer Modern (`NewCMMath-Book.otf`)** *(đi kèm gói `newcomputermodern` của LaTeX; nếu chỉ dùng Typst thì tải gói `newcomputermodern` từ CTAN để cài phông thủ công)*

### 4) Cập nhật toàn bộ công cụ định kỳ

- **Windows (PowerShell):**
  ```powershell
  winget upgrade Git.Git Python.Python.3.12 Typst.Typst JohnMacFarlane.Pandoc oschwartz10612.Poppler
  python -m pip install --upgrade pip sympy numpy pymupdf
  tlmgr update --self --all   # nếu dùng TeX Live (MiKTeX cập nhật trong MiKTeX Console -> Updates)
  ```
- **macOS:**
  ```bash
  brew upgrade git python typst pandoc poppler
  python3 -m pip install --upgrade pip sympy numpy pymupdf
  sudo tlmgr update --self --all
  ```
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update && sudo apt upgrade -y
  python3 -m pip install --upgrade pip sympy numpy pymupdf
  ```

### 5) Kiểm tra nhanh môi trường (1 lệnh)

- **Windows (PowerShell):**
  ```powershell
  'git','python','lualatex','xelatex','typst','pandoc','pdftoppm' | ForEach-Object { $c = Get-Command $_ -ErrorAction SilentlyContinue; if ($c) { "[OK] $_ -> $($c.Source)" } else { "[--] $_ (chua cai)" } }; python -c "import sympy, numpy, fitz; print('[OK] Python libs: sympy, numpy, pymupdf')"
  ```
- **macOS / Linux (Bash):**
  ```bash
  for cmd in git python3 lualatex xelatex typst pandoc pdftoppm; do command -v "$cmd" >/dev/null && echo "[OK] $cmd -> $(command -v "$cmd")" || echo "[--] $cmd (chua cai)"; done; python3 -c "import sympy, numpy, fitz; print('[OK] Python libs: sympy, numpy, pymupdf')"
  ```

## Hướng dẫn Sử dụng (Usage Guide)

### Chạy trọn gói 4 bước (Mặc định)

- **Từ tài liệu học phần (slide / PDF / ảnh / đề cương):**
  ```text
  /exam-generator Tạo đề thi tham khảo cuối kỳ môn Giải tích 1 từ thư mục @[tai-lieu-gt1/], mức khó 3/5, gồm 20 câu trắc nghiệm và 2 bài tự luận, xuất PDF kèm bảng đáp án.
  ```
- **Tích hợp hệ sinh thái `summary` & `socratic-study-bridge`:**
  ```text
  /exam-generator Tạo đề luyện tập đánh đúng lỗ hổng từ @[Tóm tắt/<Tên_Môn>.md], @[Tóm tắt/source/summary-context.md] và @[Tóm tắt/source/tutor-state-<Tên_Môn>.md], mức khó 4/5, xuất PDF kèm lời giải.
  ```

### Chạy lẻ từng bước (tiết kiệm quota)

- **Chỉ tạo đề Markdown (Bước 1 — Generate):**
  ```text
  /exam-generator Chỉ chạy Generate (chưa kiểm định, chưa xuất PDF) từ @[tai-lieu/], đề giữa kỳ mức khó 3/5.
  ```
- **Chỉ kiểm định mù & lập đáp án (Bước 2 — Review):**
  ```text
  /exam-generator Chỉ chạy Review cho @[outputs/exams/<môn>/<loại>/<lượt>/work/exam.md] với ngữ cảnh @[.../work/exam-context.md].
  ```
- **Chỉ sửa đề & chốt `exam-final.md` (Bước 3 — Revise):**
  ```text
  /exam-generator Chỉ chạy Revise từ @[.../work/exam.md] và báo cáo @[.../work/review.md].
  ```
- **Chỉ xuất PDF từ file Markdown có sẵn (Bước 4 — Export PDF):**
  ```text
  /exam-generator Chỉ xuất PDF từ @[.../exam-final.md].
  ```

### Tạo lượt đề mới chống trùng lặp

```text
/exam-generator Tạo đề lượt mới từ ngữ cảnh @[.../work/exam-context.md] (đối chiếu chống trùng lặp với @[.../exam-final.md]).
```

> **Lưu ý:**
> - Nếu bạn chưa nêu **mức khó (1–5)** hoặc cơ cấu đề, agent sẽ đề xuất ngắn gọn và hỏi xác nhận đúng 1 lượt trước khi sinh đề.
> - Bước **Export PDF** tự động phát hiện công cụ có sẵn trên máy (`lualatex` → `xelatex` → `typst` + `pandoc`) và **không bao giờ tự cài đặt phần mềm hệ thống** hay sửa cấu hình máy người dùng.

## Output Layout

Each exam run is stored in its own directory (by default `outputs/exams/<subject>/<exam-type>/<run>/`):

```text
outputs/exams/<subject>/<exam-type>/<run>/
├── exam-final.md           # Finalized Markdown exam (with answer key as configured)
├── exam.pdf                # Visually verified PDF exam
├── work/                   # Intermediate Generate & Review files
│   ├── exam.md             # Answer-free draft exam
│   ├── exam-context.md     # Run specification & calibration scale (bias-free)
│   ├── exam-options.md     # Options-only payload (when MCQs/True-False exist)
│   ├── review-blind.md     # Blind options-only audit report (Pass 1B)
│   └── review.md           # Independent answer key & review report
└── build/                  # Clean .tex/.typ source and figure assets only
```

## Difficulty Scale (1–5)

| Level | General meaning |
| :--- | :--- |
| **1** | Baseline or reference difficulty (supports single or combined multi-exam benchmarks) |
| **2** | Slightly more demanding |
| **3** | Clearly more demanding |
| **4** | High difficulty with substantial multi-step reasoning |
| **5** | Maximum discrimination within scope ("chặn 10") |

The five-level scale is recalibrated per course and run. See [`references/generate.md`](references/generate.md) for details.

## Repository Structure

```text
exam-generator/
├── README.md
├── LICENSE
├── SKILL.md                 # Workflow orchestration, model routing, and output contract
└── references/
    ├── sources.md           # Source roles, classroom notation alignment, and ecosystem links
    ├── generate.md          # Generation rules, difficulty calibration, and distractor design
    ├── review.md            # Two-pass Helium blind review and independent verification
    ├── revise.md            # Verified revision, Python regression, and Mini-1B re-check
    └── export-pdf.md        # OS-agnostic PDF typesetting, visual QA, and Zero-Clutter cleanup
```

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
