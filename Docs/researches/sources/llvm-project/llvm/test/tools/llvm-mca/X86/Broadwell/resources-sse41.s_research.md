# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse41.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse41.s`
- Purpose: covers SSE4.1 blend, dot-product, extract/insert, min/max, sign/zero-extend moves, packed multiplies, `ptest`, and rounding instructions.
- Important symbols/configuration: several instructions are multi-uOp despite simple syntax (`blendv*`, `dpp*`, `pmulld`, `round*`); store-extract forms validate store pressure and memory flags; `movntdqa` is modeled as a load-only streaming read.
- Dependencies/integration: validates Broadwell SSE4.1 scheduling classes and correct canonical printing of implicit-mask forms like `blendvpd`/`pblendvb`.
- Risks: implicit-mask instructions and dot-product instructions are easy places for mnemonic-print or operand-order regressions; many rows depend on subtle multi-uOp decomposition.
- Study notes: useful for seeing which SSE4.1 instructions are treated as simple shuffles versus genuinely heavier compound operations.
