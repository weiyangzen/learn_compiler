# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_histogram_summaries.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_histogram_summaries.sql`
- Purpose: computes per-histogram summary statistics and emits them as `ChromeHistogramSummaries`.
- Important symbols: import `chrome.histograms`; `HistogramSummaryTable` with `AVG`, `COUNT`, `SUM`, `MAX`, `PERCENTILE(..., 90/50)`.
- Dependencies/integration: wraps the standard `chrome_histograms` view into a proto-friendly summary.
- Risks/study notes: all stats are integer-cast, so fractional values are truncated; percentiles depend on Perfetto SQL percentile implementation semantics.
