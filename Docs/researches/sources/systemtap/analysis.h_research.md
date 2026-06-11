# Research: sources/systemtap/analysis.h

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/analysis.h`
- Public wrapper for the optional Dyninst analysis interface.
- Important symbols:
  - Declares `liveness(...)` and `flush_analysis_caches()` when `HAVE_DYNINST`.
  - Provides macro fallbacks when Dyninst is absent: `liveness(...)` always yields `0`, `flush_analysis_caches()` is a no-op.
  - Documents the shared tri-state convention: `<0 false`, `==0 unknown`, `>0 true`.
- Dependencies: `config.h` for `HAVE_DYNINST`; relies on types like `systemtap_session`, `target_symbol`, `Dwarf_Addr`, and `location_context` being available through surrounding includes.
- Integration role: isolates Dyninst-dependent code behind a stable interface so the rest of SystemTap can compile with or without Dyninst support.
- Risks:
  - The fallback is a macro, not a function, so call-site debugging/type checking differs between Dyninst and non-Dyninst builds.
  - Header-level declarations assume prerequisite type visibility from other includes.
- Study notes: this file is small but important for understanding build-time feature gating and the meaning of a `0` result.
