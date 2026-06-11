# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/utils.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/utils.sql`
Purpose: normalizes raw device curves into concrete lookup tables and indexes, and derives CPU dependency metadata from them. Important symbols: `_filtered_curves_1d` and `_filtered_curves_2d` expand active/idle variants into a unified `idle` column; `_filtered_curves_l3`, `_gpu_filtered_curves`, `_tpu_filtered_curves`, and `_filtered_curves_interconnect` specialize other subsystems; `_cpu_w_dsu_dependency`, `_cpu_w_dependency_default_vote`, `_cpus_for_static`, and `_cpu_lut_dependencies` are metadata tables driving later dependency resolution. Dependencies/integration: pulls all intrinsic curve tables plus device and utility modules, and is the main contract between plugin data and estimator logic. Risks/study notes: GPU idle-state normalization maps active to `2`, which must stay in sync with GPU state encoding; default dependency voting chooses minimum `dep_freq`, a simple fallback that may underrepresent intended behavior; indexes suggest these tables are on hot join paths.
