# Manuscript Builds

This directory holds two LaTeX builds of *Repeatable but Not Interchangeable: Evaluating LLM Grading on Authentic Coursework*, sharing `references.bib` and the pure-LaTeX vector figures under `figures/`.

## Extended preprint (`main.tex`)

```bash
make -C paper
make -C paper figures
```

Requires `pdflatex`, `latexmk`, and `bibtex`. Compiles the full single-column article with the complete appendix (`results_appendix.tex`).

## ESCAPE 37 submission (`escape.tex`)

Targets the official PSE Press *Systems and Control Transactions* (SCT) format for ESCAPE 37 (5 to 8 pages, two-column, maximum 250-word abstract). The Makefile downloads the pinned PSE Press template (`psepress/psepress` commit `5d29cf2ef30016aee67814d59cddd279e38de3d2`, MIT license) into `.psepress/` so no binary fonts, logos, or Word templates are committed to this repository.

```bash
make -C paper escape         # two-column SCT PDF: build/escape/escape37.pdf
make -C paper escape-review  # single-column review PDF: build/escape-review/escape37-review.pdf
make -C paper escape-zip     # LaTeX ZIP for Overleaf or psepress.github.io/psepress
make -C paper escape-docx    # official ESCAPE 37 DOCX via PSE Press latex_to_word.py
```

Requires `lualatex`, `biber`, `pdflatex`, `latexmk`, `pdftoppm`, `curl`, `tar`, `zip`, and `python3`.

Both `main.tex` and `escape.tex` include a fail-closed `\pending{...}` macro gated by `\ifsubmission`: set `\submissiontrue` before final submission so the build stops if any unresolved marker remains.

## Cleanup

- `make -C paper clean`: removes LaTeX build artifacts and `build/`, keeping the cached `.psepress/` download.
- `make -C paper distclean`: also removes `.psepress/`.
