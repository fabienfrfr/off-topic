TYPST ?= typst

.PHONY: all externe interne full clean

# Externe (toujours disponible) + interne et full si les fichiers privés sont présents
all: externe
	@for v in interne full; do if [ -f config_$$v.typ ]; then $(MAKE) --no-print-directory $$v; else echo "(version $$v ignorée : config_$$v.typ absent)"; fi; done

externe:
	$(TYPST) compile retex.typ RETEX_IA_externe.pdf

interne:
	@test -f config_interne.typ || (echo "config_interne.typ absent (fichier privé)"; exit 1)
	$(TYPST) compile --input version=interne retex.typ RETEX_IA_interne.pdf

full:
	@test -f config_full.typ || (echo "config_full.typ absent (fichier privé)"; exit 1)
	$(TYPST) compile --input version=full retex.typ RETEX_IA_full.pdf

clean:
	rm -f RETEX_IA_externe.pdf RETEX_IA_interne.pdf RETEX_IA_full.pdf
