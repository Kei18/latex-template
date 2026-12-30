# Repository guidance

- This repository contains the LaTeX manuscript.
  It is intended for submission to top AI and robotics venues such as AAAI, ICAPS, AAMAS, NeurIPS, CoRL, and T-RO.

## Language and writing

- Communicate in the user's preferred language when they specify one.
  Otherwise, use the language of their message.
- Write the manuscript and repository documentation in American English.
- Put each sentence on its own source line in the manuscript and repository documentation so Git diffs are easy to review.

## Manuscript organization

- The main file is `main.tex`.
  Use `content.tex` for the main text, `abs.tex` for the abstract, `appendix.tex` for the appendix, and `ref.bib` for references.
- In `ref.bib`, use the matching BibTeX string macro from `sty/ref-macro.bib` for conference proceedings and journal names whenever available (e.g., `booktitle = ijcai`).
- Put figure and table LaTeX files in `fig/` and include them from `content.tex` with `\input{...}`.
  Put raw figure assets in `fig/raw/`.
  Follow `fig/tmp.tex` as an example.
- Put each pseudocode algorithm in its own `.tex` file under `algo/` and include it from `content.tex` with `\input{...}`.
- Use the `booktabs` package when creating LaTeX tables.
- Use `cleveref` for manuscript cross-references, with `\cref{...}` in running text and `\Cref{...}` at the beginning of a sentence.
- Use a nonbreaking space (`~`) before `\cite{...}` to keep the citation with the preceding word, as in `Smith~\cite{smith2024}`.

## Editing and verification

- Respect the existing manuscript and user changes.
  Edit only what the request requires.
- When editing a TikZ figure, compile the manuscript and resolve any compilation errors before finishing.
- Before committing, run `pre-commit run --all-files` using `.pre-commit-config.yaml`.
  Review any automatic edits, especially changes to `ref.bib`.
