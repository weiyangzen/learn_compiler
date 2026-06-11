# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-4.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-4.s`
This regression targets another false-dependency case: `imulw %ax,%bx`, `lzcntw %ax,%bx`, `addw %cx,%bx`, with the comment explicitly stating `lzcnt` cannot run in parallel with `imul` because of `%bx`. The checks emphasize degraded throughput over 1500 iterations, `imulw`’s use of `Zn2Multiplier`, and the growing queue delays for the later instructions. Study note: it distinguishes true dataflow from scoreboard-style partial-register blocking, which is exactly the kind of microarchitectural modeling `llvm-mca` must preserve.
