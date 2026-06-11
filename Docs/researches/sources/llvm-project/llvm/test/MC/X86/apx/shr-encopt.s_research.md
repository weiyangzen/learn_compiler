# Research: sources/llvm-project/llvm/test/MC/X86/apx/shr-encopt.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-encopt.s`
- Purpose: verifies `shr $1,...` short-form encoding optimization.
- Important symbols/config: covers `{evex}`, `{nf}`, 3-operand APX, and memory forms across all widths.
- Dependencies/integration: checks assembler canonicalization from explicit immediate-one syntax to `d0/d1` encodings.
- Risks: same ABI-visible byte regression risk as `shl-encopt.s`.
- Study notes: printed output drops the literal `1`, confirming LLVM’s preferred canonical assembly text.
