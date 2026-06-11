# Research: sources/perfetto/protos/perfetto/trace/power/battery_counters.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/power/battery_counters.proto`
Purpose: captures instantaneous and cumulative battery measurements. Important symbols: `charge_counter_uah`, `capacity_percent`, signed `current_ua`, `current_avg_ua`, optional `name`, `energy_counter_uwh`, `voltage_uv`. Integration role: `TracePacket.battery`. Risks/study: mixed units and sign conventions matter; `name` is only relevant for multi-battery devices.
