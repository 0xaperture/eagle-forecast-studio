# Model Validation and Confidence Report

> **SYNTHETIC DEMONSTRATION — NOT REAL DATA.** All locations, dates (relative to an imaginary issue date), observations, weather, scores and evaluation results below are invented. This is a mock report, not an application-generated forecast or evidence of actual performance. Do not use for travel planning.

## Illustrative retrospective experiment

Imagine 100 eligible survey dates and 400 location-level predictions per horizon. The following values are fabricated to demonstrate evaluation presentation, not derived from a simulation or actual backtest.

| Horizon | Seasonal top-three overlap | Persistence | Adaptive ensemble | Momentum |
|---|---:|---:|---:|---:|
| 1 week | 45% | 60% | 58% | 56% |
| 2 weeks | 45% | 51% | 55% | 53% |
| 3 weeks | 45% | 46% | 48% | 52% |
| 4 weeks | 45% | 45% | 45% | 45% |

Top-three overlap is the mean fraction of actual top-three locations also predicted in the top three. In this example persistence improves on the seasonal reference by 15 percentage points at one week.

| Horizon | Nominal interval coverage | Mock covered / eligible | Mock observed coverage | Mock mean width |
|---|---:|---:|---:|---:|
| 1 week | 90% | 270/300 | 90% | 110 |
| 2 weeks | 90% | 264/300 | 88% | 145 |
| 3 weeks | 90% | 276/300 | 92% | 180 |
| 4 weeks | 90% | 267/300 | 89% | 210 |

Coverage is the fraction of observations inside prediction intervals, not exact-count accuracy. Wider intervals may increase coverage at the expense of usefulness.

## Interpretation

The fictional results illustrate horizon-dependent model selection and the need for chronological validation, uncertainty assessment and prospective testing. They establish no real model performance.
