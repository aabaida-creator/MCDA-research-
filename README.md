# Replication code

**Article:** *How sustainability, climate and artificial intelligence are reshaping multi-criteria decision analysis: A bibliometric and scientometric analysis*


This code reproduces every table, figure and number in the manuscript and its Supplementary Material, starting from the raw Scopus exports. `11_validate.py` compares 145 values reported in the submitted manuscript with the pipeline's output, and all of them match (`output/validation_report.md`). Stage 13, added in revision, computes the analyses of Appendix H (see Section 6).

## 1. Get the data

Scopus licence terms do not allow the records to be redistributed, so each user exports them again.

1. In Scopus › Advanced search, run the query below. The manuscript's search date is 4 June 2026. Later runs pick up records indexed after that date, so expect small differences.
2. Export **all fields** as CSV: citation information, bibliographic information, abstract and keywords, and include references. Scopus allows at most 20,000 records per export, so change the `PUBYEAR` limits and export three files:

| File name expected in `data/raw/` | Publication years |
|---|---|
| `2020_2022_18k.csv` | 2020–2022 |
| `2023_2024_15k.csv` | 2023–2024 |
| `2025_9k.csv` | 2025 |

The query:

```
TITLE-ABS-KEY ( ( "multi-criteria decision analysis" OR "multicriteria decision analysis"
  OR "multi criteria decision analysis" OR "multi-criteria decision making"
  OR "multicriteria decision making" OR "multi criteria decision making"
  OR "multiple criteria decision making" OR "multiple criteria decision analysis"
  OR "multiple criteria decision aid" OR "multi-attribute decision making"
  OR "multi-attribute utility theory" OR "multiple attribute utility theory"
  OR mcda OR mcdm OR madm )
  OR ( ( "analytic hierarchy process" OR ahp OR "analytic network process" OR anp OR topsis
  OR vikor OR electre OR promethee OR maut OR mavt OR macbeth OR dematel OR todim OR copras
  OR moora OR waspas OR "simple multi-attribute rating technique" )
  AND ( decision OR criteria OR "decision-making" OR ranking OR selection OR prioritization
  OR evaluation ) ) )
AND PUBYEAR > 2019 AND PUBYEAR < 2026
AND ( LIMIT-TO ( DOCTYPE , "ar" ) ) AND ( LIMIT-TO ( PUBSTAGE , "final" ) )
AND ( LIMIT-TO ( SRCTYPE , "j" ) ) AND ( LIMIT-TO ( LANGUAGE , "English" ) )
```

`output/tables/corpus_EIDs.csv` lists the Scopus identifiers (EIDs) of the 43,015 articles. You can rebuild exactly the same corpus by searching Scopus with `EID(...)`.

## 2. Install and run

Python 3.11 or later is needed; the published results used Python 3.13.

```
pip install -r requirements.txt
python run_all.py
```

`run_all.py` runs stages 01 to 14 in order, which takes about 6 minutes on a laptop. `logs/run_all_log.txt` is the log of the run behind the revised manuscript. The data can live in another folder:

```
MCDA_RAW_DIR=/path/to/exports python run_all.py
```

To re-run only some stages, give their numbers, e.g. `python run_all.py 06 10 11`. Each stage can also be run on its own (`python 06_keywords.py`); stages read the outputs of the earlier ones.

## 3. What each stage produces

Table and figure numbers refer to the revised article (December 2026) and its Supplementary Material (Appendices A–H). Docstrings in the stage scripts still use the numbering of an earlier, longer draft; Section 7 maps the two.

| Stage | Revised article | Main outputs (`output/`) |
|---|---|---|
| `01_corpus.py`: de-duplication, retraction filter, relevance check, removals by period | §3.1, Fig. 1 | `data/corpus.pkl`, `results/corpus.json`, `tables/corpus_EIDs.csv` |
| `02_performance.py`: output, sources, countries, authors, citations | Tables 2, 3, F.2, F.3; §4.1–4.2 | `tables/table2…table5`, `tables/countries_all.csv` |
| `03_laws.py`: Lotka (ML and Pao least squares, KS tests), Bradford zones | Table F.1, Fig. F.1 | `tables/table6_lotka_bradford.csv` |
| `04_prevalence.py`: method and theme shares, z-tests, annual series, Spearman | Figs. 5, 6, F.2, F.3; §4.3–4.4; Table C.3 | `tables/prevalence_*.csv`, `tables/themes_by_year.csv` |
| `05_period_test.py`: Jensen–Shannon test of the period boundary | §3.2; Appendix E | `results/period_test.json` |
| `06_keywords.py`: thesaurus, emerging/fading terms, clusters, 27-setting grid, Leiden | Tables F.6, F.7, E.1; Fig. 7 | `tables/table7_*`, `tables/table8_*`, `tables/tableS5_copairs.csv` |
| `07_references.py`: reference parsing and harmonisation, Price index, inflows | §3.4, §4.6; Fig. 9 | `data/refs_parsed.pkl`, `tables/price_index_by_year.csv`, `tables/knowledge_inflows.csv` |
| `08_bursts.py`: Kleinberg bursts and parameter sensitivity | §4.5; Fig. 8; Table E.2 | `tables/keyword_bursts.csv`, `tables/reference_bursts.csv`, `tables/tableS6_*` |
| `09_cocitation.py`: co-citation clusters, betweenness turning points | Tables F.4, F.5; §4.5 | `tables/table9_*`, `tables/table10_*` |
| `10_figures.py`: all figures, as vector PDF and 300-dpi PNG | Figs. 1–3, 5–9, F.1–F.3 | `figures/*.pdf`, `figures/*.png` |
| `11_validate.py`: comparison with the submitted manuscript | — | `validation_report.md` |
| `12_collaboration.py`: international co-authorship network and collaboration tests | §4.2, Fig. 4 | `figures/fig03b_collab_network.*`, `tables/collab_countries.csv`, `tables/collab_tests.csv` |
| `13_revision_checks.py`: analyses added in revision | Appendix H, Tables H.1–H.8; §3.1–3.3, §4.2–4.4, §5.1–5.2 | `tables/rev_*.csv`, `results/revision_checks.json`, `validation/validation_sample.xlsx` |
| `14_validation_results.py`: agreement, precision and use from the two coders' sheets (needs the coded sheets; see Section 6) | Appendix H.8, Table H.8; §3.3 | `tables/rev_A11_validation_by_family.csv`, `results/validation_coding.json` |

Shared code is in `lib/`:
- `dictionaries.py` holds every dictionary used in the paper: the MCDA anchor, 12 method families, 22 themes, the keyword thesaurus, knowledge-inflow domains and reference aliases (Table S4).
- `common.py` holds the field parsing and indicators.
- `networks.py` builds the networks (association strength, Louvain, Leiden).
- `bursts.py` implements Kleinberg's model.
- `references.py` parses and harmonises cited references.
- `style.py` sets the figure style.

`config.py` holds every parameter in Table S2. Country names are harmonised across Scopus spelling variants (e.g. Türkiye and Turkey) in `lib/dictionaries.py`.

## 4. Notes

- **Determinism.** Python randomises string hashing in each new process. That changes the order in which keywords and references come out of sets, and Louvain partitions depend on node order. `config.py` therefore fixes `PYTHONHASHSEED=1`, and each stage relaunches itself with it if necessary. With other hash seeds, up to five of the nine Period 1 co-membership counts in Table S5 move by one or two of the 27 settings, and the Period 1 Leiden ARIs range up to 0.84. This is the instability the robustness grid is designed to expose. Every pattern the article draws from Table S5 holds under all hash seeds tested: GIS stays with renewable energy and climate change, and GIS–LCA, GIS–SDGs, ML–optimisation and AI–sustainability all strengthen from Period 1 to Period 2.
- **Curated tables.** Some tables show a selection from the full ranked lists that the code writes:
  - **Table 7** shows twelve emerging and twelve fading terms, chosen by the authors to illustrate the groups discussed in §4.8. The complete lists, ranked by rate ratio, are in `tables/table7_emerging_keywords.csv` (at least 40 occurrences in Period 2) and `tables/table7_fading_keywords.csv` (at least 50 in Period 1).
  - **Table 10** shows five references per period. Two are left out: Roy (1968), which appears in both periods and is listed under Period 1, and a split variant of Hwang & Yoon (1981) ("multiple *attributes*"), which is a duplicate.
  - **Table 8 and Table 9** name clusters by marker keywords and references; see `cluster_label` and `MARKERS`. The "Main change" column of Table 8 is the authors' interpretation.
- **Context series.** The 2010–2019 counts in Fig. 2a come from Scopus Analyze and are not part of the corpus (Appendix B). They are stored in `config.py`.
- **Data protection.** `output/data/`, `output/validation/` and `data/coding/` hold Scopus content (records, titles and abstracts), so do not redistribute them. The CSV tables in `output/tables/` hold aggregate indicators only, and so does `corpus_EIDs.csv`, which is a list of identifiers.

## 5. Reference output

`expected_output/` holds the tables, results, figures and validation report from the run that produced the manuscript, so a new run can be compared file by file. It does not contain `output/data/`, which holds Scopus records.

## 6. Revision (December 2026)

Three files changed and two were added for the revised manuscript; everything else is as submitted.

- `01_corpus.py` also records how many records each removal step takes out of each period (`removed_duplicate_eid_by_period`, `removed_duplicate_doi_by_period`, `removed_retracted_by_period` in `results/corpus.json`): 12 records in 2020–2022 and 13 in 2023–2025, which reconciles the identification counts (18,158 and 24,882) with the final counts (18,146 and 24,869).
- `10_figures.py` draws Fig. 1 with these removals by period and the final count in each period box.
- `13_revision_checks.py` (new) computes the analyses of Appendix H with the same records, dictionaries and two-proportion z-tests as the main article:
  - A1: application breadth (16 application domains, Shannon evenness) and signals of method invention (Table H.3);
  - A2: system-level energy applications and their coupling with energy-system models, LCA and stakeholder terms (Table H.4);
  - A3 and A9: the AI category under narrow, baseline and broad definitions and in author keywords only, its components, and explainability terms among ML/AI articles (Table H.5);
  - A4: the two branches of the Scopus query, matched in titles, abstracts and author and index keywords (Table H.2);
  - A5: francophone affiliations among African articles (Section 4.2);
  - A6: persistence of the main changes by year and the 2020–2021 versus 2024–2025 split (Table H.6);
  - A7 and A8: mention versus title-or-keyword use, number of families per article and hybrid pairs (Table H.7);
  - A10: review and bibliometric titles in the corpus (Table H.1);
  - A11: the stratified random sample of 300 articles (25 per method family, seed 2026) for manual validation (Table H.8). The sample file contains titles and abstracts and is not distributed; it is rebuilt by the stage.

## 7. Numbering in earlier drafts

| Earlier draft (docstrings, file names) | Revised article |
|---|---|
| Table 2, Table 3, Table 4, Table 5 | Table 2, Table F.2, Table 3, Table F.3 |
| Table 6 | Table F.1 |
| Tables 7, 8 | Tables F.6, F.7 |
| Tables 9, 10 | Tables F.4, F.5 |
| Tables S2, S3, S4, S5, S6 | Tables C.2, C.3, D.1, E.1, E.2 |
| `fig03_geography`, `fig03b_collab_network` | Figs. 3, 4 |
| `fig04_methods`, `fig05b_topic_evolution` | Figs. 5, 6 |
| `fig04b_laws`, `figS1_themes`, `figS2_trajectories` | Figs. F.1, F.2, F.3 |
- `14_validation_results.py` (new) reads the two coders' sheets for that sample (`data/coding/coder_1.xlsx`, `coder_2.xlsx`, or the folder in `MCDA_CODING_DIR`) and reports agreement (percentage and Cohen's kappa), precision and the use of the matched method by family (Table H.8). The sheets contain titles and abstracts and are not distributed; `run_all.py` stops at this stage if they are missing, after all other outputs are written.
