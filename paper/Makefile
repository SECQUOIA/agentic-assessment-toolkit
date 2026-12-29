PSEPRESS_COMMIT := 5d29cf2ef30016aee67814d59cddd279e38de3d2
PSEPRESS_URL := https://github.com/psepress/psepress/archive/$(PSEPRESS_COMMIT).tar.gz

.PHONY: all figures escape-template escape-stage escape-check-clean escape escape-review escape-zip escape-docx escape-final clean distclean

all:
	latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

figures:
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig1_overview.tex
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig2_cost_final_review_standalone.tex
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig3_rubric_sensitivity_standalone.tex

escape-template:
	@if [ ! -f .psepress/latex_template/psepress.sty ] || [ "$$(cat .psepress/.commit 2>/dev/null)" != "$(PSEPRESS_COMMIT)" ]; then \
		rm -rf .psepress && \
		mkdir -p .psepress && \
		curl -fsSL "$(PSEPRESS_URL)" -o .psepress/psepress.tar.gz && \
		tar -xzf .psepress/psepress.tar.gz -C .psepress --strip-components=1 && \
		rm -f .psepress/psepress.tar.gz && \
		printf '%s\n' "$(PSEPRESS_COMMIT)" > .psepress/.commit; \
	fi

escape-stage: escape-template figures
	rm -rf build/escape
	mkdir -p build/escape/media
	cp .psepress/latex_template/psepress.sty .psepress/latex_template/preprint.cls build/escape/
	cp -r .psepress/latex_template/fonts build/escape/
	cp .psepress/latex_template/media/pse-press.png \
		.psepress/latex_template/media/systems-control-transactions.png \
		.psepress/latex_template/media/cc-by-sa.png \
		build/escape/media/
	pdftoppm -png -r 300 -singlefile figures/fig1_overview.pdf build/escape/media/fig1_overview
	pdftoppm -png -r 300 -singlefile figures/fig2_cost_final_review_standalone.pdf build/escape/media/fig2_cost_final_review
	pdftoppm -png -r 300 -singlefile figures/fig3_rubric_sensitivity_standalone.pdf build/escape/media/fig3_rubric_sensitivity
	cp escape.tex build/escape/main.tex
	cp references.bib build/escape/references.bib

escape-check-clean:
	@python3 -c 'import pathlib, re, sys; tex = pathlib.Path("escape.tex").read_text(encoding="utf-8"); body = tex.split(chr(92) + "begin{document}", 1)[1]; count = body.count(chr(92) + "pending{"); m = re.search(re.escape(chr(92) + "renewcommand{" + chr(92) + "PaperAbstract}{") + "(.*?)" + re.escape("}") + r"\s*" + re.escape(chr(92) + "renewcommand{" + chr(92) + "PaperKeywords}"), tex, re.S); sys.exit("ERROR: could not parse PaperAbstract") if not m else None; raw = "\n".join(line for line in m.group(1).splitlines() if not line.lstrip().startswith("%")); clean = raw.replace(chr(92) + "%", "%").replace(chr(92) + chr(36), chr(36)); words = len(clean.split()); hyph_words = len(re.findall(r"[A-Za-z0-9]+", re.sub(r"[^A-Za-z0-9\s]", " ", clean))); print("Abstract word count:", words, "(alphanumeric/hyphen-split:", str(hyph_words) + ")"); sys.exit("ERROR: " + str(count) + " unresolved pending marker(s) in escape.tex") if count else None; sys.exit("ERROR: abstract exceeds 250 words: " + str(words)) if words > 250 else None'

escape: escape-stage
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape && biber main
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cp build/escape/main.pdf build/escape/escape37.pdf

escape-review: escape-stage
	rm -rf build/escape-review
	mkdir -p build/escape-review
	cp -r build/escape/psepress.sty build/escape/preprint.cls build/escape/fonts build/escape/media build/escape/references.bib build/escape-review/
	sed 's/\\documentclass\[10pt,letterpaper\]{article}/\\documentclass[10pt,letterpaper]{preprint}/' build/escape/main.tex > build/escape-review/main.tex
	grep -q '\\documentclass\[10pt,letterpaper\]{preprint}' build/escape-review/main.tex
	cd build/escape-review && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape-review && biber main
	cd build/escape-review && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape-review && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cp build/escape-review/main.pdf build/escape-review/escape37-review.pdf

escape-zip: escape-stage
	rm -f build/escape37-submission.zip
	cd build/escape && zip -r ../escape37-submission.zip main.tex references.bib psepress.sty preprint.cls fonts media

escape-docx: escape-stage
	rm -f build/escape37-submission.docx
	cd build/escape && python3 ../../.psepress/latex_to_word.py --input main.tex --output ../escape37-submission.docx --conference escape-37-2027

escape-final: escape-check-clean escape-stage
	sed 's/\\submissionfalse/\\submissiontrue/' escape.tex > build/escape/main.tex
	grep -q '\\submissiontrue' build/escape/main.tex
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape && biber main
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cd build/escape && lualatex -interaction=nonstopmode -halt-on-error main.tex
	cp build/escape/main.pdf build/escape/escape37.pdf
	@pages=$$(pdfinfo build/escape/escape37.pdf | awk '/^Pages:/ {print $$2}'); \
		echo "ESCAPE 37 PDF pages: $$pages"; \
		if [ -z "$$pages" ] || [ "$$pages" -lt 5 ] || [ "$$pages" -gt 8 ]; then \
			echo "ERROR: page count $${pages:-empty} outside 5 to 8 limit"; exit 1; \
		fi
	rm -f build/escape37-submission.zip build/escape37-submission.docx
	cd build/escape && zip -r ../escape37-submission.zip main.tex references.bib psepress.sty preprint.cls fonts media
	cd build/escape && python3 ../../.psepress/latex_to_word.py --input main.tex --output ../escape37-submission.docx --conference escape-37-2027

clean:
	latexmk -C main.tex
	cd figures && latexmk -C fig1_overview.tex fig2_cost_final_review_standalone.tex fig3_rubric_sensitivity_standalone.tex
	rm -f main.bbl main.blg main.out main.toc main.run.xml main.bcf
	rm -f figures/*.aux figures/*.fdb_latexmk figures/*.fls figures/*.log figures/*.pdf figures/*.synctex.gz
	rm -rf build

distclean: clean
	rm -rf .psepress
