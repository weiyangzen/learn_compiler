# Research: sources/perfetto/src/trace_processor/metrics/sql/android/g2d_duration.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/g2d_duration.sql`
Templated G2D duration extractor over `g2d_frame_{{g2d_type}}*` counters. It builds raw spans (`raw_g2d_*_spans`), valid active spans (`g2d_*_spans`), anomaly rows (`g2d_*_errors`), per-track instances (`g2d_*_instances`), and final `{{output_table}}` proto. Integration role is reusable frame-duration/error summarization for hardware/software G2D; risks/study notes: correctness depends on clean 0/1 counter transitions, and error logic explicitly flags repeated 1s or repeated 0 edges.
