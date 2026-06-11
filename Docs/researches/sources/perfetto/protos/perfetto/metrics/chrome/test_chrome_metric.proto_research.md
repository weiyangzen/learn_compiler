# Research: sources/perfetto/protos/perfetto/metrics/chrome/test_chrome_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/test_chrome_metric.proto`
Purpose: tiny test-only Chrome metric used to validate the extension mechanism and metric pipeline. Key symbols: `TestChromeMetric.test_value` with a custom `unit` annotation. Dependencies/integration: imported into `all_chrome_metrics.proto` as extension `1001`. Risks/study notes: low functional value beyond plumbing; because it occupies a real extension number, compatibility still matters.
