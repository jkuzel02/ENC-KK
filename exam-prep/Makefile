BUILD    := build
TARGETS  := 01-ustni-priprava.pdf 02-prakticke-pripady.pdf 03-seminarni-otazky.pdf

.PHONY: all clean

all: $(TARGETS)

%.pdf: %.tex
	mkdir -p $(BUILD)
	xelatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD) $<
	xelatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD) $<
	cp $(BUILD)/$@ $@

clean:
	rm -rf $(BUILD)
