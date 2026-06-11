# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.h`
- Purpose: declares the X86 LBR perf-event wrappers behind Linux/libpfm feature guards.
- Important symbols: `X86LbrPerfEvent`, `X86LbrCounter`, `checkLbrSupport()`, `start()`, `readOrError()`.
- Dependencies: `PerfHelper.h`, LLVM `Error`, and compile-time Linux/libpfm macros.
- Integration role: header consumed by the X86 target backend.
- Study notes: entire API disappears when the feature macros are absent, so callers must stay behind matching compile-time guards.
