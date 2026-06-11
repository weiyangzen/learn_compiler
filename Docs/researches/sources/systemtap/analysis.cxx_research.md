# Research: sources/systemtap/analysis.cxx

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/analysis.cxx`
- Implements Dyninst-backed register liveness analysis for probe locations when `HAVE_DYNINST` is enabled.
- Important symbols:
  - `bin_info`, `cached_info`, `flush_analysis_caches()` cache parsed binaries (`Symtab`, `SymtabCodeSource`, `CodeObject`).
  - `analysis` constructor opens/parses an executable and reuses cached parse state.
  - Architecture-specific `dyninst_register_64` / `dyninst_register_32` tables translate DWARF register numbers to Dyninst `MachRegister`s.
  - `cached_liveness` stores `LivenessAnalyzer*` keyed by executable path.
  - `liveness(...)` returns tri-state semantics: `1` live, `-1` not live, `0` unknown/unavailable.
- Dependencies:
  - Local: `config.h`, `session.h`, `loc2stap.h`, `analysis.h`.
  - External: Dyninst `SymtabAPI`, `ParseAPI`, `liveness`, `dyn_regs`, plus DWARF/location types from included headers.
- Integration role: this is an optional analysis pass used to decide whether a register-resident variable is live at a probe point inside a parsed function/basic block.
- Risks:
  - All cache ownership is manual; callers must invoke `flush_analysis_caches()` or parsed objects and analyzers persist.
  - Only `std::bad_alloc` is caught; other Dyninst failures fall back only through null checks or exceptions escaping elsewhere.
  - Register translation is compile-time architecture gated; unsupported width/arch combinations quietly return `0`.
  - `cached_liveness` is keyed only by executable, so reuse assumptions depend on Dyninst `LivenessAnalyzer` behavior across multiple functions.
- Study notes: trace `liveness()` in order: parse executable, inspect `ctx.locations.back()`, map DWARF register, find containing `Function`/`Block`, query `LivenessAnalyzer::Before`.
