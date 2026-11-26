# Daily Training · Workout Log and Progress Tracking

**Making daily exercise records easier to capture, compare and understand.**

[Back to portfolio](../README.md)

<img src="../assets/fitness-exercise-detail.png" alt="Exercise detail showing start and finish illustrations and a muscle diagram; no personal workout history" width="320">

*Exercise reference interface; no personal workout records are shown. Illustration credits are listed below.*

## The user problem

A short training note often leaves out details that matter later: which machine was used, whether the weight was per side, or whether a set was actually completed. Combining unlike records can make a progress chart misleading.

## What I built

- A mobile-oriented workout log with exercises, equipment, weights, repetitions and completion status.
- Exercise discovery with Chinese instructions, reference illustrations and muscle-group views.
- Progress views that separate exercises, equipment and weight conventions.
- A calendar that distinguishes completed training or explicitly recorded attendance from plans.
- Browser persistence plus export/import for backup and recovery.
- Historical-record handling that preserves incomplete notes without treating them as completed performance.

## A design decision that matters

**Comparable records need a consistent meaning.** Weight per side is stored separately from an unspecified total weight. Different equipment is tracked separately, and unfinished sets do not enter completed-set statistics.

**Missing information stays missing.** A historical note containing a weight but no repetitions can be completed later. It does not become a fabricated training result merely to fill a chart.

These choices connect data quality with the user experience: the chart should help someone interpret their training rather than reward more data points.

## Technology

JavaScript · HTML/CSS · browser local storage · import/export · exercise data mapping · SVG muscle diagrams · progress visualization

## What this project demonstrates

Product iteration around a recurring personal need, careful interpretation of user-entered data, and a compact interface combining record entry with visual feedback.

**中文摘要：** 手机健身日志，记录动作、器械、重量、次数和完成状态，并按日期查看趋势。不同器械与重量口径分开统计，缺失信息保留待补，避免训练图表产生误导。

[Exercise and muscle illustration credits](../ASSET-CREDITS.md#daily-training) · [Back to portfolio](../README.md)
