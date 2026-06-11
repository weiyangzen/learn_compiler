# Research: sources/llvm-project/llvm/test/MC/RISCV/empty-string.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/empty-string.s`
- Purpose: negative parser test showing an empty string literal line is not treated as inert input.
- Important symbols/config: `REQUIRES: riscv-registered-target`; expected diagnostic is `unrecognized instruction mnemonic`.
- Dependencies/integration: exercises lexer/parser behavior through `llvm-mc`.
- Risks/study notes: tiny edge-case regression guard; likely prevents accidental token swallowing or silent acceptance.
