# LaTeX Report

## Main file
Compile `main.tex`.

## Structure
- `chapters/`: individual report chapters.
- `references.bib`: bibliography database.

## Figures
Figures are stored in the sibling directory:
`../09_Report_Figures/`

The main document already includes this directory in its graphics path.

## Compilation
Recommended sequence when using a local LaTeX installation:

1. pdflatex main.tex
2. biber main
3. pdflatex main.tex
4. pdflatex main.tex

Some LaTeX editors can run this sequence automatically.
