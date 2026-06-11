# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_irq_runtime.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_irq_runtime.sql`
Purpose: reports longest and threshold-exceeding IRQ slice runtimes for hardware and software IRQs.

Important symbols/configuration: filters `slice` on `category = 'irq'`; partitions into `hw_irq_runtime` by `name GLOB 'IRQ (*)'`; top-level metric includes max runtime, count, anomaly ratio, and top 10 longest slices.

Dependencies/integration: uses raw slice table only.

Risks: hardware/software classification is name-based; thresholds are hard-coded to 1 ms and 5 ms.

Study notes: straightforward anomaly-style metric over IRQ slices.
