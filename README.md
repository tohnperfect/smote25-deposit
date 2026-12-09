# SMOTE25: data and code for "SMOTE 25 Years of Magic: What Has Been Done, What the Evidence Shows, and Whom It Reached"

![SMOTE: 25 Years of Magic. Cover image showing the SMOTE interpolation rule and three of its variations](assets/smote25_magic_cover.png)

*The cover image is in this repository only; it is not part of the Zenodo record.*

Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam (Department of Statistics, Faculty of Science, Khon Kaen University).

This deposit holds the data and code behind the survey: the coding sheets of the three extractions (with the second
pass and its adjudication), the scripts that build every table and figure of the paper and of its online appendix
and the number ledger, the search strings, run times, counts and request logs, the identifiers of every record of the
systematic search with each screening decision and code, the OpenAlex snapshot of the reach analysis, the codebooks
and instructions, the codes of the two samples of the systematic search (the coverage sample and the use audit) with
their blind second coding and its adjudication, the PubMed identifiers of the harm search with their decisions and
codes, and the code and per-fold results of the benchmark and of the rerun on the reference collection, with the five
re-implementations and their validations. In the records of the authors' checks (the spot checks of the adjudications
and the log of the papers obtained through the library), each author's name is replaced by "an author".
`MANIFEST.tsv` lists every file with its size and SHA-256.

**Not included.** The abstracts of the records (the Scopus export is licensed content), the full texts of the papers,
the passages quoted from them (the `quote`, `evidence` and similar columns were removed, and the adjudicators' reasons
are left out; `BUILD_REPORT.json` lists every removed column), the data files of the benchmark tasks (each comes from the source its notes give), the
screening and check workbooks, and the model TabPFN-3.5 with its outputs: the results of the TabPFN arm of the rerun,
per fold or averaged, are not included, as the authors decided, because the model's license lets its outputs be used
for non-commercial purposes only, while the data of this deposit carry CC BY 4.0. The scripts of the arm are included.

## Versions of the paper

*This section is in this repository only; it is not part of the Zenodo record.*

The paper has a longer and a shorter version. Both are on arXiv under the identifier 2611.34511; the version number
tells them apart.

- **Longer version:** [arXiv:2611.34511v2](https://arxiv.org/abs/2611.34511v2), 26 November 2026. 61 pages, 10 figures,
  and 17 tables, with the appendices in the paper and an online appendix of 55 pages as an ancillary file. (Version 1,
  of 25 November 2026, differs from it in punctuation, in the abstract, and in one appendix.)
  Cite as: Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam. SMOTE 25 Years of Magic: What
  Has Been Done, What the Evidence Shows, and Whom It Reached. arXiv:2611.34511v2, 2026.
- **Shorter version:** arXiv:2611.34511v3, December 2026. 36 pages, 3 figures, and 7 tables, with an online appendix
  of 107 pages as an ancillary file. The main text keeps the findings and the core numbers; the detail and the
  appendices of the longer version are in the online appendix. It is being posted to arXiv as a replacement, and
  https://arxiv.org/abs/2611.34511v3 works once arXiv has announced it.
  Cite as: Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam. SMOTE 25 Years of Magic: What
  Has Been Done, What the Evidence Shows, and Whom It Reached. arXiv:2611.34511v3, 2026.

The data and code of this deposit underlie both versions.

## How to cite

Please cite the paper: Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam. SMOTE 25 Years of Magic: What Has Been Done, What the Evidence Shows, and Whom It Reached. arXiv:2611.34511 (see "Versions of the paper" above for the longer and the shorter version). Journal version: to be added when the paper is published.
To cite these files: Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam. SMOTE25: data and code for "SMOTE 25 Years of Magic: What Has Been Done, What the Evidence Shows, and Whom It Reached". Zenodo, https://doi.org/10.5281/zenodo.24212321. The same
files are in the GitHub repository https://github.com/tohnperfect/smote25-deposit.

## Licenses

Data: CC BY 4.0 (`LICENSE-DATA.md`). Code: MIT (`LICENSE-CODE`).
