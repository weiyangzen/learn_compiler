# Research: sources/perfetto/protos/perfetto/metrics/android/irq_runtime_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/irq_runtime_metric.proto`
IRQ runtime metric with top-slice details, over-threshold stats, and separate `hw_irq`/`sw_irq` summaries. Standalone schema. Important study point is that threshold values are stored as strings, suggesting thresholds may be human-readable labels rather than pure numeric cutoffs.
