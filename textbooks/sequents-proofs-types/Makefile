# سیکوئنٹ، ثبوت، ٹائپ
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: spt-screen-ur.pdf spt-print-ur.pdf spt-print-cover-ur.pdf index.html

print: spt-print-ur.pdf spt-print-cover-ur.pdf

# the cover reads the number of pages of the print version
spt-print-cover-ur.pdf: spt-print-ur.pdf

%-ur.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html spt-screen-ur.pdf
	convert spt-screen-ur.pdf[0] spt.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c spt-screen.tex spt-print.tex spt-print-cover.tex
