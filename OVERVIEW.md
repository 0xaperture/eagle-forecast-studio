# Conceptual architecture

The Studio separates quantitative forecasting from exploratory research and human decision-making. This diagram describes responsibilities, not implementation details.

```mermaid
flowchart TD
 A[Official historical surveys] --> B[Data quality and historical analysis]
 B --> C[Statistical forecasts]
 B --> D[Walk-forward evaluation]
 D --> E[Uncertainty calibration]
 E --> F[Photography decision support]
 C --> F
 G[Weather and river data] --> H[Exploratory predictor research]
 B --> H
 I[Daylight and travel estimates] --> F
 F --> J[Analysis export]
 J --> K[AI-assisted public-source research]
 K --> L[Human trip decision]
 F --> L
```

| Layer | Responsibility |
|---|---|
| Data | Preserve observation dates, distinguish missing counts from zero and review imports. |
| Forecast | Estimate expected activity using historical and recent observations. |
| Evaluation | Compare candidates against earlier-season baselines using chronological tests. |
| Uncertainty | Describe historical interval coverage and forecast limitations. |
| Photography | Combine activity, reliability, weather, daylight and approximate travel considerations. |
| Intelligence | Research recent public sightings independently of the statistical forecast. |

Environmental predictors are research candidates, not assumed operational improvements. The application runs locally; optional AI-assisted interpretation can use exported summaries. Source code, parameters, storage layouts and internal interfaces are intentionally omitted.
