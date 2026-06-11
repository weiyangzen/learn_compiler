# Research: sources/perfetto/protos/perfetto/metrics/android/display_metrics.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/display_metrics.proto`
Display subsystem metric with duplicate-frame counts, refresh-rate stats, update-power-state runtime, and DPU/DDIC underrun breakdowns. No imports. Main risks are schema evolution and deprecation handling (`total_dpu_underrun_count` deprecated in favor of nested `DpuState`), plus multiple similar concepts split between global and per-display views.
