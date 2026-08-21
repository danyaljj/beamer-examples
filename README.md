# beamer-examples

Minimalist academic Beamer slide themes and example decks.

## Theme

- **`khashabi.sty`** — a reusable minimalist Beamer theme (royal-blue title accent,
  charcoal centered frame titles, rounded callouts, speech bubbles, trajectory nodes,
  gray page numbers). Serif math via `\usefonttheme[onlymath]{serif}`, Arial-like sans
  body via `helvet`.
  - Options: `\usepackage[nopagenumber]{khashabi}`, `\usepackage[logo=path]{khashabi}`.

## Example decks

| File | What it shows |
|------|---------------|
| `01-metropolis-style.tex` | Metropolis-flavored minimalist deck |
| `02-serif-classic.tex` | Classic serif academic deck |
| `03-ultra-minimal.tex` | Ultra-minimal layout |
| `04-stanford-dove.tex` | Default theme + `dove` colortheme, Stanford-red structure |
| `05-khashabi-style.tex` | Demo of every `khashabi.sty` element |
| `interp-talk/llm-interpretability.tex` | A multi-session LLM-interpretability lecture deck |

## Building

```sh
pdflatex <file>.tex   # run twice for page references
```

## Study notes

Two self-contained HTML study guides for mechanistic interpretability are included at
the repo root (`interpretability-study-guide.html`, `interpretability-study-handbook.html`).

## Figure attribution

Some figures in `interp-talk/` are reproduced from third-party sources for teaching and
are attributed inline on their slides (e.g. Meng et al., *Locating and Editing Factual
Associations in GPT* (ROME); Elhage et al., *A Mathematical Framework for Transformer
Circuits*). Rights remain with the original authors.
