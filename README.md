> **Template.** Starting point for data publications by Pavlo Kulyk on GitHub and Zenodo. Read [PUBLISHING.md](PUBLISHING.md) first. In a new repository, replace every *[…]*, delete PUBLISHING.md and delete this note.

# DATASET NAME — plain-language subtitle

**What this is.** *[One paragraph: what was collected, when, from where, how much, and how it was coded.]*

**Author.** Pavlo Kulyk. *[The author's part in creating the data, if it needs saying.]*

**Version.** vYYYY.MM, D Month YYYY · DOI [10.5281/zenodo.NNNNNNNN](https://doi.org/10.5281/zenodo.NNNNNNNN) (resolves to the latest version)

## What is in this repository

| File | What it is |
|---|---|
| `data/….csv` | *[Rows, columns, one row per …]* |
| `….xlsx` | *[All of the above as one Excel workbook, one sheet per file.]* |
| `scripts/` | *[Python scripts that rebuild … from the CSV files.]* |
| `LICENSE`, `LICENSE-CODE`, `CITATION.cff` | Licences and citation metadata. |

The CSV files are UTF-8 with BOM (they open directly in Excel), comma-separated, with a header row.

## What is not in the dataset, and why

- **No …** *[Texts, e-mail addresses, photographs, personal identifiers, non-public records, internal working fields: what was left out and why.]*

## Headline numbers to check your copy against

*[The key counts a reader can recompute to confirm they have the right files.]*

## Reproducing the analysis

*[How to install and run the scripts, and which script makes which output.]*

## How to check a number yourself

*[One or two worked examples, from the CSV to a headline number.]*

## Things to know before analysing

- *[Blank versus zero, classifications that do not coincide, cut-off dates, rows that share a name.]*

## Data dictionary

| Column | Filled rows | Meaning |
|---|---|---|
| `id` | *[n]* | *[…]* |

## Licence

- Data (*[files and folders]*): [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).
- Code (`scripts/`): [MIT](LICENSE-CODE).

## Use of AI tools

*[What was made with the help of an AI coding assistant (Claude, Anthropic): the scripts in `scripts/`, this documentation, exports.]* No AI tool was used to *[collect / classify]* the records: *[who did it and how]*. The author checked the scripts and their output against the data and is responsible for the dataset and for every figure derived from it.

## How to cite

Kulyk, P. (YYYY). *DATASET NAME: descriptive subtitle* (vYYYY.MM) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.NNNNNNNN

This DOI always resolves to the latest version. Each version also has a DOI of its own, listed below; cite that one if you need the exact files you used.

Machine-readable metadata is in `CITATION.cff`.

## Versions

| Version | Date | DOI | Changes |
|---|---|---|---|
| vYYYY.MM | D Month YYYY | [10.5281/zenodo.NNNNNNNN](https://doi.org/10.5281/zenodo.NNNNNNNN) | First public release. |
