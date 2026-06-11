# Research: sources/llvm-project/llvm/test/MC/RISCV/insn-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn-invalid.s`
Negative coverage for generic `.insn` parsing on `riscv32`. It exercises operand-count failures, invalid format tags, immediate/range checks, raw-length encoding rules, and parser-expression errors; it depends on `llvm-mc` diagnostics and `FileCheck` column matching, so the main risk is brittle line/column text when `.insn` grammar or validation rules change.
