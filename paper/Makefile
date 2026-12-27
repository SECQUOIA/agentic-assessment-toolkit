.PHONY: all figures clean

all:
	latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

figures:
	cd figures && latexmk -pdf -interaction=nonstopmode -halt-on-error fig1_overview.tex

clean:
	latexmk -C main.tex
	cd figures && latexmk -C fig1_overview.tex
	rm -f main.bbl main.blg main.out main.toc main.run.xml main.bcf
	rm -f figures/fig1_overview.aux figures/fig1_overview.fdb_latexmk \
		figures/fig1_overview.fls figures/fig1_overview.log \
		figures/fig1_overview.pdf figures/fig1_overview.synctex.gz
