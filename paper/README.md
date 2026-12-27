# Manuscript Builds

This directory holds two LaTeX builds of *Repeatable but Not Interchangeable: Evaluating LLM Grading on Authentic Coursework*, sharing `references.bib` and the pure-LaTeX vector figures under `figures/`.

## Extended preprint (`main.tex`)

```bash
make -C paper
make -C paper figures
```

Requires `pdflatex`, `latexmk`, and `bibtex`. Compiles the full single-column article with the complete appendix (`results_appendix.tex`).

## ESCAPE 37 submission (`escape.tex`)

Targets the official PSE Press *Systems and Control Transactions* (SCT) format for ESCAPE 37 (5 to 8 pages, two-column, maximum 250-word abstract). The Makefile downloads the pinned PSE Press template (`psepress/psepress` commit `5d29cf2ef30016aee67814d59cddd279e38de3d2`, MIT license) into `.psepress/` and records the commit in `.psepress/.commit` so no binary fonts, logos, or Word templates are committed to this repository.

```bash
make -C paper escape         # draft two-column SCT PDF: build/escape/escape37.pdf
make -C paper escape-review  # draft single-column review PDF: build/escape-review/escape37-review.pdf
make -C paper escape-zip     # draft LaTeX ZIP for Overleaf or psepress.github.io/psepress
make -C paper escape-docx    # draft ESCAPE 37 DOCX via PSE Press latex_to_word.py
make -C paper escape-final   # gated final build: checks pending items, abstract, pages, then builds PDF/ZIP/DOCX
```

Requires `lualatex`, `biber`, `pdflatex`, `latexmk`, `pdftoppm`, `pdfinfo`, `curl`, `tar`, `zip`, and `python3`.

Both `main.tex` and `escape.tex` include a `\pending{...}` macro gated by `\ifsubmission` for LaTeX builds. Because `escape-zip` and the PSE Press `latex_to_word.py` converter bypass TeX conditionals, always run `make -C paper escape-final` for submission packaging: it fails if any `\pending{}` marker remains after `\begin{document}`, if the abstract exceeds 250 words, or if `escape37.pdf` falls outside 5 to 8 pages, and it enables `\submissiontrue` before producing the PDF, ZIP, and DOCX.

## Cleanup

- `make -C paper clean`: removes LaTeX build artifacts and `build/`, keeping the cached `.psepress/` download.
- `make -C paper distclean`: also removes `.psepress/`.
