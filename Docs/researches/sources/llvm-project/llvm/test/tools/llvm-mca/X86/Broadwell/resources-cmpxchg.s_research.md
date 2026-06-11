# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmpxchg.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmpxchg.s`
- Purpose: checks Broadwell cost modeling for `cmpxchg8b/16b`, with and without explicit `lock`.
- Important symbols/configuration: only four instructions are tested; expected results are very heavy (`14`/`19` uOps, high latency, load+store flags set).
- Dependencies/integration: validates complex atomic read-modify-write instruction tables in `llvm-mca`; resource checks exercise nearly every execution/load/store-related port.
- Risks: `lock` forms are expected to match unlocked forms here, so any future distinction in modeling or printing would break this file; atomics are especially sensitive to scheduler-table tweaks.
- Study notes: this is a compact example of an instruction-table test for expensive microcoded operations rather than simple ALU/vector ops.
