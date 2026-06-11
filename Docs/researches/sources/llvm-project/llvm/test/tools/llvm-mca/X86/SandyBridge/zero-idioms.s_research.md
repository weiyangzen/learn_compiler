# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/zero-idioms.s

Source group: `group-007134-a44081bea728`
Grouped report: `Docs/researches/groups/group-007134-a44081bea728_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/zero-idioms.s`
- Purpose: tests Sandy Bridge zero-idiom recognition and its impact on latency, throughput, register-file mappings, resource pressure, timeline, and wait statistics.
- Important configuration: `llvm-mca` runs with `-timeline -register-file-stats -iterations=1`; the opening comment documents the intended architectural boundary: renamer-based zeroing should not apply to 16/8-bit GPRs, MMX, or `ANDN` variants.
- Important symbols/data: instruction groups deliberately compare recognized zero idioms (`sub/xor`, XMM/YMM `xor*`, many self-sub/self-compare vector forms) against non-zero-idiom or unsupported cases (`MMX`, `pandn`/`andn*`). Check data shows recognized idioms with zero latency and no resource pressure, while unsupported cases still execute on integer/SIMD ports and occupy mappings.
- Dependencies/integration: depends on the Sandy Bridge renamer/zero-idiom model inside `llvm-mca`, the timeline renderer, register-file accounting, and `FileCheck`.
- Risks: this file is semantically dense; a small change in zero-idiom classification can affect instruction info, resource tables, timeline rows, and average-wait tables. The commented-out invalid `pcmpgtq %mm2, %mm2` line also documents an assembler constraint that future edits must preserve.
- Study notes: the test shows LLVM distinguishing between “value becomes zero/all-ones by dependency breaking” and “same-looking algebraic operation that still consumes execution resources.” XMM/YMM self-ops are heavily optimized; MMX counterparts are not. `ANDN` variants remain executed instructions even when source and destination match.
