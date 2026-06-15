# CLAUDE.md — Study Case Report Generator

## Project Overview

This workspace is a **LaTeX study case report generator**. Given a problem statement and supporting media in `Project Context/`, Claude produces a comprehensive, professional LaTeX report (~150 pages), compiles it, and saves both the `.tex` source and the compiled `.pdf` into a new `Output/` folder.

> **Note:** This root directory is the working environment only and is not pushed to GitHub.

---

## Repository Structure

```
Studycase generation/
├── CLAUDE.md                   ← this file
├── Header Logos/
│   ├── btpConsultingLogo.png   ← BTP Consulting firm logo (used in header)
│   └── Coat_of_arms_of_Morocco.svg.png  ← Moroccan coat of arms (used in header)
├── images/                     ← Front cover image candidates
│   ├── 1 (2).jpeg
│   ├── 1 (4).jpeg
│   ├── 1 (5).jpeg
│   ├── 4.jpeg
│   ├── 5.png
│   ├── une_image_hyper_r_image_.jpeg
│   ├── _site_supervision_image (1).png
│   └── _site_supervision_image (2).png
├── Project Context/            ← INPUT: problem statement, media, data dropped by user
├── Report Templates/           ← Reference .docx files for structure/style inspiration
│   ├── Méthodologie.docx
│   ├── Méthodologie_1.docx
│   ├── Méthodologie_2.docx
│   └── Méthodologie_3.docx
└── Output/                     ← CREATED AT RUNTIME: contains final .tex + .pdf
```

---

## Workflow — Step by Step

### 1. Ingest Project Context
- Read **all files** dropped in `Project Context/` (PDFs, images, Word docs, text files, etc.).
- Extract the core **problem statement**, domain, objectives, available data, and any constraints.
- Use the file-reading skill for any non-text formats.

### 2. Extract Structure from Report Templates
- Read **all four** `.docx` files in `Report Templates/` using the docx skill.
- For each template, extract and record:
  - The **full heading hierarchy** (H1 → H2 → H3), preserving order and nesting
  - **Recurring sections** that appear across multiple templates (these are mandatory)
  - **Optional sections** that appear in only some templates (include if relevant to the problem domain)
  - Writing tone, terminology, and formatting conventions (table styles, caption patterns, numbering schemes)
- Produce a **merged canonical outline** by:
  1. Unioning all recurring sections in the order they most commonly appear
  2. Inserting optional sections where contextually appropriate for the current study case
  3. Expanding any section that is thin across templates but important for the domain (add sub-sections)
- This merged outline becomes the **authoritative structure** for the report — do not substitute a generic structure.

### 3. Plan the Report Structure
- Using the merged outline from Step 2, draft the full chapter/section plan targeting ~150 pages.
- Annotate each section with:
  - Estimated page count
  - Whether it warrants a diagram or graph (flag as `[VIZ]`)
  - Data or content source from Project Context that feeds it
- Confirm the total estimated pages reach ≥ 140 before writing.

### 4. Select Front Cover Image
- Review all images in `images/` and select the **most contextually appropriate** one for the cover page (e.g., site supervision photos for construction cases).
- Reference the chosen image in the LaTeX `\includegraphics` cover page command.

### 5. Generate the LaTeX Report
- Write a single, self-contained `.tex` file.
- Use `pdflatex` or `xelatex` (prefer `xelatex` for Unicode/French support).
- **Header/footer**: include both logos from `Header Logos/` — BTP Consulting logo and Moroccan coat of arms — on the cover page using `fancyhdr`.
- **Language**: match the language of the Project Context (likely French — use `\usepackage[french]{babel}`).
- **Page target**: aim for ~150 pages of substantive content.
- **Diagrams & graphs**: generate inline using TikZ, PGFPlots, or forest for every section that lends itself to visual representation:
  - Flowcharts → TikZ
  - Gantt charts → pgfgantt
  - Bar/line/pie charts → PGFPlots
  - Org charts / tree structures → forest or TikZ
  - Tables with data → booktabs
  - Process diagrams → TikZ with arrows.meta
- All figures must have captions and be referenced in the List of Figures.
- All tables must have captions and be referenced in the List of Tables.

### 6. Compile
```bash
# Run twice to resolve cross-references
xelatex -output-directory=Output Output/report.tex
xelatex -output-directory=Output Output/report.tex
```
If bibliography is used:
```bash
biber Output/report
```

### 7. Deliver Output
- Create `Output/` folder if it does not exist.
- Place `report.tex` and `report.pdf` inside `Output/`.
- Confirm page count and that no compilation errors remain.

---

## LaTeX Package Checklist

Always include these in the preamble:

```latex
\usepackage[french]{babel}       % Language
\usepackage{fontspec}            % XeLaTeX font support
\usepackage{geometry}            % Page margins
\usepackage{fancyhdr}            % Headers & footers with logos
\usepackage{graphicx}            % Images
\usepackage{booktabs}            % Professional tables
\usepackage{longtable}           % Multi-page tables
\usepackage{tikz}                % Diagrams
\usepackage{pgfplots}            % Charts & graphs
\usepackage{pgfgantt}            % Gantt charts (if applicable)
\usepackage{forest}              % Tree/org diagrams
\usepackage{xcolor}              % Colors
\usepackage{hyperref}            % Clickable TOC & links
\usepackage{cleveref}            % Smart cross-references
\usepackage{caption}             % Figure/table captions
\usepackage{subcaption}          % Subfigures
\usepackage{enumitem}            % List customization
\usepackage{setspace}            % Line spacing
\usepackage{tocloft}             % TOC customization
\usepackage{titlesec}            % Section heading styles
\usepackage{microtype}           % Typographic refinement
```

---

## Header / Footer Setup (fancyhdr)

```latex
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\includegraphics[height=1cm]{../Header Logos/btpConsultingLogo.png}}
\fancyhead[R]{\includegraphics[height=1cm]{../Header Logos/Coat_of_arms_of_Morocco.svg.png}}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0.4pt}
```

---

## Diagram & Graph Generation Rules

| Section type               | Tool              | Notes                              |
|----------------------------|-------------------|------------------------------------|
| Process / workflow         | TikZ flowchart    | Use `shapes.geometric`, `arrows.meta` |
| Project timeline           | pgfgantt          | Show phases, milestones            |
| Quantitative data          | PGFPlots bar/line | Label axes, use color theme        |
| Proportions / breakdown    | PGFPlots pie      | With percentage labels             |
| Organizational hierarchy   | forest            | Top-down tree layout               |
| Risk matrix                | TikZ grid         | Color-coded cells                  |
| Comparison table           | booktabs          | Alternating row shading            |

- Every diagram must be wrapped in a `figure` environment with `\caption{}` and `\label{}`.
- Use a consistent color palette throughout (define 3–5 named colors in preamble).

---

## Quality Checklist Before Delivering Output

- [ ] Cover page includes: title, subtitle, date, client/entity, selected cover image, both logos
- [ ] TOC, List of Figures, List of Tables are present and accurate
- [ ] All chapters have substantive content (no placeholder text)
- [ ] Total page count ≥ 140 pages
- [ ] All `\ref{}` and `\label{}` are resolved (no `??` in output)
- [ ] No `Overfull \hbox` warnings for main body text
- [ ] `Output/report.pdf` opens and renders correctly
- [ ] Both `.tex` and `.pdf` are in `Output/`

---

## Important Notes

- **Path handling**: all image paths in the `.tex` file should be relative to the `Output/` folder (e.g., `../images/4.jpeg`, `../Header Logos/btpConsultingLogo.png`).
- **Encoding**: use UTF-8 throughout; XeLaTeX handles French accents natively with `fontspec`.
- **No placeholder content**: every section must contain real, contextually derived content based on the Project Context files.
- **Confidentiality**: do not include the absolute local path (`C:\Users\anoua\...`) anywhere in the report.