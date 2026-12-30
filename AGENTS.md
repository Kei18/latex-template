# Repository guidance

- This repository contains the LaTeX manuscript.
  It is intended for submission to top AI and robotics venues such as AAAI, ICAPS, AAMAS, NeurIPS, CoRL, and T-RO.

## Language and writing

- Communicate in the user's preferred language when they specify one.
  Otherwise, use the language of their message.
- Write the manuscript and repository documentation in American English.
- Put each sentence on its own source line in the manuscript and repository documentation so Git diffs are easy to review.
- Use a nonbreaking space (`~`) before `\cite{...}` to keep the citation with the preceding word, as in `Smith~\cite{smith2024}`.
- In math mode, group digits in large integers in threes from the right using `{,}`, as in `$10{,}000$` or `$1{,}000{,}000$`.

## Manuscript organization

Keep the repository root uncluttered by organizing supporting files by purpose.

- Store LaTeX style files (`.sty`) under `sty/`.
- The main file is `main.tex`.
  Use `content.tex` for the main text, `abs.tex` for the abstract, `appendix.tex` for the appendix, and `ref.bib` for references.
  Keep venue-specific setup in `main.tex` so the same `content.tex` can be included when switching to another venue's template.
- Put figure and table LaTeX files in `fig/` and include them from `content.tex` with `\input{...}`.
  Put raw figure assets in `fig/raw/`.
  Follow `fig/tmp.tex` as an example.
- Put each pseudocode algorithm in its own `.tex` file under `algo/` and include it from `content.tex` with `\input{...}`.

## Packages and macros

- Write pseudocode using the `algorithmic` environment provided by `sty/algpseudocodex.sty`.
- Reuse existing macros from `sty/custom.sty` for mathematical notation and pseudocode whenever applicable.
- Use the `booktabs` package when creating LaTeX tables.
- Use `siunitx` for quantities with units, such as `\SI{30}{\second}`.
- Use `cleveref` for manuscript cross-references, with `\cref{...}` in running text and `\Cref{...}` at the beginning of a sentence.
- In `ref.bib`, use the matching BibTeX string macro from `sty/ref-macro.bib` for conference proceedings and journal names whenever available (e.g., `booktitle = ijcai`).
- For each of the `pages` and `volume` fields in `ref.bib`, either include the field in every applicable entry or omit it from all entries.

## Editing and verification

- Respect the existing manuscript and user changes.
  Edit only what the request requires.
- When editing a TikZ figure, compile the manuscript and resolve any compilation errors before finishing.
- Before committing, run `pre-commit run --all-files` using `.pre-commit-config.yaml`.
  Review any automatic edits, especially changes to `ref.bib`.
