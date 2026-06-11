# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/histograms.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/histograms.sql`
Purpose: unifies Chrome histogram samples emitted on thread tracks and process tracks. Important symbols: CTE `hist` extracting `chrome_histogram_sample.name` and `.sample`, and final `chrome_histograms` union that attaches thread/process identity. Dependencies: `slice`, `thread_track`, `process_track`, `thread`, `process`; requires category `disabled-by-default-histogram_samples` or compatible datasource emission. Integration role: convenience table for querying histogram samples with execution context. Risks/study notes: only slices named `HistogramSample` in the specific category are included, so other emission patterns are ignored.
