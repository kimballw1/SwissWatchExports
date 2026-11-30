# Evolution in the Trade of Time

Why Swiss watch exports fell by half in pieces but rose 2.6x in value from 2000 to 2025, using Swiss customs data.

- **Interactive site:** https://kimballw1.github.io/SwissWatchExports/interactive/
- **Write-up:** [`WriteUp.html`](WriteUp.html) (rendered from [`WriteUp.qmd`](WriteUp.qmd)), also at https://kimballw1.github.io/SwissWatchExports/WriteUp.html

## Folder layout

| Path | What it is |
|---|---|
| `WriteUp.qmd` / `WriteUp.html` | The blog post (Quarto source and rendered file) |
| `code/` | R scripts, run in numeric order |
| `data/raw/` | Downloaded source data |
| `data/clean/` | Cleaned data and merged panels, with a codebook |
| `output/` | Figures, tables and saved regression results used by the write-up |
| `interactive/` | Interactive site: `index.html` plus the embedded `paper.html` |
| `references.bib` | Data sources cited in the write-up |

## Reproducing

Open `Econ423Project.Rproj` in RStudio and run the scripts in order:

1. `code/01_Clean.R` cleans the raw data and builds the panels in `data/clean/`
2. `code/02_Descriptives.R` and `code/02_Price_Volume_Decomposition.R` make the descriptive figures and the decomposition
3. `code/03_*.R` run the smartwatch, wealth and gold regressions and save results to `output/`

Then render the write-up with `quarto render WriteUp.qmd`.

The raw customs file (`data/raw/bazg_watch_exports_monthly.csv`) is too large for GitHub, so it is not in the repo. You can download it from the Swiss Federal Office for Customs and Border Security (Swiss-Impex). The cleaned version is included, so every script from step 2 onward runs without it.

To rebuild the interactive site after re-rendering the write-up, run `python3 interactive/build.py`. It needs pandas, geopandas and pyogrio.
