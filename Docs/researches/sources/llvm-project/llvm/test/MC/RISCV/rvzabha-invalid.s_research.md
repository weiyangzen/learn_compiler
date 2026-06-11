# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzabha-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-invalid.s`
Purpose: Negative syntax/feature-rule tests for byte/halfword AMOs.
Important symbols/configuration: Uses `+a,+zabha`; checks mandatory parenthesized memory operand, zero-only offset restriction, invalid suffix spellings, and non-zero offsets on `amocas.b/h`.
Dependencies/integration: Assembler syntax validation for narrowed AMO memory operands and suffix parsing.
Risks/study notes: The zero-offset rule is explicit and important: syntax accepts optional offsets only when they are `0`.
