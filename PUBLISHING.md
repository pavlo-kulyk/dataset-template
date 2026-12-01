# How data publications are made

The house standard for datasets and research published by Pavlo Kulyk on GitHub and Zenodo. Worked examples:

- **WAR & SANCTIONS**: [repository](https://github.com/pavlo-kulyk/war-and-sanctions-dataset), [Zenodo](https://doi.org/10.5281/zenodo.24678571)
- **UNFORTUNATELY**: [repository](https://github.com/pavlo-kulyk/unfortunately), [Zenodo](https://doi.org/10.5281/zenodo.24282476)

A new publication starts from this repository: **Use this template → Create a new repository**. Then work through the sections below and delete this file from the new repository.

## 1. Repository

- One public repository per publication, in the `pavlo-kulyk` organisation.
- Before the first commit, set the author to the GitHub no-reply address, so that no personal e-mail or computer name ends up in the history:

  ```bash
  git config user.name "Pavlo Kulyk"
  git config user.email "87186184+Let-s-begin-the-adventure@users.noreply.github.com"
  ```

- Data as CSV (UTF-8 with BOM so that Excel opens them directly, comma-separated, one header row), optionally also as one Excel workbook. Scripts in `scripts/`, their output in `results/` or `charts/`.

## 2. Title and version

- Title: `DATASET NAME IN CAPITALS: descriptive subtitle`, for example *WAR & SANCTIONS: persons, connections and artworks of the War & Sanctions and War & Art databases, 12 February 2024*. The same title goes into `.zenodo.json`, `CITATION.cff` and "How to cite". The README heading may use a shorter form: `DATASET NAME — plain-language subtitle`.
- Release tags: `vYYYY.MM` for a release, `vYYYY.MM.N` for a correction (v2026.11, v2026.11.1). In `CITATION.cff` the version is written without the `v`.

## 3. Description

One text, used unchanged in three places: the Zenodo description, the `description` in `.zenodo.json` and the `abstract` in `CITATION.cff`. It says what was collected, when, from where, how much, how it was coded, and what is deliberately left out.

## 4. What never goes into public data

Texts of private correspondence, e-mail addresses, phone numbers, photographs, personal identifiers (tax numbers, passports, home addresses), records that were not public, internal working fields. Whatever is computed from withheld material is published as ready-made columns instead. The README lists what was left out and why. The full working data stay offline.

## 5. Metadata files

**`.zenodo.json`** is required. Zenodo reads it in preference to `CITATION.cff`. Without it Zenodo publishes a release as **Software** and drops the affiliation and the language; this happened to UNFORTUNATELY v2026.11.1 and had to be repaired by hand. Keep these fields: `upload_type: dataset`, the title, `creators` with `"affiliation": "Independent researcher"`, the description, `license: cc-by-4.0`, `access_right: open`, `keywords`, `language: eng`. Leave out `version`; Zenodo takes it from the release tag. If the data come from or reproduce a publication, add:

```json
"related_identifiers": [
  {"identifier": "10.1007/s42803-024-00089-y", "relation": "isSourceOf", "resource_type": "publication-article", "scheme": "doi"}
]
```

**`CITATION.cff`**: `type: dataset`, the author with the same affiliation, version, release date, `license: CC-BY-4.0`, `repository-code`, keywords, the abstract, and `references` for source publications. Add `doi` (the concept DOI) once the first release exists.

**`LICENSE`**: CC BY 4.0, for data, charts and results. **`LICENSE-CODE`**: MIT, for scripts; check the year.

## 6. README

Sections, in this order. `README.md` in this template has all of them as a skeleton.

1. Heading, then **What this is** (one paragraph), **Author**, **Version** (tag, date, concept DOI that "resolves to the latest version").
2. What is in this repository: a table of files, then the CSV format.
3. What is not in the dataset, and why.
4. Headline numbers to check your copy against.
5. Reproducing the analysis (or: how to redraw the charts).
6. How to check a number yourself.
7. Things to know before analysing: blanks versus zeros, classifications that do not coincide, cut-off dates, duplicates.
8. Data dictionary: column, filled rows, meaning.
9. Licence.
10. Use of AI tools: what an AI assistant helped with, that no AI tool collected or classified the records (when that is true), and that the author checked the output and is responsible for it.
11. How to cite: `Kulyk, P. (YYYY). *Title* (vYYYY.MM) [Data set]. Zenodo. https://doi.org/<concept DOI>`, then the note on per-version DOIs.
12. Versions: a table of version, date, version DOI, changes.

## 7. Release and Zenodo

1. Switch the repository on in Zenodo → GitHub (once per repository).
2. Make a GitHub release only when the author says so. Every release becomes a permanent Zenodo version with its own DOI, and it cannot be deleted.
3. After the release, check the new Zenodo record against the previous version or a sister record:
   - resource type **Dataset**;
   - creator `Kulyk, Pavlo`, affiliation `Independent researcher`;
   - languages: English and the languages of the data content (WAR & SANCTIONS has English, Ukrainian and Russian);
   - licence CC BY 4.0, keywords;
   - related identifiers: Zenodo adds the GitHub link itself; a source publication goes in as "Is source of";
   - copyright `Copyright (C) YYYY Pavlo Kulyk`. `.zenodo.json` does not carry it, so add it with **Edit → Publish**.

   All fields at once: `curl -s -H 'Accept: application/vnd.inveniordm.v1+json' https://zenodo.org/api/records/<record id> | jq .metadata`
4. Editing metadata on Zenodo (Edit → Publish) changes the same version and keeps its DOI. Only new files need a new version.
5. After the first release, put the concept DOI into the README (Version, How to cite) and `CITATION.cff`. After every release, add the version DOI to the README "Versions" table. These are ordinary commits, without a new release.
