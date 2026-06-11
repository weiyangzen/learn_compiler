# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.cpp

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.cpp`
- Purpose: implements lookup and derived-table construction for x86 register/memory folding, unfolding, and broadcast-folding tables.
- Important symbols/config: includes generated `X86GenFoldTables.inc`; uses `lookupFoldTableImpl` for binary search and debug-time sort/uniqueness checks; builds lazy static helper structs `X86MemUnfoldTable` and `X86BroadcastFoldTable`.
- Dependencies: depends on `X86InstrFoldTables.h`, `X86InstrInfo.h`, `llvm::lower_bound`, `array_pod_sort`, and the generated fold tables plus `TB_*` flag bits from `X86FoldTablesUtils.h`.
- Integration role: this is backend infrastructure for deciding whether a register-form instruction can fold a memory operand, unfold back to a register form, or switch to a broadcast form, which later optimization/isel code can query cheaply.
- Risks: correctness depends on generated table ordering and flag consistency. The unfolding path deliberately drops entries with `TB_NO_REVERSE`; broadcast-by-size lookup may yield multiple same-key entries and therefore relies on post-search linear scan plus `matchBroadcastSize`.
- Study notes: follow the three layers separately: direct folding lookup, lazily built unfold table, and lazily built memory->broadcast table. The comments on `Table2Addr` vs `Table0..4` help decode flag usage.
