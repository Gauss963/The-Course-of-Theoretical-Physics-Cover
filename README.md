# The Course of Theoretical Physics: Covers in TikZ

Cover pages for the ten volumes of Landau and Lifshitz's *Course of Theoretical Physics*, redrawn in pure TikZ. There are no embedded images: every band, disc and line of text is vector graphics, so the covers stay sharp at any size.

All ten covers share one layout file. Page size, positions, font sizes and the disc pattern are identical across the series. Only the colours and the text change from volume to volume.

![The ten covers on two bookshelves](all-covers.png)

## Volumes

| Vol. | Title | Source file | Reference image |
| ---: | --- | --- | --- |
| 1 | Mechanics | `Mechanics.tex` | `Mechanics.png` |
| 2 | The Classical Theory of Fields | `Field-theory.tex` | `Field-theory.jpg` |
| 3 | Quantum Mechanics (Non-relativistic Theory) | `Quantum-Mechanics.tex` | `Quantum Mechanics-Non-Relativistic-Theory.jpg` |
| 4 | Quantum Electrodynamics | `Quantum-Electrodynamics.tex` | `Quantum-Electrodynamics.jpg` |
| 5 | Statistical Physics, Part 1 | `Statistical-Physics-1.tex` | `Statistical-Physics-1.jpg` |
| 6 | Fluid Mechanics | `Fluid-Mechanics.tex` | `Fluid-Mechanics.jpg` |
| 7 | Theory of Elasticity | `Theory-of-Elasticity.tex` | `Theory-of-Elasticity.jpg` |
| 8 | Electrodynamics of Continuous Media | `Electrodynamics-of-Continuous-Media.tex` | `Electrodynamics-of-Continuous-Media.jpg` |
| 9 | Statistical Physics, Part 2 | `Statistical-Physics-2.tex` | `Statistical-Physics-2.jpeg` |
| 10 | Physical Kinetics | `Physical-Kinetics.tex` | `Physical-Kinetics.jpg` |

Each `.tex` file compiles to a one-page A4 PDF (210 × 297 mm) with the same name. The compiled PDFs are committed alongside the sources.

## Building

The covers are built with [Tectonic](https://tectonic-typesetting.github.io/), which downloads the packages and fonts it needs on first use.

```bash
tectonic Mechanics.tex
```

To build every cover:

```bash
for f in *.tex; do case "$f" in cover-layout.tex|all-covers.tex) ;; *) tectonic "$f";; esac; done
```

`all-covers.tex` shows all ten covers standing on two white bookshelves, volumes 1–5 on the top shelf and 6–10 on the bottom one. It places the compiled cover PDFs, so build the single covers first:

```bash
tectonic all-covers.tex
```

The files need XeTeX (for `fontspec`), so a regular TeX distribution also works with `xelatex Mechanics.tex`. The font is TeX Gyre Heros, a free Helvetica clone that ships with TeX Live and with Tectonic's bundle.

## How it works

`cover-layout.tex` holds the whole design. A volume file only sets colours and text, then inputs the layout:

```latex
\def\coColors{%
  \definecolor{cText}{RGB}{12,19,19}%    text
  \definecolor{cRule}{RGB}{168,208,208}% thin rules and author band
  \definecolor{cBg}{RGB}{229,211,83}%    background of the graphic
  \definecolor{cLeft}{RGB}{176,211,204}% left discs
  \definecolor{cRight}{RGB}{243,211,82}}% right discs and bottom band
\def\coTitle{Mechanics}
\def\coEdition{Third Edition}
\def\coSeries{}                          % empty: line is left out
\def\coCourse{Course of Theoretical Physics}
\def\coVolume{Volume 1}
\def\coAuthors{L.D. Landau and E.M. Lifshitz}
\def\coInst{Institute of Physical Problems, USSR Academy of Sciences, Moscow}
\def\coTransl{}
\input{cover-layout}
```

Optional settings:

- `cLine`: colour of the two thin rules, if it differs from the author band (default `cRule`).
- `cBottom`: colour of the bottom band (default `cRight`).
- `\coTitleTop`: first line of a two-line title, placed above `\coTitle`.
- `\coFooter`: publisher line in the bottom band, for example `Pergamon Press`.
- A line can carry its own colour, for example `\def\coEdition{\color{cEd}2nd edition}` after defining `cEd` in `\coColors`.

The layout is drawn on a 692 × 1000 grid that maps onto A4. Disc radii are given in `bp`, so the discs stay round even though the grid is scaled slightly differently in each direction.

## Notes

- Colours were sampled from the reference images, which are scans and photos of printed books. They are close to the printed covers but are not official values.
- Exact layouts vary between printings. This series uses the *Theory of Elasticity* cover as its template, so the other volumes do not match their own reference images exactly.
- The reference images are scans of the publisher's covers and are kept here only as the source for the redrawing.
