# Research: sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.cc`
- Purpose: implements `__intrinsic_window`, a SQLite virtual table that synthesizes evenly spaced `[ts, dur]` windows over a configured interval.
- Important symbols: `kSchema` defines hidden config columns plus visible `ts`, `dur`, `quantum_ts`; `BestIndex` special-cases `rowid = ?` to support “return first row only”; `Filter/Next/Eof/Column` drive cursor iteration.
- Dependencies: SQLite vtab API, `sqlite::Module<>` helpers, Perfetto SQL plugin registration, `base::StringToInt64`, `sqlite::result`.
- Integration role: registered through `WindowOperatorPlugin::RegisterSqliteModules`, exposing the intrinsic table to trace-processor SQL.
- Risks: `kWindowDur` column returns `static_cast<int>(t->window_dur)` instead of `sqlite_int64`, which can truncate large durations; `quantum == 0` falls back to whole-window step, so callers must know that semantic; `Rowid` deliberately unsupported.
- Study notes: `idxNum` is used as a boolean transport from `BestIndex` to `Filter`; `kReturnFirst` is mainly for update-like SQLite patterns needing a single row.
