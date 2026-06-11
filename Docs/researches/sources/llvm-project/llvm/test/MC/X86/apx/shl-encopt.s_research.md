# Research: sources/llvm-project/llvm/test/MC/X86/apx/shl-encopt.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-encopt.s`
- Purpose: focused encoding-optimization test ensuring `shl $1,...` uses the short implicit-count encodings.
- Important symbols/config: checks `{evex}`, `{nf}`, APX 3-operand, and memory forms across all widths; verifies output prints without explicit `$1`.
- Dependencies/integration: relies on assembler canonicalization/optimization, not just raw acceptance.
- Risks: if MC stops folding immediate `1` to `D0/D1`, codegen remains functionally correct but ABI-visible bytes change; this test catches that.
- Study notes: compare against `shl-att.s` to see the optimized `d0/d1` choice replacing `c0/c1 + imm8`.
