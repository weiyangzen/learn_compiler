# Research: sources/llvm-project/llvm/test/MC/X86/apx/div-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/div-intel.s`
- Purpose: Intel-syntax version of APX `div` coverage for unary register and memory operands with `{evex}` and `{nf}`.
- Important details: It checks typed memory printing only, since `div` has no alternate operand ordering to stress. Integration-wise this is syntax parity for APX prefix handling; study note is that any failure here likely points to shared unary-op parsing rather than divide-specific semantics.
