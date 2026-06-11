# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-miflags.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-miflags.td`
Purpose: tests matching and rewriting `MIFlags` in combiner rules. `MIFlagsTest` matches a `G_ZEXT` with required and forbidden flags, then emits a `G_MUL` copying, setting, and unsetting flags. Role: validates both predicate-side flag tests and apply-side `GIR_CopyMIFlags`/`GIR_SetMIFlags`/`GIR_UnsetMIFlags`. Risk/study note: this is correctness-critical for fast-math-like flags.
