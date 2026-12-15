# Eagle Forecast Studio

**Where data science meets wildlife photography.**

Personal research project · Predictive analytics · Decision intelligence · Closed source

## Why I built it

As a wildlife photographer, I wanted to spend more time photographing bald eagles and less time driving from location to location looking for them. I needed something to help me determine which weekend would be optimal for my eagle photography trip. That question evolved into a personal research project exploring how historical observations and statistical forecasting can support better decisions.

## What it does

Eagle Forecast Studio analyzes winter bald eagle activity across 12 Mississippi River locks and dams. It combines historical survey analysis, statistical forecasting, uncertainty estimates and photography planning in a local Python/Streamlit application.

- Historical analysis spanning 12 winter seasons, with gaps.
- One- to four-week forecast evaluation and model comparison.
- Empirical prediction intervals and historical reliability assessment.
- Exploratory weather, river, climate and migration research.
- Photography opportunity scoring and approximate trip planning.
- JSON exports for supplemental AI-assisted research and interpretation.

## Selected research results

| Metric | Historical evaluation |
|---|---:|
| Observations per forecast horizon | 1,437 |
| Eligible survey dates | 138 |
| One-week seasonal top-three hit rate | 48.07% |
| One-week persistence top-three hit rate | 59.18% |
| Improvement | 11.11 percentage points |
| One-week nominal 90% interval coverage | 90.79% observed |

These are retrospective results, not guarantees of future performance. The top-three hit rate measures overlap with the observed top three, not exact count accuracy. See [validation results](research/VALIDATION.md).

## Explore the project

- [Architecture](architecture/OVERVIEW.md)
- [Research methodology](research/METHODOLOGY.md)
- [Validation results](research/VALIDATION.md)
- [Data sources and limitations](docs/DATA_SOURCES.md)
- [Photography workflow](docs/WORKFLOW.md)
- [Illustrative forecast report](sample-reports/EXAMPLE.md)
- [Roadmap](docs/ROADMAP.md)
- [Copyright and access](COPYRIGHT.md)

## Technology and author

Python, Streamlit, pandas, NumPy, statistical modeling, visualization and public data services.

Created by Sonny Ayran — cybersecurity professional and wildlife photographer. AI-assisted development and analysis support the project; interpretation and publication remain my responsibility.

## Project status

Active personal research. This repository is a documentation-only showcase. Application code, executable packages and internal configurations are not distributed. Forecasts are experimental and intended for photography planning, not wildlife management or safety decisions.
