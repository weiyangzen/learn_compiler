# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umin-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umin-diagnostics.s`
- Purpose: negative tests for `umin`.
- Important symbols/config: same `not llvm-mc` pattern as `umax-diagnostics.s`.
- Covered failures: invalid list shape, misaligned starting register for a paired list, invalid restricted scalar source register, and suffix mismatch on that restricted register.
- Dependencies/integration: parser/semantic validation for grouped unsigned minimum instructions.
- Risks: message-string sensitivity and intentionally limited scope.
- Study notes: essentially the diagnostic twin of `umax-diagnostics.s`; good for confirming shared operand rules across related mnemonics.
