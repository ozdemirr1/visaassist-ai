# Report (LaTeX)

Source of the CMPE 491/492 report, written on the Istanbul Bilgi University thesis template.

- **Template files (not in the repository):** download the department's "Istanbul Bilgi
  University Thesis Template" (course page, CMPE 491) and copy `ibu-thesis.sty` to
  `report/styles/` and the university logo to `report/figures/LOGO.png`. Both stay local: the
  template is the department's, so it is not redistributed here.
- **Compile:** pdfLaTeX with BibTeX, from this folder: `latexmk -pdf main.tex`
  (`latexmk -C` removes the build output). On Overleaf: compiler *pdfLaTeX*; Overleaf runs
  BibTeX by itself.
- **Citations:** IEEE numeric style (`ieeetr`), `\cite{key}`; entries in `references.bib`.
- **Structure:** `main.tex` (preamble, front matter, order), `sections/` (1 Introduction to
  7 Conclusion, the order the course asks for), `appendices/`, `figures/` (sources in
  `figures/src/`), `data/` (evaluation results with their READMEs), `tools/`.
- **Generated:** `appendices/a-rules.tex` comes from `data/requirements/`
  (`cd backend && uv run python ../report/tools/rules_table.py`); do not edit it by hand.
- **Submission file:** `123200171_Furkan_Ozdemir_Report1.pdf` (copy of `main.pdf`).
