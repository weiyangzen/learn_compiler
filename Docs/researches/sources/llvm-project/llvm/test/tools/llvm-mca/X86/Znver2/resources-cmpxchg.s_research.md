# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-cmpxchg.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-cmpxchg.s`
- Purpose: checks Znver2 modeling for `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed forms.
- Important symbols/config: all operands are memory-only; expected output marks both `MayLoad` and `MayStore`.
- Dependencies/integration: validates difficult atomic/compound memory instruction entries in the scheduler model, including lock-prefixed decoding.
- Notable visible behavior: `cmpxchg8b` is modeled as extremely large (`18` uOps) but low latency `1`; `cmpxchg16b` is modeled as `1` uOp with `100` latency and no explicit resource pressure; locked and unlocked forms share the same visible numbers here.
- Risks/study notes: these numbers are clearly model-specific and likely approximate; unusual asymmetry between `cmpxchg8b` and `cmpxchg16b` makes this a likely hotspot when backend modeling changes.
