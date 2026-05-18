# MSc Computing Cheatsheets — Imperial College London

LaTeX cheatsheets for the MSc Computing programme at Imperial College London. Shared publicly in the hope that future students find them useful.

## Motivation

During revision I built dense reference sheets covering each module's key concepts, proofs, and formulae. For the open-book exams I trimmed these down to a tight 2-page version. Both variants live here.

## Structure

Each module folder contains up to two files:

| File | Purpose | Format |
|------|---------|--------|
| `main_revision.tex` | Full reference — everything worth knowing | A3 landscape, multi-column |
| `main_exam.tex` | Exam-day cheatsheet — fits on 2 pages | A3 landscape, 2 pages max |

Images referenced by the `.tex` files are stored alongside them as `.png` files.

### Modules

| Folder | Notes |
|--------|-------|
| `Algorithms/` | |
| `Computer Systems/` | |
| `Computer Vision/` | |
| `Logic and Mathematics for Computing/` | |
| `Machine Learning/` | |
| `Principles and Practice of Programming (C++)/Part 1/` | Exam sheet only |
| `Principles and Practice of Programming (C++)/Part 2/` | |
| `Software Engineering Design (Java)/` | |

## Pre-built PDFs

GitHub Actions compiles every `.tex` file on each push to `main` and attaches the PDFs to tagged [releases](../../releases). Download from there if you don't want to compile locally.

## Compile locally

You need a standard TeX Live installation (`texlive-latex-extra` and `texlive-fonts-recommended` cover all packages used). Then from within a module folder:

```bash
pdflatex main_revision.tex
pdflatex main_exam.tex
```

Run `pdflatex` twice if you see layout warnings on the first pass.

## Licence

Feel free to use, adapt, and redistribute. A mention or link back is appreciated but not required.
