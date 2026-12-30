My Foolish Latex Template
---

See [AGENTS.md](AGENTS.md) for manuscript conventions, file organization, and checks to run before committing.

## Info

- target: xxxx-yy
- deadline: 20yy-mm-dd

## Workflow

- [ ] apply style files specified by the target conference/journal
- [ ] create an overleaf project and import this repo
- [ ] invite co-authors to the project
- [ ] complete the initial draft as quickly as possible
- [ ] revise many times until almost perfect (__two weeks before the deadline__)
- [ ] grammarly
- [ ] ask comments from your co-authors
- [ ] fit the page limit
- [ ] preparing appendix / code / video
- [ ] remove all comment lines
- [ ] submit, let's pray🙏🏻

![](./fig/raw/phd030415s.gif)

## Note

### compiling
the template relies on [Latexmk](http://personal.psu.edu/jcc8/software/latexmk/).

### formatting

[pre-commit](https://pre-commit.com/) is a convenient tool.
In particular, I prefer to format bibtex styles with [bibtex-tidy](https://github.com/FlamingTempura/bibtex-tidy).
Try the following to setup:

```sh
pre-commit install
```

For each commit, formatting is automatically performed.

### Directory Structure

```text
|-- AGENTS.md          # manuscript and repository conventions
|-- README.md
|-- main.tex           # entry point and venue-specific setup
|-- content.tex        # main text, preferably kept in one file
|-- abs.tex            # abstract
|-- ack.tex            # acknowledgments
|-- appendix.tex       # appendix
|-- ref.bib            # references
|-- algo/              # pseudocode
|   `-- search.tex
|-- fig/               # figures and tables included from content.tex
|   |-- raw/           # source images
|   |-- table.tex
|   `-- tmp.tex
`-- sty/
    |-- algpseudocodex.sty
    |-- custom.sty     # manuscript macros
    |-- preprint.sty
    `-- ref-macro.bib  # BibTeX venue names
```
