PSEPRESS_COMMIT := 5d29cf2ef30016aee67814d59cddd279e38de3d2
PSEPRESS_URL := https://github.com/psepress/psepress/archive/$(PSEPRESS_COMMIT).tar.gz

.PHONY: all figures escape-template escape-stage escape escape-review escape-zip escape-docx clean distclean

all:
	latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

figures:
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig1_overview.tex
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig2_cost_final_review_standalone.tex
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig3_rubric_sensitivity_standalone.tex

escape-template:
	@if [ ! -f .psepress/latex_template/psepress.sty ]; then \
		mkdir -p .psepress && \
		curl -fsSL "$(PSEPRESS_URL)" -o .psepress/psepress.tar.gz && \
		tar -xzf .psepress/psepress.tar.gz -C .psepress --strip-components=1 && \
		rm -f .psepress/psepress.tar.gz; \
	fi

escape-stage: escape-template figures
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

clean:
	latexmk -C main.tex
	cd figures && latexmk -C fig1_overview.tex fig2_cost_final_review_standalone.tex fig3_rubric_sensitivity_standalone.tex
	rm -f main.bbl main.blg main.out main.toc main.run.xml main.bcf
	rm -f figures/*.aux figures/*.fdb_latexmk figures/*.fls figures/*.log figures/*.pdf figures/*.synctex.gz
	rm -rf build

distclean: clean
	rm -rf .psepress
