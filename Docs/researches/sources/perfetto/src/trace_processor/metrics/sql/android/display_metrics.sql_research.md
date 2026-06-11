# Research: sources/perfetto/src/trace_processor/metrics/sql/android/display_metrics.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/display_metrics.sql`
Aggregates several display-health signals: duplicate frames (`SAME_FRAME`), DPU/DDIC underruns from counters and slices, panel refresh-rate spans from `panel_fps`, and `DisplayPowerController#updatePowerState` runtime. Key views are `same_frame`, `duplicate_frames_logged`, `dpu_underrun_detail`, `dpu_underrun`, `ddic_underrun_detail`, `non_repeated_panel_fps`, `panel_fps_spans`, `update_power_state_stats`, and `display_metrics_output`. Integration role is broad display diagnostics; risks/study notes: “old” and “new” DPU underrun sources are unioned then the max is taken, panel-FPS stats only observe value changes, and trace naming differences directly affect coverage.
