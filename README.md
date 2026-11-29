# DAS732 A3: Three Visual Analytics Workflows

**From Snapshots to Trajectories: three visual analytics workflows on global internet adoption**
Team Plot Twist: Parikshith Aithal K V (BT2024249), Sindhoor Ganapathi Hegde (BT2024014), Varshith M Gowda (BT2024227)

Core dataset: the OWID "Internet" panel from A1 (217 countries, 1960 to 2025). The A1 report is the appendix of the A3 report.

## The workflows

One main question (*can infrastructure and history explain and forecast which countries get online, and does feeding
each iteration's inferences back into the data change the answer?*) is answered by three unrolled Keim workflows, one
per family of methods. Each workflow diagram carries its question and hypotheses with verdicts, the figures plugged
into the stage that produced them, a numbered analysis path, and one edge labelled "Feedback loop" whose
transformation changes the data (not just a filter).

| Workflow | Iteration 1 (raw) | Feedback loop T | Iteration 2 (transformed) |
|---|---|---|---|
| W1 Statistics | V1, V1d, V2, V3 | artefact rules; per-owner mobile; each curve in its own time `t - t0` and scale `y/L`; headroom | V9, V1c, V1e, V1f |
| W2 Unsupervised | V4, V5, V5b, V6, V6b, V6c | snapshot to 2000-2025 trajectories; Euclidean to DTW | V8a, V8, V8d |
| W3 Supervised | V7 | 13 history features from W1's inferences; in-fold MICE; drift-triggered conformal re-calibration | V10, V11, V12b, V13, V12 |

V0 shows the three workflows together and V14 is the synthesis.

## What is in this folder

| Path | Contents |
|---|---|
| `report/DAS732_A3_Report.pdf` | IEEE-format report, 25 pages, with the A1 report appended (47 pages in total; A1 is not assessed) |
| `report/DAS732_A3_Report.tex` | LaTeX source. Figures are read from `report/figs/` and `report/diagrams/` |
| `images/` | The 28 report figures as 29 PNG files (V11 has two panels, V11a and V11b). The diagrams (V0, W1-W3) are also vector PDFs in `report/diagrams/` |
| `report/diagrams/` | TikZ sources and vector PDFs of the workflow diagrams (V0, W1-W3) |
| `report/figs/`, `report/diagrams/thumbs/` | Size-optimised copies of `images/` used by the report PDF |
| `slides/` | Data-story deck (6-minute cut, PPTX and PDF) |
| `app.py` | Interactive Streamlit demo; tabs are tagged with their workflow, and the Workflow tab shows V0 and W1-W3 |
| `src/` | All code |
| `outputs/` | Every table and number quoted in the report (CSV/JSON), plus the run logs |
| `data/raw/` | `master_dataset.csv` (A1 merged panel) and `region_lookup.csv` (A1 continents) |
| `data/processed/` | Generated parquet files (iteration-2 panel, out-of-fold predictions, forecasts) |

## Run it

```bash
pip install -r requirements.txt   # exact versions (Python 3.14); other versions shift forecast numbers slightly
python src/run_all.py             # regenerates images/ and outputs/
python -m streamlit run app.py    # interactive demo
cd report && latexmk -pdf DAS732_A3_Report.tex
```

## Use of AI tools

Generative AI was used as follows. Claude (Anthropic) helped write and edit the report text, generated parts of the
analysis code and the code that draws the workflow diagrams, and was used to discuss and refine our research
questions and hypotheses. Antigravity was used to write the user-interface code of the interactive demonstrator. The team ran every analysis, checked every number against the generated outputs, and is responsible for
the content. Each member's individual statement is in `AI_DISCLOSURE_STATEMENT.pdf`.
