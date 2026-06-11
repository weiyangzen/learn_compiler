# Research: sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.h`
- Purpose: declares the virtual-table module and its in-memory state.
- Important symbols: `FilterType`, `Vtab` config (`quantum`, `window_start`, `window_dur`), `Cursor` iteration state (`window_end`, `step_size`, `current_ts`, `quantum_ts`, `row_id`), `kModule = CreateModule()`.
- Dependencies: `sqlite::Module<WindowOperatorModule>` wrapper over `sqlite3_module`.
- Integration role: header-level contract used by plugin registration and SQLite module creation.
- Risks: `kType = kCreateOnly` means instances are parameterized at creation time only; default `window_dur = int64 max` is safe for SQLite typing but can amplify overflow mistakes in callers.
- Study notes: comment explicitly documents `kReturnFirst` as useful for `UPDATE`-style access patterns.
