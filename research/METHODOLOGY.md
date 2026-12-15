# Research methodology

## Research question

Can historical bald eagle surveys and recent activity help identify promising photography destinations more effectively than seasonal expectations alone?

## Study design

The dataset spans 12 available winter seasons between 2012/13 and 2025/26, excluding 2018/19 and 2020/21. Coverage varies by location and survey date. The study covers Locks and Dams 11–22; not every location appears in every season.

Candidate approaches include historical seasonal baselines, recent-activity persistence, momentum and adaptive combinations. Weather, river conditions, upstream freezing, snow and climate indices are evaluated as exploratory predictors. A candidate is not promoted simply because it fits historical data.

Chronological walk-forward evaluation uses earlier available observations to predict later surveys. Missing reports are not treated as zero. Model comparisons use common eligible observations within each horizon.

## Evaluation measures

- Top-three hit rate: average overlap between predicted and observed top-three destinations, divided by three, on eligible survey dates.
- Mean absolute error (MAE): average absolute difference between expected and observed eagle counts.
- Interval coverage: fraction of eligible actual counts within estimated prediction intervals.
- Interval width: the breadth of the uncertainty range; wider is not automatically better.

## Research limitations

Survey counts are snapshots, not complete population censuses. Missing observations, survey effort, variable migration and small numbers of winters constrain inference. Retrospective selection can overfit; prospective evaluation of issued forecasts is needed. Environmental associations do not establish causality. The photography index is a decision heuristic, not a validated probability of photographic success.
