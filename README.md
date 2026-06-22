# UQL Beamer Template

Presentation template, built on the [SimpleDarkBlue](https://github.com/pm25/SimpleDarkBlue-BeamerTheme) Beamer theme.

## Files

| File              | Purpose                                                        |
| ----------------- | -------------------------------------------------------------- |
| `main.tex`        | The deck. Preamble + title page + example frames.              |
| `ref.bib`         | Bibliography. Add entries and cite with `\cite{key}`.          |
| `figure/`         | Images. Drop your figures here.                                |
| `figure/uql-logo.png` | Lab logo, shown bottom-center on the title page.           |
| `fonts/`          | Bundled **SUITE** font ([repo](https://github.com/sun-typeface/SUITE), SIL OFL), used for **Hangul** only. |

## Build

Compile with **LuaLaTeX** (required by the bundled SUITE OpenType fonts). The
included `.latexmkrc` already selects it, so:

```sh
latexmk main.tex
```

or manually:

```sh
lualatex main && bibtex main && lualatex main && lualatex main
```

Requires a TeX Live install with the `beamertheme-simpledarkblue` package and
`kotex` (for Korean).

## Customize

- **Title / author / institute:** edit the metadata block in `main.tex`.
- **Logo:** replace `figure/uql-logo.png` with your own PNG or PDF (keep the
  filename, or update the `\titlegraphic{...}` line). Adjust `height=1.2cm` to resize.
- **Font:** Hangul uses SUITE; Latin and math keep the default Computer Modern. Set in
  the `FONTS` block of `main.tex` via `\setmainhangulfont`/`\setsanshangulfont`. To put
  SUITE on Latin too, add `\setmainfont{SUITE}`/`\setsansfont{SUITE}`. Delete the block
  to revert to the theme's default fonts.
- **No Korean?** remove `\usepackage{kotex}` and the `FONTS` block.

## Fonts & license

The Hangul font is **SUITE** by SUNN, from the official repository:
<https://github.com/sun-typeface/SUITE>

- **License:** SIL Open Font License 1.1 (see `fonts/OFL.txt`).
- The two OTF files in `fonts/` are the **original, unmodified** static weights
  (Regular, Bold) taken straight from that repo — so the OFL Reserved Font Name
  ("SUITE") restriction does not apply.
- **Just dropping the OTFs into `fonts/` is enough** — no system install needed.
- The OFL only asks that, when you redistribute the fonts (e.g. share or publish this
  template), you **keep `fonts/OFL.txt` with them**, don't sell the fonts on their own,
  and don't release a modified font under the name "SUITE". Embedding the font in a
  compiled PDF is explicitly allowed. Nothing else is required.
