# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/clear-super-register-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/clear-super-register-2.s`
Two `LLVM-MCA-BEGIN/END` regions validate that `movss` and `movsd` explicitly zero upper XMM lanes, letting `addps` proceed without waiting for long `sqrtss`/`sqrtsd` completion. Important symbols are the paired scalar sqrt/load/add sequences and the distinct region-level totals; risk is that partial-register-write handling for SSE is easy to regress because the producer and consumer operate on overlapping but not identical lane widths.
