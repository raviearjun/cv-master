# Master CV — Ravie Arjun Nadhief

Pure LaTeX source for Ravie Arjun Nadhief's master CV, automatically compiled to PDF on every push to `main` via GitHub Actions.

## Download Latest PDF

- **[CV_Ravie_Arjun_Nadhief.pdf](https://github.com/raviearjun/cv-master/releases/latest/download/CV_Ravie_Arjun_Nadhief.pdf)**

## Build Locally

Requires a TeX distribution with `latexmk` and `XCharter` (e.g., TeX Live):

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

Clean auxiliary files:

```bash
latexmk -c main.tex
```
