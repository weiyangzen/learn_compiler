# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/device_infos.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/device_infos.sql`
Purpose: repository-local device catalog for Wattson, defining supported devices, CPU-policy layouts, idle offsets/mappings, devfreq requirements, vote behavior, and GPU IDs. Important symbols: `_wattson_device` resolves the active device from guest SoC metadata, SoC metadata, or device-name mapping; `_dev_cpu_policy_map`, `_device_policies`, and `_policy_masks` drive CPU aggregation; `_use_devfreq*`, `_idle_state_map_override`, `_deepest_idle`, `_dev_vote_by_freq`, and `_gpuid_map` parameterize multiple subsystems. Dependencies/integration: anchored on `android.device` metadata and helper macros from `wattson.utils`. Risks/study notes: this is a large hand-maintained lookup source with many magic constants and explicit CPU counts; unsupported devices simply disappear because `_wattson_device` joins against supported offset rows; adding new SoCs requires coherent updates across several tables here.
