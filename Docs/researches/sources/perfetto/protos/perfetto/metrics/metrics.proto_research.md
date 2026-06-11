# Research: sources/perfetto/protos/perfetto/metrics/metrics.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/metrics.proto`
Purpose: central registry/root message for Perfetto “v1” metrics and trace metadata/stats. Key symbols: `TraceMetadata`, `TraceAnalysisStats`, and especially `TraceMetrics`, which imports many Android/common protos, reserves removed slots, exposes many optional metric fields, and declares extension ranges for demo/vendor/Chrome/WebView/AndroidXR metrics; comments explicitly say v1 is soft-deprecated and no new fields should be added. Dependencies/integration: this is the hub every extension file targets and the build graph fans into. Risks/study notes: extremely high compatibility surface, heavy import graph, and mixed direct fields plus extensions make tag management critical.
