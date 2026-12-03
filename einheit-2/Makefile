# ---------------------------------------------------------------------------
#  Foliensatz "Security" (Modul 2, Online) -- eine Version
#
#    make         baut einheit-2/sveltekit-security.pdf
#    make clean   löscht die Hilfsdateien in einheit-2/build/
#
#  latexmk läuft im Projektordner, damit das Theme gefunden wird.
# ---------------------------------------------------------------------------
MAIN := sveltekit-security

.PHONY: all clean

all:
	cd .. && latexmk -pdf -bibtex- -interaction=nonstopmode -halt-on-error \
		-outdir=einheit-2/build einheit-2/$(MAIN).tex
	cp build/$(MAIN).pdf $(MAIN).pdf
	@echo ">> einheit-2/$(MAIN).pdf"

clean:
	rm -rf build
