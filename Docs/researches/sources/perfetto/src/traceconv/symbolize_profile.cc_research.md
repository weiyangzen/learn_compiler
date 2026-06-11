# Research: sources/perfetto/src/traceconv/symbolize_profile.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/symbolize_profile.cc`
- Purpose: ingests a trace, runs Perfetto symbolization, and emits symbol packets that can be prepended/appended back into trace data.
- Important symbols/config: `SymbolizeProfile`; environment selection via `BREAKPAD_SYMBOL_DIR` or `PERFETTO_SYMBOLIZER_MODE`, using `profiling::GetPerfettoBinaryPath()` for index/find modes. Depends on `TraceProcessor`, `ReadTraceUnfinalized`, and `profiling::SymbolizeDatabaseAndLog`.
- Risk/study notes: hard-fails if no symbol paths are configured or symbolization reports an error; useful as the minimal “trace in, symbol packets out” path for native-symbol enrichment.
