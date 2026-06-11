# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-cmpxchg.s

Source group: `group-007167-ecdd0182365b`
Grouped report: `Docs/researches/groups/group-007167-ecdd0182365b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-cmpxchg.s`
- Purpose: validates heavyweight atomic compare-exchange modeling for `cmpxchg8b`/`cmpxchg16b`, with and without `lock`.
- Important configuration: four instructions only, all memory operands. The checks mark them as both `MayLoad` and `MayStore`; the locked forms have identical numbers to the unlocked forms in this file.
- Important symbols/data: `cmpxchg8b` is modeled as `19` uOps, latency `3`, throughput `6.00`; `cmpxchg16b` as `28` uOps, latency `4`, throughput `14.75`. Resource pressure is concentrated entirely on the four integer ALUs in the reported tables.
- Dependencies/integration: this is a regression fence for unusual microcoded/atomic instruction modeling in the Znver3 backend as presented by llvm-mca.
- Risks: the equality between locked and unlocked forms is easy to overlook and could hide model simplification; the resource table is coarse here and does not expose memory-system nuance beyond flags.
- Study notes: this file is mostly about exceptional cost magnitude. Compared with neighboring scalar tests, these instructions are modeled as dramatically more expensive and throughput-limited.
