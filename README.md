# Paper Template

## Structure
```
main.tex                 master file (only \input lines + title/abstract/bib)
preamble/
  packages.tex           all \usepackage lines
  commands.tex           all custom macros (\F, \wt, \Golay, ...)
  config.tex             layout + theorem environments + prose environment
sections/
  00_abstract.tex
  01_introduction.tex
  02_topic1.tex
  03_topic2.tex
  04_topic3.tex
  05_conclusion.tex
references.bib
```

## Environments (defined in preamble/config.tex)
theorem, lemma, corollary, proposition, definition, example, remark, proof, prose

- All theorem-like environments share one counter, numbered within each section.
- `prose` is a shaded block for plain explanatory text; the optional argument is a heading: `\begin{prose}[Heading] ... \end{prose}`.

## Compile
```
latexmk -pdf main.tex
```
(or run pdflatex / bibtex / pdflatex / pdflatex manually)

## Adding a section
1. Create `sections/06_name.tex`.
2. Add `\input{sections/06_name}` in `main.tex`.
