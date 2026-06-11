# Research: sources/llvm-project/llvm/test/MC/X86/apx/xor-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-intel.s`
- Purpose: Intel-syntax mirror of APX `xor` coverage.
- Important symbols/config: matches the AT&T file’s operand matrix for immediates, registers, memory, `{nf}`, and APX 3-operand forms.
- Dependencies/integration: validates Intel front-end behavior for one of the most heavily used scalar ALU ops under APX.
- Risks: same destination-first ambiguity as other Intel APX arithmetic tests; byte checks mitigate it.
- Study notes: useful reference for how LLVM prints APX non-destructive integer ALU operations in Intel syntax consistently across opcodes.
